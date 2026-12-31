# stuttgart-things/flux/homerun2

## On a bundle cluster (apps/platform)

Selected like any other app component, with credentials from a ClusterSecretStore:

| Bundle component | Path | What it deploys |
|---|---|---|
| `homerun2` | `profiles/platform-redis`, then `profiles/platform` | the namespace and redis-stack (`homerun2-redis`), then omni-pitcher, core-catcher, scout, led-catcher once redis answers |
| `homerun2-sops` | `profiles/sops`, then `profiles/sops-routes` | **instead of `homerun2`**, for a cluster without external-secrets: the whole sops stack (redis-stack, omni-pitcher, core-catcher, scout, led-catcher, light-catcher + wled-mock, demo-pitcher, notification-catcher with `notify-none`, config-viewer), credentials from a `substituteFrom` Secret (`homerun2-sops-secrets`). Do not combine with the other `homerun2-*` components, which read the store |
| `homerun2-demo-pitcher` | `profiles/platform-demo-pitcher` | demo-pitcher (waits on `homerun2`) |
| `homerun2-light-catcher` | `profiles/platform-light-catcher` | light-catcher and wled-mock (waits on `homerun2`) |
| `homerun2-sound-catcher` | `profiles/platform-sound-catcher`, then `profiles/platform-sound-catcher-routes` | sound-catcher with its browser player: messages as clips and spoken announcements (Piper), heard on the player page. Browser sink only, one replica; the office speaker is a native install on a LattePanda, see [homerun2-sound-catcher](https://github.com/stuttgart-things/homerun2-sound-catcher). Its route gives `/api/events` (SSE) no request timeout (waits on `homerun2`) |
| `homerun2-config-viewer` | `profiles/platform-config-viewer` | config-viewer: which alert triggers what in which catcher, read from the namespace through the Kubernetes API -- no credentials (waits on `homerun2`) |
| `homerun2-light-catcher-tabletennis` | `profiles/platform-light-catcher-tabletennis` | a second light-catcher, for the table tennis table, on the `tabletennis` stream in namespace `homerun2-tabletennis` (waits on `homerun2`) |
| `homerun2-light-catcher-tabletennis-sops` | `profiles/sops-light-catcher-tabletennis`, then `profiles/platform-light-catcher-tabletennis-routes` | **instead of `homerun2-light-catcher-tabletennis`**, next to `homerun2-sops`: the same instance, with the redis password from a `substituteFrom` Secret (`homerun2-light-catcher-tabletennis-sops-secrets`, key `HOMERUN2_REDIS_PASSWORD_B64` -- homerun2-sops' value) (waits on `homerun2`) |
| `homerun2-portal` | `profiles/portal`, then `profiles/portal-routes` | homerun2-portal: one page with every service's status and fragments, and each service's own UI under `/<key>/` through its reverse proxy (`HOMERUN2_PORTAL_SERVICES`). No secrets, so next to `homerun2` or `homerun2-sops` alike; each service it fronts runs with `HOMERUN2_<SERVICE>_BASE_PATH=/<key>` (waits on `homerun2`) |
| `homerun2-notification-catcher` | `profiles/platform-notification-catcher`, then `profiles/platform-notification-catcher-routes` | notification-catcher, credentials from the store: by default table tennis **results** (a won match, never a point) from stream `tabletennis` to the Teams channel in `teams-webhook-url`, starting in dry run (`HOMERUN2_NOTIFICATION_CATCHER_DRY_RUN: on`). See `components/notification-catcher/README.md` (waits on `homerun2`) |
| `homerun2-k8s-pitcher-remote` | `profiles/k8s-pitcher-remote` | **on a cluster without homerun2 of its own**: only the k8s-pitcher, pitching the `important-events` preset (Warning Events with an important reason, Ready flips of nodes, Flux objects only once a failure has lasted 5m; cooldown 1h, at most 20 per 10m) to a central homerun2 cluster's omni-pitcher (`HOMERUN2_CENTRAL_PITCHER_URL`, `CLUSTER_NAME`, both required). The central token from the store. Needs k8s-pitcher v1.5.0+. See `components/k8s-pitcher/README.md` |
| `homerun2-k8s-pitcher-remote-sops` | `profiles/k8s-pitcher-remote-sops` | **instead of `homerun2-k8s-pitcher-remote`**, without external-secrets: the central token from a `substituteFrom` Secret (`homerun2-k8s-pitcher-remote-sops-secrets`, key `HOMERUN2_K8S_PITCHER_AUTH_TOKEN`) |
| `homerun2-smoke-test` | `smoke-test` | a Job: omni-pitcher health, 401 without token, 2xx with it, one probe per component, in-cluster and through the gateway. Runs again when the Job spec changes, which includes any component version (they land in the pod template as `homerun2.stuttgart-things.com/tested-versions`); the `Completed` pod stays on purpose -- with a TTL, Flux would recreate the deleted Job and re-run it every interval. **After a bump, a `PASS` means the new version answered**: each in-cluster probe waits until the service's `/health` reports the version the bundle sets, three times in a row, because the re-run starts in parallel with the rollout (flux#432). Not for wled-mock, whose `/healthz` reports no version, and not for the external probes, which check routes |

A cluster sets `HOMERUN2_SECRET_STORE` and `HOMERUN2_REDIS_STORAGE_CLASS`; both default to sentinels.

**Redis comes first.** `homerun2` waits for `homerun2-redis`. omni-pitcher gives redis 30s at start and core-catcher does not retry at all, while a fresh redis-stack takes ~70s to answer -- applied together, the two restarted 2 and 4 times on labda-dev-a's first install.

**Routes come last.** Each of the first three brings a second Kustomization, `<name>-routes`, that applies the HTTPRoutes (`components/<c>/route`) only once the app Kustomization is Ready. Cilium resolves a route's backends once; a route applied before its Service serves HTTP 500 for good while everything reports Ready. `profiles/base` has the same split: its routes are in `profiles/base-routes`. Only the root still applies them inline.

**Credentials.** Every component's child Kustomization deletes the placeholder Secrets its base ships. The real ones come from `components/<c>/eso` (ExternalSecrets, used by the bundle components) or `components/<c>/sops` (plain Secrets from `substituteFrom`, used by `profiles/base` and the root, with the same variable names as before). The entry is `${HOMERUN2_SECRET_PATH}` (`redis-password`, `scout-auth-token`); the omni-pitcher token is read from `${HOMERUN2_OMNI_PITCHER_TOKEN_PATH}` / `..._PROPERTY`, so a cluster can share it with a client that already holds it.

**Config changes need Reloader.** The catchers (notification, core, led, light, light-tabletennis) read their ConfigMaps and Secrets once, at start, and Flux updates those objects in place -- which does not roll the pod. Each catcher's Deployment carries `reloader.stakater.com/auto: "true"`, so a cluster with [Reloader](../../infra/reloader) (`infra/platform/components/reloader`) rolls it on every change of a referenced ConfigMap or Secret, whoever wrote it -- including caller-supplied ones like platform-sthings' `-notify`. **Without Reloader the annotation does nothing** and a config change still needs `kubectl -n homerun2 rollout restart deploy/<catcher>`.

**zaehlwerk.** tabletennis clusters with `TABLETENNIS_ZAEHLWERK_PANEL: homerun2` point zaehlwerk at omni-pitcher and the led-catcher in the same cluster; omni-pitcher routes `system: tabletennis` onto the `tabletennis` stream.

**A light at the table.** `homerun2-light-catcher-tabletennis` reads that stream with a profile of its own: a one-second flash in side a's or side b's colour per point, Rainbow on a set, Fireworks on the match. The rules match on the tags zaehlwerk v0.3.0+ sends (`transition=`, `side=`), which needs light-catcher v1.1.0+. It is a second instance in its own namespace rather than a second stream on `homerun2-light-catcher`, whose wildcard rules would fire on every point -- see `components/light-catcher-tabletennis`. It drives the homerun2 wled-mock until `HOMERUN2_LIGHT_CATCHER_TABLETENNIS_WLED_ENDPOINT` names a strip.

Homerun2 application stack using Kustomize Components pattern. Deploys Redis Stack + homerun2 microservices into a shared namespace.

## Components

| Component | Type | Description |
|-----------|------|-------------|
| `redis-stack` | HelmRelease | Redis Stack with Sentinel (integral dependency) |
| `omni-pitcher` | OCIRepository + Flux Kustomization | HTTP gateway for Redis Stream ingestion |
| `core-catcher` | OCIRepository + Flux Kustomization | Redis Streams consumer with web dashboard |
| `k8s-pitcher` | OCIRepository + Flux Kustomization | K8s cluster watcher (informers + collectors) |
| `scout` | OCIRepository + Flux Kustomization | Scout service with web dashboard |
| `light-catcher` | OCIRepository + Flux Kustomization | Redis Streams consumer triggering WLED light effects |
| `light-catcher-tabletennis` | OCIRepository + Flux Kustomization | A second light-catcher on zaehlwerk's `tabletennis` stream, in its own namespace |
| `wled-mock` | OCIRepository + Flux Kustomization | WLED mock server with dashboard (for dev/testing) |
| `demo-pitcher` | OCIRepository + Flux Kustomization | Web UI for manually pitching demo messages to Redis Streams |
| `led-catcher` | OCIRepository + Flux Kustomization | Redis Streams consumer for LED display output |
| `sound-catcher` | OCIRepository + Flux Kustomization | Redis Streams consumer playing messages as clips and spoken announcements on a browser player page |
| `git-pitcher` | OCIRepository + Flux Kustomization | Watches Git repositories and pitches events to Redis Streams |
| `notification-catcher` | OCIRepository + Flux Kustomization | Redis Streams consumer that forwards messages as notifications |
| `config-viewer` | OCIRepository + Flux Kustomization | Read-only view of which alert triggers what in which catcher (reads the Kubernetes API, not Redis) |
| `portal` | OCIRepository + Flux Kustomization | Single web frontend: shell with service status, reverse proxy serving each service UI under `/<key>/` |

## Profiles

Profiles provide pre-composed subsets of components for different deployment scenarios. Use `path: ./apps/homerun2/profiles/<name>` in the Flux Kustomization instead of `path: ./apps/homerun2`.

| Profile | Components | Use case |
|---------|------------|----------|
| `profiles/base` | redis-stack, omni-pitcher, core-catcher, notification-catcher, scout | Minimal deployment: message ingestion + web dashboard + notifications + monitoring |
| `profiles/base-routes` | HTTPRoutes for omni-pitcher, core-catcher, scout, notification-catcher (UI) | **Add-on** to `profiles/base`: a second Kustomization with `dependsOn` on the base one |
| `profiles/sops` | profiles/base + led-catcher, light-catcher, wled-mock, demo-pitcher, config-viewer | The whole stack on the sops path, as one Kustomization. Needs only the Secret keys `profiles/base` needs |
| `profiles/sops-routes` | HTTPRoutes for all nine of them (notification-catcher: its UI) | **Add-on** to `profiles/sops`: a second Kustomization with `dependsOn` on it |
| `profiles/sops-light-catcher-tabletennis` | light-catcher-tabletennis + its `sops/` | **Add-on** to `profiles/sops`: the table tennis light-catcher in its own namespace. Needs `HOMERUN2_REDIS_PASSWORD_B64`; its route is `profiles/platform-light-catcher-tabletennis-routes` |
| `profiles/base-sound-catcher` | sound-catcher + its `sops/` | **Add-on** to `profiles/base`: the sops counterpart to `profiles/platform-sound-catcher`. Needs `HOMERUN2_REDIS_PASSWORD_B64` |
| `profiles/base-sound-catcher-routes` | HTTPRoute for sound-catcher | **Add-on** to `profiles/base-sound-catcher`: a second Kustomization with `dependsOn` on it |
| `profiles/portal` | portal | **Add-on** to any profile: holds no secrets, so it fits the eso and the sops path alike. Each service in `HOMERUN2_PORTAL_SERVICES` must run with `BASE_PATH=/<key>` |
| `profiles/portal-routes` | HTTPRoute for portal | **Add-on** to `profiles/portal`: a second Kustomization with `dependsOn` on it |
| `profiles/k8s-pitcher-remote` | k8s-pitcher + its `remote/` and `eso/` | **Standalone**, on a cluster without homerun2: pitches important events to a central omni-pitcher, token from the store |
| `profiles/k8s-pitcher-remote-sops` | k8s-pitcher + its `remote/` and `sops/` | The same, token from `HOMERUN2_K8S_PITCHER_AUTH_TOKEN` (`substituteFrom`) |
| `profiles/cicd` | git-pitcher | **Add-on**, not standalone: deploy *alongside* `profiles/base` as a second Kustomization |
| *(root)* | 11 of the 12 components — everything except `notification-catcher` | Full stack deployment |

`profiles/cicd` composes only `git-pitcher`, and that is deliberate. It is
consumed as its own Flux Kustomization next to a `profiles/base` one (see
`clusters/labul/vsphere/platform-sthings/apps/homerun2-cicd-stack.yaml`), so it
needs neither the redis/gateway variables nor a second copy of the core stack —
which would fight the base profile over the same objects.

Note the root `kustomization.yaml` does **not** include `notification-catcher`;
that component ships only via `profiles/base`.

`profiles/base` and `profiles/sops` do not ship the catcher's routing file
(`homerun2-notification-catcher-notify`). The pod cannot start without it.
Either the cluster supplies it, or the Kustomization selects one `notify-*`
component. `notify-none` is the choice for a cluster with nowhere to post: it
renders `outputs: []`, so the catcher consumes and logs but sends nothing.
See `components/notification-catcher/README.md`.

## SUBSTITUTION VARIABLES

Version defaults are not repeated in these tables. Each component pins them in `components/<name>/requirements.yaml` (the kustomize OCI tag) and `release.yaml` (the image tag), bundle copies sit in `apps/platform/components/homerun2*/ks-*.yaml`, and renovate bumps all of them in one `fix(deps)` PR per component. A version column here was one more copy that nothing updated.

### Global

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_NAMESPACE` | `homerun2` | no | Shared namespace for all components |
| `GATEWAY_NAME` | - | yes | Gateway parentRef name |
| `GATEWAY_NAMESPACE` | `default` | no | Gateway parentRef namespace |
| `DOMAIN` | - | yes | HTTPRoute domain suffix |
| `FLUX_SOURCE_API_VERSION` | `v1` | no | OCIRepository API version (`v1` or `v1beta2`) |

### Redis Stack

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_REDIS_PASSWORD` | - | yes | Redis password (use substituteFrom Secret) |
| `HOMERUN2_REDIS_PASSWORD_B64` | - | yes | Base64-encoded Redis password (for patching KCL secrets) |
| `HOMERUN2_REDIS_VERSION` | `17.1.4` | no | Helm chart version |
| `HOMERUN2_REDIS_SERVICE_TYPE` | `ClusterIP` | no | Redis service type |
| `HOMERUN2_REDIS_PERSISTENCE_ENABLED` | `true` | no | Enable persistence |
| `HOMERUN2_REDIS_STORAGE_CLASS` | `standard` | no | Storage class |
| `HOMERUN2_REDIS_STORAGE_SIZE` | `8Gi` | no | PVC size |
| `HOMERUN2_REDIS_IMAGE_REGISTRY` | `ghcr.io` | no | Redis image registry |
| `HOMERUN2_REDIS_IMAGE_REPOSITORY` | `stuttgart-things/redis-stack-server` | no | Redis image repository |
| `HOMERUN2_REDIS_IMAGE_VERSION` | `7.4.0-v8` | no | Redis image tag |
| `HOMERUN2_REDIS_SENTINEL_REGISTRY` | `ghcr.io` | no | Sentinel image registry |
| `HOMERUN2_REDIS_SENTINEL_REPOSITORY` | `stuttgart-things/redis-sentinel` | no | Sentinel image repository |
| `HOMERUN2_REDIS_SENTINEL_VERSION` | `7.4.2-debian-12-r9` | no | Sentinel image tag |

### Omni Pitcher

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_OMNI_PITCHER_VERSION` | see `requirements.yaml` | no | OCI kustomize base + container image tag |
| `HOMERUN2_OMNI_PITCHER_HOSTNAME` | - | yes | HTTPRoute hostname prefix |
| `HOMERUN2_OMNI_PITCHER_AUTH_TOKEN` | `changeme` | no | Bearer auth token for the `/pitch` endpoint (use substituteFrom Secret) |

### Core Catcher

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_CORE_CATCHER_VERSION` | see `release.yaml` | no | Container image tag |
| `HOMERUN2_CORE_CATCHER_KUSTOMIZE_VERSION` | see `requirements.yaml` | no | OCI kustomize base tag (use `-web` suffix for web mode) |
| `HOMERUN2_CORE_CATCHER_BASE_PATH` | *(empty)* | no | `BASE_PATH`, e.g. `/core` behind homerun2-portal (v1.1.0 or later). Set, the dashboard answers only under it, on its own hostname too (`/` redirects there); `/health` stays at the root |
| `HOMERUN2_CORE_CATCHER_HOSTNAME` | - | yes | HTTPRoute hostname prefix |

### K8s Pitcher

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_K8S_PITCHER_VERSION` | see `requirements.yaml` | no | OCI kustomize base + container image tag |
| `HOMERUN2_K8S_PITCHER_NAMESPACE` | `homerun2-flux` | no | Namespace (can differ from shared namespace) |
| `HOMERUN2_OMNI_PITCHER_AUTH_TOKEN` | `changeme` | no | Bearer auth token (shared with omni-pitcher, from substituteFrom Secret) |
| `HOMERUN2_K8S_PITCHER_TRUST_BUNDLE_CM` | `cluster-trust-bundle` | no | ConfigMap name with CA bundle for TLS trust |
| `HOMERUN2_K8S_PITCHER_PROFILE_CM` | `homerun2-k8s-pitcher-profile` | no | ConfigMap name containing the K8sPitcherProfile YAML |
| `HOMERUN2_CENTRAL_PITCHER_URL` | `https://set-HOMERUN2_CENTRAL_PITCHER_URL.invalid/pitch` | yes, with `remote/` | The central omni-pitcher's `/pitch` endpoint |
| `CLUSTER_NAME` | `set-CLUSTER_NAME` | yes, with `remote/` | `spec.cluster`: names this cluster in every message |
| `HOMERUN2_K8S_PITCHER_AUTH_TOKEN` | - | yes, with `sops/` | Bearer token for the (central) omni-pitcher, from `substituteFrom` |

With `eso/` the token comes from `${HOMERUN2_SECRET_STORE}`, entry `${HOMERUN2_OMNI_PITCHER_TOKEN_PATH}`, property `${HOMERUN2_OMNI_PITCHER_TOKEN_PROPERTY}` -- the same variables as omni-pitcher's.

### Light Catcher

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_LIGHT_CATCHER_KUSTOMIZE_VERSION` | see `requirements.yaml` | no | OCI kustomize base tag |
| `HOMERUN2_LIGHT_CATCHER_VERSION` | see `release.yaml` | no | Container image tag |
| `HOMERUN2_LIGHT_CATCHER_STREAMS` | `messages` | no | `REDIS_STREAMS`, comma-separated, e.g. `messages,alerts` |
| `HOMERUN2_LIGHT_CATCHER_PROFILE_CM` | `homerun2-light-catcher-profile` | no | ConfigMap name containing the profile (effects and WLED endpoints); the default drives the wled-mock |
| `HOMERUN2_LIGHT_CATCHER_BASE_PATH` | *(empty)* | no | URL prefix of the dashboard, e.g. `/light` behind homerun2-portal (light-catcher v1.9.0+); empty serves at the root |
| `HOMERUN2_LIGHT_CATCHER_HOSTNAME` | - | yes | HTTPRoute hostname prefix |

### Light Catcher (tabletennis)

Shares the version variables above.

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_LIGHT_CATCHER_TABLETENNIS_NAMESPACE` | `homerun2-tabletennis` | no | Namespace of this instance |
| `HOMERUN2_LIGHT_CATCHER_TABLETENNIS_WLED_ENDPOINT` | `http://homerun2-wled-mock.homerun2.svc.cluster.local` | no | The WLED device at the table |
| `HOMERUN2_LIGHT_CATCHER_TABLETENNIS_PROFILE_CM` | `homerun2-light-catcher-profile` | no | ConfigMap (key `profile.yaml`, in the instance's namespace) mounted as the profile; the default is the component's own |
| `HOMERUN2_LIGHT_CATCHER_TABLETENNIS_HOSTNAME` | `light-catcher-tabletennis` | no | HTTPRoute hostname prefix |
| `HOMERUN2_LIGHT_CATCHER_TABLETENNIS_BASE_PATH` | *(empty)* | no | URL prefix of this instance's dashboard, e.g. `/table` behind homerun2-portal (`table=http://homerun2-light-catcher.homerun2-tabletennis`); its own variable, so it does not share `/light` with the other light-catcher |

### WLED Mock

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_WLED_MOCK_VERSION` | see `requirements.yaml` | no | OCI kustomize base + container image tag |
| `HOMERUN2_WLED_MOCK_HOSTNAME` | - | yes | HTTPRoute hostname prefix |
| `HOMERUN2_WLED_MOCK_BASE_PATH` | *(empty)* | no | URL prefix of the dashboard, e.g. `/wled` behind homerun2-portal (v1.10.0+). The WLED API `/json/...`, `/health` and `/healthz` stay at the root too |

### Demo Pitcher

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_DEMO_PITCHER_VERSION` | see `requirements.yaml` | no | OCI kustomize base + container image tag |
| `HOMERUN2_DEMO_PITCHER_HOSTNAME` | - | yes | HTTPRoute hostname prefix |
| `HOMERUN2_DEMO_PITCHER_BASE_PATH` | *(empty)* | no | URL prefix, e.g. `/pitch` behind homerun2-portal (v2.1.0+); the `/pitch` API moves to `<prefix>/pitch`, `/health` stays at the root |

### LED Catcher

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_LED_CATCHER_VERSION` | see `requirements.yaml` | no | OCI kustomize base + container image tag |
| `HOMERUN2_LED_CATCHER_HOSTNAME` | - | yes | HTTPRoute hostname prefix |
| `HOMERUN2_LED_CATCHER_UI_STREAM_PRESETS` | *(empty)* | no | Comma-separated stream buttons in the web simulator, e.g. `messages,tabletennis`. Empty: only the configured stream |
| `HOMERUN2_LED_CATCHER_STREAMS` | `messages` | no | `REDIS_STREAMS`, comma-separated, e.g. `messages,alerts` |
| `HOMERUN2_LED_CATCHER_PROFILE_CM` | `homerun2-led-catcher-profile` | no | ConfigMap (key `profile.yaml`) mounted as the display profile; the default is the base's own |
| `HOMERUN2_LED_CATCHER_IDLE` | `off` | no | Idle screen: `off` or `clock` |
| `HOMERUN2_LED_CATCHER_IDLE_STYLE` | `classic` | no | `LED_IDLE_STYLE` (led-catcher v0.29.0+): the clock's face, `classic`, `big`, `binary`, `words`, `analog`, or `rotate` (a different one every interval) |
| `HOMERUN2_LED_CATCHER_IDLE_COLOR_MODE` | `fixed` | no | `LED_IDLE_COLOR_MODE` (v0.29.0+): `fixed`, `daylight` (follows the time of day) or `random` |
| `HOMERUN2_LED_CATCHER_IDLE_INTERVAL` | `300` | no | `LED_IDLE_INTERVAL` (v0.29.0+): seconds a `rotate`/`random` slot lasts, 30-86400 |
| `HOMERUN2_LED_CATCHER_TZ` | `UTC` | no | Time zone of the idle clock and the card's HH:MM, e.g. `Europe/Berlin` |
| `HOMERUN2_LED_CATCHER_DISPLAY_QUEUE` | `1` | no | `DISPLAY_QUEUE` (led-catcher v0.21.0+): how many finite displays wait their turn, first in first out. `1`: the newest waiting one replaces the rest |
| `HOMERUN2_LED_CATCHER_BASE_PATH` | *(empty)* | no | `BASE_PATH`, e.g. `/led` behind homerun2-portal. Set, the app answers only under it, on its own hostname too (`led-catcher.<domain>/led/`); `/healthz` stays at the root |

### Sound Catcher

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_SOUND_CATCHER_VERSION` | see `requirements.yaml` | no | OCI kustomize base + container image tag |
| `HOMERUN2_SOUND_CATCHER_HOSTNAME` | `sound-catcher` | no | HTTPRoute hostname prefix of the player page |
| `HOMERUN2_SOUND_CATCHER_STREAMS` | `messages` | no | `REDIS_STREAMS`, comma-separated |
| `HOMERUN2_SOUND_CATCHER_PROFILE_CM` | `homerun2-sound-catcher-profile` | no | ConfigMap (key `profile.yaml`) with the sound rules; the default is the base's own |
| `HOMERUN2_SOUND_CATCHER_BASE_PATH` | *(empty)* | no | URL prefix of the player page, e.g. `/sound` behind homerun2-portal (v0.4.0+); `/health` stays at the root. Set it on the routes Kustomization too: its SSE rule matches `<BASE_PATH>/api/events` |
| `HOMERUN2_SOUND_CATCHER_SUSPEND` | `false` | no | Suspend both Kustomizations |

The redis password comes from the store like the other catchers' (`eso/`) or from `HOMERUN2_REDIS_PASSWORD_B64` (`sops/`). The `/play` token and S3 sounds are not wired yet: both are optional in the Deployment, and an ExternalSecret for a store entry that does not exist would hold the Kustomization not-Ready.

### Git Pitcher

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_GIT_PITCHER_VERSION` | see `requirements.yaml` | no | OCI kustomize base + container image tag |

### Config Viewer

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_CONFIG_VIEWER_KUSTOMIZE_VERSION` | see `requirements.yaml` | no | OCI kustomize base tag |
| `HOMERUN2_CONFIG_VIEWER_VERSION` | see `release.yaml` | no | Container image tag |
| `HOMERUN2_CONFIG_VIEWER_HOSTNAME` | `config-viewer` | no | HTTPRoute hostname prefix |
| `HOMERUN2_CONFIG_VIEWER_BASE_PATH` | *(empty)* | no | URL prefix of the UI, e.g. `/config` behind homerun2-portal (v0.3.0+); `/health` and `/healthz` stay at the root |

### Notification Catcher

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_NOTIFICATION_CATCHER_KUSTOMIZE_VERSION` | see `requirements.yaml` | no | OCI kustomize base tag |
| `HOMERUN2_NOTIFICATION_CATCHER_VERSION` | see `release.yaml` | no | Container image tag |
| `HOMERUN2_NOTIFICATION_CATCHER_STREAMS` | `messages,alerts` | no | `REDIS_STREAMS`, comma-separated |
| `HOMERUN2_NOTIFICATION_CATCHER_HOSTNAME` | `notification-catcher` | no | HTTPRoute hostname prefix of the read-only UI |
| `HOMERUN2_NOTIFICATION_CATCHER_BASE_PATH` | *(empty)* | no | URL prefix of the UI, e.g. `/notify` behind homerun2-portal (`notify=http://homerun2-notification-catcher`); `/healthz`, `/health` and `/metrics` stay at the root. The portal shows the latest dispatched messages on its overview from the catcher release after v3.13.0 |

The UI is always on (`HTTP_ADDR=:8080`, readiness on `/healthz`, Service in `components/notification-catcher/service.yaml`): the loaded routing config with secrets redacted, the event log with each output's result, the dead-letter tab. No token, like the other homerun2 UIs. See `components/notification-catcher/README.md` for routing, dry run and credentials.

### Portal

**BASE_PATH through a bundle.** The bundle components pass each service's `HOMERUN2_<SERVICE>_BASE_PATH` through with `/` as the default, not empty: kustomize drops the quotes before Flux substitutes, so an empty default lands as YAML null and the API server refuses the whole bundle (`hack/check-substitute-strings.py`). Every homerun2 service reads `/` as the root. Applied directly (a `profiles/*` path, as on a cluster without the bundle), the variables keep their empty default.

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_PORTAL_VERSION` | see `requirements.yaml` | no | OCI kustomize base + container image tag |
| `HOMERUN2_PORTAL_HOSTNAME` | `portal` | no | HTTPRoute hostname prefix; the portal takes the whole hostname |
| `HOMERUN2_PORTAL_SERVICES` | `led=http://homerun2-led-catcher` | no | `PORTAL_SERVICES`: comma-separated `key=url` (or `key\|Title=url`), in navigation order. Each service is served under `/<key>/` and must run with `BASE_PATH=/<key>` (led-catcher: v0.18.0 or later) |

### Scout

| Variable | Default | Required | Purpose |
|----------|---------|----------|---------|
| `HOMERUN2_SCOUT_KUSTOMIZE_VERSION` | see `requirements.yaml` | no | OCI kustomize base tag |
| `HOMERUN2_SCOUT_VERSION` | see `release.yaml` | no | Container image tag |
| `HOMERUN2_SCOUT_HOSTNAME` | - | yes | HTTPRoute hostname prefix |

The WLED mock provides a dashboard simulating a WLED device. Use it during development/testing instead of a real WLED device. The light-catcher's profile should point its endpoints to `homerun2-wled-mock.NAMESPACE.svc.cluster.local`.

The k8s-pitcher component **deletes** the KCL-generated profile ConfigMap. The calling side must provide its own profile ConfigMap with cluster-specific configuration (pitcher address, collectors, informers). For CRD watching, add the CRD API group to the ClusterRole on the calling side.

## SECRETS MANIFEST (SOPS ENCRYPTED)

Create a plaintext secret file (e.g., `homerun2-flux-secrets.yaml`):

```yaml
---
apiVersion: v1
kind: Secret
metadata:
  name: homerun2-flux-secrets
  namespace: flux-system
type: Opaque
stringData:
  HOMERUN2_REDIS_PASSWORD: "your-secure-password" #pragma: allowlist secret
  HOMERUN2_REDIS_PASSWORD_B64: "<base64-encoded-password>" #pragma: allowlist secret
  HOMERUN2_OMNI_PITCHER_AUTH_TOKEN: "your-auth-token" #pragma: allowlist secret
```

Generate the base64 value:

```bash
echo -n 'your-secure-password' | base64
```

Encrypt with SOPS using age (via local sops):

```bash
sops --encrypt \
  --age <AGE_PUBLIC_KEY> \
  --encrypted-regex '^(data|stringData)$' \
  --input-type yaml --output-type yaml \
  homerun2-flux-secrets.yaml > homerun2-flux-secrets.enc.yaml \
  && mv homerun2-flux-secrets.enc.yaml homerun2-flux-secrets.yaml
```

Or encrypt via Dagger:

```bash
# encrypt
dagger call -m github.com/stuttgart-things/dagger/sops@v1.0.0 encrypt \
  --age-key env://AGE_PUB \
  --plaintext-file homerun2-flux-secrets.yaml \
  --file-extension yaml \
  export --path=homerun2-flux-secrets.yaml

# decrypt (for verification)
dagger call -m github.com/stuttgart-things/dagger/sops@v1.0.0 decrypt \
  --age-key env://SOPS_AGE_KEY \
  --encrypted-file homerun2-flux-secrets.yaml \
  export --path=/tmp/homerun2-flux-secrets.decrypted.yaml
```

Commit the encrypted file to the cluster repo. Flux will decrypt it at reconciliation time using the `sops-age` secret.

## GIT-REPOSITORY MANIFEST

```bash
kubectl apply -f - <<EOF
---
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: flux-apps
  namespace: flux-system
spec:
  interval: 1m0s
  url: https://github.com/stuttgart-things/flux.git
  ref:
    branch: main
EOF
```

## KUSTOMIZATION EXAMPLE

```yaml
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: homerun2-flux
  namespace: flux-system
spec:
  interval: 1h
  retryInterval: 1m
  timeout: 5m
  sourceRef:
    kind: GitRepository
    name: flux-apps
  path: ./apps/homerun2
  prune: true
  wait: true
  postBuild:
    substitute:
      HOMERUN2_NAMESPACE: homerun2-flux
      FLUX_SOURCE_API_VERSION: v1beta2
      GATEWAY_NAME: my-gateway
      GATEWAY_NAMESPACE: default
      DOMAIN: my-cluster.example.com
      HOMERUN2_OMNI_PITCHER_VERSION: v1.2.0
      HOMERUN2_OMNI_PITCHER_HOSTNAME: pitcher
      HOMERUN2_CORE_CATCHER_VERSION: v0.5.0
      HOMERUN2_CORE_CATCHER_KUSTOMIZE_VERSION: v0.5.0-web
      HOMERUN2_CORE_CATCHER_HOSTNAME: catcher
      # K8s Pitcher
      HOMERUN2_K8S_PITCHER_VERSION: v0.4.0
      HOMERUN2_K8S_PITCHER_NAMESPACE: homerun2-flux
      HOMERUN2_K8S_PITCHER_PROFILE_CM: homerun2-k8s-pitcher-profile
      # Light Catcher + WLED Mock
      HOMERUN2_LIGHT_CATCHER_VERSION: v0.3.0
      HOMERUN2_LIGHT_CATCHER_HOSTNAME: light-catcher
      HOMERUN2_WLED_MOCK_VERSION: v0.3.0
      HOMERUN2_WLED_MOCK_HOSTNAME: wled-mock
      # Demo Pitcher
      HOMERUN2_DEMO_PITCHER_VERSION: v1.4.0
      HOMERUN2_DEMO_PITCHER_HOSTNAME: demo-pitcher
      # Redis Stack
      HOMERUN2_REDIS_VERSION: "17.1.4"
      HOMERUN2_REDIS_SERVICE_TYPE: ClusterIP
      HOMERUN2_REDIS_PERSISTENCE_ENABLED: "true"
      HOMERUN2_REDIS_STORAGE_CLASS: nfs4-csi
      HOMERUN2_REDIS_STORAGE_SIZE: 8Gi
    substituteFrom:
      - kind: Secret
        name: homerun2-flux-secrets
```

## COMPLETE EXAMPLE: MOVIE-SCRIPTS CLUSTER

Full deployment of the homerun2 stack on the `movie-scripts` cluster:

**Cluster config** (`clusters/labul/vsphere/movie-scripts/homerun2-flux.yaml`):

```yaml
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: homerun2-flux
  namespace: flux-system
spec:
  interval: 1h
  retryInterval: 1m
  timeout: 5m
  sourceRef:
    kind: GitRepository
    name: flux-apps
  path: ./apps/homerun2
  prune: true
  wait: true
  postBuild:
    substitute:
      HOMERUN2_NAMESPACE: homerun2-flux
      FLUX_SOURCE_API_VERSION: v1beta2
      GATEWAY_NAME: movie-scripts2-gateway
      GATEWAY_NAMESPACE: default
      DOMAIN: movie-scripts2.sthings-vsphere.labul.sva.de
      HOMERUN2_OMNI_PITCHER_VERSION: v1.2.0
      HOMERUN2_OMNI_PITCHER_HOSTNAME: pitcher
      HOMERUN2_CORE_CATCHER_VERSION: v0.5.0
      HOMERUN2_CORE_CATCHER_KUSTOMIZE_VERSION: v0.5.0-web
      HOMERUN2_CORE_CATCHER_HOSTNAME: catcher
      # K8s Pitcher
      HOMERUN2_K8S_PITCHER_VERSION: v0.4.0
      HOMERUN2_K8S_PITCHER_NAMESPACE: homerun2-flux
      HOMERUN2_K8S_PITCHER_PROFILE_CM: homerun2-k8s-pitcher-profile
      # Light Catcher + WLED Mock
      HOMERUN2_LIGHT_CATCHER_VERSION: v0.3.0
      HOMERUN2_LIGHT_CATCHER_HOSTNAME: light-catcher
      HOMERUN2_WLED_MOCK_VERSION: v0.3.0
      HOMERUN2_WLED_MOCK_HOSTNAME: wled-mock
      # Demo Pitcher
      HOMERUN2_DEMO_PITCHER_VERSION: v1.4.0
      HOMERUN2_DEMO_PITCHER_HOSTNAME: demo-pitcher
      # Redis Stack
      HOMERUN2_REDIS_VERSION: "17.1.4"
      HOMERUN2_REDIS_SERVICE_TYPE: ClusterIP
      HOMERUN2_REDIS_PERSISTENCE_ENABLED: "true"
      HOMERUN2_REDIS_STORAGE_CLASS: nfs4-csi
      HOMERUN2_REDIS_STORAGE_SIZE: 8Gi
      HOMERUN2_REDIS_IMAGE_REGISTRY: ghcr.io
      HOMERUN2_REDIS_IMAGE_REPOSITORY: stuttgart-things/redis-stack-server
      HOMERUN2_REDIS_IMAGE_VERSION: 7.4.0-v8
      HOMERUN2_REDIS_SENTINEL_REGISTRY: ghcr.io
      HOMERUN2_REDIS_SENTINEL_REPOSITORY: stuttgart-things/redis-sentinel
      HOMERUN2_REDIS_SENTINEL_VERSION: 7.4.2-debian-12-r9
    substituteFrom:
      - kind: Secret
        name: homerun2-flux-secrets
```

**K8s Pitcher profile ConfigMap** (calling side defines this separately):

```yaml
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: homerun2-k8s-pitcher-profile
  namespace: homerun2-flux
data:
  profile.yaml: |
    apiVersion: homerun2.sthings.io/v1alpha1
    kind: K8sPitcherProfile
    metadata:
      name: movie-scripts
    spec:
      pitcher:
        addr: https://pitcher.movie-scripts2.sthings-vsphere.labul.sva.de/pitch
        insecure: false
      auth:
        tokenFrom:
          secretKeyRef:
            name: homerun2-k8s-pitcher-token
            namespace: homerun2-flux
            key: auth-token
      collectors:
        - kind: Node
          interval: 60s
        - kind: Pod
          namespace: "*"
          interval: 30s
        - kind: Event
          namespace: "*"
          interval: 15s
      informers:
        - group: ""
          version: v1
          resource: pods
          namespace: "*"
          events: [add, update, delete]
        - group: apps
          version: v1
          resource: deployments
          namespace: homerun2-flux
          events: [add, update, delete]
```

**Resulting endpoints:**

| Service | URL |
|---------|-----|
| Omni Pitcher | `https://pitcher.movie-scripts2.sthings-vsphere.labul.sva.de` |
| Core Catcher | `https://catcher.movie-scripts2.sthings-vsphere.labul.sva.de` |
| Light Catcher | `https://light-catcher.movie-scripts2.sthings-vsphere.labul.sva.de` |
| WLED Mock | `https://wled-mock.movie-scripts2.sthings-vsphere.labul.sva.de` |
| Demo Pitcher | `https://demo-pitcher.movie-scripts2.sthings-vsphere.labul.sva.de` |
| K8s Pitcher | *(cluster-internal, watches K8s API and pitches to Omni Pitcher)* |
| Redis Stack | `redis-stack.homerun2-flux.svc.cluster.local:6379` (internal) |

## HOW IT WORKS

Uses the Kustomize Components pattern:

1. **Root kustomization.yaml** composes eleven components (`redis-stack` + `omni-pitcher` + `core-catcher` + `k8s-pitcher` + `scout` + `light-catcher` + `wled-mock` + `demo-pitcher` + `led-catcher` + `git-pitcher` + `config-viewer`); `notification-catcher` is reachable only through `profiles/base`
2. **Outer Flux Kustomization** (consumer) reads `./apps/homerun2` from GitRepository, substitutes variables
3. **Redis Stack component** deploys Redis via HelmRelease into the shared namespace
4. **Omni Pitcher component** creates an OCIRepository + inner Flux Kustomization that reconciles the kustomize base from OCI, patches secrets, overrides image tag, and wires Redis connection
5. **Core Catcher component** same pattern as pitcher — patches secrets, sets `CATCHER_MODE=web`, removes KCL-generated HTTPRoute (replaced by component-level HTTPRoute with custom hostname)
6. **K8s Pitcher component** watches the K8s API via informers/collectors and sends events to omni-pitcher. Mounts CA trust bundle for TLS. Profile ConfigMap is defined on the calling side (cluster-specific config)
7. **Light Catcher component** consumes messages from Redis Streams and triggers WLED light effects based on configurable YAML profiles. Exposes an HTMX dashboard via HTTPRoute
8. **WLED Mock component** provides a mock WLED device with dashboard for development/testing. The light-catcher profile endpoints should point to `homerun2-wled-mock.NAMESPACE.svc.cluster.local` when using the mock
9. **Demo Pitcher component** provides a web UI for manually composing and pitching demo messages directly to Redis Streams. Useful for testing and demos without needing curl or the omni-pitcher API

Adding more homerun2 services is done by adding new component folders under `components/`. New profiles can be created under `profiles/` by composing the desired components.

## COMPLETE EXAMPLE: STHINGS-PLATFORM CLUSTER (BASE PROFILE)

Minimal deployment using the `profiles/base` profile (redis-stack, omni-pitcher, core-catcher, notification-catcher, scout):

**Cluster config** (`clusters/labul/vsphere/sthings-platform/apps/homerun2.yaml`):

```yaml
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: homerun2
  namespace: flux-system
spec:
  interval: 1h
  retryInterval: 1m
  timeout: 5m
  sourceRef:
    kind: GitRepository
    name: flux-apps
  path: ./apps/homerun2/profiles/base
  prune: true
  wait: true
  postBuild:
    substitute:
      HOMERUN2_NAMESPACE: homerun2
      FLUX_SOURCE_API_VERSION: v1
      GATEWAY_NAME: sthings-platform-gateway
      GATEWAY_NAMESPACE: default
      DOMAIN: sthings-platform.sthings-vsphere.labul.sva.de
      HOMERUN2_OMNI_PITCHER_VERSION: v1.6.2
      HOMERUN2_OMNI_PITCHER_HOSTNAME: omni
      HOMERUN2_CORE_CATCHER_VERSION: v0.8.0
      HOMERUN2_CORE_CATCHER_KUSTOMIZE_VERSION: v0.7.1
      HOMERUN2_CORE_CATCHER_HOSTNAME: core
      HOMERUN2_REDIS_VERSION: "17.1.4"
      HOMERUN2_REDIS_SERVICE_TYPE: ClusterIP
      HOMERUN2_REDIS_PERSISTENCE_ENABLED: "true"
      HOMERUN2_REDIS_STORAGE_CLASS: nfs4-csi
      HOMERUN2_REDIS_STORAGE_SIZE: 8Gi
      HOMERUN2_REDIS_IMAGE_REGISTRY: ghcr.io
      HOMERUN2_REDIS_IMAGE_REPOSITORY: stuttgart-things/redis-stack-server
      HOMERUN2_REDIS_IMAGE_VERSION: 7.4.0-v8
      HOMERUN2_REDIS_SENTINEL_REGISTRY: ghcr.io
      HOMERUN2_REDIS_SENTINEL_REPOSITORY: stuttgart-things/redis-sentinel
      HOMERUN2_REDIS_SENTINEL_VERSION: 7.4.2-debian-12-r9
    substituteFrom:
      - kind: Secret
        name: homerun2-secrets
```

**Resulting endpoints:**

| Service | URL |
|---------|-----|
| Omni Pitcher | `https://omni.sthings-platform.sthings-vsphere.labul.sva.de` |
| Core Catcher | `https://core.sthings-platform.sthings-vsphere.labul.sva.de` |
| Redis Stack | `redis-stack.homerun2.svc.cluster.local:6379` (internal) |

## TESTING WITH CURL

Send test events to the omni-pitcher `/pitch` endpoint:

**Minimal event:**

```bash
curl -X POST https://pitcher.<DOMAIN>/pitch \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <AUTH_TOKEN>" \
  -d '{
    "title": "Test Message",
    "message": "This is a test message"
  }'
```

**Full event with all fields:**

```bash
curl -X POST https://pitcher.<DOMAIN>/pitch \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <AUTH_TOKEN>" \
  -d '{
    "title": "Deployment Notification",
    "message": "Service xyz deployed successfully to production",
    "severity": "success",
    "author": "ci-pipeline",
    "system": "demo-system",
    "tags": "deployment,production,success",
    "assigneeaddress": "ops-team@example.com",
    "assigneename": "Ops Team",
    "artifacts": "docker://registry.example.com/xyz:1.0.0",
    "url": "http://example.com/deployment/xyz"
  }'
```

**Example using the movie-scripts cluster:**

```bash
curl -X POST https://pitcher.movie-scripts2.sthings-vsphere.labul.sva.de/pitch \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <AUTH_TOKEN>" \
  -d '{
    "title": "Infrastructure Alert",
    "message": "CPU usage exceeded 90% on node-3",
    "severity": "warning",
    "author": "monitoring",
    "system": "movie-scripts",
    "tags": "infra,cpu,alert"
  }'
```

**Health check:**

```bash
curl https://pitcher.<DOMAIN>/health
```

**Payload fields:**

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `title` | string | yes | - | Short title of the message |
| `message` | string | yes | - | Message content |
| `severity` | string | no | `info` | `info`, `warning`, `error`, `success` |
| `author` | string | no | `unknown` | Creator of the message |
| `system` | string | no | `homerun2-omni-pitcher` | Originating system |
| `tags` | string | no | - | Comma-separated tags |
| `assigneeaddress` | string | no | - | Assignee email/address |
| `assigneename` | string | no | - | Assignee name |
| `artifacts` | string | no | - | Related artifacts (e.g., container image) |
| `url` | string | no | - | Related URL |

**Response:**

```json
{
  "objectId": "550e8400-e29b-41d4-a716-446655440000-demo-system",
  "streamId": "messages",
  "status": "success",
  "message": "Message successfully enqueued"
}
```

## RELATED DOCUMENTATION

- [homerun2-omni-pitcher](https://stuttgart-things.github.io/homerun2-omni-pitcher/) — API gateway docs
- [homerun2-core-catcher](https://stuttgart-things.github.io/homerun2-core-catcher/) — Consumer/dashboard docs
- [homerun2-demo-pitcher](https://stuttgart-things.github.io/homerun2-demo-pitcher/) — Demo pitcher web UI docs
- [homerun2-light-catcher](https://stuttgart-things.github.io/homerun2-light-catcher/) — WLED light effects consumer docs
