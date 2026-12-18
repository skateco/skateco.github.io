+++
title = 'Secrets'
date = 2024-09-13T12:58:25+02:00
draft = false
type="docs"
weight = 7
+++

Secrets are scheduled across all nodes in the cluster, stored as [podman secrets](https://docs.podman.io/en/latest/markdown/podman-secret-create.1.html)

```shell
cat <<EOF | skate apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: test
  namespace: my-app
type: Opaque
data:
  username: dXNlcg==
  password: NTRmNDFkMTJlOGZh
EOF
```

`podman kube play` actually stores the full yaml as the secret value, and supports injecting or mounting secrets into containers.

## Reading secrets

`skate get secret` over the deploy credentials shows every value as `<redacted>`. To see the
values, add `--show-values`; that goes over the admin credentials and asks for the sudo
password. See [Security](../../security/#node-access).

```shell
skate get secret test -n my-app --show-values
```

## Editing secrets

`skate edit` shows the real values, base64-encoded in `data`, and applies your changes when you
save. It also asks for the sudo password. See [Edit](../../commands/edit/#secrets).

```shell
skate edit secret test -n my-app
```

## Injecting secrets

Secrets within the same namespace can be injected via:
```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: my-app
spec:
  ...
  template:
    spec:
      containers:
      - name: echo
        ...
        env:
        - name: TEST_SECRET
          valueFrom:
            secretKeyRef:
              name: test
              key: password

```
## Mounting Secrets

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: my-app
spec:
  ...
  template:
    spec:
      containers:
      - name: echo
        ...
        volumeMounts:
        - name: test-mount
          mountPath: /etc/foo
          readOnly: true
      volumes:
      - name: test-mount
        secret:
          secretName: test
          optional: false
```

