+++
title = 'Persistent Volumes'
date = 2026-12-02T09:00:00+01:00
draft = false
type="docs"
+++

Skate tracks volumes as `PersistentVolumeClaim` (PVC) resources. Apply one like any other
manifest:

```shell
cat <<EOF | skate apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
  namespace: my-app
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi   # informational, not enforced
EOF
```

## Mounting a PVC

A pod mounts it with `persistentVolumeClaim`:

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: my-app
spec:
  ...
  template:
    spec:
      containers:
      - name: postgres
        ...
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: db-data
```

A `claimName` with no PVC in the applied files or the cluster gets an *implicit* PVC of the
same name in the pod's namespace, so manifests written before PVCs keep working.

## Storage classes

The built-in class `skate-local` is the default. A PVC without `storageClassName` uses the
StorageClass annotated `storageclass.kubernetes.io/is-default-class: "true"` if there is
one, and `skate-local` otherwise.

StorageClasses are cluster-wide, so applying one takes the admin path and asks for the
[sudo password](../../security/#the-sudo-password). Every class currently places volumes
like `skate-local`. A PVC's class can't change after it's created.

## Placement

A `skate-local` volume lives on one node, its *home node*. The first pod that mounts the
PVC is scheduled normally, and the node it lands on becomes the home node. Every later pod
that mounts the PVC, including a pod recreated after an edit and every replica of a
Deployment, is created on the home node only.

{{< callout type="warning" >}}
If the home node is cordoned, unreachable or gone, the pod isn't created anywhere. A pod
that's already running is left alone, and `skate apply` fails naming the PVC and the node.
{{< /callout >}}

## Ownership

Pods normally get a fresh host UID range each time they start (see
[workload isolation](../../security/#workload-isolation)). That would leave a restarted pod
unable to write the files it wrote before, so a pod that mounts a PVC gets a fixed one.

Each PVC gets its own 1024-ID UID/GID block, chosen once, from a region of `/etc/subuid` and
`/etc/subgid` that Skate reserves on every node as `skate-pinned:<base>:<size>`. The region
is the same on every node; `skate create node` or `skate upgrade node` picks it the first
time, above every node's existing entries, and records it as `pinned_id_region` in the
cluster config. Node setup fails, naming the entry, if an existing entry overlaps it.

A pod that mounts a PVC runs with
`--userns=auto:uidmapping=0:<base>:1024,gidmapping=0:<base>:1024`, so it always gets the
same host IDs and can keep writing the files earlier pods wrote. Pods granted host identity
keep `--userns=host`, and pods without PVCs keep plain `--userns=auto`.

A pod runs in one UID block, so the PVCs one pod mounts share it: a new PVC mounted
alongside PVCs that already have a block takes their block. A pod that mounts existing PVCs
with different blocks is refused, naming them.

Each node checks that a pod's `skate.io/uid-base` label is a block inside its
`skate-pinned` region before playing it, so a manifest sent to a node directly can't map
container root onto another host account.

## Volumes

Each PVC is backed by its own podman volume, `skate-<namespace>_<claim>`, so the same claim
name in two namespaces never shares data. Each Deployment replica gets its own,
`skate-<namespace>_<claim>_<replica>`. Volumes carry the labels `skate.io/namespace`,
`skate.io/claim` and `skate.io/uid-base`. A pod can only mount volumes in its own namespace.

{{< callout type="info" >}}
Claims in DaemonSets and CronJobs aren't PVCs yet: they still mount a plain podman volume
named after the `claimName`, with plain `--userns=auto`.
{{< /callout >}}

## Commands

```shell
skate get pvc [-n <namespace>] [<name>]       # class, home node, UID base, size, implicit
skate describe pvc -n <namespace> <name>      # the same, and the pods that mount it
skate delete pvc -n <namespace> <name>
```

Deleting a pod or a Deployment, or scaling a Deployment down, never deletes volumes;
scaling back up reuses the replicas' volumes.

`skate delete pvc` removes the PVC's record on every node and its volumes on its home node.
It's refused while a pod mounts the PVC, naming the pod, and while the home node is
unreachable. Deleting a namespace deletes its PVCs and their volumes.

## Upgrading from v1.0.x

Volume data from v1.0 isn't carried over to PVC-backed volumes automatically. See
[UPGRADING.md](https://github.com/skateco/skate/blob/main/UPGRADING.md#v10x-to-persistent-volumes)
for how to restore a volume by hand.
