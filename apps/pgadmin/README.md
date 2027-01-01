# pgadmin

pgAdmin for the databases ordered as `PostgresDB` (crossplane-configurations#632)
in a cluster's shared CloudNativePG cluster, with OIDC login. One instance per
cluster: Postgres is only reachable inside it.

The chart is [`apps/pgadmin/install`](https://github.com/stuttgart-things/argocd/tree/main/apps/pgadmin)
of the argocd catalog, read from its Git tag. What a user sees, how the entries
get there and how the login works is described there. This directory only passes
the values.

## Requirements

| | |
|---|---|
| Shared Postgres | `PostgresCluster` with `serverCertificate`: connections use `sslmode=verify-full` |
| Trust bundle | ConfigMap `cluster-trust-bundle`, key `trust-bundle.pem`, with the CA of Postgres and of the issuer |
| External Secrets | a `ClusterSecretStore` that may be used from the namespace, entry with `client_id` and `client_secret` |
| OIDC client | redirect URI `https://<hostname>.<domain>/oauth2/authorize`, code flow with PKCE |
| Cilium | the network policy is a `CiliumNetworkPolicy` |

## Variables

| Variable | Default | |
|---|---|---|
| `INGRESS_DOMAIN` | required | in the bundle: `INFRA_DOMAIN` |
| `PGADMIN_OIDC_ISSUER` | required | no trailing slash |
| `PGADMIN_OIDC_SECRET_KEY` | required | entry in the store |
| `PGADMIN_OIDC_SCOPES` | `openid profile email` | ZITADEL: add the `:aud` scope of the project with the team roles, or users do not see their teams' databases |
| `PGADMIN_OIDC_SECRET_STORE` | `vault-cicd` | |
| `PGADMIN_HOSTNAME` | `pgadmin` | |
| `GATEWAY_NAME`, `GATEWAY_NAMESPACE` | `cilium-gateway`, `default` | in the bundle: `INFRA_GATEWAY_*` |
| `PGADMIN_POSTGRES_CLUSTER`, `PGADMIN_POSTGRES_NAMESPACE` | `shared`, `postgres-shared` | |
| `PGADMIN_STORAGE_CLASS` | `openebs-hostpath` | no NFS: pgAdmin keeps its settings in SQLite |
| `PGADMIN_CHART_TAG` | see `requirements.yaml` | tag of the argocd catalog |
| `PGADMIN_NAMESPACE` | `pgadmin` | |

## Example

Component `pgadmin` of the [`apps/platform`](../platform) bundle:

```yaml
  components:
    - ../components/pgadmin
  postBuild:
    substitute:
      INFRA_DOMAIN: platform.example.com
      INFRA_GATEWAY_NAME: platform-gateway
      PGADMIN_OIDC_ISSUER: https://zitadel.example.com
      PGADMIN_OIDC_SCOPES: openid profile email urn:zitadel:iam:org:project:id:<id>:aud
      PGADMIN_OIDC_SECRET_KEY: platform-pgadmin-oidc
```
