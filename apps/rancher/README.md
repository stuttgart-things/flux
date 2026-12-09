# stuttgart-things/flux/rancher

Deploys [Rancher](https://artifacthub.io/packages/helm/rancher-stable/rancher) via the
`rancher-stable` Helm repo.

- TLS is terminated at the Gateway API `Gateway`; the chart runs with `ingress.enabled: false`
  and `tls: external`, and traffic is routed via a `HTTPRoute` (port `80`).
- A private/internal CA is trusted via `privateCA: true` and the `tls-ca` secret
  (`cacerts.pem`). That secret is distributed into the namespace by **trust-manager**
  (see `infra/trust-manager`), so no CA material needs to be supplied to this app.

> **Requires** `infra/trust-manager` with `secretTargets.enabled: true` and a Bundle
> writing the `tls-ca` secret (`cacerts.pem`) into `${RANCHER_NAMESPACE}`.

## SECRET

The app reads the initial admin password from a `BOOTSTRAP_PASSWORD` key in a
`Secret` wired in via the Kustomization's `substituteFrom`.

**Production (GitOps):** commit the Secret **SOPS-encrypted** next to the app so
Flux decrypts and applies it — no manual `kubectl apply`. See the
cluster's GitOps repo, e.g. `apps/rancher-secrets.enc.yaml` next to the
Kustomization (`sops --encrypt --age <recipient> rancher-secrets.yaml`).

**Quick dev bootstrap** (non-GitOps):

```bash
kubectl apply -f - <<EOF
---
apiVersion: v1
kind: Secret
metadata:
  name: rancher-secrets
  namespace: flux-system
type: Opaque
stringData:
  BOOTSTRAP_PASSWORD: "ChangeMe123" #pragma: allowlist secret
EOF
```

## GIT-REPOSITORY MANIFEST

`apps/rancher` is on `main`; production consumes it via the shared
`apps-upstream` `GitRepository`. For a standalone/dev deploy you can point at
`main` directly:

```bash
kubectl apply -f - <<EOF
---
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: stuttgart-things-flux-rancher-dev
  namespace: flux-system
spec:
  interval: 1m0s
  url: https://github.com/stuttgart-things/flux.git
  ref:
    branch: main
EOF
```

## KUSTOMIZATION EXAMPLE

```bash
kubectl apply -f - <<EOF
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: rancher
  namespace: flux-system
spec:
  interval: 1h
  retryInterval: 1m
  # above the HelmRelease's own RANCHER_TIMEOUT (12m), or the Kustomization
  # reports a failure while the install is still running
  timeout: 20m
  sourceRef:
    kind: GitRepository
    name: stuttgart-things-flux-rancher-dev
  path: ./apps/rancher
  prune: true
  wait: true
  postBuild:
    substitute:
      RANCHER_NAMESPACE: cattle-system
      RANCHER_VERSION: 2.16.0
      RANCHER_REPLICAS: "3"
      INGRESS_HOSTNAME: rancher
      INGRESS_DOMAIN: example.com
      CLUSTER_ISSUER: cluster-issuer-approle
      GATEWAY_NAME: cilium-gateway
      GATEWAY_NAMESPACE: default
    substituteFrom:
      - kind: Secret
        name: rancher-secrets
EOF
```

## VARIABLES

Run `task get-variables` against this folder to list all `\${VAR:-default}` substitutions.

| Variable | Default | Purpose |
|---|---|---|
| `RANCHER_NAMESPACE` | `cattle-system` | Target namespace |
| `RANCHER_VERSION` | `2.16.0` | Rancher chart version (stable channel) |
| `RANCHER_REPLICAS` | `3` | Rancher replica count |
| `RANCHER_TIMEOUT` | `12m` | HelmRelease install/upgrade timeout |
| `STHINGS_CLUSTER_VERSION` | `0.3.20` | `sthings-cluster` helper chart version |
| `INGRESS_HOSTNAME` | `rancher` | Hostname prefix |
| `INGRESS_DOMAIN` | _(required)_ | Base domain |
| `CLUSTER_ISSUER` | _(required)_ | cert-manager `ClusterIssuer` for the gateway cert |
| `GATEWAY_NAME` | _(required)_ | Gateway API `Gateway` name |
| `GATEWAY_NAMESPACE` | `default` | Gateway namespace |
| `BOOTSTRAP_PASSWORD` | _(secret)_ | Initial admin bootstrap password |

## VERSIONS AND UPGRADES

`RANCHER_VERSION` must exist in the **stable** channel
(`https://releases.rancher.com/server-charts/stable/index.yaml`); a version that
is only in `latest` fails the chart pull. Renovate bumps the default in
`release.yaml` and `apps/platform/components/rancher/ks-rancher.yaml` together;
the table and example in this README are not updated by Renovate.

> **A Rancher minor upgrade is one-way.** Rancher migrates its data on upgrade;
> downgrading the chart afterwards is not supported and the only way back is a
> restore from backup (rancher-backup operator, or as a last resort an etcd
> snapshot of the whole local cluster).
> Consumers should **pin `RANCHER_VERSION`** instead of riding the default, and
> bump minors deliberately: check the release notes and supported Kubernetes
> range (`kubeVersion` in the chart), take a backup, then bump. Patch releases
> within a minor are the low-risk path.
