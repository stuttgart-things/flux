# litellm

[LiteLLM](https://docs.litellm.ai) as the LLM gateway of a lab
(stuttgart-things/stuttgart-things#5768). Apps ask for an alias, the model behind
it is set here.

| Alias | `components/models-openrouter` | `components/models-ollama-gpu` |
|---|---|---|
| `chat-default` | OpenRouter, then a second OpenRouter model | `bonsai-27b` on ollama-gpu, then OpenRouter |
| `chat-quality` | OpenRouter Nemotron 3 Ultra, then the two models of `chat-default` | the same model, then `chat-default` |
| `embed-default` | OpenRouter `baai/bge-m3` | `bge-m3` on ollama-gpu, then OpenRouter `baai/bge-m3` |
| `embed-openai-small` | OpenRouter `openai/text-embedding-3-small`, paid, no fallback | the same |

Pick exactly **one** models component. Swapping it is how the Harvester lab
switches to OpenRouter only. Another embedding model means re-indexing every
consumer. Do not run LiteLLM on ollama-gpu itself: the fallback would go down
with it.

## Requirements

- **Database**, not part of this app: a `PostgresDB` order
  (crossplane-configurations#604) with `database: litellm` and
  `app.namespace: litellm`. It creates the Secret `postgres-litellm`; the release <!-- pragma: allowlist secret -->
  reads its `uri`. The order's `host` is a Service name, so Postgres has to run on
  **the same cluster**. The Secret must exist before the first install.
- **Secret** `litellm-secrets` in `flux-system`, SOPS-encrypted (below).
- A Gateway for the route.
- `infra/reloader`, optional: without it, restart the pod by hand after a key or
  the database password changed. A changed model list restarts it by itself.

## Example

In the [`apps/platform`](../platform) bundle: component `litellm`, with
`LITELLM_MODELS` as `models-openrouter` (default) or `models-ollama-gpu`.

On its own, LabUL, OpenRouter only:

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: litellm
  namespace: flux-system
spec:
  interval: 1h
  retryInterval: 1m
  timeout: 20m
  prune: true
  wait: true
  sourceRef:
    kind: GitRepository
    name: flux-apps
  path: ./apps/litellm
  components:
    - ./components/models-openrouter
  postBuild:
    substituteFrom:
      - kind: Secret
        name: litellm-secrets
        optional: false
---
# After the release: Cilium resolves a route's backends once.
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: litellm-httproute
  namespace: flux-system
spec:
  dependsOn:
    - name: litellm
  interval: 1h
  retryInterval: 1m
  timeout: 5m
  prune: true
  wait: true
  sourceRef:
    kind: GitRepository
    name: flux-apps
  path: ./apps/litellm/components/httproute
  postBuild:
    substitute:
      GATEWAY_NAME: my-gateway
      INGRESS_DOMAIN: my-cluster.example.com
```

Harvester lab, ollama-gpu first: the same with

```yaml
  components:
    - ./components/models-ollama-gpu
  postBuild:
    substitute:
      LITELLM_LOCAL_CHAT_URL: http://ollama-gpu.sthings.lab:8080/v1
      LITELLM_LOCAL_EMBED_URL: http://ollama-gpu.sthings.lab:11434/v1
```

A powered-off GPU VM does not refuse connections, it lets them time out: every
attempt then takes up to `LITELLM_LOCAL_TIMEOUT` before the fallback. Lower it if
that hurts.

## Secrets

| Key | What |
|---|---|
| `LITELLM_MASTER_KEY` | admin key, has to start with `sk-`; also the UI login |
| `LITELLM_SALT_KEY` | encrypts credentials in the database. **Never change it afterwards** |
| `LITELLM_OPENROUTER_API_KEY` | the lab's OpenRouter key, only here |

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: litellm-secrets
  namespace: flux-system
type: Opaque
stringData:
  LITELLM_MASTER_KEY: <sk- + openssl rand -hex 32>
  LITELLM_SALT_KEY: <sk- + openssl rand -hex 32>
  LITELLM_OPENROUTER_API_KEY: <key from openrouter.ai>
```

Encrypt it with the cluster's age recipient before it goes into git:

```bash
sops -e --age <recipient> --encrypted-regex '^(data|stringData)$' \
  litellm-secrets.yaml > litellm-secrets.enc.yaml && rm litellm-secrets.yaml
```

A missing key is substituted as an empty string, without an error.

Virtual keys per app (budget, rate limit) are created in the UI or with
`POST /key/generate`. They live in the database, not in git.

## UI login through ZITADEL (optional)

`components/oidc` adds single sign-on to `/ui`. Apps are not affected, they keep
their virtual keys (OIDC tokens for API calls need an Enterprise licence). SSO is
free for up to **5 users**, so let the provider admit only those who need it.

```yaml
  components:
    - ./components/models-openrouter
    - ./components/oidc
  postBuild:
    substitute:
      INGRESS_DOMAIN: my-cluster.example.com
      LITELLM_OIDC_ISSUER: https://zitadel.example.com
```

- Client: confidential web app, code flow, redirect `https://<host>/sso/callback`.
  Its `LITELLM_OIDC_CLIENT_ID` and `LITELLM_OIDC_CLIENT_SECRET` go into
  `litellm-secrets` **before** the component is switched on: a missing key is an
  empty string.
- Role: a **string** claim `litellm_role` in the userinfo with `proxy_admin` or
  `proxy_admin_viewer`. ZITADEL sends roles as a map, so an action has to set it.
- CA: the ConfigMap `cluster-trust-bundle` in the namespace (trust-manager). It
  replaces the built-in CAs, so it must also contain the public ones.
- Provider down: `/fallback/login`, user `admin`, password = master key.

Not wired into the `apps/platform` bundle.

## Guardrail

`mask-credentials` (LiteLLM's built-in content filter, in `release.yaml`) masks
API keys, tokens and private keys in every request before it leaves for a
provider. It knows patterns, not meaning: a password in a sentence passes. On for
everyone; different rules per key or team need a LiteLLM Enterprise licence.

## Variables

| Variable | Default |
|---|---|
| `LITELLM_NAMESPACE` | `litellm` |
| `LITELLM_VERSION` | `1.115.1` (the chart; the image is its appVersion) |
| `LITELLM_DB_SECRET`, `LITELLM_DB_URL_KEY` | `postgres-litellm`, `uri` |
| `LITELLM_DB_POOL` | `5` (an order allows 20 connections by default) |
| `LITELLM_REPLICAS` | `1` (more need Redis for shared limits) |
| `LITELLM_CPU_REQUEST`, `LITELLM_MEMORY_REQUEST`, `LITELLM_MEMORY_LIMIT` | `250m`, `1Gi`, `4Gi` |
| `LITELLM_REQUEST_TIMEOUT` | `300` (seconds) |
| `LITELLM_CHAT_MODEL` | `openrouter/free` (picks a random free model per request; a fixed `:free` model can disappear without notice) |
| `LITELLM_CHAT_FALLBACK_MODEL` (openrouter) | `google/gemma-4-31b-it:free` |
| `LITELLM_QUALITY_MODEL` | `nvidia/nemotron-3-ultra-550b-a55b:free` |
| `LITELLM_EMBED_MODEL` | `baai/bge-m3` |
| `LITELLM_LOCAL_CHAT_MODEL`, `LITELLM_LOCAL_CHAT_URL` (ollama-gpu) | `bonsai-27b`, `http://ollama-gpu.sthings.lab:8080/v1` |
| `LITELLM_LOCAL_EMBED_MODEL`, `LITELLM_LOCAL_EMBED_URL` (ollama-gpu) | `bge-m3`, `http://ollama-gpu.sthings.lab:11434/v1` |
| `LITELLM_LOCAL_TIMEOUT` (ollama-gpu) | `120` (seconds) |
| `LITELLM_HOSTNAME`, `INGRESS_DOMAIN` (route) | `llm`, none (required) |
| `GATEWAY_NAME`, `GATEWAY_NAMESPACE` (route) | `cilium-gateway`, `default` |
| `LITELLM_ROUTE_TIMEOUT` (route) | `600s` |
| `LITELLM_OIDC_ISSUER`, `INGRESS_DOMAIN` (oidc) | none (required) |
| `LITELLM_OIDC_ROLE_CLAIM` (oidc) | `litellm_role` |
| `LITELLM_TRUST_BUNDLE_CM`, `LITELLM_TRUST_BUNDLE_KEY` (oidc) | `cluster-trust-bundle`, `trust-bundle.pem` |

The chart is the new `litellm` chart (single image, `monolith`), not the retired
`litellm-helm`. It migrates the database in a Job before every install and
upgrade; the first one takes a few minutes.
