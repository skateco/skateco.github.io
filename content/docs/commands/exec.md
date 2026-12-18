+++
title = 'Exec'
date = 2026-12-18T12:00:00+01:00
draft = false
type = 'docs'
weight = 2
+++

`skate exec` runs a command in a pod's container, like `kubectl exec`.

```shell
skate exec -n my-app dpl-nginx-0 -- ls -la /usr/share/nginx/html
skate exec -it -n my-app deployment/nginx -- sh
```

<!--more-->

It needs the sudo password. See [Sudo](#sudo).

## Targets

The target is a pod name, as `skate get pods` shows it, or a workload:

| Target | Runs in |
|---|---|
| `dpl-nginx-0` | that pod |
| `deployment/nginx` (`deploy/`) | the first running pod of the deployment |
| `statefulset/postgres` (`sts/`) | the first running pod of the statefulset |
| `daemonset/node-exporter` (`ds/`) | the first running pod of the daemonset |

`-n` picks the namespace (default: `default`).

## Containers

`-c` picks the container. Without it, skate uses:

1. The container that the pod's `kubectl.kubernetes.io/default-container` annotation names.
2. Else, the pod's first container.

```yaml
metadata:
  annotations:
    kubectl.kubernetes.io/default-container: app
```

A pod with more than one container prints which one it chose:

```text
Defaulted container "app" out of: app, sidecar
```

## Flags

| Flag | Does |
|---|---|
| `-i`, `--stdin` | Passes your stdin to the command. |
| `-t`, `--tty` | Runs the command on a terminal. Window resizes are passed on. |
| `-c`, `--container` | The container to run in. |
| `-n`, `--namespace` | The pod's namespace. |

- `-t` needs `-i`, and stdin must be a terminal; otherwise it's ignored, as kubectl does.
- Without `-t`, stdout and stderr stay separate, so piping works:

  ```shell
  skate exec -i -n my-app dpl-nginx-0 -- sh -c 'cat > /tmp/index.html' < index.html
  skate exec -n my-app sts/postgres -- pg_dump app > app.sql
  ```

- Everything after `--` reaches the container unchanged: spaces, quotes and `$` included.

## Exit codes

Skate exits with the command's exit code, or 128 plus the signal number if a signal ended it:

```shell
skate exec -n my-app dpl-nginx-0 -- sh -c 'exit 7'; echo $?
7
```

## Sudo

Pods run under rootful podman, so `skate exec` connects with the admin credentials and runs
`sudo podman exec` on the pod's node. It asks for the sudo password; see
[Security](../../security/#the-sudo-password).

For scripts, pass the password as the first line of stdin. With `-i`, the rest of stdin goes to
the command:

```shell
printf '%s\n' "$PW" | skate exec --sudo-password-stdin -n my-app dpl-nginx-0 -- nginx -t
```

- The password only travels on stdin, never as an argument.
- Skate reads your stdin for the command only after it has the password, so the password never
  reaches the command.
- A wrong password runs nothing:
  ```text
  Error: node-1: sudo rejected the password given with --sudo-password-stdin; nothing on the node was changed
  ```
