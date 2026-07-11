# Kubernetes

Reference for Kubernetes concepts, architecture, and core resources. Use this file for mental models and vocabulary; for day-to-day commands see [kubernetes-cli.md](kubernetes-cli.md) or the one-page [kubernetes-cheatsheet.md](kubernetes-cheatsheet.md).

Official docs: [kubernetes.io/docs](https://kubernetes.io/docs/home/). Current stable docs target Kubernetes v1.36 (check with `kubectl version`).

## Key facts

- Kubernetes (K8s) is an open-source platform for managing containerized workloads with declarative configuration and automation
- Google open-sourced Kubernetes in 2014; the name comes from Greek *helmsman/pilot* — K8s abbreviates the eight letters between K and s
- Kubernetes is **not** a PaaS, CI/CD system, or built-in database/middleware layer — it provides composable building blocks
- Kubernetes is **not** traditional orchestration (sequential A→B→C workflows); it continuously reconciles *desired state* toward *actual state*
- The control plane exposes the Kubernetes API; `kubectl` and other clients talk to that API
- Workloads run on **nodes** (worker machines); the control plane schedules **pods** onto nodes
- A **pod** is the smallest deployable unit — one or more containers sharing network and storage
- **Namespaces** provide soft multi-tenancy and resource isolation within a cluster
- **Labels** and **selectors** connect resources (e.g. a Service routes to Pods with matching labels)
- **Controllers** (Deployment, ReplicaSet, StatefulSet, DaemonSet, Job, CronJob) reconcile desired replica counts and rollout behavior
- **Services** provide stable network endpoints and load balancing to pods
- **Ingress** (and Gateway API) expose HTTP/S routes from outside the cluster to services
- **ConfigMaps** and **Secrets** inject configuration without baking it into container images
- **PersistentVolume** / **PersistentVolumeClaim** provide durable storage decoupled from pod lifecycle
- **RBAC** (Roles, ClusterRoles, RoleBindings, ClusterRoleBindings) controls who can do what via the API
- **Helm** packages applications as charts; **Kustomize** overlays YAML without templating (built into kubectl)

## What Kubernetes provides

| Capability | Mechanism |
|------------|-----------|
| Service discovery & load balancing | Services, DNS (CoreDNS), kube-proxy |
| Storage orchestration | PV, PVC, StorageClass, CSI drivers |
| Automated rollouts & rollbacks | Deployments, ReplicaSets, `kubectl rollout` |
| Bin packing / scheduling | Scheduler places pods on nodes by resources and constraints |
| Self-healing | Restart failed containers; replace pods; respect readiness probes |
| Secret & config management | Secrets, ConfigMaps, mounted volumes or env vars |
| Horizontal scaling | `kubectl scale`, HPA (Horizontal Pod Autoscaler) |
| Batch workloads | Job, CronJob |

## Cluster architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Control plane                            │
│  API server │ etcd │ scheduler │ controller-manager          │
└──────────────────────────┬──────────────────────────────────┘
                           │ Kubernetes API
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │  Node   │        │  Node   │        │  Node   │
   │ kubelet │        │ kubelet │        │ kubelet │
   │ kube-   │        │ kube-   │        │ kube-   │
   │ proxy   │        │ proxy   │        │ proxy   │
   │  Pods   │        │  Pods   │        │  Pods   │
   └─────────┘        └─────────┘        └─────────┘
```

| Component | Role |
|-----------|------|
| **kube-apiserver** | Front end for the Kubernetes API; all clients and components communicate here |
| **etcd** | Consistent, highly available key-value store for all cluster data |
| **kube-scheduler** | Assigns pods to nodes based on resources, affinity, taints/tolerations |
| **kube-controller-manager** | Runs controller loops (Deployment, Node, ServiceAccount, etc.) |
| **cloud-controller-manager** | Cloud-specific controllers (LB, routes, volumes) when running on a cloud |
| **kubelet** | Agent on each node; ensures containers in pod specs are running and healthy |
| **kube-proxy** | Network rules on each node for Service IP routing and load balancing |
| **Container runtime** | containerd, CRI-O, etc. — actually runs containers |

## Core resource types

| Kind | Short | Namespaced | Purpose |
|------|-------|------------|---------|
| Pod | `po` | yes | One or more containers; atomic scheduling unit |
| Deployment | `deploy` | yes | Declarative updates for ReplicaSets and pods |
| ReplicaSet | `rs` | yes | Maintains a stable set of replica pods |
| StatefulSet | `sts` | yes | Pods with stable identity and ordered deployment |
| DaemonSet | `ds` | yes | One pod per node (agents, log collectors) |
| Job | `job` | yes | Run pods to completion |
| CronJob | `cj` | yes | Scheduled jobs |
| Service | `svc` | yes | Stable network endpoint for pods |
| Ingress | `ing` | yes | HTTP/S routing to services |
| ConfigMap | `cm` | yes | Non-sensitive configuration data |
| Secret | — | yes | Sensitive data (base64-encoded at rest) |
| Namespace | `ns` | no (is a scope) | Virtual cluster subdivision |
| Node | `no` | no | Worker machine |
| PersistentVolume | `pv` | no | Cluster storage resource |
| PersistentVolumeClaim | `pvc` | yes | Pod request for storage |
| ServiceAccount | `sa` | yes | Identity for pods accessing the API |

Run `kubectl api-resources` for the full list on your cluster version.

## Declarative vs imperative

| Style | Example | When to use |
|-------|---------|-------------|
| **Declarative** (preferred) | `kubectl apply -f deployment.yaml` | Production, GitOps, reproducible infra |
| **Imperative** | `kubectl create deployment nginx --image=nginx` | Quick experiments, learning |
| **Imperative + dry-run** | `kubectl create deployment nginx --image=nginx --dry-run=client -o yaml` | Generate starter YAML |

Production best practice: store manifests in version control and use `kubectl apply` (or GitOps tools like Argo CD / Flux).

## Workload lifecycle mental model

1. Write a manifest (YAML/JSON) describing desired state
2. `kubectl apply -f manifest.yaml` → API server stores spec in etcd
3. Controllers observe the spec and create/update child resources
4. Scheduler assigns pods to nodes; kubelet starts containers
5. Probes (liveness, readiness, startup) determine health and traffic routing
6. Changes trigger rolling updates; failures trigger restarts or rollbacks

## Probes

| Probe | Purpose |
|-------|---------|
| **Liveness** | Restart container if unhealthy |
| **Readiness** | Remove pod from Service endpoints until ready |
| **Startup** | Disable liveness/readiness until slow-starting app is up |

## Networking basics

- Every pod gets its own IP; pods can reach each other without NAT
- **ClusterIP** (default): internal-only service IP
- **NodePort**: expose on each node's IP at a static port
- **LoadBalancer**: provision external LB (cloud integration)
- **ExternalName**: CNAME to external DNS name
- **NetworkPolicy**: firewall rules between pods (requires CNI support)

## Security basics

- **RBAC**: least-privilege access for users and service accounts
- **Pod Security Standards** / admission: restrict privileged pods, host namespaces, etc.
- **Secrets**: not encryption at rest by default — enable encryption at rest in etcd for production
- **ServiceAccount tokens**: mounted automatically in pods; scoped by RBAC bindings
- Cloud auth: GKE uses `gke-gcloud-auth-plugin`; AKS uses `kubelogin` (built-in cloud auth removed from kubectl in 1.26+)

## Local development clusters

| Tool | Command | Notes |
|------|---------|-------|
| **minikube** | `minikube start` | Local single-node cluster; [docs](https://minikube.sigs.k8s.io/docs/) |
| **kind** | `kind create cluster` | Kubernetes-in-Docker; good for CI |
| **k3d** | `k3d cluster create` | Lightweight k3s in Docker |

After starting a local cluster, verify with `kubectl cluster-info` and `kubectl get nodes`.

## Common issues

| Problem | Solution |
|---------|----------|
| `connection refused` on `kubectl cluster-info` | No cluster or wrong kubeconfig context; run `kubectl config get-contexts` |
| Pod stuck `Pending` | Insufficient resources, taints, PVC not bound — `kubectl describe pod <name>` |
| Pod `CrashLoopBackOff` | App error — `kubectl logs <pod> --previous`; check liveness probe |
| Pod `ImagePullBackOff` | Wrong image name/tag or missing registry credentials |
| Service unreachable | Check selector labels match pod labels; verify readiness probes |
| `Forbidden` errors | RBAC — `kubectl auth can-i <verb> <resource>` |
| Wrong namespace | `kubectl config set-context --current --namespace=<ns>` or `-n <ns>` |
| Client/server version skew | Keep kubectl within one minor version of the cluster |

## When to read which doc

| Task or question | Start here |
|------------------|------------|
| Install kubectl | [Install kubectl (Linux)](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/) |
| Day-to-day CLI commands | [kubernetes-cli.md](kubernetes-cli.md) |
| kubectl quick reference | [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/) |
| Docker → kubectl mapping | [kubectl for Docker Users](https://kubernetes.io/docs/reference/kubectl/docker-cli-to-kubectl/) |
| Cluster components | [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/) |
| Workloads (Deployments, etc.) | [Workloads](https://kubernetes.io/docs/concepts/workloads/) |
| Services & networking | [Services, Load Balancing, and Networking](https://kubernetes.io/docs/concepts/services-networking/) |
| Storage | [Storage](https://kubernetes.io/docs/concepts/storage/) |
| Security | [Security](https://kubernetes.io/docs/concepts/security/) |
| Helm charts | [helm.sh/docs](https://helm.sh/docs/) |
| Kustomize | [kubectl book — kustomize](https://kubectl.docs.kubernetes.io/guides/introduction/kustomize/) |

## References

- [Kubernetes documentation](https://kubernetes.io/docs/home/)
- [Kubernetes concepts overview](https://kubernetes.io/docs/concepts/overview/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
- [kubectl command reference](https://kubernetes.io/docs/reference/kubectl/generated/)
- [Helm](https://helm.sh/docs/)
- [Kustomize](https://kubectl.docs.kubernetes.io/guides/introduction/kustomize/)
- [minikube](https://minikube.sigs.k8s.io/docs/)
- [kind](https://kind.sigs.k8s.io/)
- [Artifact Hub (Helm charts)](https://artifacthub.io/)
