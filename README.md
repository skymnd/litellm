# LiteLLM in a homelab

This repo is my personal configuration for running
[LiteLLM](https://docs.litellm.ai/) on my homelab with docker-compose.
LiteLLM is an OpenAI-compatible gateway. Here it sits in front of Amazon Ergo-1.0 on AWS Bedrock so
that each person signs in with Authentik, creates their own API key, and their spend is tracked per user.

LiteLLM and its Postgres database run on the Traefik VM. They are not internet-facing.

Users only reach Ergo through LiteLLM. The AWS side (the `litellm-bedrock` IAM user and the policy that
lets it invoke Ergo) is in the `ai` unit of `terraform-aws`.

## Environment Variables

Copy `.env.template` to `.env` and fill it in.

| Variable | Purpose |
| --- | --- |
| `HOMELAB_DOMAIN` | Base domain. LiteLLM is served at `litellm.<domain>` |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Postgres. Use a password without URL special characters, it is placed in a connection URL |
| `LITELLM_MASTER_KEY` | Admin key and break-glass login. Must start with `sk-` |
| `LITELLM_SALT_KEY` | Encrypts credentials stored in the database. Set it once, changing it later makes stored credentials unreadable |
| `AWS_BEARER_TOKEN_BEDROCK` | Bedrock API key for the `litellm-bedrock` IAM user |
| `NTFY_URL`, `NTFY_AUTH` | ntfy topic for budget alerts and the base64 value of its write-only token. See the ntfy repo README |
| `AUTHENTIK_URL` | Base URL of Authentik, for example `https://auth.domain.tld` |
| `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` | From the LiteLLM provider in Authentik |

## Models

`config.yaml` defines two models:

| Model | Maps to | Used for |
| --- | --- | --- |
| `ergo` | `global.amazon.ergo-1.0` | Coding, for people signed in to LiteLLM |
| `luna` | `global.openai.gpt-6-luna` | Mealie (recipe import and ingredient parsing). Accepts text and images, no audio |

Both use the Global inference profile in eu-west-1, the only kind available from EU Regions. Global profiles
can process requests in any Region, so the data is not kept in the EU. For `luna`, Bedrock also keeps inputs and
outputs that its abuse classifier flags for up to 30 days. The IAM policy for `luna` is in the `ai` unit of
`terraform-aws`, and the first call may need OpenAI's model terms accepted in the Bedrock console. If it is
denied, read the error: it can name the account's default Bedrock project as a missing resource.
Prices come from LiteLLM's built-in price list, which it refreshes from GitHub at startup, so `ergo` has none in
the config. `luna` has fallback prices in `config.yaml` ($0.10 per million input tokens, $0.50 per million output)
in case the list lacks the model. After the first request, check that the spend in the UI is not zero. If a
model is missing from the list, spend shows as zero, and you can add `input_cost_per_token` and
`output_cost_per_token` under `litellm_params` as a fallback.

## Key for Mealie

Mealie calls LiteLLM with its own virtual key so its spend is separate. Create it once, signed in as an admin
(Virtual Keys > Create New Key):

| Field | Value |
| --- | --- |
| Key alias | `mealie` |
| Models | `luna` only |
| Max budget | `5` (USD) |
| Budget duration | `1mo` |

Copy the key (it starts with `sk-`) into Mealie's group settings, see the `mealie` repo README. It counts toward
the whole-proxy cap below. The Grafana `mealie-overview` dashboard filters LiteLLM metrics on the `mealie` alias.
Test it with:

```sh
curl https://litellm.<domain>/v1/chat/completions \
  -H "Authorization: Bearer <mealie key>" -H "Content-Type: application/json" \
  -d '{"model":"luna","messages":[{"role":"user","content":"Say hello"}]}'
```

## Sign-in with Authentik

The LiteLLM application is defined in `authentik/terraform` (`oauth2_providers.litellm`).

The master key still works for username/password login (`admin` and the master key) if Authentik is down.

## Budgets and alerts

Set in `config.yaml`:

| Budget | Value | Notes |
| --- | --- | --- |
| Each SSO user | $20 per month | `max_internal_user_budget`. Covers all of that user's personal keys. |
| Whole proxy | $30 per month | `max_budget`. Everyone's spend together, including the master key. Requests fail once it is spent. |

LiteLLM sends a budget alert to ntfy (topic `litellm-budget`) when 15% of a user or whole-proxy budget is left, and
again when it is spent. It checks on the next request after spend crosses the threshold, and sends each alert at most
once per 24 hours.
```

## Creating and rotating the Bedrock API key

The key is not managed by Terraform so the secret never enters state. After applying the `ai` unit:

```sh
aws iam create-service-specific-credential \
  --user-name litellm-bedrock \
  --service-name bedrock.amazonaws.com \
  --credential-age-days 90
```

Put `ServiceApiKeyValue` in `AWS_BEARER_TOKEN_BEDROCK` and redeploy. The key expires after the number of days
you choose. Before then, create a new one, update `.env`, redeploy, and delete the old one with
`aws iam delete-service-specific-credential` (list them with `aws iam list-service-specific-credentials`).

## Deployment

The Gitea Actions workflow in `.gitea/workflows/deploy.yml` calls the reusable workflow in the central
`ansible` repository, which updates the VM, pulls this repo, starts the Compose services,
checks `https://litellm.<domain>/health/liveliness` and sends an ntfy message if the run fails.
Configure the same Gitea variables and secrets as the other repos.

`.env` is not in git. Create it on the VM at `/home/md/litellm/.env` before the first deploy.

## Monitoring

LiteLLM serves Prometheus metrics from a separate listener on port 4001. The port is not published and
Traefik does not route to it, so it is reachable only on the `proxy` Docker network.
`prom-docker/prometheus.yml` has a `litellm` job that scrapes `litellm:4001`. This relies on Prometheus being on
the same VM and `proxy` network, as it is for Coder. The `grafana` repo has a
`litellm-overview` dashboard (spend and usage per user, health, latency, and LiteLLM's official all-metrics
dashboard as collapsed rows). The `Target down` alert there covers the `litellm` job without changes.
