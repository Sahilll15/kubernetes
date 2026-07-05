# Kubernetes in One Day — Topic Roadmap

**Goal:** build the complete mental model + meet every core object in ~8.5 focused hours. Concepts over internals; deep dives later. Visual page: `../index.html`.

> **The one idea:** Kubernetes is **declarative** — you submit a *desired state*, and controllers **continuously reconcile** reality toward it. Every object is a variation on that loop.

---

## Block 0 — Containers & the problem (~30 min)
- Containers recap (images vs containers, why Docker packages app + deps) — the one prerequisite.
- The orchestration problem: many containers across many machines (schedule, heal, scale, network, update).
- What K8s is: open-source container orchestrator running your desired state.
- K8s vs Docker/Compose/Swarm.

## Block 1 — Cluster architecture (~60 min)
- Control plane (brain) vs worker nodes (muscle).
- Control plane: **API server** (front door), **etcd** (state DB), **scheduler** (places pods), **controller manager** (reconcile loops).
- Node: **kubelet** (runs pods), **kube-proxy** (networking), **container runtime** (containerd).
- Reconciliation loop; **kubectl** talks to the API — everything is an API object.
- Flow: `kubectl apply` → control plane stores + reconciles → kubelet runs pods on nodes.

## Block 2 — Workload objects (~120 min) — the heart
- **Pod** — smallest unit; 1+ containers sharing net/storage; ephemeral.
- **ReplicaSet** — keeps N pods alive (managed by Deployments).
- **Deployment** — the one you use: rolling updates, rollbacks, scale stateless apps.
- **Labels & selectors** — tags that glue objects (Service → pods).
- **Namespaces** — logical partitions.
- **StatefulSet** — stable identity + storage (databases).
- **DaemonSet** — one pod per node (agents).
- **Job / CronJob** — finite / scheduled tasks.
- Differentiate: Deployment (stateless) · StatefulSet (stable identity+storage) · DaemonSet (per node) · Job/CronJob (finite).

## Block 3 — Networking & exposure (~75 min)
- Pod network model: each pod gets an IP (flat network via CNI); pod IPs are ephemeral → need Services.
- **Service** — stable address + load balancing over pods (label selector).
- Service types: **ClusterIP** (internal) · **NodePort** (port on nodes) · **LoadBalancer** (cloud LB) · **ExternalName** (DNS alias).
- **Ingress + Ingress Controller** — HTTP(S) routing by host/path; one entry point.
- **CoreDNS** — in-cluster DNS.
- Differentiate: Service = stable internal endpoint · Ingress = HTTP router to outside. Reach: ClusterIP → NodePort → LoadBalancer.

## Block 4 — Configuration & storage (~60 min)
- **ConfigMap** — non-sensitive config (env vars/files).
- **Secret** — sensitive values (base64, not encrypted by default — caveat).
- **Volumes** — ephemeral (`emptyDir`) vs persistent; `hostPath` exists (avoid in prod).
- **PV / PVC / StorageClass** — PV = the actual disk (supply); PVC = pod's request (demand); StorageClass = dynamic provisioning factory.

## Block 5 — Scheduling, health, scaling (~60 min)
- **Requests & limits** — CPU/mem ask vs ceiling; drives scheduling.
- **Probes** — liveness (restart if dead) · readiness (hold traffic) · startup (slow starters).
- Self-healing — restart policies + controllers replace failed pods.
- **HPA** — scale pods by metrics; Cluster Autoscaler scales nodes (concept).
- Placement — nodeSelector, affinity/anti-affinity, taints & tolerations.

## Block 6 — Security basics (~45 min)
- AuthN (who you are) vs AuthZ (what you can do).
- **RBAC**: Role/ClusterRole (permissions) + RoleBinding/ClusterRoleBinding (who gets them). Role = namespaced, ClusterRole = cluster-wide.
- **ServiceAccounts** — identities for workloads (not humans).
- **Admission controllers** — validate/mutate requests before storage (concept).
- **Network Policies** — restrict pod-to-pod traffic.

## Block 7 — Operating & packaging (~60 min)
- Manifest structure: `apiVersion`, `kind`, `metadata`, `spec`.
- kubectl essentials: `get`/`describe`, `apply -f`, `logs`, `exec -it`, `port-forward`, `rollout status`/`undo`.
- Rolling updates & rollbacks (Deployments).
- **Helm** — package manager: charts, releases, values.
- **Kustomize** — env overlays (concept).
- **GitOps / ArgoCD** — Git is source of truth; controller syncs cluster to repo.

## Block 8 — Ecosystem (name-check, ~15 min)
- Managed K8s: EKS / GKE / AKS.
- Observability: metrics-server, Prometheus + Grafana.
- CRDs & Operators — extend K8s (concept only day 1).

---

## What to skip on day 1
Installing a cluster from scratch (kubeadm), CNI internals, writing custom controllers/operators, etcd tuning, kube-proxy iptables/IPVS. Learn what they *are*, not the internals. Do run a local cluster (**minikube** or **kind**) and deploy a Pod → Deployment → Service by hand — that hour cements the most.

## The spine to remember
**Pod → Deployment → Service → Ingress → ConfigMap/Secret → PVC → RBAC → Helm.** Everything else attaches to these eight.

> Maps to UDAAN Batch 11 K8s module (see [[Syllabus]]): RBAC/service accounts/admission controllers, PV/PVC/StorageClass, Helm, ArgoCD & GitOps.
