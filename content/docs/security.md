+++
title = 'Security'
date = 2026-12-02T09:00:00+01:00
draft = false
weight = 4
type = 'docs'
prev = 'commands/'
next = 'web-ui'
+++

- Deploying and administering nodes use separate credentials.
- Every pod runs in its own user namespace.
- Host privileges need an explicit per-namespace grant.

<!--more-->

## Node access

### Credentials

| | Used for | Config |
|---|---|---|
| **Deploy** | `apply`, `delete`, `get` | `default-user`, `default-key` (per node: `user`, `key`) |
| **Admin** | node setup and admin operations | `admin-user`, `admin-key` (per node: same names) |

```shell
skate create cluster my-cluster \
  --default-user skate-deploy --default-key ~/.ssh/deploy_ed25519 \
  --admin-user admin --admin-key ~/.ssh/admin_ed25519
```

Without admin credentials, Skate uses the deploy ones and prints a warning.

### Deploy path

- Deploy keys are restricted to a forced command (node setup adds it):
  ```text
  restrict,command="skatelet gateway-client --id <name>" <key>
  ```
- The gateway only accepts allowlisted requests; deploys never run your code as the deploy user.
- The `skate` namespace (coredns, ingress) is admin-only.

### The sudo password

The admin account needs a sudo password (`NOPASSWD` is refused). Skate prompts once per
command for:

- `skate create node`, `skate upgrade node`
- `apply`/`delete` in the `skate` namespace, and StorageClasses
- `skate rollout`, `skate cluster reschedule`
- `skate get secret --show-values`, `skate edit secret`
- `skate exec`

For automation, pass it as the first line of stdin with `--sudo-password-stdin`. The rest of
stdin goes to the command:

```shell
printf '%s\n' "$PW" | skate create node --sudo-password-stdin --name node-1 ...
```

Don't pass the password as an argument or environment variable.

### Secrets

Secret values show as `<redacted>` on the deploy path. To see them (asks for the sudo password):

```shell
skate get secret test -n my-app --show-values
```

[`skate edit secret`](../commands/edit/#secrets) shows the real values too, and never leaves them in a kept file.

### Node host keys

Skate pins each node's SSH host key in the cluster config. A node that presents another key
is refused, and both fingerprints are shown.

`skate create node` pins the key:

- with `--host-key-fingerprint SHA256:...`, only a key with that fingerprint;
- else from `~/.ssh/known_hosts`, without asking (a different key listed there is refused);
- else it shows the fingerprint and asks. Without a terminal (CI), it pins the key and says so.

```shell
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub        # on the node: print its fingerprint
skate cluster pin-host-keys                             # pin nodes added before pinning existed
skate cluster pin-host-keys --node node-1 --replace     # after reinstalling a node
```

Share the cluster config with the keys already pinned, so no developer's first connection decides.

### Volume moves

[Moving a volume](../components/persistent-volumes/#moving-volumes) has the home node SSH to
the target as the deploy user:

- The home node relays the login challenge to your `skate`, which signs it once.
- The deploy key never leaves your machine (key file or ssh-agent works).
- No `authorized_keys` change on any node.
- `skate` trusts the home node to use that login only for the target it named.

## Workload isolation

- Pods run under rootful podman with `--userns=auto`: container root maps to an
  unprivileged host UID.
- UIDs come from the `containers` user's 1,000,000-ID range in `/etc/subuid` and
  `/etc/subgid`, created by `skate create node`. No two pods share a range.
- Pods with a [PVC](../components/persistent-volumes/#ownership) get a fixed UID block instead.

{{< callout type="warning" >}}
Isolated pods can't write root-owned files, including data from skate before v1.0.
Clusters from v0.5.x must be recreated; see
[UPGRADING.md](https://github.com/skateco/skate/blob/main/UPGRADING.md).
{{< /callout >}}

## Host privileges

Each node checks every pod against its admission policy. A pod asking for an ungranted
privilege is rejected, naming the missing grant.

### Host user namespace

An admitted pod runs as host root (`--userns=host`) only if it asks for any of:

- `securityContext.privileged: true`
- `hostNetwork`, `hostPID` or `hostIPC`
- `hostUsers: true`
- a read-write `hostPath`

Everything else, including read-only `hostPath`s, stays on `--userns=auto`. Host path
ownership is never changed (no `:U` or idmapped mounts).

### Grants

- `hostNetwork`, `hostPID`, `hostIPC`, `hostUsers`, `privileged`
- `hostPath`: a `prefix`, optionally `readOnly: true`
- `capabilities` (eg `[NET_ADMIN]`), `sysctls` (eg `[net.core.somaxconn]`)
- `seccompUnconfined`, `appArmorUnconfined`, `seLinuxOptions`, `unmaskedProcMount`

Podman annotations (`io.podman.annotations.*`) are always rejected.

### The policy file

`/etc/skate/policy.yaml` on each node, owned by root:

```yaml {filename="/etc/skate/policy.yaml"}
version: 1
defaults: {}
namespaces:
  skate:
    hostNetwork: true
    hostPath:
      - prefix: /var/lib/skate/dns
      - prefix: /var/lib/skate/ingress
  monitoring:            # reads /proc, keeps its own user namespace
    hostPath:
      - prefix: /proc
        readOnly: true
  backup:                # writes to the host, so runs as host root
    hostPath:
      - prefix: /srv/backups
```

- Missing file: the [built-in default](https://github.com/skateco/skate/blob/main/src/resources/default-policy.yaml)
  grants only the `skate` namespace.
- A namespace's entry replaces `defaults`; it isn't merged.

### Granting from the cluster config

Instead of editing each node, add a `policy` map to the cluster in `~/.skate/config.yaml`,
then re-run `skate create node`:

```yaml {filename="~/.skate/config.yaml"}
clusters:
- name: production
  policy:
    monitoring:
      hostPath:
      - prefix: /proc
        readOnly: true
  nodes: []
```

- `skate` and `defaults` are reserved.
- Unlisted namespaces get nothing.

## Minimum versions

- podman 4.9.3+
- Linux kernel 6.8+ (Ubuntu 24.04 baseline)

`skate create node` checks both before changing the node.
