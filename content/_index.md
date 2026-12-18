+++
title = 'Skate'
date = 2024-09-04T10:34:46+02:00
layout="hextra-home"
+++

{{< hextra/hero-badge >}}
  <div class="hx-w-2 hx-h-2 hx-rounded-full hx-bg-primary-400"></div>
  <span>Free, open source</span>
  {{< icon name="arrow-circle-right" attributes="height=14" >}}
{{< /hextra/hero-badge >}}

<div class="hx-mt-6 hx-mb-6">
{{< hextra/hero-headline >}}
K8s, but simple
{{< /hextra/hero-headline >}}
</div>

<div class="hx-mb-12">
{{< hextra/hero-subtitle >}}
A lightweight, multi-host, daemonless mini-paas that supports deploying kubernetes manifests.

{{< /hextra/hero-subtitle >}}
</div>

<div class="hx-mb-6">
{{< hextra/hero-button text="Get Started" link="docs/getting-started" >}}
</div>

<div class="home-terminal">

```shell
# install skate
curl -sL \
  https://raw.githubusercontent.com/skateco/skate/refs/heads/main/hack/install-skate.sh \
  | bash

# create a cluster and add a node
skate create cluster my-cluster --default-user skate-deploy --admin-user admin
skate create node --name node-1 --subnet-cidr 20.1.0.0/16 --host 10.0.0.1

# deploy a normal kubernetes manifest
skate apply -f deployment.yaml

skate get pods
```

</div>

<div class="home-section home-features">
  <div class="home-feature">
    <span class="home-feature-icon">{{< icon name="sparkles" attributes="height=28" >}}</span>
    <h3>Simple</h3>
    <p>Simple and easy to use, yet powerful and feature-rich.</p>
  </div>
  <div class="home-feature">
    <span class="home-feature-icon">{{< icon name="document-text" attributes="height=28" >}}</span>
    <h3>Manifests are all you need</h3>
    <p>Deploy with k8s manifests. Use what you already know.</p>
  </div>
  <div class="home-feature">
    <span class="home-feature-icon">{{< icon name="chip" attributes="height=28" >}}</span>
    <h3>Low resource</h3>
    <p>No daemon, no control plane, leverages systemd ecosystem. Written in Rust.</p>
  </div>
</div>

<div class="home-section">
  <h2>A web UI for your cluster</h2>
  <p class="home-lead">Run <code>skate ui --open</code> to see your cluster in the browser. It needs nothing extra on the nodes.</p>
  <img class="home-screenshot" width="2560" height="1440" src="images/web-ui-overview.png" alt="The skate web UI's overview page">
  <a class="home-link" href="docs/web-ui">Read about the web UI</a>
</div>
