# Kubernetes CLI (kubectl)

Reference for using Kubernetes from the command line: `kubectl`, kubeconfig, related tools, and task-to-command lookup. For concepts and architecture see [kubernetes.md](kubernetes.md). For a one-page quick reference see [kubernetes-cheatsheet.md](kubernetes-cheatsheet.md).

Official docs: [kubectl reference](https://kubernetes.io/docs/reference/kubectl/) · [Quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/) · Current docs target Kubernetes v1.36.

## Key facts

- `kubectl` is the primary CLI for communicating with a cluster's control plane via the Kubernetes API
- Syntax: `kubectl [command] [TYPE] [NAME] [flags]` — resource types are case-insensitive (`pod`, `pods`, `po` are equivalent)
- Config lives in `~/.kube/config` by default; override with `KUBECONFIG` env var or `--kubeconfig` flag
- Keep kubectl within **one minor version** of the cluster (e.g. v1.36 client works with v1.35–v1.37 control planes)
- **Declarative `apply`** is the recommended production workflow; imperative `create`/`delete` for experiments
- `-A` is shorthand for `--all-namespaces`
- `-o yaml`, `-o json`, `-o wide`, `-o name` control output format for scripting
- `--dry-run=client -o yaml` previews objects without submitting to the cluster
- `kubectl explain <type>` shows field documentation inline — essential for writing manifests
- Cloud auth plugins required since 1.26: GKE (`gke-gcloud-auth-plugin`), AKS (`kubelogin`)
- Kustomize is built into kubectl: `kubectl apply -k <dir>` and `kubectl kustomize <dir>`

## Installation

```bash
# Linux binary (amd64)
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Verify
kubectl version --client
kubectl version          # client + server (needs cluster access)
```

Package managers: `apt install kubectl`, `brew install kubectl`, `snap install kubectl --classic`. See [install docs](https://kubernetes.io/docs/tasks/tools/).

## kubeconfig essentials

```bash
kubectl config view                          # merged config
kubectl config get-contexts                  # list contexts (clusters)
kubectl config current-context               # active context
kubectl config use-context my-cluster        # switch cluster
kubectl config set-context --current --namespace=dev   # default namespace

# Multiple config files
export KUBECONFIG=~/.kube/config:~/.kube/config-staging
kubectl config view
```

| Field | Meaning |
|-------|---------|
| **cluster** | API server URL + CA cert |
| **user** | Credentials (cert, token, or exec plugin) |
| **context** | Binds a cluster + user + optional default namespace |

Verify connectivity:

```bash
kubectl cluster-info
kubectl get nodes
```

## Shell setup

```bash
# Autocomplete (bash)
source <(kubectl completion bash)
echo 'source <(kubectl completion bash)' >> ~/.bashrc

# Alias
alias k=kubectl
complete -o default -F __start_kubectl k

# Context/namespace shortcuts (bash)
alias kx='f() { [ "$1" ] && kubectl config use-context $1 || kubectl config current-context; }; f'
alias kn='f() { [ "$1" ] && kubectl config set-context --current --namespace $1 || kubectl config view --minify | grep namespace; }; f'
```

## When to use which command

| Task | Command |
|------|---------|
| Install / verify kubectl | `kubectl version --client` |
| Switch cluster | `kubectl config use-context <ctx>` or `kubectx` |
| Switch namespace | `kubectl config set-context --current --namespace=<ns>` or `kubens <ns>` |
| Deploy from YAML | `kubectl apply -f manifest.yaml` |
| Deploy with Kustomize | `kubectl apply -k overlays/production/` |
| Preview without applying | `kubectl apply -f manifest.yaml --dry-run=client -o yaml` |
| See what would change | `kubectl diff -f manifest.yaml` |
| List pods | `kubectl get pods` / `kubectl get po -A` |
| Pod details + events | `kubectl describe pod <name>` |
| Pod logs (follow) | `kubectl logs -f <pod>` |
| Previous container logs | `kubectl logs <pod> --previous` |
| Shell into pod | `kubectl exec -it <pod> -- /bin/sh` |
| Port-forward to pod | `kubectl port-forward pod/<pod> 8080:80` |
| Port-forward to service | `kubectl port-forward svc/<svc> 8080:80` |
| Copy files to/from pod | `kubectl cp local.txt <pod>:/tmp/` |
| Scale deployment | `kubectl scale deployment/<name> --replicas=3` |
| Rolling update image | `kubectl set image deployment/<name> <container>=<image>:<tag>` |
| Rollout status | `kubectl rollout status deployment/<name>` |
| Rollback deployment | `kubectl rollout undo deployment/<name>` |
| Delete resource | `kubectl delete -f manifest.yaml` or `kubectl delete pod <name>` |
| Delete by label | `kubectl delete pods -l app=nginx` |
| Explain resource fields | `kubectl explain pod.spec.containers` |
| List API resources | `kubectl api-resources` |
| Check permissions | `kubectl auth can-i create pods` |
| Node metrics | `kubectl top nodes` (requires metrics-server) |
| Pod metrics | `kubectl top pods` |
| Debug pod | `kubectl debug <pod> -it --image=busybox` |
| Debug node | `kubectl debug node/<node> -it --image=busybox` |
| Drain node for maintenance | `kubectl drain <node> --ignore-daemonsets` |
| Cordon / uncordon node | `kubectl cordon <node>` / `kubectl uncordon <node>` |
| Export cluster state | `kubectl cluster-info dump` |

## kubectl command groups

### Basic (create, expose, run)

```bash
kubectl create deployment nginx --image=nginx:1.27
kubectl create job hello --image=busybox:1.36 -- echo "Hello World"
kubectl create cronjob hello --image=busybox --schedule="*/5 * * * *" -- echo hi
kubectl expose deployment nginx --port=80 --type=LoadBalancer
kubectl run -it --rm debug --image=busybox --restart=Never -- sh
```

### Apply and manage (production)

```bash
kubectl apply -f ./manifests/
kubectl apply -f https://example.com/manifest.yaml
kubectl apply -f - <<EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-config
data:
  key: value
EOF

kubectl diff -f deployment.yaml
kubectl replace --force -f pod.yaml          # delete + recreate (causes outage)
kubectl edit deployment/nginx                # open in $EDITOR
kubectl patch deployment nginx -p '{"spec":{"replicas":3}}'
```

### Get, describe, watch

```bash
kubectl get pods -o wide
kubectl get pods -A -o custom-columns=NAME:.metadata.name,STATUS:.status.phase
kubectl get pods -l app=nginx --field-selector=status.phase=Running
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl get events --types=Warning
kubectl get deploy nginx-deployment --subresource=status
kubectl get pods -w                            # watch mode
```

### Output formats (for scripts)

| Flag | Use |
|------|-----|
| `-o yaml` | Full object as YAML |
| `-o json` | Full object as JSON |
| `-o name` | `resource/name` only |
| `-o wide` | Extra columns (node, IP) |
| `-o jsonpath='{.items[*].metadata.name}'` | Extract fields |
| `-o custom-columns=NAME:.metadata.name` | Custom table |

Scripting conventions ([usage conventions](https://kubernetes.io/docs/reference/kubectl/conventions/)):

- Use machine-readable output (`-o json`, `-o name`, `-o yaml`)
- Fully qualify API versions in scripts: `deployments.apps/nginx` not just `deployment/nginx`
- Do not rely on implicit namespace or context in automation

### Rollouts

```bash
kubectl set image deployment/frontend www=nginx:1.28
kubectl rollout status -w deployment/frontend
kubectl rollout history deployment/frontend
kubectl rollout undo deployment/frontend
kubectl rollout undo deployment/frontend --to-revision=2
kubectl rollout restart deployment/frontend
```

### Logs and exec

```bash
kubectl logs deploy/my-app
kubectl logs deploy/my-app -c sidecar --tail=100
kubectl logs -f -l app=my-app --all-containers
kubectl exec deploy/my-app -- ls /
kubectl exec -it my-pod -c my-container -- /bin/bash
kubectl attach my-pod -i
```

### Labels, annotations, scale

```bash
kubectl label pods my-pod env=prod
kubectl label pods my-pod env-                    # remove label
kubectl annotate pods my-pod desc="my app"
kubectl scale --replicas=5 deployment/nginx
kubectl autoscale deployment nginx --min=2 --max=10 --cpu=80
```

### Namespaces and contexts

```bash
kubectl create namespace staging
kubectl get all -n staging
kubectl -n staging get pods
kubectl config set-context --current --namespace=staging
```

### Cluster and node operations

```bash
kubectl get nodes
kubectl describe node <node>
kubectl top node <node>
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>
kubectl taint nodes <node> dedicated=special:NoSchedule
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
```

### Auth and debugging

```bash
kubectl auth can-i create deployments --namespace=prod
kubectl auth can-i '*' '*' --all-namespaces
kubectl api-versions
kubectl api-resources --namespaced=true
kubectl api-resources --verbs=list,get
kubectl explain deployment.spec --recursive
kubectl version
kubectl cluster-info dump --output-directory=/tmp/cluster-state
```

Verbosity for debugging API calls: `kubectl get pods -v=8` (up to `-v=9` shows full HTTP bodies).

## Docker → kubectl mapping

| Docker | kubectl |
|--------|---------|
| `docker run -d nginx` | `kubectl create deployment nginx --image=nginx` |
| `docker ps` | `kubectl get pods` |
| `docker logs -f <id>` | `kubectl logs -f <pod>` |
| `docker exec -it <id> sh` | `kubectl exec -it <pod> -- sh` |
| `docker stop/rm <id>` | `kubectl delete deployment <name>` (deleting pod alone respawns it) |
| `docker version` | `kubectl version` |
| `docker info` | `kubectl cluster-info` |

Full mapping: [kubectl for Docker Users](https://kubernetes.io/docs/reference/kubectl/docker-cli-to-kubectl/).

## Kustomize (built into kubectl)

```bash
kubectl kustomize overlays/production/     # render YAML
kubectl apply -k overlays/production/      # render + apply
kubectl version --client                     # shows embedded Kustomize version
```

Kustomize uses a `kustomization.yaml` with `resources`, `patches`, `configMapGenerator`, and `images` overrides. Docs: [kustomize.io](https://kubectl.docs.kubernetes.io/guides/introduction/kustomize/).

## Related CLI tools

| Tool | Purpose | Install |
|------|---------|---------|
| **helm** | Package manager — install/upgrade/rollback charts | `brew install helm` |
| **kubectx** | Fast context (cluster) switching | `brew install kubectx` or `kubectl krew install ctx` |
| **kubens** | Fast namespace switching | `brew install kubectx` or `kubectl krew install ns` |
| **krew** | kubectl plugin manager | [krew.sigs.k8s.io](https://krew.sigs.k8s.io/) |
| **stern** | Tail logs from multiple pods | `kubectl krew install stern` |
| **k9s** | Terminal UI for cluster exploration | `brew install k9s` |
| **kind** | Local clusters in Docker | `brew install kind` |
| **minikube** | Local single-node cluster | [minikube.sigs.k8s.io](https://minikube.sigs.k8s.io/docs/start/) |
| **kubectl-convert** | Convert manifests between API versions | [install plugin](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-kubectl-convert-plugin) |
| **kubelogin** | Azure AKS auth | `az aks install-cli` |
| **gke-gcloud-auth-plugin** | GKE auth | `gcloud components install gke-gcloud-auth-plugin` |

### Helm essentials

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm search repo nginx
helm install my-nginx bitnami/nginx
helm list
helm upgrade my-nginx bitnami/nginx --set replicaCount=3
helm rollback my-nginx 1
helm uninstall my-nginx
```

Charts on [Artifact Hub](https://artifacthub.io/).

### kubectx / kubens

```bash
kubectx                          # list contexts
kubectx prod-cluster             # switch context
kubectx -                        # switch to previous context
kubens staging                   # switch namespace
kubens -                         # previous namespace
```

### stern (multi-pod logs)

```bash
stern nginx                      # all pods matching "nginx"
stern -n kube-system coredns     # filter by namespace
stern app --since 1h --tail 50
```

## Troubleshooting workflow

```bash
# 1. What is wrong?
kubectl get pods -n <ns>
kubectl describe pod <pod> -n <ns>          # Events section is key

# 2. Why is it crashing?
kubectl logs <pod> -n <ns>
kubectl logs <pod> -n <ns> --previous       # last crashed instance
kubectl logs <pod> -c <container> -n <ns>

# 3. Can I reach it?
kubectl get svc -n <ns>
kubectl get endpoints -n <ns>
kubectl port-forward svc/<svc> 8080:80 -n <ns>

# 4. Is it a permissions issue?
kubectl auth can-i <verb> <resource> -n <ns>

# 5. What changed?
kubectl rollout history deployment/<name> -n <ns>
kubectl diff -f deployment.yaml
```

| Symptom | Likely cause | Check |
|---------|--------------|-------|
| `Pending` | No schedulable node, PVC pending, taints | `kubectl describe pod` |
| `CrashLoopBackOff` | App exits on start, bad command, probe failure | `kubectl logs --previous` |
| `ImagePullBackOff` | Wrong image, missing pull secret | `kubectl describe pod` → Events |
| `CreateContainerConfigError` | Missing ConfigMap/Secret reference | `kubectl describe pod` |
| `OOMKilled` | Memory limit too low | `kubectl describe pod` → Last State |
| `Forbidden` | RBAC denial | `kubectl auth can-i` |
| `connection refused` | Wrong context, cluster down | `kubectl config current-context` |

## Common issues

| Problem | Solution |
|---------|----------|
| `The connection to the server ... was refused` | Start local cluster (`minikube start`) or fix kubeconfig context |
| `error: You must be logged in` / `No Auth Provider Found` | Install cloud auth plugin (GKE/AKS) or refresh credentials |
| `error: the server doesn't have a resource type` | Wrong API version or CRD not installed — `kubectl api-resources` |
| Editing Deployment recreates pods unexpectedly | Normal — use `kubectl rollout status` to watch |
| `kubectl cp` fails | Container image needs `tar` binary |
| Script output changes between runs | Use `-o json` and fully qualified resource names |
| Accidental wrong cluster | Use `kubectx` with prompt in shell (`kube-ps1`); confirm with `kubectl config current-context` |

## Quick reference (most-used)

```bash
# Deploy
kubectl apply -f .
kubectl apply -k .

# Inspect
kubectl get all -n <ns>
kubectl describe pod <pod>
kubectl logs -f <pod>
kubectl exec -it <pod> -- sh

# Update
kubectl set image deployment/<name> <ctr>=<image>:<tag>
kubectl rollout status deployment/<name>
kubectl rollout undo deployment/<name>

# Scale & delete
kubectl scale deployment/<name> --replicas=3
kubectl delete -f .
kubectl delete pod <pod> --grace-period=0 --force   # last resort

# Cluster
kubectl get nodes
kubectl top pods
kubectl cluster-info
```

Full cheat sheet: [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/).

## References

- [kubectl overview](https://kubernetes.io/docs/reference/kubectl/)
- [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [kubectl generated command reference](https://kubernetes.io/docs/reference/kubectl/generated/)
- [kubectl usage conventions](https://kubernetes.io/docs/reference/kubectl/conventions/)
- [kubectl for Docker Users](https://kubernetes.io/docs/reference/kubectl/docker-cli-to-kubectl/)
- [Install kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
- [Configure access to clusters](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)
- [Kubectl Book](https://kubectl.docs.kubernetes.io/)
- [Helm documentation](https://helm.sh/docs/)
- [kubectx/kubens](https://github.com/ahmetb/kubectx)
- [Krew (kubectl plugins)](https://krew.sigs.k8s.io/)
- [Concepts → kubernetes.md](kubernetes.md)
