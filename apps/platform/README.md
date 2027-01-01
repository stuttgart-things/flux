# apps/platform

The app layer, selected exactly like [`infra/platform`](../../infra/platform):
one kustomize Component per app, all opt-in, chosen with `spec.components` on
the consumer's own Flux Kustomization.

```
apps/platform/
├── root/          empty kustomization — the consumer's spec.path
└── components/
    ├── openbao/     → ./apps/openbao     (requires cilium-gateway, a seal; route: openbao-httproute)
    ├── openbao-sops/ → ./apps/openbao    (instead of openbao: static seal, key from a Secret; openbao-prereqs first)
    ├── vault/       → ./apps/vault       (existing instances only — see below; + vault-autounseal, route: vault-httproute)
    ├── rancher/     → ./apps/rancher     (requires cilium-gateway, cert-manager-install)
    ├── minio/       → ./apps/minio       (requires cilium-gateway + a Secret; routes: minio-httproute)
    ├── minio-oidc/  + OIDC login (ZITADEL) on the minio console  (add-on: needs minio earlier + a Secret)
    ├── backstage/   → ./apps/backstage   (requires cilium-gateway + a Secret)
    ├── clusterbook/ → ./apps/clusterbook  (requires cilium-gateway + a Secret; lab-bound)
    ├── redis-stack/ → ./apps/redis-stack (requires a StorageClass + a Secret)
    ├── harbor/      → ./apps/harbor      (requires cilium-gateway, cert-manager-install, a StorageClass + a Secret)
    ├── harbor-oidc/ + OIDC login (ZITADEL) on harbor  (add-on: needs harbor earlier + two Secrets)
    ├── harbor-project-proxy/ → ./apps/harbor/components/project-proxy
    │                  (requires harbor; route: harbor-project-proxy-httproute)
    ├── keycloak/    → ./apps/keycloak    (requires cilium-gateway, cert-manager-install, a StorageClass + a Secret)
    ├── openldap/    → ./apps/openldap    (requires a StorageClass + a Secret)
    ├── infisical/   → ./apps/infisical   (requires cilium-gateway, a StorageClass + a Secret)
    ├── backstage-rag-postgres/ → ./apps/backstage-rag-postgres
    │                  (requires backstage, cnpg-operator, cnpg-barman-cloud, velero, the ESO vault store)
    ├── backstage-rag-postgres-sops/ → ./apps/backstage-rag-postgres
    │                  (instead of backstage-rag-postgres: no backups, no ESO; requires backstage, cnpg-operator, a SOPS Secret)
    ├── homepage/    → ./apps/homepage    (requires cilium-gateway + a homepage-config ConfigMap)
    ├── uptime-kuma/ → ./apps/uptime-kuma (requires cilium-gateway, trust-manager, a StorageClass)
    ├── k8sgpt-operator/ → ./apps/k8sgpt-operator, then ./apps/k8sgpt-operator/scan
    │                  (no requirements; K8sGPT without AI, one Result CR per finding)
    ├── litellm/     → ./apps/litellm     (requires cilium-gateway, an ordered database + a Secret; route: litellm-httproute)
    ├── pgadmin/     → ./apps/pgadmin     (requires cilium-gateway, external-secrets, the shared Postgres + an OIDC client in the store)
    ├── run-things/  → ./apps/run-things  (requires cilium-gateway)
    ├── clusterscope/ → ./apps/clusterscope (requires cilium-gateway, a git repo + git-sync-auth)
    ├── clusterscope-labview/ → ./apps/clusterscope (instead of clusterscope: Vault kubeconfigs + git token, config, probes)
    ├── vcluster/    → ./apps/vcluster
    ├── zitadel/     → ./apps/zitadel     (a StorageClass + a Secret; route: zitadel-httproute)
    ├── sthings-portal/ → OCI artifact sthings-portal-kustomize (OIDC login; a Secret + a CA ConfigMap
    │                  in its namespace; route: sthings-portal-routes; INSTEAD of homerun2-portal on one host)
    │
    │   SOPS-only clusters (no external-secrets), each an ALTERNATIVE:
    ├── homerun2-sops/           → ./apps/homerun2/profiles/sops      (instead of homerun2; a StorageClass + a Secret)
    ├── homerun2-light-catcher-tabletennis-sops/
    │                            → ./apps/homerun2/profiles/sops-light-catcher-tabletennis
    │                              (instead of homerun2-light-catcher-tabletennis; homerun2 + a Secret)
    ├── homerun2-sound-catcher-sops/
    │                            → ./apps/homerun2/profiles/base-sound-catcher
    │                              (instead of homerun2-sound-catcher; homerun2 + a Secret)
    ├── homerun2-git-pitcher-sops/
    │                            → ./apps/homerun2/profiles/cicd
    │                              (no ESO variant; homerun2 + a Secret + a watch-config ConfigMap)
    ├── homerun2-k8s-pitcher-remote-sops/
    │                            → ./apps/homerun2/profiles/k8s-pitcher-remote-sops
    │                              (instead of homerun2-k8s-pitcher-remote; a Secret with the central token)
    ├── tabletennis-sops/        → ./apps/tabletennis/profiles/sops   (instead of tabletennis; cnpg-operator + a Secret)
    ├── tabletennis-sops-backup/ → ./apps/tabletennis/profiles/sops   (instead of tabletennis; + cnpg-barman-cloud, S3)
    └── tabletennis-sandbox/     → ./apps/tabletennis/profiles/sandbox (NEXT TO tabletennis*: a second pair where Pong plays a league)
```

(The listing above is not exhaustive: the homerun2 and tabletennis families
have more components; see `components/`.)

## Two bundles, one cluster

`infra-platform` and `apps-platform` are two Kustomizations side by side. The
apps bundle deliberately reads the **same** variable names as the infra one —
`INFRA_DOMAIN`, `INFRA_GATEWAY_NAME`, `INFRA_GATEWAY_NAMESPACE` — so a cluster
can define them once in a ConfigMap and `substituteFrom` it in both, rather
than writing its own domain twice in two files that will eventually disagree.

`dependsOn` crosses bundles freely: several apps depend on `cilium-gateway`,
which the infra bundle provides. Flux does not care which Kustomization owns a
name, only that it exists and is ready. Selecting an app whose dependency is
not selected anywhere gives no error — it waits on "dependency not ready"
forever, which reads like slowness.

## SOPS-only clusters: the `-sops` alternatives

A cluster where Flux decrypts SOPS but no external-secrets controller, store or
peer Vault exists -- an edge box -- cannot use `homerun2`, `tabletennis` or
`openbao`: their credentials come from a ClusterSecretStore, or from a transit
seal. Each has an alternative with the same child Kustomization names, reading
a `substituteFrom` Secret in `flux-system` instead:

| Component | Secret (default name) | Keys |
|---|---|---|
| `homerun2-sops` | `homerun2-sops-secrets` | `HOMERUN2_REDIS_PASSWORD_B64`, `TEAMS_WEBHOOK_URL`; optional `HOMERUN2_OMNI_PITCHER_AUTH_TOKEN`, `HOMERUN2_SCOUT_AUTH_TOKEN` | <!-- pragma: allowlist secret -->
| `homerun2-light-catcher-tabletennis-sops` | `homerun2-light-catcher-tabletennis-sops-secrets` | `HOMERUN2_REDIS_PASSWORD_B64` -- the same value as `homerun2-sops`' | <!-- pragma: allowlist secret -->
| `homerun2-sound-catcher-sops` | `homerun2-sound-catcher-sops-secrets` | `HOMERUN2_REDIS_PASSWORD_B64` -- the same value as `homerun2-sops`' | <!-- pragma: allowlist secret -->
| `homerun2-git-pitcher-sops` | `homerun2-git-pitcher-sops-secrets` | `HOMERUN2_REDIS_PASSWORD_B64` (as `homerun2-sops`'), `HOMERUN2_GIT_PITCHER_GITHUB_TOKEN_B64` | <!-- pragma: allowlist secret -->
| `homerun2-k8s-pitcher-remote-sops` | `homerun2-k8s-pitcher-remote-sops-secrets` | `HOMERUN2_K8S_PITCHER_AUTH_TOKEN` -- the CENTRAL cluster's omni-pitcher token | <!-- pragma: allowlist secret -->
| `tabletennis-sops` | `tabletennis-sops-secrets` | `SCHMETTERPAUSE_DB_PASSWORD`, `SCHMETTERPAUSE_SESSION_KEY`; optional `ZAEHLWERK_OMNI_PITCHER_TOKEN`, `ZAEHLWERK_REDIS_PASSWORD`, `SCHMETTERPAUSE_SCOREBOARD_TOKEN`, `SCHMETTERPAUSE_KIOSK_TOKEN` | <!-- pragma: allowlist secret -->
| `tabletennis-sops-backup` | `tabletennis-sops-secrets` | the above + `SCHMETTERPAUSE_BACKUP_ACCESS_KEY_ID`, `SCHMETTERPAUSE_BACKUP_SECRET_ACCESS_KEY` |
| `tabletennis-sandbox` | `tabletennis-sandbox-secrets` | `SCHMETTERPAUSE_DB_PASSWORD`, `SCHMETTERPAUSE_SESSION_KEY`, `SCHMETTERPAUSE_SCOREBOARD_TOKEN`, `ZAEHLWERK_MATCHES_TOKEN`; optional `ZAEHLWERK_REDIS_PASSWORD` (homerun2's, with the redis panel) | <!-- pragma: allowlist secret -->
| `openbao-sops` | `openbao-sops-secrets` | `OPENBAO_SEAL_STATIC_KEY` (`openssl rand -base64 32`); optional `OPENBAO_TERRAFORM_PASSWORD`, `OPENBAO_ADMIN_PASSWORD` (both needed with `OPENBAO_INIT: self-init-userpass`) |

Select one of each pair, never both: the alternative renders the same child
Kustomization (`homerun2`, `homerun2-light-catcher-tabletennis`,
`homerun2-k8s-pitcher-remote`, `tabletennis`, `openbao`), and the bundle build
fails on the duplicate. Switching between the two rebuilds the child in place
rather than pruning it.

- `homerun2-sops` renders the notification-catcher's routing file in its own
  build: `HOMERUN2_SOPS_NOTIFY`, default `none` (nothing leaves the cluster).
- `homerun2-light-catcher-tabletennis-sops` renders the redis password Secret
  in the same build as the namespace it creates (`homerun2-tabletennis`), and
  waits on `homerun2` (the child of `homerun2-sops`). Its Secret is its own,
  not `homerun2-sops-secrets`: a renderer generates one Secret per AppProfile
  entry, and two profiles declaring one name would write it twice. Its
  `HOMERUN2_REDIS_PASSWORD_B64` must be `homerun2-sops`' -- reference both
  from one source. The route is `homerun2-light-catcher-tabletennis`' own path,
  unchanged.
- With `TABLETENNIS_ZAEHLWERK_PANEL: homerun2`, zaehlwerk needs homerun2's
  omni-pitcher token and redis password: `ZAEHLWERK_OMNI_PITCHER_TOKEN` and <!-- pragma: allowlist secret -->
  `ZAEHLWERK_REDIS_PASSWORD` must equal `HOMERUN2_OMNI_PITCHER_AUTH_TOKEN` and
  the decoded `HOMERUN2_REDIS_PASSWORD_B64`. Nothing derives one from the
  other; reference both from one source. The AppProfiles therefore default
  these, and the redis password, to `set-...` placeholders, not generated
  values.
- `TABLETENNIS_SCHMETTERPAUSE_ADMIN: 'on'` (quoted -- a bare `on` is YAML
  1.1 `true`; default `off`) with `TABLETENNIS_SCHMETTERPAUSE_BOOTSTRAP_ADMIN:
  <display name>` grants that player the admin flag at every start (the same
  components as `tabletennis`; schmetterpause `docs/admin-and-observers.md`
  for the order: join, make admin, then mark as observer under `/admin`).
  `on` without a name grants nothing (default `admin-name-unset`).
- `TABLETENNIS_SCOREBOARD_HANDOVER: sops` (default `off`) switches on
  schmetterpause's scoreboard API and zaehlwerk's handover together: the
  scoring page offers schmetterpause's players, and a won match is reported
  back. One variable selects both components, so the feature cannot be half
  on. Both sides read `SCHMETTERPAUSE_SCOREBOARD_TOKEN` from the Secret (the
  AppProfiles generate it, 64 hex characters). zaehlwerk calls
  `TABLETENNIS_ZAEHLWERK_SCHMETTERPAUSE_URL`, by default schmetterpause's
  HTTPRoute; a cluster without trust-manager's CA bundle sets the in-cluster
  `http://schmetterpause.<namespace>.svc.cluster.local` instead. `on` is the
  ESO variant and refuses to build here. Details: `apps/tabletennis/README.md`.
- `TABLETENNIS_SCHMETTERPAUSE_KIOSK: sops` (default `off`) switches on
  schmetterpause's `/kiosk` (`SCHMETTERPAUSE_KIOSK_TOKEN` → `SP_KIOSK_TOKEN`,
  `openssl rand -hex 32`): one unlocked device at the table creates players
  and enters counted results for everybody, e.g. a tournament nobody plays
  from their phone. Admins take devices back under `/admin`.
- `TABLETENNIS_FOB_CHECKIN: sops` (default `off`) switches on check-in by
  fob at both ends: schmetterpause links and resolves key fobs
  (`SCHMETTERPAUSE_RFID_UID_KEY` → `SP_RFID_UID_KEY`, at least 32 characters;
  a new key unlinks every fob), zaehlwerk takes the hub's check-ins
  (`ZAEHLWERK_CHECKIN_TOKEN` → `CHECKIN_TOKEN`, which the table mock reads
  from the same Secret). Needs `TABLETENNIS_SCOREBOARD_HANDOVER: sops`,
  schmetterpause v0.17.0 and zaehlwerk v0.19.0 (the env entry for
  `CHECKIN_TOKEN` comes from its base).
- `TABLETENNIS_SCHMETTERPAUSE_ZAEHLWERK: 'on'` (default `off`) sets
  schmetterpause's `SP_ZAEHLWERK_URL` to
  `TABLETENNIS_SCHMETTERPAUSE_ZAEHLWERK_URL` (default zaehlwerk's HTTPRoute):
  the running score on the start page and, with the scoreboard, check-in by
  phone, where the pod calls zaehlwerk itself. The component mounts
  trust-manager's CA bundle into schmetterpause for that call.
- `tabletennis-sops-backup` writes WAL and base backups to any S3 endpoint
  (`TABLETENNIS_SCHMETTERPAUSE_BACKUP_*`), with no `dependsOn` on it: an
  in-cluster `minio` beside it comes up in parallel and archiving retries.
- `openbao-sops` applies `openbao-prereqs` (the namespace and the seal key
  Secret, `./apps/openbao/seal-static-secret`) before `openbao`, which runs
  `seal-static` plus `./components/${OPENBAO_TOPOLOGY}`: `multi-node`
  (default, the base unchanged) or `single-node`. The plain `openbao`
  component has the same topology slot.
- `openbao-sops` also has an init slot, `./components/${OPENBAO_INIT}`:
  `init-none` (default, nothing changes: `bao operator init` by hand) or
  `self-init-userpass` -- OpenBao initialises itself on first start, keeps no
  root token, and leaves two userpass logins: `terraform` with a PKI-only
  policy (automation) and the break-glass `admin` (everything, short-lived
  tokens; password only in SOPS, used by hand, never in automation).
  Passwords `OPENBAO_TERRAFORM_PASSWORD` and `OPENBAO_ADMIN_PASSWORD`, carried
  by `openbao-prereqs` into the seal Secret as `terraform-password` and
  `admin-password`. Fresh, empty storage only;
  see [`apps/openbao`](../openbao/README.md#self-initialisation-componentsself-init-userpass).
  The plain `openbao` has no init slot.

## argo-cd moved

It lives in [`cicd/platform`](../../cicd/platform) now, with tekton, dapr and
crossplane. Its child Kustomization always pointed at `./cicd/argo-cd`; only
the wrapper was here, and ArgoCD is not an app a platform happens to run, it is
how a platform delivers things. A consumer that selected
`../components/argo-cd` has to repoint that line.

## The apps that need a Secret you must supply

`rancher`, `minio`, `backstage`, `redis-stack`, `harbor`, `keycloak`,
`openldap`, `infisical`, `zitadel` and `litellm` use
`substituteFrom` with `optional: false`. That is on purpose: left optional, Flux proceeds with the
variables unset and installs a MinIO with an empty admin password, and reports
success.

### AppProfiles: generating that Secret instead of writing it

`keycloak`, `harbor`, `harbor-project-proxy`, `minio`, `infisical` and `zitadel` carry a `profile.yaml` next to their `ks-*.yaml`
(the infra bundle's profiles are listed in
[`infra/platform`](../../infra/platform/README.md#appprofiles)).
It lists the vars a cluster may set for the app, which of them are required, and
the Secret with its keys and how each value is made (generated, referenced from
SOPS or Vault, or literal). blueprints' `render-cluster-apps` reads it and renders
both the bundle's `spec.components` and `postBuild.substitute`, and the
SOPS-encrypted Secret in `flux-system`
([stuttgart-things/blueprints#206](https://github.com/stuttgart-things/blueprints/issues/206)).

`hack/check-app-profiles.py` keeps each profile true to its component in both
directions: the vars the component reads, `required: true` for every `set-...`
placeholder, and exactly the keys of `# substituteFrom-keys:`. Only a `${VAR}` in
a YAML value counts; one in a comment substitutes nothing. The releases quote
the substituted credentials, so any generated value renders as a string; the
profiles still generate `alnum`, because a chart may put the value somewhere
`! # %` would need escaping.
`hack/vet-app-profiles.sh` checks the values themselves (generate types, ref
syntax, unknown fields) with `kcl vet` against the
[`app-profile`](https://github.com/stuttgart-things/kcl/tree/main/models/app-profile)
KCL schema.

So do the SOPS alternatives `homerun2-sops`,
`homerun2-light-catcher-tabletennis-sops`, `tabletennis-sops`,
`tabletennis-sops-backup` and `openbao-sops` (below). Their Secrets also carry
the keys of `# substituteFrom-optional-keys:`: keys the build reads WITH a
default that a cluster still has to be able to set (an auth token whose
default is `changeme`). check-substitutefrom-keys.py keeps that list true too:
each key must be read, and read with a default.

## redis-stack needs a StorageClass

`REDIS_STACK_STORAGE_CLASS` defaults to a `set-REDIS_STACK_STORAGE_CLASS`
placeholder rather than the base's `standard`, which no cluster in this fleet
has: a missing StorageClass leaves the PVCs Pending while the HelmRelease
reports installed. The password comes from `REDIS_STACK_PASSWORD` in
`${REDIS_STACK_SECRET:-redis-stack-secrets}`.

This is a general-purpose Redis. `homerun2` and `dapr-workflows` each deploy
their own from a copy of the same base and do not use it.

## keycloak and openldap are selected together, but not wired together

Both are standalone: selecting `openldap` beside `keycloak` gives you a
directory at `ldap://openldap.openldap:389` and a Keycloak that does not know
about it. The user federation is realm configuration, done in Keycloak.

Their Secrets carry the same key names (`ADMIN_USER`, `ADMIN_PASSWORD`) — the
bases share them — so they are two Secrets, `keycloak-secrets` and
`openldap-secrets`, not one. Keycloak needs both keys; openldap only
`ADMIN_PASSWORD` (the user defaults to `admin`).

Keycloak runs behind the Gateway through `apps/keycloak/components/httproute`,
which also turns the chart's Ingress off. That is more than a route: with no
Ingress the chart stops setting `KC_HOSTNAME`, and Keycloak 26 then refuses to
start, so the component sets it — plus `proxyHeaders: xforwarded`, without
which every redirect is `http://` behind a TLS-terminating Gateway.

## zitadel: SOPS Secret, no Certificate, a bootstrap key in the cluster

`zitadel` renders two children: `zitadel` (PostgreSQL as its own release,
then ZITADEL with the Login UI v2) and `zitadel-httproute` (`dependsOn:
zitadel`). Details: [`apps/zitadel`](../zitadel/README.md).

- **Secret** `zitadel-secrets` in `flux-system`: `ZITADEL_MASTERKEY` (exactly
  32 characters, never changes), `ZITADEL_DB_PASSWORD`,
  `ZITADEL_DB_ADMIN_PASSWORD`, `ZITADEL_ADMIN_PASSWORD` (needs a symbol: the
  default password policy rejects alnum). No ESO variant -- it is meant for the
  infra clusters, which deliver secrets with SOPS.
- **No Certificate.** The route sits on the Gateway's wildcard listener, so the
  wildcard certificate is what clients see. `APPS_CLUSTER_ISSUER` is not read.
- **Terraform bootstrap** without the console: the setup job creates the
  machine user `terraform` (IAM_OWNER) and leaves its JSON key in the Secret
  `terraform` (key `terraform.json`) in `ZITADEL_NAMESPACE`, outside every
  inventory.

## sthings-portal: an OCI base, a Secret you create, one host with homerun2-portal

`sthings-portal` applies the release's kustomize artifact
(`ghcr.io/stuttgart-things/sthings-portal-kustomize`) directly: the
OCIRepository and the Kustomization `sthings-portal` live in the component,
not under `./apps`, so the base stays free of Flux objects. Its route is
`sthings-portal-routes` (`dependsOn: sthings-portal`). Details and the ArgoCD
note: [`apps/sthings-portal`](../sthings-portal/README.md).

- **Secret** `STHINGS_PORTAL_AUTH_SECRET` (default `sthings-portal-auth`) in
  the portal's namespace, not in `flux-system` and not via `substituteFrom`:
  `users` (emergency access), `session-key`, `oidc-client-secret`. Created by
  hand -- the client secret lives in Terraform state only. Hence no
  `secrets:` in its AppProfile.
- **CA** of the OIDC provider: by default trust-manager's
  `cluster-trust-bundle`.
- **Same default host as `homerun2-portal`** (`portal.<INFRA_DOMAIN>`): select
  one of the two. Swapping them in one change prunes the old route before the
  new one is applied.

## Things the cluster supplies that no component ships

None of these is substituted, so no check sees them missing. Each one leaves a
pod stuck while the objects around it apply cleanly:

- **homepage** mounts a `homepage-config` ConfigMap (services, settings,
  bookmarks, widgets, kubernetes) in `HOMEPAGE_NAMESPACE`. Dashboard content is
  cluster data. Without it: ContainerCreating.
- **clusterscope** reads `username`/`password` from a `git-sync-auth` Secret in
  `CLUSTERSCOPE_NAMESPACE`, with no `optional` — dummy values for a public
  repo. Without it: CreateContainerConfigError. `CLUSTERSCOPE_GIT_REPO` is
  required as well.
- **backstage-rag-postgres** reads two entries from the ESO store's KV mount —
  `backstage-rag-postgres` (`username`, `password`) and
  `backstage-rag-postgres-s3` (`access_key`, `secret_key`) — and needs
  `RAG_PG_STORAGE_CLASS`, `RAG_S3_ENDPOINT` and a pre-created bucket. Its paths
  are relative to the store's mount, not the base's `kv/data/...` form.

## backstage needs an image tag and a GitHub OAuth app

Two things are worth knowing before selecting it:

- **`BACKSTAGE_IMAGE_TAG` is the image, not the chart.** The component leaves
  the chart version to the base, where the renovate annotation lives, and
  threads only the tag of `ghcr.io/stuttgart-things/sthings-backstage`. Its
  default is the base's `latest`, which is a placeholder rather than a choice —
  set a released tag per cluster.
- **Sign-in needs a GitHub OAuth app per cluster.** The resolver is
  `usernameMatchingUserEntityName`, so the callback URL
  `https://backstage.<domain>/api/auth/github/handler/frame` and a `User` entity
  matching the GitHub username both have to exist. `BACKSTAGE_CATALOG_ORG`
  decides which org file those entities come from.

The catalog ConfigMap the Deployment mounts is shipped by the app itself. It
used to be a cluster prerequisite, and a missing one does not degrade the
catalog — the pod never starts, while everything reports Ready.

## minio stays on chart 16, and why

The base sits on chart 16 deliberately — it predates MinIO's licence change, and
a higher number is not an improvement. Renovate had carried base and component
to 17.0.21; both are back on 16.0.10, and a `packageRule` in `renovate.json`
holds the chart below 17, because of the caveat below:

Chart 17 splits the console into its own deployment with its own image. The
base parameterises the registry globally but not that repository, so it
resolves to `ghcr.io/bitnami/minio-object-browser` and cannot be pulled — while
the server keeps serving and the HelmRelease reports installed. The mirror does
carry `ghcr.io/stuttgart-things/minio-object-browser:2.0.2-debian-12-r3`, so 17
is reachable once that repository is set too. That is a licence decision first
and a config change second.

Until it is made, the default is `16.0.10`. The component threads
`MINIO_VERSION` — the image values it still leaves entirely to the base.

The component renders two children: `minio` and `minio-httproute`
(`./apps/minio/components/httproute`, `dependsOn: minio`). The routes are applied
only once the Service exists — a route applied before it serves HTTP 500 for
good (the same split as the homerun2 `*-routes`).

## OIDC login on Harbor: `harbor-oidc`

An add-on to `harbor`, listed **after** it (stuttgart-things#5023). Harbor
takes OIDC from its configuration, which the core reads from
`CONFIG_OVERWRITE_JSON` at every start; the component only points the chart at
two Secrets the cluster supplies in `HARBOR_NAMESPACE`:

```yaml
  components:
    - ../components/harbor
    - ../components/harbor-oidc
```

- `HARBOR_OIDC_SECRET_NAME` (default `harbor-oidc-zitadel`), key
  `overrides.json` (SOPS / ESO, it holds the client secret):

  ```json
  {
    "auth_mode": "oidc_auth",
    "oidc_name": "ZITADEL",
    "oidc_endpoint": "https://zitadel.example",
    "oidc_client_id": "<client id>",
    "oidc_client_secret": "<client secret>",
    "oidc_scope": "openid,profile,email,offline_access",
    "oidc_verify_cert": true,
    "oidc_auto_onboard": true,
    "oidc_user_claim": "preferred_username",
    "oidc_groups_claim": "harbor_groups",
    "oidc_admin_group": "harbor-admin"
  }
  ```

  The groups claim must be a **list**; ZITADEL's roles claim is a map, so the
  zitadel-config roots add `harbor_groups` with an action (`harbor-admin` →
  Harbor system admin, `harbor-user` → login only, projects through group or
  user membership). `offline_access` plus a refresh token grant on the client
  keep the CLI secret (`docker login`) valid past the ID token's lifetime.
  Redirect URI: `https://<HARBOR_HOSTNAME>.<HARBOR_DOMAIN>/c/oidc/callback`.
- `HARBOR_OIDC_CA_SECRET` (default `harbor-oidc-ca`), key `ca.crt`: the
  issuer's CA (`internalTLS.caBundleSecret`; internal TLS stays off), e.g. a
  trust-manager `Bundle` with a Secret target in the harbor namespace.

Switching `auth_mode` works only while Harbor has **no local users** besides
`admin`. The local admin stays as emergency access.

## OIDC login on the MinIO console: `minio-oidc`

An add-on to `minio`, listed **after** it: it patches the `minio` child
Kustomization with a HelmRelease patch (stuttgart-things#5023). The root user
stays as emergency access.

```yaml
  components:
    - ../components/minio
    - ../components/minio-oidc
  postBuild:
    substitute:
      MINIO_OIDC_ISSUER: https://zitadel.example
```

- `MINIO_IDENTITY_OPENID_*`: discovery URL from `MINIO_OIDC_ISSUER`, client
  ID and secret from the Secret `MINIO_OIDC_SECRET_NAME` (default
  `minio-oidc-zitadel`, keys `client-id`, `client-secret`) in the minio
  namespace, scopes `MINIO_OIDC_SCOPES`
- policies from the claim `MINIO_OIDC_CLAIM` (default `minio_policy`, a
  **list** of MinIO policy names). ZITADEL's roles claim is a map, so the
  zitadel-config roots add the list with an action: `minio-admin` →
  `consoleAdmin`, `minio-readwrite` → `readwrite`, `minio-readonly` →
  `readonly`
- confidential web client, redirect
  `https://<MINIO_HOSTNAME_CONSOLE>.<INFRA_DOMAIN>/oauth_callback`
  (`MINIO_BROWSER_REDIRECT_URL` is the console's URL)
- the issuer's CA: `MINIO_OIDC_CA_CONFIGMAP` (default `cluster-trust-bundle`)
  becomes MinIO's root store via `SSL_CERT_FILE`, so it has to carry the
  public roots as well (trust-manager `useDefaultCAs`)

Console login only: S3 clients keep using access keys (or STS
`AssumeRoleWithWebIdentity` with a ZITADEL token).

## `vault` never becomes Ready on its own

Its component is the only one here with `wait: false`, and that is not a
workaround. A fresh Vault starts `Initialized=false, Sealed=true`; its
readiness probe fails while sealed; so a waiting Kustomization can never
succeed on first install. It times out and retries forever against a Vault
behaving exactly as designed, until a human runs `vault operator init` and
unseals it.

Measured on cluster-test4, deploying all five components at once:

```
vault    False  timeout waiting for: [StatefulSet/vault/vault-server InProgress]
         pod Running 0/1, Sealed=true
openbao  True   unsealed by its transit seal, no human involved
```

## vault vs openbao

`vault` is here for the instances that already exist. **Prefer `openbao` for
anything new:**

- Vault is BUSL-licensed from 1.15.0 up; OpenBao is MPL-2.0.
- Auto-unseal. Vault CE has no HSM seal, so our instances use an external
  operator that stores the shamir keys *and the root token* in a Secret beside
  the server they unseal. OpenBao carries a real `seal` stanza — `transit`,
  `static` or `pkcs11` — and the `openbao` component makes that a choice.
- They are **not migratable** in either direction beyond Vault 1.14.1: the
  documented in-place path covers 1.14.1 only, needs raft + shamir, and is
  explicitly unsupported from 1.15.0 up. Moving means a new instance and moving
  workloads, not an upgrade.

The `hashicorp/vault` Terraform provider works against OpenBao unchanged —
every resource type `stuttgart-things/vault-base-setup` uses was applied
against OpenBao 2.6.2 with provider v5.11.0, PKI issuance and AppRole login
included.
