+++
title = 'Operations'
date = 2026-12-18T00:00:00+01:00
draft = false
type = 'docs'
prev = 'web-ui'
next = false
weight = 5
+++

Upgrade, drain and rebalance nodes, see resource usage, and back up a cluster.

<!--more-->

## Install a specific version

Set `VERSION` to a GitHub release tag, prereleases included:

```shell
curl -sL https://raw.githubusercontent.com/skateco/skate/refs/heads/main/hack/install-skate.sh \
  | VERSION=v1.2.0-rc.1 bash
```

Without `VERSION`, the installer uses the latest stable release.

## Upgrade nodes

Upgrade the nodes each time you upgrade `skate`:

```shell
skate upgrade node node-1
```

- `skate create node` and `skate upgrade node` install the skatelet release that matches `skate --version`.
- If that release isn't published for the node's platform, the command fails and installs nothing.
- A different `skate` and skatelet version may not understand each other. Commands that read that node then fail.

To install a skatelet you built yourself:

```shell
skate upgrade node node-1 --skatelet-binary ./target/x86_64-unknown-linux-gnu/release/skatelet
```

## Cordon and drain

```shell
skate cordon node-1      # no new pods (except DaemonSets) on node-1
skate drain node-1       # cordon, then move everything off it
skate uncordon node-1
```

`skate drain` shows the plan and asks to confirm. `-y` doesn't ask; `--dry-run` only prints the plan.

```text
Draining node-1 will:
  - pod web/dpl-api-0 removed from node-1
  + pod web/dpl-api-0 on node-2
  ⇄ pod web/app moves: PersistentVolumeClaim web/data (120.0 MiB used) from node-1 to node-2, about 3s
  ✖ pod web/pg stays on node-1: can't place pod pg.web: its PersistentVolumeClaim web/pgdata lives on node node-1, which is cordoned
  = daemonset skate/coredns keeps its pod on node-1
Pods marked ✖ keep running on the node; --force stops them.
```

- Deployments, StatefulSets, CronJobs and bare pods are rescheduled. Deployments follow their strategy.
- Pods with [`skate-movable`](../components/persistent-volumes/#moving-volumes) volumes take them along.
- DaemonSet pods stay, so the node keeps its DNS and ingress.
- A pod that can't leave (eg a `skate-local` PVC lives there) keeps running, and the command fails naming it.
- `--force` stops such pods instead. They don't come back on uncordon: reapply them, or `skate rollout restart` their workload.

## Rebalance

Uncordoning doesn't move pods back. To spread each Deployment's replicas evenly again:

```shell
skate cluster reschedule --rebalance
```

- A node runs at most `ceil(replicas / schedulable nodes)` replicas of a Deployment.
- Replicas that mount PVCs stay with their volumes.

## Resource usage

```shell
skate top pods -A        # each pod's node, CPU in cores and memory
skate top pods -n web api-1 -o yaml
skate top nodes          # each node's CPU and memory, and its share of the node
```

- `top pods` takes the same `-n`, `-A` and name as `skate get pods`.
- `-o json` and `-o yaml` print `PodMetrics` and `NodeMetrics` (`metrics.k8s.io/v1beta1`).

## Export and back up

`skate get all` lists every kind `skate apply` takes, except Pods.

```shell
skate get all -A                                          # a table per kind
skate get all -A -o yaml --neat --show-values > all.yaml  # a full backup; asks for the sudo password
skate apply -f all.yaml                                   # restore it, here or on another cluster
```

- Without `--neat`, `-o yaml` prints what skate stored. You can't apply that output again.
- `--neat` prints the manifests as you applied them, without `skate.io/` labels and annotations.
- Without `--show-values`, Secrets print as `<redacted>`. `skate apply` refuses `<redacted>` values.
- Volume data isn't exported, only the PVC objects.
- `skate apply` applies resources in kind order, whatever the order in the file.

For pods, `--neat` prints the manifest the pod was declared with:

```shell
skate get pod dpl-api-0 -n web -o yaml --neat
```
