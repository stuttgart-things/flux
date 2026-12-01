# k10

[Veeam Kasten K10](https://docs.kasten.io/) (chart `k10` from `https://charts.kasten.io`):
Kubernetes-native backup/restore with a dashboard.

| Path | What |
|---|---|
| `./infra/k10` | Namespace, HelmRepository, HelmRelease `k10` |
| `components/httproute` | Gateway API `HTTPRoute` for the dashboard (the chart has none) |
| `components/location-profile` | S3 **Location Profile** (expects the Secret `K10_PROFILE_SECRET`) |
| `components/external-secret` | That Secret via ESO from Vault/OpenBao. Leave it out and provide the Secret yourself (e.g. SOPS) |

## Usage

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: k10
  namespace: flux-system
spec:
  interval: 1h
  timeout: 15m
  path: ./infra/k10
  components:
    - components/httproute
    - components/location-profile
    - components/external-secret
  sourceRef:
    kind: GitRepository
    name: flux-infra
  prune: true
  wait: true
  postBuild:
    substitute:
      K10_CLUSTER_NAME: labul-app-dev
      GATEWAY_NAME: cilium-gateway
      GATEWAY_NAMESPACE: default
      DOMAIN: app-dev.example.com
      K10_HOSTNAME: k10
      K10_PROFILE_BUCKET: k10
      K10_PROFILE_S3_ENDPOINT: https://minio.example.com
      K10_ESO_SECRET_STORE_NAME: openbao-cluster
      K10_ESO_SECRET_PATH: k10
```

Dashboard: `https://<K10_HOSTNAME>.<DOMAIN>/k10/` (`/` redirects there). With
the default token auth, log in with a ServiceAccount token, e.g.
`kubectl -n kasten-io create token k10-k10 --duration=24h`.

## Variables

| Variable | Default | Purpose |
|---|---|---|
| `K10_NAMESPACE` | `kasten-io` | Namespace for K10, the route, Profile and Secret |
| `K10_VERSION` | `9.0.12` | Chart version (renovate-managed) |
| `K10_CLUSTER_NAME` | `""` | Cluster name shown in the dashboard |
| `K10_EULA_ACCEPT` / `K10_EULA_COMPANY` / `K10_EULA_EMAIL` | `false` / `""` / `""` | Accept the EULA up front. With `true` the chart **requires** company and email |
| `K10_TOKEN_AUTH_ENABLED` | `true` | Token login. Off with no other auth mode = an open dashboard |
| `K10_CA_CERT_CONFIGMAP` / `K10_CA_CERT_KEY` | `""` / `trust-bundle.pem` | CA bundle for an S3 endpoint with a lab cert. The ConfigMap must exist, or the pods do not start |
| `GATEWAY_NAME` / `GATEWAY_NAMESPACE` | — / `default` | *httproute:* parent Gateway |
| `K10_HOSTNAME` / `DOMAIN` | `k10` / — | *httproute:* host `<K10_HOSTNAME>.<DOMAIN>` |
| `K10_PROFILE_NAME` | `s3` | *location-profile:* Profile name |
| `K10_PROFILE_BUCKET` | — | *location-profile:* bucket (must exist) |
| `K10_PROFILE_S3_ENDPOINT` | — | *location-profile:* S3 endpoint (MinIO URL) |
| `K10_PROFILE_S3_REGION` | `us-east-1` | *location-profile:* region |
| `K10_PROFILE_SKIP_SSL_VERIFY` | `false` | *location-profile:* skip TLS verification |
| `K10_PROFILE_SECRET` | `k10-s3-secret` | *location-profile / external-secret:* Secret name (type `secrets.kanister.io/aws`, keys `aws_access_key_id`, `aws_secret_access_key`) |
| `K10_ESO_SECRET_STORE_NAME` / `_KIND` | `vault-cluster` / `ClusterSecretStore` | *external-secret:* ESO store |
| `K10_ESO_SECRET_PATH` | `k10` | *external-secret:* entry NAME under the store's mount, not a `…/data/…` path |
| `K10_ESO_ACCESS_KEY_PROPERTY` / `_SECRET_KEY_PROPERTY` | `access_key` / `secret_key` | *external-secret:* properties in the entry |
| `K10_ESO_REFRESH_INTERVAL` | `1h` | *external-secret:* ESO refresh |

## Location Profile and StorageRepository

- The Profile CRD (`config.kio.kasten.io`) is **not** in the chart; K10 creates
  it at runtime. So the Profile is rendered by a second HelmRelease
  (`k10-location-profile`, `sthings-cluster` chart) with `dependsOn: k10`. A
  plain manifest in this Kustomization would fail its dry-run on a fresh cluster
  and block K10 itself.
- **StorageRepositories** (`repositories.kio.kasten.io`, aggregated API) are
  created by K10 from the Profile on the first backup/export. The API cannot
  create them, so they are not declared here.
- K10 validates a Profile asynchronously. A Ready HelmRelease does not mean the
  bucket is reachable. Check it with:

  ```bash
  kubectl get profiles.config.kio.kasten.io -n kasten-io          # VALIDATION Success|Failed
  kubectl get storagerepositories.repositories.kio.kasten.io -n kasten-io
  ```

The S3 user needs the same bucket-scoped policy as `infra/velero` (see its
README), on its own bucket.
