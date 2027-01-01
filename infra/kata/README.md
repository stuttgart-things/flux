# kata

[Kata Containers](https://katacontainers.io) from the official chart
`kata-deploy`: a pod with `runtimeClassName: kata` runs in its own QEMU micro-VM
with its own kernel.

Tested 2026-12-27 on a single-node RKE2 v1.35.10 VM, installed through Flux.
Removal through Flux and an upgrade are not tested yet.
[stuttgart-things#5878](https://github.com/stuttgart-things/stuttgart-things/pull/5878)
has the results, `tests/kata` there the manifests and the script. An idle Kata pod
took about 190 MiB and 6 s to start, against 1 s with runc.

## Before you install

- **`/dev/kvm` on the node.** In a VM that means nested virtualization plus CPU
  type `host`. The install job stops before it changes a node without it.
- **containerd 2.2 or newer:** RKE2 from v1.35.9. Kata 4.4.0 needs containerd
  2.3, hence 4.3.1 and the hold in `renovate.json`.
- **Label the nodes first:** `kubectl label node <node> stuttgart-things.com/kata=true`.
  With no labelled node the install fails after two minutes.
- **It restarts the RKE2/k3s service** on every labelled node. On a single-node
  cluster the API is away for a moment.
- **Cilium without kube-proxy** needs `socketLB.hostNamespaceOnly=true`,
  otherwise Kata pods reach no Service and no DNS.

## Consume

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: kata
  namespace: flux-system
spec:
  interval: 1h
  retryInterval: 1m
  timeout: 20m
  prune: true
  wait: true
  sourceRef:
    kind: GitRepository
    name: flux-infra
  path: ./infra/kata
  postBuild:
    substitute:
      KATA_K8S_DISTRIBUTION: rke2
```

| Variable | Default | |
|---|---|---|
| `KATA_VERSION` | `4.3.1` | chart version = Kata version |
| `KATA_K8S_DISTRIBUTION` | `rke2` | or `k3s`; decides where the containerd config goes and which service restarts |
| `KATA_RECONCILE` | `false` | `true` also installs Kata on nodes labelled later |

Not threaded: the namespace (`kata-system`), the node label and the shims, see
`values.yaml`. There is no `infra-platform` component yet.

## Nodes added later

The install job runs only on a Helm install or upgrade. A node labelled later
gets nothing until the next upgrade. With `KATA_RECONCILE: "true"` a CronJob
looks every 15 minutes and installs Kata on such nodes. It skips nodes that have
it and removes nothing. Not tested on a cluster yet.

## Check

The RuntimeClass is no proof: the chart creates it before the install job runs.
The job sets this label on a node once Kata works there:

```bash
kubectl get nodes -L katacontainers.io/kata-runtime    # true
kubectl -n kata-system get jobs,pods
```

## Remove

Removing the Kustomization uninstalls the release, and a hook job takes Kata off
the nodes. The namespace stays on purpose (`namespace.yaml` says why); delete it
by hand afterwards.
