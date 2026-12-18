+++
title = 'Web UI'
date = 2026-12-06T21:30:00+01:00
draft = false
weight = 5
type = 'docs'
prev = 'security'
next = 'operations'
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

## The overview

![The skate web UI's overview page](/images/web-ui-overview.png)

## Security

The UI listens on `127.0.0.1` only, and the link carries a token that changes every run. Anyone with the link can see and change your cluster, so don't share it.
