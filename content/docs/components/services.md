+++
title = 'Services'
date = 2024-09-13T12:58:12+02:00
draft = false
type="docs"
weight = 8
+++


Skate services are [Linux Virtual Server](https://en.wikipedia.org/wiki/Linux_Virtual_Server) backed, enabling cross node
load balancing and service discovery.

The following will create a service listening on port 80 with name `nginx.my-app.svc.cluster.skate` pointing towards all pods in the deployment
`nginx` in namespace `my-app` on port 80.

```shell
cat <<EOF | skate apply -f -
apiVersion: v1
kind: Service
metadata:
  name: nginx
  namespace: my-app
spec:
  selector:
    app.kubernetes.io/name: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
EOF
```

## Cluster IPs

Each Service gets one virtual IP from `10.30.0.0/16`, the same on every node.
Pods, nodes and host-network pods (such as the ingress) can connect to it.

- Without `spec.clusterIP`, skate picks an IP from a hash of the namespace and name.
  A re-apply keeps it.
- You can set `spec.clusterIP`. Skate refuses an IP outside the range, a reserved address
  (`10.30.0.0`, `10.30.0.1`, `10.30.255.255`), or one that another Service has.
- `skate get services` shows the IP in the `CLUSTERIP` column.
- The Service's pods see a node's address, not the client pod's address.
- A Service can select a `hostNetwork` pod. Two such pods on one node can't use the same port.

## NodePort

`type: NodePort` makes a Service reachable from outside the cluster, on every node.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: data
spec:
  type: NodePort
  selector:
    app.kubernetes.io/name: postgres
  ports:
  - port: 5432
    nodePort: 30432 # optional
```

- The port is in `30000-32767` and is the same on every node.
- Without `nodePort`, skate picks the lowest free port. A re-apply keeps it.
- A node port that another Service uses is refused.
- TCP only. `type: LoadBalancer` and `type: ExternalName` are refused.
- The pods see the address of the node that got the connection, not the client's.
- `skate get services` shows node ports as `5432:30432/TCP`.
- With a host firewall (eg ufw), open `30000-32767/tcp`.

## DNS

| Name | Resolves to |
|---|---|
| `<service>.<namespace>.svc.cluster.skate` | The Service's cluster IP |
| `<app>.<namespace>.pod.cluster.skate` | The pods of a Deployment, StatefulSet or DaemonSet |
| `<app>-<n>.<app>.<namespace>.pod.cluster.skate` | Pod `n` of a [StatefulSet](../statefulsets/) |

- Each node runs coredns on `169.254.53.53`. Other names go to the node's `/etc/resolv.conf` resolvers.
- Short names, such as `<service>.<namespace>`, don't resolve.
- With a host firewall, allow UDP and TCP port 53 from the pod subnet to `169.254.53.53`.
- If coredns stops on a node, the pods on that node can't resolve names.

## Firewall rules

Skate uses the nftables tables `ip skate-services`, `arp skate-services` and `ip skate-nodeports`.
Don't use the mark bits `0x4000` (and the bits below it), `0x8000` or `0x10000` in other rules.
