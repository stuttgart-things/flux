# stuttgart-things/flux/machinery

Flux app for machinery — gRPC + HTMX service for watching Crossplane-managed Kubernetes custom resources. Deploys via OCI kustomize base (built from KCL manifests) with Gateway API HTTPRoute.

## Kustomization Example

```bash
kubectl apply -f - <<EOF
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: machinery
  namespace: flux-system
spec:
  interval: 1h
  retryInterval: 1m
  timeout: 5m
  sourceRef:
    kind: GitRepository
    name: stuttgart-things-flux
  path: ./cicd/machinery
  prune: true
  wait: true
  postBuild:
    substitute:
      MACHINERY_NAMESPACE: machinery
      MACHINERY_VERSION: v1.14.0
      MACHINERY_HOSTNAME: machinery
      # NOTE: this path no longer carries the HTTPRoute -- it lives in
      # ./cicd/machinery/httproute and needs a SECOND Kustomization that
      # dependsOn this one. Cilium resolves an HTTPRoute's backendRefs once,
      # and machinery's Service is created by the nested Kustomization inside
      # this path, so a route applied together with it answers 500 forever.
      # The cicd-platform bundle's machinery component does both for you.
      GATEWAY_NAME: movie-scripts2-gateway
      GATEWAY_NAMESPACE: default
      DOMAIN: movie-scripts2.sthings-vsphere.labul.sva.de
EOF
```

## Substitution Variables

| Variable | Default | Description |
|---|---|---|
| `MACHINERY_NAMESPACE` | `machinery` | Target namespace |
| `MACHINERY_VERSION` | `v1.14.0` | Image + kustomize OCI tag — **keep the `v`** |
| `MACHINERY_HOSTNAME` | `machinery` | HTTPRoute hostname prefix |
| `MACHINERY_GRPC_HOSTNAME` | `machinery-grpc` | GRPCRoute hostname prefix (`./grpcroute` only) |
| `GATEWAY_NAME` | *(required)* | Gateway API gateway name |
| `GATEWAY_NAMESPACE` | `default` | Gateway namespace |
| `DOMAIN` | *(required)* | Domain suffix for HTTPRoute hostname |
| `MACHINERY_BASE_PATH` | `/` (no prefix) | Dashboard URL prefix behind sthings-portal, e.g. `/machinery` (v1.16.0+). `/` is no prefix; the env entry is always set |
| `MACHINERY_ROUTE` | `all` | Bundle components only: what the own hostname serves, `all` or `api` (`./httproute/components/route-*`) |

Both `ghcr.io/stuttgart-things/machinery` and `ghcr.io/stuttgart-things/machinery-kustomize` publish `v`-prefixed tags, so one variable serves both — but only in that form. A bare `1.13.4` leaves the `OCIRepository` unresolvable, and the resulting error does not mention the version, so the app simply never deploys.

## What the dashboard watches

The kinds and fields come from `config.json` in the `machinery-watch-config` ConfigMap ([`watch-config.yaml`](watch-config.yaml)), mounted at `/etc/machinery` and pointed to by `MACHINERY_CONFIG`. machinery reads it once, at start. The Deployment carries `reloader.stakater.com/auto: "true"`, so where the infra component `reloader` runs, a change rolls the pod; elsewhere, restart it by hand (`kubectl -n machinery rollout restart deploy/machinery`). It ships this fleet's XRs:

| kind | shown |
|---|---|
| `ClusterStack` | `status.stage` — the one field to look at when a build is stuck — plus endpoint, domain and IP; `Stage`, `StatusReady` (`status.ready`) and `ArgoRegister` (`spec.rancher.argocd.register`) also as info fields, so a gRPC client gets them as keys instead of parsing `connection_details`; `UID`, `DeletionTimestamp` and `ResourceRefs` (`spec.crossplane.resourceRefs`) for cluster-build-watch's discovery and teardown watch (stuttgart-things#3831) |
| `Kustomization` | Flux: last applied and attempted revision, path — whether an order in git has reached the cluster yet |
| `Application` | Argo CD: project, sync and health status, last operation phase, revision(s), destination name/server — for the Argo checkpoint of cluster-build-watch (`Project` is the per-cluster AppProject; generated Applications carry no cluster label). Not served on clusters without Argo CD, which machinery tolerates (re-probed every 30 s) |
| `Platform` | `readyComponents` / `componentCount`, so `3 / 4` is visible without opening the YAML |
| `XIPReservation` | reservation status, FQDN, addresses |
| `VaultK8sAuth` | Vault address and cluster (its status is empty today, so Ready comes from conditions) |
| `NativeProxmoxVM` | IP, VMID, whether it started, and whether its AnsibleRun succeeded |
| `NativeVsphereVM` | IP, MOID, power state, and whether its AnsibleRun succeeded |
| `AnsibleRun` | reason and result, plus the PipelineRun name — which is what you need to find the logs |
| `XVirtualMachine` | A VM order on machinery-hv ([harvester#982](https://github.com/stuttgart-things/harvester/issues/982)): IP, VM and Ansible ready, size, OS. Composes a `HarvesterVM` |
| `RancherCluster`, `HarvesterVM`, `Cni`, `ClusterAccess`, `VaultSecretSet`, `AppSecretProfile` | The Harvester lab's XRs ([harvester#927](https://github.com/stuttgart-things/harvester/issues/927)): a ClusterStack's parts (Rancher cluster, CNI with version and Gateway API, the cluster access with endpoint, version and node count, the Vault secret sets) and Harvester VMs (IP, VM and Ansible ready, size). Paths checked on machinery-hv and crossplane-mgmt; clusters without these XRDs report them as unserved. RBAC: `vault.` and `secrets.stuttgart-things.com` in `rbac.yaml` |
| `ManagedNamespace` | The namespace it created and whether it is ready: what machinery-order-service follows a namespace order (templates `xr-namespace-*`) to Ready with ([harvester#927](https://github.com/stuttgart-things/harvester/issues/927)). RBAC: `resources.stuttgart-things.com` is in `rbac.yaml` already |
| `PostgresDB` | A database order ([crossplane-configurations#604](https://github.com/stuttgart-things/crossplane-configurations/issues/604)): database, host, where the app Secret and the Vault entry are (never the password), backup retention. The order's usage text reads these fields. RBAC: `database.stuttgart-things.com` in `rbac.yaml` |
| `LLMKey` | An order for a key of the LLM gateway: type, owner, models, budget, where the key is in Vault (never the key) and its name in LiteLLM. The order's usage text reads these fields. RBAC: `llm.stuttgart-things.com` in `rbac.yaml` |
| `MicroVM` | A micro-VM order ([crossplane-configurations#616](https://github.com/stuttgart-things/crossplane-configurations/issues/616)): the address of its VS Code, size, target cluster, additional open hosts and owner. The order's usage text reads `URL` and `Message`. RBAC: `resources.stuttgart-things.com` is in `rbac.yaml` already |
| `KataNode` | One more node for micro-VMs ([crossplane-configurations#637](https://github.com/stuttgart-things/crossplane-configurations/pull/637)): cluster, IP, VMID, and what it is doing or what failed. Needs kata-node v0.1.0 on the cluster |
| `Configuration`, `Provider`, `Function` | Crossplane packages: package reference and current revision. For machinery-order-service's cluster health check ([#31](https://github.com/stuttgart-things/machinery-order-service/issues/31)), which reads their `Healthy` condition: one `Healthy=False` makes the management cluster not ready for new orders. Ready when `Installed` and `Healthy` are True (`readyConditions`, machinery#119; before that the dashboard showed every package as not ready) |
| `CompositeResourceDefinition`, `EnvironmentConfig` | XRDs: group, kind, versions and owning ConfigurationRevision; EnvironmentConfigs by name and with their `Labels` (sorted `k=v`, machinery#117), so an order whose `environmentConfig` label value no EnvironmentConfig has is refused too. For machinery-order-service's capabilities ([#32](https://github.com/stuttgart-things/machinery-order-service/issues/32)): an order for an XR kind the cluster does not offer is refused before its pull request. XRDs are Ready when `Established`, EnvironmentConfigs (no status) count as ready (machinery#119) |

The two VM kinds are separate entries rather than one, because their `status.share` blocks genuinely differ: proxmox reports `vmId` and `started`, vsphere `moid` and `powerState`. Merged, one column would always be blank.

The file is deliberately **not** a substitution variable: it is one document, identical on every cluster here, and threading ~60 lines of JSON through `postBuild.substitute` would mean escaping it across newlines for nothing. To watch something else, patch the ConfigMap.

It is also deliberately **not** called `machinery-config`. That name belongs to the Kustomize base, which feeds it to the container through `envFrom` — a `config.json` key there would additionally be offered as an environment variable, and `config.json` is not a valid environment variable name.

Field paths are verified against a live cluster rather than read off the XRD schemas. For the VM kinds that is not a formality: both XRDs declare `status.share` as an open object with **no** declared properties, so the schema says nothing about what is in it. Note that the renderer does not support array indexing (`spec.parentRefs[0].name`); point at the parent path and let it flatten.

## RBAC lives beside the watch set

The kinds machinery displays are configured in [`watch-config.yaml`](watch-config.yaml);
the permission to read them is in [`rbac.yaml`](rbac.yaml), deliberately in the
same directory.

It used to be in the kustomize base over in `stuttgart-things/machinery`. That
is a different repository, so #193 — which retargeted the watch set at this
fleet's XRs — changed what machinery looks at without changing what it may
read, and the two disagreed in silence.

The failure is easy to misread. The Deployment reports 1/1, the HTTPRoute
attaches, HTTPS answers in milliseconds — and every request is a 500, because
each informer is stuck on

```
clusterstacks.config.stuttgart-things.com is forbidden:
User "system:serviceaccount:machinery:machinery" cannot list resource
"clusterstacks" in API group "config.stuttgart-things.com" at the cluster scope
```

The grant is read-only (`get`, `list`, `watch`) and cluster-scoped, because the
XRs are. It covers both groups this fleet uses, `config.stuttgart-things.com`
and `resources.stuttgart-things.com`, plus `kustomizations` in
`kustomize.toolkit.fluxcd.io` and `applications` in `argoproj.io`.

**Adding a kind to `watch-config.yaml` means adding its group here, in the same
commit.** That is the point of the two files being neighbours.

## Endpoints

| Endpoint | Description |
|---|---|
| `https://<hostname>.<domain>/` | HTMX dashboard (under `MACHINERY_BASE_PATH` when set; not on this host with `MACHINERY_ROUTE: api`) |
| `https://<hostname>.<domain>/api/v1/resources` | JSON API (Backstage's claim picker), always at the root |
| `https://<hostname>.<domain>/health` | Health, always at the root |
| `machinery.<namespace>.svc:50051` | gRPC API, in-cluster, plaintext |
| `<grpc-hostname>.<domain>:443` | gRPC API through the Gateway, TLS — only with the `machinery-grpcroute` component |

## Behind sthings-portal

The dashboard has no login of its own. Behind
[sthings-portal](../../apps/sthings-portal/README.md) (machinery-portal,
stuttgart-things/stuttgart-things#4262) the portal forwards `/<key>/...`
unchanged, so machinery serves its dashboard under that prefix:
`MACHINERY_BASE_PATH: /machinery` with the portal entry
`machinery|Machinery=http://machinery.machinery.svc.cluster.local:8080`.
machinery v1.16.0+ (stuttgart-things/machinery#111); older releases ignore it.

- `BASE_PATH` is a container env entry, so changing it rolls the pod.
- **The env entry is always there**, `BASE_PATH=/` by default. machinery
  trims the trailing slash and reads `/` as no prefix, so an unset cluster
  behaves as before -- but its Deployment gained the entry and rolled once
  when this came in (stuttgart-things/flux#945). The value must start with
  `/` (machinery refuses to start otherwise).
- `/health` and `GET /api/v1/resources` stay at the root under any prefix
  (machinery `web.go`, `handler()`): the portal's health poll and Backstage
  are unchanged. With the portal's `X-Forwarded-Prefix` the dashboard shows a
  compact header.

### The own hostname: `MACHINERY_ROUTE`

The bundle components (`machinery`, `machinery-auth`, `machinery-argocd`)
pick one of [`./httproute/components/route-*`](httproute/components) for the
HTTPRoute on `machinery.<domain>`:

| `MACHINERY_ROUTE` | the own hostname serves |
|---|---|
| `all` (default) | everything: dashboard, JSON API, health |
| `api` | `/api/...` and `/health` -- the dashboard only through sthings-portal |

Anything else answers 404 from the Gateway. With `api`, set
`MACHINERY_BASE_PATH` and the portal entry too, or the dashboard is nowhere.
There is no `health`-only option on purpose: Backstage's MachineryClaimPicker
reads `https://machinery.<domain>/api/v1/resources` (`BACKSTAGE_MACHINERY_URL`)
from other clusters, so the API stays on this host. The GRPCRoute
(`machinery-grpcroute`, its own hostname) is not affected by either variable.

```yaml
# cluster's cicd/platform.yaml, postBuild.substitute
MACHINERY_BASE_PATH: /machinery     # = the portal key
MACHINERY_ROUTE: api                # own host: /api + /health only
```

## gRPC from another cluster

The `machinery-grpcroute` component of the cicd-platform bundle adds a
`GRPCRoute` (`./grpcroute`) on the Gateway's `https` listener, with its own
hostname: an HTTPRoute and a GRPCRoute on the same hostname conflict under the
Gateway API rules. It is opt-in because it exposes the API beyond the cluster
— **without authentication** unless the cluster selects `machinery-auth` or
`machinery-auth-sops` (next section). Everything it serves is read-only status.

## gRPC auth (opt-in per cluster)

machinery (v1.14.0) can require `authorization: Bearer <token>` on every
ResourceService call (`auth.enabled` in `config.json`). A cluster switches it
on by selecting the cicd component **`machinery-auth` instead of `machinery`**
(or `machinery-auth-sops`, below) — an alternative with the same two Kustomizations under the same names, plus:

| piece | where |
|---|---|
| `"auth": {"enabled": true, "tokenFile": "/var/run/machinery-auth/token"}` in `config.json` | `MACHINERY_AUTH_CONFIG`, substituted into [`watch-config.yaml`](watch-config.yaml); empty everywhere else, so plain `machinery` renders byte-identical |
| ExternalSecret `machinery-auth-token` (`<mount>/machinery-grpc` → `token`) | [`auth/external-secret.yaml`](auth/external-secret.yaml) |
| Secret mounted at `/var/run/machinery-auth` (required volume) | patch in [`auth-mount/kustomization.yaml`](auth-mount/kustomization.yaml), shared by both token sources |

Cluster variables: `MACHINERY_AUTH_ESO_STORE` (required — the ClusterSecretStore,
e.g. `vault-machinery`), `MACHINERY_AUTH_ESO_STORE_KIND`,
`MACHINERY_AUTH_TOKEN_PATH` (`machinery-grpc`), `MACHINERY_AUTH_TOKEN_PROPERTY`
(`token`), `MACHINERY_AUTH_ESO_REFRESH_INTERVAL`.

### SOPS instead of ESO: `machinery-auth-sops`

A Flux cluster that keeps its Secrets SOPS-encrypted in its own repo selects
**`machinery-auth-sops`** instead. Same Kustomizations, same config member and
mount; the ExternalSecret is replaced by a plain Secret `machinery-auth-token`
([`auth-sops/secret.yaml`](auth-sops/secret.yaml)) whose `token` is
substituted from `MACHINERY_AUTH_TOKEN` in a substituteFrom Secret in
`flux-system` — `machinery-auth-sops-secrets` unless
`MACHINERY_AUTH_SOPS_SECRET` names another. No default: a missing Secret fails
the `machinery` Kustomization before anything is applied.

```yaml
# cluster repo, SOPS-encrypted, applied by flux-system
apiVersion: v1
kind: Secret
metadata:
  name: machinery-auth-sops-secrets
  namespace: flux-system
stringData:
  MACHINERY_AUTH_TOKEN: <openssl rand -hex 32>  # pragma: allowlist secret
```

The value has to stay a YAML string after substitution (`openssl rand -hex 32`
is). Every client sends the same value.

What auth covers: **every** ResourceService RPC on `:50051` — through the
GRPCRoute *and* in-cluster plaintext. Not covered: `/grpc.health.v1.Health/*`
(the kubelet's gRPC probes keep working) and the HTMX dashboard, which calls
the server in-process.

**Clients first.** machinery without auth installs no interceptor, so a client
that already sends a token is unaffected; machinery with auth rejects every
client that does not. So: give every client the token, then switch the server.
`cluster-build-watch` gets it with `CLUSTER_BUILD_WATCH_MACHINERY_AUTH: on`
(it reads the same Vault entry, `machinery-grpc` / `token`). `machinery-client`
and grpcurl take it as `--token` / `-H 'authorization: Bearer …'`.

The token is read once, at start: a rotated value needs a new pod
(`kubectl -n machinery rollout restart deploy/machinery`). Without the Secret,
the new pod waits in ContainerCreating, the old one keeps serving, and the
`machinery` Kustomization reports the ExternalSecret not Ready (with
`machinery-auth-sops`: fails on the missing substituteFrom Secret).

### Testing it

There is nothing to see in a **browser**: the route only matches
`resourceservice.ResourceService` calls over HTTP/2, so a page request
matches no rule. The dashboard stays on the HTTPRoute hostname.

machinery registers **no gRPC reflection**, so `grpcurl list` fails; hand it
the proto. Take the proto from the release the cluster runs -- with an older
one, grpcurl drops the fields it does not know (`conditions`, `generation`,
...) **without any warning**, and the response simply looks shorter.

```bash
# in a checkout of stuttgart-things/machinery at the deployed tag
H=machinery-grpc.machinery.4sthings.tiab.ssc.sva.de:443
P="-import-path resourceservice -proto resource_service.proto"

grpcurl $P -d '{"kind":"ClusterStack"}' $H resourceservice.ResourceService/GetResources
grpcurl $P -d '{"kind":"ClusterStack","name":"app-dev","namespace":"default"}' \
  $H resourceservice.ResourceService/GetResourceDetail
grpcurl $P -d '{"kind":"Kustomization","name":"machinery-xrs","namespace":"flux-system"}' \
  $H resourceservice.ResourceService/GetResourceDetail
grpcurl $P -d '{"kind":"ClusterStack"}' $H resourceservice.ResourceService/WatchResources
```

Or with `machinery-client` from the machinery release -- it defaults to
plaintext, so switch TLS on:

```bash
export MACHINERY_SERVER=machinery-grpc.machinery.4sthings.tiab.ssc.sva.de:443
export MACHINERY_INSECURE=false
machinery-client list  --kind=ClusterStack
machinery-client get   --kind=ClusterStack --name=app-dev --namespace=default
machinery-client watch --kind=ClusterStack
```

What a working route answers with, and what each failure means:

| Call | Expected |
|---|---|
| `GetResourceDetail` on an existing object | JSON with `ready`, `infoFields`, `conditions`, `generation`, `creationTimestamp` |
| an unknown name | `NotFound` |
| a kind not in `watch-config.yaml` | `InvalidArgument` (lists the valid kinds) |
| a configured kind whose CRD the cluster lacks | `Unavailable` |
| the same call with `-plaintext` on `:80` | `Unimplemented` -- the route is bound to `https` only, by design |
| `grpc.health.v1.Health/Check` through the Gateway | not routed (the rule matches `ResourceService` only); use `GetResources` as the reachability probe |

The certificate is the Gateway's wildcard certificate (`wildcard-machinery-tls`
on the machinery cluster). If the client does not trust the issuing CA, pass
`-cacert <ca.pem>` (grpcurl) or `--ca-cert` (machinery-client); `-insecure` /
`--tls-skip-verify` only for a quick look. The issuer is the lab CA
(`tiab.labda.sva.de`), so a container image does **not** trust it out of the
box -- mount the CA into the client.

### The Gateway must negotiate HTTP/2 (ALPN)

gRPC clients on grpc-go >= 1.67 (machinery-client, any current Go worker)
abort the TLS handshake when the listener negotiates no ALPN:

```
credentials: cannot check peer: missing selected ALPN property
```

That is a **Cilium install** setting, not a Gateway API or Flux one:
`gatewayAPI.enableAlpn` (and `enableAppProtocol`). Clusters built with
`sthings.rke` get it from stuttgart-things/deploy-configure-rke `2026.10.01`
on; `machinery` has it since 2026-10-01 (Cilium helm revision 4). Check a
listener:

```bash
echo | openssl s_client -connect machinery-grpc.<domain>:443 \
  -servername machinery-grpc.<domain> -alpn h2 2>/dev/null | grep -i alpn
# ALPN protocol: h2      <- ok
# No ALPN negotiated     <- current gRPC clients fail
```

**A green grpcurl proves nothing here**: grpcurl builds on older grpc-go
(e.g. 1.61) do not enforce ALPN and connect anyway. Test with
`machinery-client`, or check ALPN with openssl as above.
`GRPC_ENFORCE_ALPN_ENABLED=false` in the client is the escape hatch, not a
fix -- grpc-go will drop it.

## Note: PipelineRuns re-appearing daily

Machinery only **watches** Crossplane XRs (`AnsibleRun`, `VMProvision`, …) and surfaces their status — it does not create PipelineRuns itself. PipelineRuns shown in its dashboard are rendered by the `stage-time` compositions via Crossplane's `provider-kubernetes` `Object`s (`managementPolicies: ["*"]`).

If runs in the CI namespace appear to re-trigger every morning, the cause is the cluster-wide Tekton operator pruner deleting them, followed by Crossplane recreating them on the next reconcile. The fix lives in `cicd/tekton` — see that app's README section *Caveat: Pruner + Crossplane-managed PipelineRuns* and the opt-in `components/ci-namespace` component that annotates the namespace with `operator.tekton.dev/prune.skip=true`.
