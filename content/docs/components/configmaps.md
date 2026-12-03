+++
title = 'ConfigMaps'
date = 2026-12-03T00:00:00+01:00
draft = false
type="docs"
weight = 1
+++

{{< callout type="info" >}}
Needs skate v1.1.0 or newer on the CLI and every node (`skate upgrade node`).
{{< /callout >}}

ConfigMaps are stored on every node in the cluster. A pod can use the ConfigMaps in its own
namespace.

```shell
cat <<EOF | skate apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: my-app
data:
  LOG_LEVEL: debug
  app.conf: |
    listen 8080
EOF
```

In a single `skate apply`, ConfigMaps are applied before the workloads that use them.

## Using ConfigMaps

Pods, Deployments, DaemonSets and CronJobs can use them as env vars or files:

```yaml
      containers:
      - name: app
        ...
        envFrom:
        - configMapRef:
            name: app-config          # every key becomes an env var
        env:
        - name: LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: LOG_LEVEL
        volumeMounts:
        - name: config
          mountPath: /etc/app         # one file per key
      volumes:
      - name: config
        configMap:
          name: app-config
```

If a pod references a ConfigMap that doesn't exist in its namespace, the pod fails to start
with an error naming the ConfigMap. Add `optional: true` to the reference to skip it instead.

## Updating

Changing a ConfigMap doesn't restart the pods that use it. Restart them to pick up the new
values:

```shell
skate rollout restart deployment/my-app -n my-app
```

## Managing

```shell
skate get cm -n my-app
skate describe configmap app-config -n my-app
skate delete configmap app-config -n my-app
```

## Limits

- `binaryData` isn't supported.
- Data is limited to 1 MiB per ConfigMap.
