+++
title = 'Documentation'
date = 2024-09-13T13:16:36+02:00
draft = false
+++

👋 Hej! Welcome to the Skate documentation!

<!--more-->

## What is Skate?

Skate is a minimalist container platform designed with simplicity in mind.

Deploy to skate using the same k8s manifests you already know, but skip the enormous complexity of running k8s yourself.

## Features


- **Kubernetes Manifests** - Deploy using the same syntax you use in your day job, without the burden of running k8s yourself.
- **Low resource** - Skate is written in rust, runs no daemon of it's own and uses minimal resources.
- **Battery-included** - Ingress resources get LetsEncrypt TLS by default.
- **Isolated by default** - Every pod runs in its own user namespace, and host privileges need an explicit per-namespace grant.
- **Persistent volumes** - PersistentVolumeClaims keep a pod's data on its node, with stable file ownership across restarts.
- **Service discovery** - Every Service gets a cluster IP and a DNS name. NodePort Services are reachable from outside.
- **Multi-host** - Pods spread across nodes. Drain a node, and its Deployments move to the others.
- **Web UI** - `skate ui` shows your cluster in the browser, from your own machine.

## Supported platforms

| | |
|---|---|
| **Nodes** | Ubuntu 24.04, Fedora 42 and 43, Fedora CoreOS stable (x86_64, aarch64) |
| **CLI** | macOS (aarch64), Linux (x86_64, aarch64) |

Fedora CoreOS nodes must first rebase onto the skate image:

```shell
sudo rpm-ostree rebase --reboot ostree-unverified-registry:ghcr.io/skateco/fcos-skate
```

You can deploy Pods, Deployments, StatefulSets, DaemonSets, CronJobs, Ingresses, Secrets,
ConfigMaps, Services (ClusterIP and NodePort) and PersistentVolumeClaims.


## Install

```shell
curl -sL https://raw.githubusercontent.com/skateco/skate/refs/heads/main/hack/install-skate.sh |bash
```


## Questions or Feedback?

{{< callout emoji="❓" >}}
Skate is still in active development.
Have a question or feedback? Feel free to [open an issue](https://github.com/skateco/skate/issues)!
{{< /callout >}}

## Next

Dive right into the following section to get started:

{{< cards >}}
{{< card link="getting-started" title="Getting Started" icon="document-text" subtitle="Learn how to create a cluster using Skate" >}}
{{< card link="components/persistent-volumes" title="Persistent Volumes" icon="database" subtitle="Keep data across pod restarts with PVCs" >}}
{{< card link="commands" title="Commands" icon="terminal" subtitle="Edit resources and run commands in pods" >}}
{{< card link="security" title="Security" icon="shield-check" subtitle="Node access, the sudo password and workload isolation" >}}
{{< card link="web-ui" title="Web UI" icon="desktop-computer" subtitle="See and manage your cluster in the browser" >}}
{{< card link="operations" title="Operations" icon="cog" subtitle="Upgrade, drain and back up your cluster" >}}
{{< /cards >}}

