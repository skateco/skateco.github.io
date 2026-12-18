+++
title = 'Persistent Volumes'
date = 2026-12-02T09:00:00+01:00
draft = false
type="docs"
weight = 6
+++

Skate tracks volumes as `PersistentVolumeClaim` (PVC) resources.

## Creating a PVC

```shell
cat <<EOF | skate apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
  namespace: my-app
spec:
  storageClassName: skate-local   # optional, see Storage classes
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi   # not enforced; used to estimate move times
EOF
```

## Mounting a PVC

```yaml
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: db-data
```

A `claimName` with no matching PVC gets an *implicit* PVC of the same name, so older
manifests keep working.

## Storage classes

| Class | Behaviour |
|---|---|
| `skate-local` (default) | Volume stays on its home node. |
| `skate-movable` | Volume can follow its pod to another node. See [Moving volumes](#moving-volumes). |

- A PVC without `storageClassName` uses the class annotated
  `storageclass.kubernetes.io/is-default-class: "true"`, else `skate-local`.
- A PVC's class can't change after it's created.
- StorageClasses are cluster-wide, so applying one asks for the
  [sudo password](../../security/#the-sudo-password).
- Custom classes behave like `skate-local`, unless their provisioner is `skate-movable`:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: rebalancing
provisioner: skate-movable
parameters:
  moveMargin: "120"     # points another node must win by; default 200
  compression: zstd     # zstd (default) or none
  allowMove: "true"     # "false" behaves like skate-local
```

## Placement

- A volume lives on one node, its *home node*: wherever the first pod that mounts it lands.
- Later pods that mount it (recreated pods, Deployment replicas) only run on the home node.
- If the home node is cordoned, unreachable or gone, the pod isn't created and
  `skate apply` fails naming the PVC and node. A running pod is left alone.
- `skate-movable` volumes can leave a cordoned home node, but not an unreachable one.

## Moving volumes

### When a pod moves

When a pod whose PVCs are all `skate-movable` is created or recreated (edit, crash,
`skate cluster reschedule`, cordon, `nodeSelector` change, new node), nodes are scored:

- the usual scores (pod count, free resources): up to 200 points apart
- plus `VolumeLocality`: 100 for the home node, minus 1 point per 6 seconds of estimated
  transfer for other nodes

The pod moves only if the best node beats the home node by more than `moveMargin`.

- **Default (200):** moves only when the home node can't take the pod (cordoned, unhealthy,
  excluded by `nodeSelector`).
- **Lower:** lets pods rebalance.

### What a move does

1. Stops the pod on the home node.
2. Streams the volumes, compressed, from the home node straight to the target over SSH.
3. Imports them on the target with the same UID block.
4. Starts the pod on the target.
5. Makes the target the home node and marks the old copy *stale*.

{{< callout type="warning" >}}
The pod is down for the whole transfer. Preview with `skate apply --dry-run` or
`skate cluster reschedule --dry-run`: each planned move is listed with size and estimated time.
{{< /callout >}}

### Failures and limits

- Moves run one at a time, after the rest of the apply.
- A failed move restarts the pod on its home node; other moves still run.
- Re-running the command retries only the moves that didn't complete.
- A volume can't move while another pod mounts the same PVC (eg other Deployment replicas).

### Transfer rates

Move times are estimated from each node's measured send rate (the slower of the two nodes,
or the last real move between them, or 2 MiB/s if unknown).

- `skate create node` probes the new node.
- `skate upgrade node` re-probes if the rate is over a week old.
- `skate cluster probe-transfer [--node NAME]` probes on demand.

### Node-to-node SSH

- Nodes connect to each other on `peer_host` and `peer_port`.
- `peer_port` defaults to the node's `port` (or 22). Set `skate create node --peer-port`
  when nodes see each other on a different port than you do (NAT, port forwarding, bastion).
- The deploy key never leaves your machine; see [Security](../../security/#volume-moves).

## Ownership

Pods that mount a PVC get a fixed UID block, so they can keep writing their files across
restarts (other pods get a fresh range each time, see
[workload isolation](../../security/#workload-isolation)).

- Each PVC gets a 1024-ID UID/GID block from a `skate-pinned:<base>:<size>` region of
  `/etc/subuid` and `/etc/subgid`, the same on every node.
- The pod runs with `--userns=auto:uidmapping=0:<base>:1024,gidmapping=0:<base>:1024`.
- PVCs mounted by the same pod share a block. A pod that mounts PVCs with different blocks
  is refused.
- Nodes reject a pod whose `skate.io/uid-base` label is outside the pinned region.

## Volumes

- Each PVC is a podman volume named `skate-<namespace>_<claim>`.
- Each Deployment replica gets its own: `skate-<namespace>_<claim>_<replica>`.
- A pod can only mount volumes in its own namespace.
- A StatefulSet's `volumeClaimTemplates` make one PVC per pod. See [StatefulSets](../statefulsets/#keeping-data).
- A CronJob's claims are PVCs. See [CronJobs](../cronjobs/#volumes).
- Claims in DaemonSets aren't PVCs, because a PVC lives on one node. They mount a plain podman
  volume named after the `claimName`, and `skate apply` prints a warning.

## Commands

```shell
skate get pvc [-n <namespace>] [<name>]                       # class, home node, UID base, size, stale copies
skate describe pvc -n <namespace> <name>                      # the same, plus pods that mount it
skate delete pvc -n <namespace> <name>
skate delete stale-copy -n <namespace> <name> --node <node>   # remove a copy a move left behind
```

- Deleting or scaling down pods never deletes volumes; scaling up reuses them.
- `skate delete pvc` removes the volume and its stale copies. It's refused while a pod
  mounts the PVC or a node holding it is unreachable.
- Deleting a namespace deletes its PVCs.

## Upgrading from v1.0.x

Volume data from v1.0 isn't carried over automatically. See
[UPGRADING.md](https://github.com/skateco/skate/blob/main/UPGRADING.md#v10x-to-persistent-volumes).
