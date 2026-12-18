+++
title = 'StatefulSets'
date = 2026-12-18T00:00:00+01:00
draft = false
type="docs"
weight = 9
+++

A StatefulSet gives each pod a stable name, hostname, DNS name and PVC.

```shell
cat <<EOF | skate apply -f -
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
  namespace: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
      - name: postgres
        image: postgres:17
        env:
        - name: POSTGRES_PASSWORD
          value: example   # use a Secret in production
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ReadWriteOnce]
      resources:
        requests:
          storage: 1Gi
EOF
```

## Pod identity

Pod `n` of StatefulSet `db` in namespace `my-app` gets:

| | Value |
|---|---|
| Skate pod name | `sts-db-<n>` |
| Hostname | `db-<n>` (the node's hostname with `hostNetwork: true`) |
| DNS name | `db-<n>.db.my-app.pod.cluster.skate` |
| PVC per claim template | `<template>-db-<n>`, eg `data-db-0` |

- `db.my-app.pod.cluster.skate` returns the addresses of all pods of `db`.
- A pod's names resolve only when its containers are healthy.
- A recreated pod keeps its name, hostname and PVCs.
- Each PVC has its own [home node](../persistent-volumes/#placement), so each pod follows its own volume.
- A claim that the pod template mounts directly is shared, as in a Deployment.

## Ordering

With the default `podManagementPolicy: OrderedReady`:

- Pod `n` is created only when pod `n-1` is ready.
- A pod is ready when each container runs and is healthy. Podman runs `livenessProbe`
  and `startupProbe` as health checks, and ignores `readinessProbe`.
- If a pod is not ready after 5 minutes, the apply fails. The next apply waits for that pod again.
- Scale-down removes pods from the highest ordinal down, one at a time.

`podManagementPolicy: Parallel` turns the ordering and the readiness wait off.

## Updates

- `updateStrategy: RollingUpdate` (default) replaces changed pods from the highest ordinal down,
  one ready pod at a time.
- `rollingUpdate.partition: <p>` keeps the pods below `p` as they are.
- `updateStrategy: OnDelete` doesn't replace a running pod. It creates missing pods, and
  replaces stopped pods and pods on a cordoned node.

```shell
skate rollout restart statefulset/db -n my-app
```

`skate drain` and [volume moves](../persistent-volumes/#moving-volumes) don't follow the ordering.

## Keeping data

PVCs stay when you scale down or delete the StatefulSet. A pod that comes back mounts its old
PVC. To remove the data:

```shell
skate delete pvc data-db-2 -n my-app
```

## Managing

```shell
skate get sts -n my-app
skate describe statefulset db -n my-app
skate delete statefulset db -n my-app
```

## Limits

- `ordinals.start` must be `0`.
- The hostname and DNS name use the StatefulSet's name, not `serviceName`. There are no headless Services.
- `minReadySeconds` is ignored.
- `persistentVolumeClaimRetentionPolicy: Delete` prints a warning; the PVCs are kept.
- While skate waits for a pod, it holds the cluster's write lease. Another `skate apply` or the
  web UI waits up to 2 minutes, then fails.
