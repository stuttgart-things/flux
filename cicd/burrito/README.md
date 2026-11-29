# burrito

[burrito](https://github.com/padok-team/burrito) (padok-team), a Terraform /
OpenTofu operator: `TerraformRepository` + `TerraformLayer` CRs, plans on a
timer, a UI. Wired here for **drift detection** -- layers with
`remediationStrategy.autoApply: false` only plan (stuttgart-things#5099).

| Path | What |
|---|---|
| `.` | Namespace, OCI HelmRepository, HelmRelease (S3 datastore, encryption, trust bundle) |
| `httproute/` | the UI on the cluster Gateway |
| `monitoring/` | PodMonitor + PrometheusRule (needs the Prometheus Operator CRDs) |

Wiring, variables and the Secrets a cluster supplies:
[`cicd/platform/README.md`](../platform/README.md#terraform-drift-detection-burrito-burrito-oidc-burrito-monitoring).

## Deployment example

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: cicd-platform
  namespace: flux-system
spec:
  sourceRef:
    kind: GitRepository
    name: flux-apps
  path: ./cicd/platform/root
  components:
    - ../components/burrito
    - ../components/burrito-oidc
    - ../components/burrito-monitoring
  postBuild:
    substitute:
      INFRA_DOMAIN: example.org                               # -> burrito.example.org
      INFRA_GATEWAY_NAME: cilium-gateway
      INFRA_GATEWAY_NAMESPACE: default
      BURRITO_NAMESPACE: burrito-system
      BURRITO_VERSION: "0.15.0"
      BURRITO_HOSTNAME: burrito
      BURRITO_DRIFT_DETECTION_INTERVAL: 10m
      BURRITO_S3_BUCKET: burrito-example                      # REQUIRED
      BURRITO_S3_ENDPOINT: https://minio.example.org          # REQUIRED
      BURRITO_S3_REGION: us-east-1
      BURRITO_S3_SECRET: burrito-s3
      BURRITO_ENCRYPTION_SECRET: burrito-encryption
      BURRITO_CA_CONFIGMAP: cluster-trust-bundle
      BURRITO_VALUES_CONFIGMAP: burrito-values
      BURRITO_OIDC_ISSUER: https://zitadel.example.org        # burrito-oidc
      BURRITO_OIDC_SECRET: burrito-oidc
      BURRITO_OIDC_ROLES_CLAIM: argocd_roles
      BURRITO_OIDC_ADMIN_ROLE: argocd-admin
      BURRITO_DRIFT_ALERT_FOR: 30m                            # burrito-monitoring
```

Tenants, in the ConfigMap `burrito-values` (key `values.yaml`). The chart
creates a runner ServiceAccount `burrito-runner` in every tenant; list
`serviceAccounts` only for ADDITIONAL ones -- naming `burrito-runner` there
fails the install ("already registered id ServiceAccount/burrito-runner"):

```yaml
tenants:
  - namespace:
      create: true
      name: burrito-layers
```

S3 other than AWS (MinIO): the datastore sets
`AWS_REQUEST_CHECKSUM_CALCULATION=when_required`. With the SDK default it
streams uploads as aws-chunked, and MinIO refuses a chunk over 16 MiB -- the
git bundle of a large repository is one (`chunk too big`, a 161 MB monorepo
bundle on machinery-dev).

A plan-only layer:

```yaml
apiVersion: config.terraform.padok.cloud/v1alpha1
kind: TerraformLayer
metadata:
  name: my-root
  namespace: burrito-layers
spec:
  branch: main
  path: path/to/root
  repository:
    name: my-repo
    namespace: burrito-layers
  remediationStrategy:
    autoApply: false
```
