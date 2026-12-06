+++
title = 'Web UI'
date = 2026-12-06T21:30:00+01:00
draft = false
type = 'docs'
prev = 'security'
+++

`skate ui` serves a web UI for your cluster from your own machine. It needs nothing extra on the nodes.

<!--more-->

## Open the UI

```shell
skate ui --open
```

This prints a link and opens it in your browser. Without `--open`, open the printed link yourself.

The UI shows the current context's cluster. To show another one:

```shell
skate ui --context my-cluster --open
```

Stop it with `Ctrl-C`.

## Options

| Option | Default | |
|---|---|---|
| `--context` | current context | The cluster to show |
| `--port` | a free port | The port to serve on |
| `--refresh-interval` | `5` | Seconds between refreshes |
| `--open` | off | Open the link in your browser |

## What you get

- **Overview:** CPU, memory and disk use, counts of nodes, pods and workloads, and anything that needs attention.
- **A page per kind:** nodes, Deployments, DaemonSets, CronJobs, pods, Services, Ingresses, PVCs, ConfigMaps and Secrets (names and keys only, never values). Each list can be searched and sorted.
- **Detail pages:** an object's fields, its containers or ports, its pods, and its manifest. Pods and workloads stream their logs live.
- **Node pages:** OS, kernel, CPU, memory, disk, load and uptime, and the pods running there.
- **Usage:** each pod's CPU and memory.
- **Actions:** cordon or uncordon a node, restart a Deployment or DaemonSet, run a CronJob now, and delete objects. Each asks you to confirm first.

Pages update by themselves after each refresh.

## Security

The UI listens on `127.0.0.1` only, and the link carries a token that changes every run. Anyone with the link can see and change your cluster, so don't share it.

## From another device

To open the UI from a phone or another computer, forward its port over SSH. Start it on a fixed port:

```shell
skate ui --port 7811
```

Then, on the other device, forward that port to the machine running it:

```shell
ssh -L 7811:127.0.0.1:7811 you@your-machine
```

and open the printed link there.
