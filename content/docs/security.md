+++
title = 'Security'
date = 2026-12-02T09:00:00+01:00
draft = false
type = 'docs'
prev = 'components/'
+++

Skate separates who can deploy from who can administer a node, isolates every pod in its
own user namespace, and checks each pod against a per-node admission policy before it
starts.

<!--more-->

## Node access

Skate uses two sets of SSH credentials:

- **Deploy credentials** for routine work like `skate apply`, `skate delete` and `skate get`.
  These are the cluster's `default-user` and `default-key`; per-node `user` and `key`
  override them.
- **Admin credentials** for node administration. These are `admin-user` and `admin-key`,
  with optional per-node `admin-user` and `admin-key` overrides.

Set both when you create the cluster:

```shell
skate create cluster my-cluster \
  --default-user skate-deploy --default-key ~/.ssh/deploy_ed25519 \
  --admin-user admin --admin-key ~/.ssh/admin_ed25519
```

If no admin credential is configured, Skate falls back to the deploy credential and
prints a warning. Older configuration files remain valid.

### The deploy path

Deploy keys live in the `skate-deploy` account's `authorized_keys` with a forced command,
which node setup generates:

```text
restrict,command="skatelet gateway-client --id <name>" <key>
```

The gateway accepts one allowlisted request through a root-owned socket. No deploy-path
operation ever runs caller-controlled code as the deploy user.

The `skate` namespace, where Skate's own coredns and ingress run, is admin-only: deploy
credentials can't apply, delete or create jobs there.

### The sudo password

Admin operations elevate with `sudo` on the admin account, so that account needs a sudo
password; `NOPASSWD` sudo is refused. The admin operations are:

- `skate create node` and `skate upgrade node`
- `apply` and `delete` in the `skate` namespace, and applying StorageClasses
- `skate rollout` and `skate cluster reschedule`
- `skate get secret --show-values`

Skate prompts for the password on the terminal once per command, and asks again if sudo
rejects it.

For automation, the global `--sudo-password-stdin` flag reads the password from the first
line of stdin instead. Anything after the first line is left for the command, so
`skate apply -f -` takes the password line followed by the manifests:

```shell
printf '%s\n' "$PW" | skate create node --sudo-password-stdin --name node-1 ...
```

A password sudo rejects is then an error, not a new prompt. Don't pass the password on
the command line or in the environment.

### Secrets are redacted on the deploy path

Secrets read over the deploy path show every value as `<redacted>`. To read the values,
use the admin credential (it asks for the sudo password):

```shell
skate get secret test -n my-app --show-values
```

### Volume moves

Moving a [`skate-movable` volume](../components/persistent-volumes/#moving-volumes) streams
it directly from its home node to the target node over SSH. The home node signs in to the
target as the deploy user with the cluster's deploy key, through the `skate` you're running:
the home node relays the login's challenge back over its connection to `skate`, which signs
it once. The key never leaves your machine (it can be in a key file or your ssh-agent), and
no node's `authorized_keys` changes.

`skate` can't tell which node that one login is really for: it trusts the home node to use
it for the target it named.

## Workload isolation

Skate runs pods with rootful podman, but each pod gets its own user namespace by default
(`podman kube play --userns=auto`). Root inside a container maps to an unprivileged host
UID taken from the `containers` user's range in `/etc/subuid` and `/etc/subgid`, and no two
pods share a range. `skate create node` creates the `containers` user and allocates that
range (1,000,000 IDs, above every existing entry).

Pods that mount a [PersistentVolumeClaim](../components/persistent-volumes/) get a fixed
UID block instead, so they can keep writing their volume's files across restarts.

{{< callout type="warning" >}}
Under `--userns=auto`, container root can't write files owned by host root. Data written
by skate versions before v1.0, and root-owned host paths, isn't writable by isolated pods.
Clusters from v0.5.x must be recreated; see
[UPGRADING.md](https://github.com/skateco/skate/blob/main/UPGRADING.md).
{{< /callout >}}

## Host privileges need a grant

Each node checks every pod against an admission policy before it starts it. A pod that
asks for a host privilege its namespace isn't granted is rejected, and the error names the
missing grant and the policy file.

A pod runs in the host user namespace (`--userns=host`, so container root is host root)
only when it is admitted and asks for at least one of:

- `securityContext.privileged: true` on any container
- `hostNetwork`, `hostPID` or `hostIPC`
- `hostUsers: true`
- a `hostPath` mounted read-write (including `DirectoryOrCreate` and `FileOrCreate`)

Everything else, including a pod whose only host privilege is a read-only `hostPath`, runs
with `--userns=auto`. Capabilities, sysctls and seccomp/AppArmor/SELinux overrides need
grants too, but don't by themselves give host identity. Skate never uses `:U` or idmapped
mounts, so mounting a host path never changes the ownership of host files.

### The policy

The policy is `/etc/skate/policy.yaml` on each node, owned by root. If the file is missing,
the node uses the built-in
[default policy](https://github.com/skateco/skate/blob/main/src/resources/default-policy.yaml):
the `skate` namespace gets `hostNetwork` and the `/var/lib/skate/dns` and
`/var/lib/skate/ingress` host paths that coredns and the ingress need, and every other
namespace gets nothing.

A policy file looks like this:

```yaml {filename="/etc/skate/policy.yaml"}
version: 1
defaults: {}
namespaces:
  skate:
    hostNetwork: true
    hostPath:
      - prefix: /var/lib/skate/dns
      - prefix: /var/lib/skate/ingress
  # node-exporter style monitoring: reads /proc, keeps its own user namespace
  monitoring:
    hostPath:
      - prefix: /proc
        readOnly: true
  # writes backups to the host, so runs as host root
  backup:
    hostPath:
      - prefix: /srv/backups
```

A namespace's entry replaces `defaults`; it isn't merged with it. A `hostPath` grant covers
every path under its `prefix`; with `readOnly: true` it covers read-only mounts only.

The other grants are `privileged`, `hostPID`, `hostIPC`, `hostUsers`, `capabilities` (eg
`[NET_ADMIN]`), `sysctls` (eg `[net.core.somaxconn]`), `seccompUnconfined`,
`appArmorUnconfined`, `seLinuxOptions` and `unmaskedProcMount`. Podman annotations
(`io.podman.annotations.*` and similar) are always rejected.

### Granting namespaces from the cluster config

Rather than editing each node's policy file, add a `policy` map to the cluster in
`~/.skate/config.yaml`. Each value uses the grant fields above:

```yaml {filename="~/.skate/config.yaml"}
clusters:
- name: production
  policy:
    monitoring:
      hostPath:
      - prefix: /proc
        readOnly: true
    backup:
      hostPath:
      - prefix: /srv/backups
  nodes: []
```

These grants are merged with the shipped `skate` entry. `skate` and `defaults` are
reserved and can't be configured, and unlisted namespaces stay default-deny. Re-run
`skate create node` to install policy changes on each node.

## Minimum versions

Nodes need podman 4.9.3 or newer and Linux kernel 6.8 or newer (the tested Ubuntu 24.04
baseline). `skate create node` checks the kernel and any installed podman before it changes
anything on the node, and checks a podman it installs itself right after. Either check
fails with the installed and minimum versions.
