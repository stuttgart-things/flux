# k10

[Veeam Kasten K10](https://docs.kasten.io/) (chart `k10` from `https://charts.kasten.io`):
Kubernetes-native backup/restore with a dashboard.

| Path | What |
|---|---|
| `./infra/k10` | Namespace, HelmRepositories, HelmRelease `k10` (token login) |
| `components/httproute` | Gateway API `HTTPRoute` for the dashboard (the chart has none), via a HelmRelease after `k10` |
| `components/oidc` | OIDC login (e.g. ZITADEL) instead of token auth, client via ESO |
| `components/external-secret` | The Location Profile's S3 Secret via ESO. Leave it out and provide the Secret yourself (e.g. SOPS) |
| `./infra/k10/location-profile` | S3 **Location Profile**, a **separate Kustomization** applied after the Secret (see below) |

## Usage

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: k10
  namespace: flux-system
spec:
  interval: 1h
  timeout: 20m
  path: ./infra/k10
  components:
    - components/httproute
    - components/oidc
    - components/external-secret
  sourceRef: { kind: GitRepository, name: flux-infra }
  prune: true
  wait: true            # also waits for the ExternalSecrets
  postBuild:
    substitute:
      K10_CLUSTER_NAME: my-cluster
      GATEWAY_NAME: cilium-gateway
      DOMAIN: my-cluster.example.com
      K10_CA_CERT_CONFIGMAP: cluster-trust-bundle
      K10_OIDC_ISSUER_URL: https://zitadel.example.com
      K10_OIDC_ESO_SECRET_PATH: oidc-my-cluster-k10
      K10_ESO_SECRET_STORE_NAME: vault-my-cluster
      K10_ESO_SECRET_PATH: k10
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: k10-location-profile
  namespace: flux-system
spec:
  interval: 1h
  timeout: 5m
  dependsOn:
    - name: k10        # with SOPS instead of ESO: the Kustomization of the Secret
  path: ./infra/k10/location-profile
  sourceRef: { kind: GitRepository, name: flux-infra }
  prune: true
  wait: true
  postBuild:
    substitute:
      K10_PROFILE_BUCKET: k10-my-cluster
      K10_PROFILE_S3_ENDPOINT: https://minio.example.com
```

Dashboard: `https://<K10_HOSTNAME>.<DOMAIN>/k10/` (`/` redirects there). With
token auth (no `components/oidc`), log in with the token of a ServiceAccount
bound to K10's roles. The chart (9.x) creates none for people -- `k10-k10`
from older Kasten docs does not exist:

```bash
kubectl -n kasten-io create serviceaccount k10-dashboard
kubectl create clusterrolebinding k10-dashboard-admin --clusterrole=k10-admin --serviceaccount=kasten-io:k10-dashboard
kubectl -n kasten-io create rolebinding k10-dashboard-ns-admin --role=k10-ns-admin --serviceaccount=kasten-io:k10-dashboard
kubectl -n kasten-io create token k10-dashboard --duration=24h
```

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
| `K10_OIDC_ISSUER_URL` | — | *oidc:* issuer (ZITADEL URL) |
| `K10_OIDC_ESO_SECRET_PATH` | — | *oidc:* entry holding `client_id` / `client_secret` |
| `K10_OIDC_CLIENT_ID_PROPERTY` / `_SECRET_PROPERTY` | `client_id` / `client_secret` | *oidc:* properties in the entry |
| `K10_OIDC_SCOPES` | `openid profile email` | *oidc:* scopes |
| `K10_OIDC_USERNAME_CLAIM` | `email` | *oidc:* username claim, prefixed `zitadel:` (as the apiserver does) |
| `K10_OIDC_GROUP_CLAIM` | `kubernetes_groups` | *oidc:* a **list** claim of the roles, prefixed `zitadel:`. ZITADEL's own roles claim is an object K10 cannot read; a ZITADEL action has to provide this one |
| `K10_OIDC_SESSION_DURATION` / `K10_OIDC_PROMPT` | `8h` / `select_account` | *oidc:* session length, login prompt |
| `K10_PROFILE_NAME` | `s3` | *location-profile:* Profile name |
| `K10_PROFILE_BUCKET` | — | *location-profile:* bucket (must exist) |
| `K10_PROFILE_S3_ENDPOINT` | — | *location-profile:* S3 endpoint (MinIO URL) |
| `K10_PROFILE_S3_REGION` | `us-east-1` | *location-profile:* region |
| `K10_PROFILE_SKIP_SSL_VERIFY` | `false` | *location-profile:* skip TLS verification |
| `K10_PROFILE_SECRET` | `k10-s3-secret` | *location-profile / external-secret:* Secret name (type `secrets.kanister.io/aws`, keys `aws_access_key_id`, `aws_secret_access_key`) |
| `K10_PROFILE_RELEASE_NAME` | `k10-location-profile` | *location-profile:* HelmRelease name -- set it per Kustomization when a cluster holds several Profiles |
| `K10_PROFILE_PROTECTION_PERIOD` | `240h` | *location-profile `components/immutable`:* `protectionPeriod` (Go duration, K10 allows 1-90 days) |
| `K10_ESO_SECRET_STORE_NAME` / `_KIND` | `vault-cluster` / `ClusterSecretStore` | *external-secret:* ESO store |
| `K10_ESO_SECRET_PATH` | `k10` | *external-secret:* entry NAME under the store's mount, not a `…/data/…` path |
| `K10_ESO_ACCESS_KEY_PROPERTY` / `_SECRET_KEY_PROPERTY` | `access_key` / `secret_key` | *external-secret:* properties in the entry |
| `K10_ESO_REFRESH_INTERVAL` | `1h` | *external-secret:* ESO refresh |

## Immutable backups (`location-profile/components/immutable`)

Sets `spec.locationSpec.objectStore.protectionPeriod` on the Profile: K10
writes its exports with S3 object-lock retention (WORM), so neither K10 nor a
MinIO admin can delete or overwrite them before it expires -- ransomware
protection. Usually a second Profile next to the normal one:

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: k10-location-profile-immutable
  namespace: flux-system
spec:
  dependsOn:
    - name: <the Kustomization that brings the Secret>
  path: ./infra/k10/location-profile
  components:
    - components/immutable
  postBuild:
    substitute:
      K10_PROFILE_RELEASE_NAME: k10-location-profile-immutable   # unique per Profile
      K10_PROFILE_NAME: s3-immutable
      K10_PROFILE_SECRET: k10-s3-immutable-secret
      K10_PROFILE_BUCKET: k10-my-cluster-immutable
      K10_PROFILE_S3_ENDPOINT: https://minio.example.com
      K10_PROFILE_PROTECTION_PERIOD: 24h
  # sourceRef, interval, prune, wait as usual
```

- The **bucket needs object locking, enabled at creation** (MinIO cannot turn
  it on later) -- e.g. a `MinioBucket` XR with `spec.objectLock.enabled`
  (crossplane-configurations minio >= v0.2.0). Without it the Profile fails
  validation.
- K10 adds a **safety buffer of up to 20 days** to each object's retain-until:
  objects stay locked for about `protectionPeriod` + 20 days, whatever the
  policy's retention says. Keep the period short on lab buckets.

## Ordering (both seen on the first deployment, oidc-test1)

- **HTTPRoute after the Service.** A route that reaches Cilium before Service
  `gateway` exists stays `ResolvedRefs=False / BackendNotFound` and is not
  re-resolved later: Envoy answers 500. `components/httproute` therefore renders
  the route from a HelmRelease with `dependsOn: k10`.
- **Profile after its Secret.** K10 validates a Profile once, when it appears.
  If the Secret is missing then, the Profile stays `Failed` ("secrets not
  found") after the Secret arrives. `./infra/k10/location-profile` is
  therefore its own Kustomization, ordered after the Secret by `dependsOn`. To
  repair a Profile that failed: delete it and
  `flux reconcile hr k10-location-profile -n kasten-io --force` (or the `K10_PROFILE_RELEASE_NAME` you set).
- The Profile CRD (`config.kio.kasten.io`) is not in the chart; K10 creates it
  at runtime, so the Profile comes from a HelmRelease (`sthings-cluster`) with
  `dependsOn: k10`.
- **StorageRepositories** (`repositories.kio.kasten.io`) are created by K10
  from the Profile on the first backup/export, and cannot be declared.

```bash
kubectl get profiles.config.kio.kasten.io -n kasten-io          # STATUS Success|Failed
kubectl get storagerepositories.repositories.kio.kasten.io -n kasten-io
```

The S3 user needs the same bucket-scoped policy as `infra/velero` (see its
README), on its own bucket.
