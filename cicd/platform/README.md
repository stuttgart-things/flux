# cicd/platform

The delivery layer, selected exactly like [`infra/platform`](../../infra/platform)
and [`apps/platform`](../../apps/platform): one kustomize Component per tool,
all opt-in, chosen with `spec.components` on the consumer's own Flux
Kustomization.

```
cicd/platform/
├── root/          empty kustomization — the consumer's spec.path
└── components/
    ├── argo-cd/              → ./cicd/argo-cd        (needs cilium-gateway + a Secret)
    ├── argo-cd-oidc/         + OIDC login (ZITADEL) on argo-cd  (add-on: needs argo-cd earlier + a Secret)
    ├── argocd-platform/      → ./cicd/argocd-platform/overlays/…  (an ArgoCD control plane)
    ├── argo-rollouts/        → ./cicd/argo-rollouts
    ├── argo-rollouts-dashboard-oauth2-proxy/ + ZITADEL login in front of the dashboard (add-on: needs argo-rollouts earlier + a Secret)
    ├── crossplane/           → ./cicd/crossplane/profiles/${CROSSPLANE_PROFILE}/…
    ├── crossplane-capabilities/ → …/capabilities/sets/${CROSSPLANE_CAPABILITY_SET}  (needs crossplane + sops-git)
    ├── crossplane-runtime-defaults/ → ./cicd/crossplane/runtime-defaults  (machinery profile WITHOUT fleet state only)
    ├── kro/                  → ./cicd/kro
    ├── github-arc/           → ./cicd/github-arc/…    (needs crossplane; runner sets are the cluster's own XRs)
    ├── machinery/            → ./cicd/machinery       (needs crossplane-configs)
    ├── machinery-auth/       → ./cicd/machinery + auth (alternative of machinery: gRPC bearer-token auth ON)
    ├── machinery-argocd/     → ./cicd/machinery       (alternative: needs argo-cd instead, for Argo CD clusters without Crossplane)
    ├── tekton/               → ./cicd/tekton          (needs cilium-gateway)
    ├── kargo/                → ./apps/kargo/…         (needs the ESO vault store + a Secret)
    ├── kargo-oidc/           + OIDC login (ZITADEL) on kargo  (add-on: needs kargo earlier; public client, no Secret)
    ├── dapr/                 → ./apps/dapr/root       (control plane only)
    ├── dapr-workflows/       → ./apps/dapr/workflow-secrets  (needs dapr + external-secrets; brings its own Redis)
    ├── dapr-workflows-trigger/ → ./apps/dapr/root     (the BackstageTemplateRun RGD; needs kro + dapr-workflows)
    ├── komoplane/            → ./cicd/komoplane       (needs crossplane + cilium-gateway)
    ├── burrito/              → ./cicd/burrito/…       (Terraform drift plans; needs cert-manager-install + cilium-gateway + 2 Secrets)
    ├── burrito-oidc/         + OIDC login (ZITADEL) on burrito  (add-on: needs burrito earlier + a Secret)
    ├── burrito-monitoring/   → ./cicd/burrito/monitoring  (PodMonitor + drift alert; needs burrito + kube-prometheus-stack)
    ├── claim-machinery-api/  → ./apps/claim-machinery-api    (needs cilium-gateway)
    └── clusterbook-operator/ → ./apps/clusterbook-operator
```

Several of those paths are under `apps/` and that is not an inconsistency: the
bundle a component belongs to is decided by the layer it serves, not by the
directory its base happens to sit in. `kargo`, `dapr`, `claim-machinery-api` and
`clusterbook-operator` are delivery-layer tools;
most of their bases were written before this bundle existed. `infra/platform` does the same with `flux-web` and
`headlamp`.

## Why a third bundle rather than more apps

`argo-cd` used to sit in `apps/platform`, and its child Kustomization already
pointed at `./cicd/argo-cd` — only the wrapper was in the app layer. ArgoCD,
Tekton and Crossplane are not apps a platform happens to run; they are how a
platform delivers things. Keeping them apart lets a cluster take the delivery
layer without the app layer, which is the whole point of a CI/CD cluster.

No cluster had selected `argo-cd` from `apps/platform`, so the move cost
nothing. Anything that had would need its `components:` line repointed here.

## Same variables as the other two bundles

`INFRA_DOMAIN`, `INFRA_GATEWAY_NAME` and `INFRA_GATEWAY_NAMESPACE` are read
here under the same names, so a cluster defines its domain once in a ConfigMap
and `substituteFrom`s it into all three rather than writing it three times in
files that will eventually disagree.

`dependsOn` crosses bundles freely: `argo-cd` and `tekton` depend on
`cilium-gateway`, which `infra-platform` provides. Flux does not care which
Kustomization owns a name, only that it exists and is ready. Selecting one of
them on a cluster whose infra bundle has no gateway gives no error — it waits
on "dependency not ready" forever, which reads like slowness.

## The two that need a Secret

`argo-cd` and `dapr-workflows` use `substituteFrom` with `optional: false`.
Left optional, Flux substitutes empty strings and installs an ArgoCD nobody can
log into, or a workflow runtime holding a GitHub token that is present, empty
and silently unauthorized — reporting success either way.

## dapr-workflows brings its own Redis

The same Kustomization selects `apps/dapr`'s `redis-stack` and `redis-auth`
components, and `DAPR_WORKFLOWS_REDIS_HOST` defaults to that Redis
(`redis-stack.dapr-redis:6379`). Its password is the `redis_password` field of
the same Vault entry as the two API tokens, so the chart's copy and the Dapr
component's copy cannot drift apart.

The chart's start scripts leave some shell variables bare (`$HOSTNAME`,
`$REDISPORT`). That is fine: Flux's substitution only ever touches the braced
`${VAR}` form, and a bare `$VAR` passes through to the pod untouched (#325).
`flux envsubst` shows it:

```console
$ echo '$HOSTNAME ${HOSTNAME} $${HOSTNAME}' | HOSTNAME=foo flux envsubst
$HOSTNAME foo ${HOSTNAME}
```

## Tekton's profile and its dashboard travel together

`TEKTON_PROFILE` defaults to `all` — pipelines, triggers and dashboard. The
component also renders the dashboard HTTPRoute. Narrowing the profile to
`basic` without dropping this component leaves a route pointing at a Service
that is never created: a Gateway that answers 404 for a hostname the cluster
publishes.

Tekton **Results** is off (`TEKTON_RESULT_DISABLED: true`). It needs its own
database and object storage, and a half-configured Results routes every TaskRun
log through a watcher that cannot store anything.

## The three newest components

**`komoplane`** is a read-only browser for Crossplane claims, composites and
managed resources. It depends on `crossplane` as well as `cilium-gateway`,
because without Crossplane CRs it starts, serves and shows an empty tree while
every object reports healthy — "waiting for crossplane" is a question somebody
can answer, "the dashboard is empty" is not. It ships **no authentication of
any kind**, so whatever the Gateway exposes is world-readable.

**`claim-machinery-api`** renders Crossplane claims from a profile. It does
*not* depend on `crossplane`: it returns manifests, and a cluster can run it as
a rendering service against a control plane somewhere else.

Its profile is **fetched at runtime over the network**, from a raw
githubusercontent URL pinned to a git ref — not from this repo and not from the
OCI artifact. The deployed behaviour can therefore change with no commit here,
whenever that ref moves. `CLAIM_MACHINERY_PROFILE_REF` defaults to `main`; pin
it to a tag where that matters.

**`clusterbook-operator`** reconciles the Clusterbook CRs. It carries no
`dependsOn`, unlike the `argocd-platform` wiring of the same path — there it
waits for `argo-cd` because it writes Argo CD cluster-secrets; here it is a
standalone operator that brings its own CRDs, namespace and RBAC.

It needs a `ClusterbookProviderConfig`, and this component does not ship one:
that CR names the kubeconfig Secret of the cluster hosting the backend, which
is environment data belonging in the cluster repo. Seed it with
`kustomize.toolkit.fluxcd.io/{prune,reconcile}: disabled`. Without it the
operator runs, reconciles nothing, and reports healthy.

`./apps/clusterbook-operator` is now rendered by **two** Kustomizations — this
component and `cicd/argocd-platform/base`. `hack/check-shared-path-wiring.py`
holds them in step: thread a variable in one and CI fails until it is threaded
in the other, because Flux does not inherit `postBuild.substitute` and a
cluster setting a value only one of them names silently gets the other's
default.

## machinery on an Argo CD cluster: `machinery-argocd`

`machinery` waits on `crossplane-configs`, because on a Crossplane cluster it
is a dashboard over claims. An Argo CD platform cluster has no Crossplane, and
what machinery reads there is the `Application` kind of the shared watch set
(the Argo checkpoint of cluster-build-watch, stuttgart-things/dapr-workflows#49).
`machinery-argocd` is the same pair of child Kustomizations under the same
names, `machinery` and `machinery-httproute`, waiting on `argo-cd` instead.
Select one of the two, never both; `machinery-grpcroute` works with either.

`machinery-auth` and `machinery-auth-sops` are two more alternatives of
`machinery`: the same pair with machinery's gRPC bearer-token auth on, the
token from a ClusterSecretStore or from a SOPS substituteFrom Secret
(`MACHINERY_AUTH_TOKEN`) respectively — see
[`cicd/machinery/README.md`](../machinery/README.md#grpc-auth-opt-in-per-cluster).

## OIDC login on Argo CD: `argo-cd-oidc`

An add-on to `argo-cd`, listed **after** it: it patches the `argo-cd` child
Kustomization with a HelmRelease patch (stuttgart-things#4595, #4596). The
local admin stays as emergency access.

```yaml
  components:
    - ../components/argo-cd
    - ../components/argo-cd-oidc
  postBuild:
    substitute:
      ARGO_CD_OIDC_ISSUER: https://zitadel.example
      ARGO_CD_OIDC_CLIENT_ID: "123456789012345678"   # quoted: digits only
```

- `argocd-cm`: `url` (`https://${ARGO_CD_HOSTNAME:-argocd}.${INFRA_DOMAIN}`)
  and `oidc.config` (name `ARGO_CD_OIDC_NAME`, default Zitadel; scopes
  `openid profile email`)
- `argocd-rbac-cm`: groups from the ID token claim `ARGO_CD_OIDC_GROUPS_CLAIM`
  (default `argocd_roles`), `argocd-admin` → `role:admin`, `argocd-reader` →
  `role:readonly` (`ARGO_CD_OIDC_ADMIN_GROUP` / `_READONLY_GROUP`), no default
  role. The claim must be a **list**: Argo CD cannot read ZITADEL's roles map
  (`urn:zitadel:iam:org:project:roles`); stuttgart-things' zitadel-config
  roots add `argocd_roles` with an action
- the issuer's CA: `ARGO_CD_OIDC_CA_CONFIGMAP` / `_KEY` (default
  `cluster-trust-bundle` / `trust-bundle.pem`) mounted into argocd-server,
  `SSL_CERT_FILE` points at it
- the client secret is **not** a variable: Secret `argocd-oidc-zitadel`, key
  `clientSecret`, in Argo CD's namespace, labelled
  `app.kubernetes.io/part-of: argocd`, supplied by the cluster (SOPS / ESO)

UI login only: `argocd login --sso` would need an `http://localhost:8085`
redirect at the IdP.

## OIDC login on Kargo: `kargo-oidc`

An add-on to `kargo`, listed **after** it: it patches the `kargo` child
Kustomization with a HelmRelease patch (stuttgart-things#4859). The local
admin stays as emergency access.

```yaml
  components:
    - ../components/kargo
    - ../components/kargo-oidc
  postBuild:
    substitute:
      KARGO_OIDC_ISSUER: https://zitadel.example
      KARGO_OIDC_CLIENT_ID: "123456789012345678"   # quoted: digits only
```

- `api.oidc`: issuer, client ID, username claim `email`, additional scope
  `KARGO_OIDC_SCOPES` (default ZITADEL's roles scope)
- roles from the ID token claim `KARGO_OIDC_ROLES_CLAIM` (default
  `argocd_roles`, a **list**): `argocd-admin` → Kargo admin, `argocd-reader`
  → viewer (`KARGO_OIDC_ADMIN_ROLE` / `_VIEWER_ROLE`). The defaults reuse the
  Argo CD project's roles and claim: whoever may run Argo CD may run Kargo
- **no client secret**: Kargo runs the code flow with PKCE in the browser.
  At the IdP a public client (ZITADEL: user agent app, auth method none),
  redirect `https://<kargo host>/login`
- the issuer's CA: `KARGO_OIDC_CA_CONFIGMAP` (default `cluster-trust-bundle`)
  as `api.cabundle`; the chart's init container splits a multi-cert bundle

CLI login (`kargo login --sso`): the CLI redirects to
`http://localhost:<port>/auth/callback`, which ZITADEL accepts only from a
native client. Set `KARGO_OIDC_CLI_CLIENT_ID` to such a client (native, auth
method none, redirect with a pinned port, e.g. 18080) and log in with
`kargo login <url> --sso --port 18080` (stuttgart-things#5240). Unset, the
value stays empty and nothing changes.

## Terraform drift detection: `burrito`, `burrito-oidc`, `burrito-monitoring`

[burrito](https://github.com/padok-team/burrito) plans `TerraformLayer`s on a
timer; with `remediationStrategy.autoApply: false` on the layers it never
applies, so a layer whose plan is not empty stays in `ApplyNeeded`: drift
(stuttgart-things#5099). Pre-1.0 upstream -- minor versions may break.

```yaml
  components:
    - ../components/burrito
    - ../components/burrito-oidc        # optional, after burrito
    - ../components/burrito-monitoring  # optional, needs kube-prometheus-stack
  postBuild:
    substitute:
      BURRITO_S3_BUCKET: burrito-<cluster>                      # REQUIRED
      BURRITO_S3_ENDPOINT: https://artifacts.platform.example  # REQUIRED
      BURRITO_OIDC_ISSUER: https://zitadel.example             # burrito-oidc
      # BURRITO_DRIFT_DETECTION_INTERVAL: 10m
      # BURRITO_DRIFT_ALERT_FOR: 30m
```

The cluster supplies, in `burrito-system`:

| Object | Keys | For |
|---|---|---|
| Secret `burrito-s3` (`BURRITO_S3_SECRET`) | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | the datastore (plans, logs, repo bundles) -- a provider-minio User connection Secret fits as is |
| Secret `burrito-encryption` (`BURRITO_ENCRYPTION_SECRET`) | `BURRITO_DATASTORE_STORAGE_ENCRYPTION_KEY` | AES-256 at rest; any string, losing it only loses old plans |
| Secret `burrito-oidc` (`BURRITO_OIDC_SECRET`) | `BURRITO_SERVER_OIDC_CLIENTID`, `BURRITO_SERVER_OIDC_CLIENTSECRET` | burrito-oidc: both from the Secret, so a client created at runtime needs no ID in git |
| ConfigMap `burrito-values` (`BURRITO_VALUES_CONFIGMAP`, optional) | `values.yaml` with chart `tenants:` | the namespaces burrito watches, with their runner ServiceAccounts |

- **Datastore:** S3 with path-style addressing (MinIO), encryption always on;
  the lab CA from `BURRITO_CA_CONFIGMAP` (default `cluster-trust-bundle`) is
  added NEXT TO the public roots (`SSL_CERT_DIR`), for MinIO and the issuer.
- **burrito-oidc:** basic auth off, OIDC on; `requiredClaims`
  `BURRITO_OIDC_ROLES_CLAIM: [BURRITO_OIDC_ADMIN_ROLE]` (default
  `argocd_roles: [argocd-admin]`). burrito has no roles: whoever passes sees
  every layer and can trigger runs. Redirect `https://<host>/auth/callback`.
- **burrito-monitoring:** PodMonitor on the controller (`:8080/metrics`, no
  Service in the chart) and the alerts `BurritoLayerDrift`
  (`burrito_terraform_layer_status{status="warning"}` for
  `BURRITO_DRIFT_ALERT_FOR`, default 30m -- `warning` is also the short
  PlanNeeded step of every run), `BurritoLayerError` and `BurritoMetricsAbsent`.
- Without notifications of its own, the alert is burrito's only way out;
  PR comments / commit statuses need GitHub App or token credentials on the
  TerraformRepository (not with a deploy key).

## Login in front of the Argo Rollouts dashboard: `argo-rollouts-dashboard-oauth2-proxy`

The dashboard has no login of its own and can promote, abort and restart
rollouts. This add-on to `argo-rollouts`, listed **after** it, puts an
oauth2-proxy (`./infra/oauth2-proxy`, stuttgart-things#5023) in front: the
proxy's HTTPRoute takes `ARGO_ROLLOUTS_HOSTNAME`, and the dashboard's own
route is dropped from `argo-rollouts-dashboard`.

```yaml
  components:
    - ../components/argo-rollouts
    - ../components/argo-rollouts-dashboard-oauth2-proxy
  postBuild:
    substitute:
      OAUTH2_PROXY_ISSUER: https://zitadel.example
```

Same client model as the infra components `prometheus-oauth2-proxy` /
`alertmanager-oauth2-proxy`: the cluster's ONE oauth2-proxy client, Secret
`OAUTH2_PROXY_SECRET_NAME` (client-id, client-secret, cookie-secret) in
`ARGO_ROLLOUTS_NAMESPACE`, redirect URI
`https://<ARGO_ROLLOUTS_HOSTNAME>.<INFRA_DOMAIN>/oauth2/callback` on the
client. See [`infra/oauth2-proxy`](../../infra/oauth2-proxy/README.md).

## Upgrading a Crossplane Configuration is not a version bump

A short-named `Configuration` that is also the `dependsOn` target of another
package spawns a long-named duplicate on upgrade and takes **every** package to
`Healthy=False`. Change one version at a time and watch `kubectl get pkg`
before the next one.
