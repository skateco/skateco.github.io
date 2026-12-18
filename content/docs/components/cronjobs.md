+++
title = 'Cronjobs'
date = 2024-09-13T12:58:16+02:00
draft = false
type="docs"
weight = 2
+++

Skate leverages systemd timers to schedule jobs.

```shell
cat <<EOF | skate apply -f -
apiVersion: batch/v1
kind: CronJob
metadata:
  name: test
  namespace: my-app
spec:
  schedule: "*/10 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: hello
            image: busybox:1.28
            imagePullPolicy: IfNotPresent
            command:
            - /bin/sh
            - -c
            - date; echo Hello from the Skate cluster
EOF
```

You can manually trigger an already created cronjob:
```shell
skate create job -n my-app --from=cronjob/test burner
```

## Suspending

`spec.suspend: true` stops the timer and keeps the CronJob. Apply it again without
`suspend` to resume the schedule.

Unlike Kubernetes, suspending also stops an active run.

## Volumes

A CronJob's claims are [PVCs](../persistent-volumes/):

- Every run mounts the same volume, with the same UID block.
- The CronJob runs on the PVC's home node, or moves with `skate-movable` volumes like a pod.
- A PVC that a CronJob mounts can't be deleted, even between runs.
