# Kubernetes cheatsheet

One-page quick reference for day-to-day Kubernetes work. For deeper coverage see [kubernetes.md](kubernetes.md) (concepts) and [kubernetes-cli.md](kubernetes-cli.md) (full CLI guide).

## Core objects

| Kind | Short | What it does |
|------|-------|--------------|
| Pod | `po` | Smallest unit; one or more containers |
| Deployment | `deploy` | Manages ReplicaSets; rolling updates |
| Service | `svc` | Stable network endpoint for pods |
| Ingress | `ing` | HTTP/S routing from outside the cluster |
| ConfigMap | `cm` | Non-sensitive config |
| Secret | — | Sensitive config (base64-encoded at rest) |
| Namespace | `ns` | Logical isolation within a cluster |
| Job / CronJob | `job` / `cj` | Run-to-completion / scheduled tasks |

## kubectl syntax

```text
kubectl [command] [TYPE] [NAME] [flags]
```

| Flag | Meaning |
|------|---------|
| `-n <ns>` | Namespace |
| `-A` | All namespaces |
| `-o yaml` / `-o json` / `-o wide` | Output format |
| `-l key=value` | Label selector |
| `--dry-run=client -o yaml` | Preview without applying |

## Context & cluster

```bash
kubectl config get-contexts              # list contexts
kubectl config use-context <ctx>         # switch cluster
kubectl config set-context --current --namespace=<ns>   # default ns
kubectl cluster-info
kubectl get nodes
```

## Get & inspect

```bash
kubectl get pods                         # pods in current namespace
kubectl get pods -A                      # all namespaces
kubectl get deploy,svc,ing               # multiple types
kubectl describe pod <name>              # events + details
kubectl explain pod.spec.containers      # field docs
kubectl api-resources                    # all resource types
```

## Deploy & update

```bash
kubectl apply -f manifest.yaml             # declarative (preferred)
kubectl apply -k overlays/prod/            # Kustomize overlay
kubectl diff -f manifest.yaml              # preview changes
kubectl delete -f manifest.yaml

kubectl create deployment nginx --image=nginx:1.27   # quick test
kubectl scale deployment/<name> --replicas=3
kubectl set image deployment/<name> <ctr>=<img>:<tag>
```

## Rollouts

```bash
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>
kubectl rollout undo deployment/<name> --to-revision=2
```

## Logs & debug

```bash
kubectl logs <pod>                       # current logs
kubectl logs -f <pod>                    # follow
kubectl logs <pod> --previous            # crashed container
kubectl logs -l app=nginx --tail=50

kubectl exec -it <pod> -- /bin/sh        # shell into pod
kubectl port-forward pod/<pod> 8080:80
kubectl port-forward svc/<svc> 8080:80
kubectl cp local.txt <pod>:/tmp/

kubectl debug <pod> -it --image=busybox  # ephemeral debug container
```

## Services & networking

```bash
kubectl get svc
kubectl expose deployment nginx --port=80 --target-port=80   # ClusterIP
kubectl get endpoints <svc>
kubectl get ing
```

| Service type | Use case |
|--------------|----------|
| ClusterIP | Internal only (default) |
| NodePort | Expose on each node's IP |
| LoadBalancer | Cloud LB in front of pods |

## Config & secrets

```bash
kubectl create configmap app-config --from-literal=KEY=val
kubectl create secret generic db-creds --from-literal=password=secret
kubectl get cm,secret
```

## Labels & selectors

```bash
kubectl get pods -l app=nginx
kubectl label pod <name> env=prod
kubectl delete pods -l app=nginx
```

## Nodes & maintenance

```bash
kubectl top nodes                        # needs metrics-server
kubectl top pods
kubectl cordon <node>                    # no new pods
kubectl drain <node> --ignore-daemonsets # evict for maintenance
kubectl uncordon <node>
```

## Auth & permissions

```bash
kubectl auth can-i create pods
kubectl auth can-i delete pods --as=system:serviceaccount:default:my-sa
```

## Troubleshooting flow

```text
Pod not running?
  kubectl get pods
  kubectl describe pod <name>     → Events (ImagePullBackOff, CrashLoopBackOff, Pending)
  kubectl logs <pod> [--previous]

Service unreachable?
  kubectl get svc,endpoints <name>   → endpoints should list pod IPs
  kubectl get ing                    → check rules + address

Deployment stuck?
  kubectl rollout status deployment/<name>
  kubectl describe deploy <name>
```

## Common pod statuses

| Status | Likely cause |
|--------|--------------|
| `Pending` | No schedulable node; PVC not bound; resource limits |
| `ImagePullBackOff` | Wrong image name/tag; missing registry creds |
| `CrashLoopBackOff` | App exits on start — check `logs --previous` |
| `OOMKilled` | Container exceeded memory limit |
| `Evicted` | Node pressure (disk/memory) |

## Minimal Deployment + Service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f deploy.yaml
kubectl get pods -l app=nginx
kubectl port-forward svc/nginx 8080:80   # http://localhost:8080
```

## Useful aliases

```bash
alias k=kubectl
complete -o default -F __start_kubectl k
```

## References

- [kubernetes.md](kubernetes.md) — concepts and architecture
- [kubernetes-cli.md](kubernetes-cli.md) — full kubectl reference
- [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [Kubernetes docs](https://kubernetes.io/docs/home/)
