# NFS CSI Driver

NFS CSI driver with automatic StorageClass provisioning.

## Deployment

```yaml
---
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: flux-apps
  namespace: flux-system
spec:
  interval: 1m0s
  ref:
    tag: v1.0.0
  url: https://github.com/stuttgart-things/flux.git
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: nfs-csi
  namespace: flux-system
spec:
  interval: 1h
  retryInterval: 1m
  timeout: 5m
  sourceRef:
    kind: GitRepository
    name: flux-apps
  path: ./infra/nfs-csi
  prune: true
  wait: true
  postBuild:
    substitute:
      NFS_CSI_NAMESPACE: kube-system
      NFS_CSI_VERSION: v4.13.1
      NFS_CSI_ENABLE_CRDS: "false"
      NFS_CSI_ENABLE_SNAPSHOTTER: "true"
      NFS_SERVER_FQDN: "10.31.101.26"
      NFS_SHARE_PATH: /data/col1/sthings
      CLUSTER_NAME: my-cluster
```

## Variables

| Variable | Default | Description |
|---|---|---|
| `NFS_CSI_NAMESPACE` | `kube-system` | Target namespace |
| `NFS_CSI_VERSION` | `v4.13.1` | Helm chart version |
| `NFS_CSI_ENABLE_SNAPSHOTTER` | `true` | Enable volume snapshotter |
| `NFS_CSI_ENABLE_CRDS` | `false` | Install snapshot CRDs |
| `NFS_SERVER_FQDN` | *(required)* | NFS server hostname or IP |
| `NFS_SHARE_PATH` | *(required)* | NFS export path |
| `CLUSTER_NAME` | `DOWNSTREAM` | Cluster name (used in share subdirectory) |

## Snapshot class

| Path | What it adds |
|---|---|
| `infra/nfs-csi/snapshot-class` | VolumeSnapshotClass `csi-nfs-snapclass` (driver `nfs.csi.k8s.io`, annotated `k10.kasten.io/is-snapshot-class: "true"`) for CSI snapshots, e.g. Kasten K10 |

A **separate Kustomization** with `dependsOn` on the nfs-csi one -- not a component:

```yaml
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: nfs-csi
  namespace: flux-system
spec:
  path: ./infra/nfs-csi
  postBuild:
    substitute:
      NFS_CSI_ENABLE_CRDS: "true"   # only if the cluster has no snapshot CRDs yet
      # ...
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: nfs-csi-snapshot-class
  namespace: flux-system
spec:
  dependsOn:
    - name: nfs-csi
  path: ./infra/nfs-csi/snapshot-class
  # postBuild is required even with defaults only: without it Flux does not
  # substitute and ${NFS_CSI_SNAPSHOT_CLASS_NAME:-...} stays literal.
  postBuild:
    substitute:
      NFS_CSI_SNAPSHOT_CLASS_NAME: csi-nfs-snapclass
  # sourceRef, interval, prune, wait as usual
```

| Variable | Default | Description |
|---|---|---|
| `NFS_CSI_SNAPSHOT_CLASS_NAME` | `csi-nfs-snapclass` | Name of the VolumeSnapshotClass |
| `NFS_CSI_SNAPSHOT_DELETION_POLICY` | `Delete` | `Delete` removes the snapshot archive on the share, `Retain` keeps it |

Why its own path: the chart ships the snapshot CRDs in `templates/`, so they exist only after the
nfs-csi HelmRelease. A VolumeSnapshotClass in the same Kustomization fails the dry-run on a fresh
cluster, the chart's `volumeSnapshotClass.create` fails Helm's kind mapping, and the
`sthings-cluster` helper renders only `.spec` (a VolumeSnapshotClass has `driver` and
`deletionPolicy` at the top level -- v1.266.0's component failed on exactly that). An NFS
snapshot is a `.tar.gz` of the volume's directory on the same share.

Check: `kubectl get volumesnapshotclass`

## Testing

After deployment, verify the StorageClasses:

```bash
kubectl get sc | grep nfs
# Expected: nfs3-csi and nfs4-csi
```

Create a test PVC:

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-nfs-pvc
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: nfs4-csi
  resources:
    requests:
      storage: 1Gi
EOF

kubectl get pvc test-nfs-pvc
# STATUS should be: Bound
```

## Notes

- Uses HelmRepository from `https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts`
- Includes `post-release.yaml` that creates `nfs3-csi` and `nfs4-csi` StorageClasses via the `sthings-cluster` helper chart
- The `nfs-csi-configuration` HelmRelease depends on `nfs-csi`
