# ARTEX lab (k3s + Cilium)

ARTEX plus targets (DVWA, Juice Shop) in an isolated `artexlab` namespace. Isolation is enforced by
Cilium (CiliumNetworkPolicy), not by the application.

## Requirements

- k3s without flannel and without its own network policy, with Cilium as the CNI:
  ```
  curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--flannel-backend=none --disable-network-policy" sh -
  mkdir -p ~/.kube && sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config && sudo chown $USER ~/.kube/config
  export KUBECONFIG=~/.kube/config
  cilium install --version 1.20.5 --set=ipam.operator.clusterPoolIPv4PodCIDRList="10.42.0.0/16"
  cilium status
  ```
- Disk space: k3s stops scheduling pods when free space on the `/var/lib/rancher` filesystem is low
  (DiskPressure). A dedicated disk or partition for it is recommended.
- ARTEX image built with Docker (`artex:local`).
- An Ollama endpoint reachable from the host on port 11434 (the LLM used by ARTEX).

## Running

```
# load the ARTEX image into k3s (k3s does not use Docker's images)
docker save artex:local | sudo /usr/local/bin/k3s ctr images import -

kubectl apply -f k8s/namespace.yaml     # the namespace first
kubectl apply -R -f k8s/                # everything else, including k8s/policies/
kubectl get pods -n artexlab
```

## Access

Through the ingress (Traefik bundled with k3s), in the browser:

| URL | Service |
|---|---|
| http://artex.localhost | ARTEX (UI) |
| http://proxy.artex.localhost | ARTEX recording proxy (8788) |
| http://dvwa.localhost | DVWA |
| http://juice.localhost | Juice Shop |

Note: k3s's Traefik listens on port 80 on all interfaces, so other hosts on the local network can
reach it too. Bind it to 127.0.0.1 if that is not wanted.

Without the ingress: `kubectl port-forward -n artexlab svc/artex 8787:8787` then http://localhost:8787

Shell inside a pod: `kubectl exec -it -n artexlab deploy/artex -- sh`

S3 (SeaweedFS), reachable only from ARTEX: `http://s3:8333`, key `artex` / `artexartex`.
Bucket `sources` holds the targets' source code for white-box testing (`juiceshop/`, `dvwa/`).

## First login: setup token

```
kubectl logs -n artexlab deploy/artex | grep 'Setup token'
```
Open http://artex.localhost/setup with that token and create the admin. Then configure the LLM in
the UI (for Ollama, a base URL pointing to the host on port 11434).

## Network rules (k8s/policies/)

| Pod | Ingress | Egress |
|---|---|---|
| all | nothing (default-deny) | cluster DNS only (`*.*.svc.cluster.local`) |
| artex | Traefik (8787/8788) | Ollama on the host :11434, postgres :5432, s3 :8333, targets |
| dvwa, juiceshop | artex, Traefik | nothing |
| postgres | artex :5432 | nothing |
| s3 | artex :8333 | nothing |

Exception: the host itself (kubelet, `kubectl exec`/`port-forward`) can always reach the pods.

To allow an external URL for a pod: see the two commented blocks in `k8s/policies/artex.yaml`.

## Verifying isolation

```
# from another namespace into the lab: must time out
kubectl run t --rm -it -n default --image=curlimages/curl --restart=Never -- \
  curl -m5 http://dvwa.artexlab.svc.cluster.local

# from inside to another namespace and to the internet: must fail
kubectl exec -n artexlab deploy/dvwa -- curl -m5 http://traefik.kube-system.svc.cluster.local
kubectl exec -n artexlab deploy/dvwa -- curl -m5 https://example.com

# watch drops live
kubectl -n kube-system exec ds/cilium -- cilium-dbg monitor --type drop

# applied policies (VALID=True)
kubectl get cnp -n artexlab
```

## Troubleshooting

- Pods Pending/Evicted: disk full (DiskPressure). Check `df -h /var/lib/rancher`.
- `ErrImageNeverPull` on artex: the image was not imported into k3s.
- ARTEX exits with "agent isolation self-test failed": volume permissions (the `perms` initContainer fixes it).
- "lookup postgres ... server misbehaving": DNS blocked by the policy. In Cilium, `*` does not cross a dot.
- S3 crashing on `s3.port`: needs `enableServiceLinks: false`.
- Clean up dead pods: `kubectl delete pods -n artexlab --field-selector=status.phase!=Running`
