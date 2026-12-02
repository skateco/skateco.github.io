+++
title = 'Persistent Volumes'
date = 2026-12-02T09:00:00+01:00
draft = false
type="docs"
+++

{{< callout type="info" >}}
PersistentVolumeClaims, including movable volumes, need skate v1.5.0 or newer on the CLI
and on every node. After upgrading the CLI, run `skate upgrade node` for each node.
{{< /callout >}}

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
[sudo password](../../security/#the-sudo-password). A PVC's class can't change after it's
created.

The built-in class `skate-movable` lets a pod's volumes follow it to another node (see
[Moving volumes](#moving-volumes)). A StorageClass with `provisioner: skate-movable` tunes
it:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: rebalancing
provisioner: skate-movable
parameters:
  moveMargin: "120"     # points another node must win by; default 200
  compression: zstd     # zstd (default) or none
  allowMove: "true"     # "false" places volumes exactly like skate-local
```

Every other class places volumes like `skate-local`. To use one, set `storageClassName` on
the PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
  namespace: my-app
spec:
  storageClassName: skate-movable
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi   # also used to estimate how long a move takes
```

## Placement

A `skate-local` volume lives on one node, its *home node*. The first pod that mounts the
PVC is scheduled normally, and the node it lands on becomes the home node. Every later pod
that mounts the PVC, including a pod recreated after an edit and every replica of a
Deployment, is created on the home node only.

{{< callout type="warning" >}}
For `skate-local` volumes, if the home node is cordoned, unreachable or gone, the pod isn't
created anywhere. A pod that's already running is left alone, and `skate apply` fails
naming the PVC and the node. `skate-movable` volumes can move off a cordoned home node, but
not off one that's unreachable or gone: a move needs the home node to send the data.
{{< /callout >}}

## Moving volumes

A pod whose PVCs are all `skate-movable` is placed by score whenever it's created or
recreated: an edit, a crash, `skate cluster reschedule`, a cordon, a `nodeSelector` change,
or a node added with `skate create node`.

Every node that can take the pod is scored as usual, plus a `VolumeLocality` score: 100 for
the home node, and for any other node 100 minus one point per 6 seconds the volumes would
take to move there. That time is the PVCs' requested sizes over the rate of the last move
between the two nodes; before a move has been measured, it uses the slower of the two
nodes' probed rates, or a cautious 2 MiB/s.

The pod moves only if the best node beats the home node by more than the class's
`moveMargin`. The other scores rank nodes by pod count and free resources, so one extra pod
can swing them by up to 200 points. The default margin of 200 therefore means a pod moves
only when its home node can't take it (cordoned, unhealthy, or excluded by the pod's
`nodeSelector`). Lower the margin to let pods rebalance.

### What a move does

1. Stops the pod on the home node, so nothing writes to the volume.
2. Streams each volume, compressed, directly from the home node to the target over SSH.
   The data never passes through the machine running `skate`.
3. Imports it into a new volume on the target, owned by the same UID block.
4. Starts the pod on the target.
5. Makes the target the PVC's home node, and marks the old node's copy *stale*.

{{< callout type="warning" >}}
The pod is down for the whole transfer, so moving a large volume over a slow link takes a
while. Preview moves first: `skate apply --dry-run` and `skate cluster reschedule --dry-run`
list each planned move with the volume size and estimated time, and change nothing.
{{< /callout >}}

Moves run one at a time, after everything else in the apply. A failed move doesn't stop the
others: the pod starts on its home node again and the PVC keeps its home node. A transfer
that breaks off leaves no volume on the target; a copy that arrived but whose pod then
failed to start stays there unused, and the next move to that node replaces it. Running the
command again retries only the moves that didn't complete.

A pod's volumes can't move while another pod mounts the same PVC (eg the other replicas of
a Deployment). The pod then stays on its home node, or fails if the home node can't take
it.

### Transfer rates

`skate create node` probes how fast the new node sends to another node (32 MiB of random
data, over the same path a move takes), and `skate upgrade node` probes again if the node's
rate is over a week old. To probe on demand, eg after rewiring the network:

```shell
skate cluster probe-transfer [--node NAME]
```

Each node gets one rate, measured against the fastest other node so far and saved in the
cluster config. A move between two nodes is estimated at the slower of their rates, since a
node's own link (Wi-Fi, a USB dongle) is usually the bottleneck. A failed probe only prints
a warning. The probe also checks early that the nodes can reach each other.

### Node-to-node access

Nodes must reach each other over SSH on their `peer_host` and `peer_port`. If the home node
can't reach the target, the move fails up front and the pod stays where it is.

`peer_port` defaults to the node's `port` (or 22). Set it with `skate create node
--peer-port` when `skate` reaches a node on a different port than the other nodes do, eg
through NAT, port forwarding or a bastion.

The home node signs in to the target as the deploy user with the cluster's deploy key,
without the key ever leaving your machine. See
[Security](../../security/#volume-moves) for how.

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
skate delete stale-copy -n <namespace> <name> --node <node>
```

`skate get pvc` and `skate describe pvc` list a PVC's stale copies, the volumes a move left
on its old node, with their node and age. They're kept until you remove them with
`skate delete stale-copy`, which deletes the volumes from that node only.

Deleting a pod or a Deployment, or scaling a Deployment down, never deletes volumes;
scaling back up reuses the replicas' volumes.

`skate delete pvc` removes the PVC's record on every node, and its volumes on its home node
and on every node with a stale copy. It's refused while a pod mounts the PVC, naming the
pod, and while the home node or a node with a stale copy is unreachable. Deleting a
namespace deletes its PVCs and their volumes.

## Upgrading from v1.0.x

Volume data from v1.0 isn't carried over to PVC-backed volumes automatically. See
[UPGRADING.md](https://github.com/skateco/skate/blob/main/UPGRADING.md#v10x-to-persistent-volumes)
for how to restore a volume by hand.
