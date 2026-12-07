# 1.2 Architecture

## Table of Contents
1. [Big picture](#1-big-picture)
2. [Control plane components](#2-control-plane-components)
3. [Node components](#3-node-components)
4. [The three interfaces: CRI, CNI, CSI](#4-the-three-interfaces-cri-cni-csi)
5. [Add-ons](#5-add-ons)
6. [Full request flow](#6-full-request-flow-kubectl-apply-to-running-container)
7. [Design principles](#7-design-principles-worth-memorising)
8. [Labs](#8-labs)
9. [Common mistakes](#9-common-mistakes-and-misconceptions)
10. [Self-check](#10-self-check-questions)

> Labs need a running cluster. If you don't have one, do [1.4](../1.4-local-cluster-setup/README.md) first (about 30 minutes).

---

## 1. Big picture

```
┌──────────────────────────── CONTROL PLANE ─────────────────────────────┐
│                                                                         │
│   ┌──────────────┐     ┌──────────┐      ┌───────────────────────────┐  │
│   │ kube-        │◀───▶│  etcd    │      │ kube-controller-manager   │  │
│   │ apiserver    │     │ (state)  │      │ (Deployment, Node, Job…   │  │
│   │ (front door) │     └──────────┘      │  controllers)             │  │
│   └──▲───▲───▲───┘                       └───────────────────────────┘  │
│      │   │   │         ┌──────────────┐  ┌───────────────────────────┐  │
│      │   │   └─────────│ kube-        │  │ cloud-controller-manager  │  │
│      │   │             │ scheduler    │  │ (cloud LB, nodes, routes) │  │
│      │   │             └──────────────┘  └───────────────────────────┘  │
└──────┼───┼──────────────────────────────────────────────────────────────┘
       │   │ every component talks ONLY to the API server
┌──────┼───┼──────── WORKER NODE (×N) ────────────────────────────────────┐
│      │   │                                                              │
│  ┌───▼───▼───┐   ┌────────────┐   ┌──────────────────────────────────┐  │
│  │  kubelet  │──▶│ container  │──▶│  Pod  Pod  Pod  (your containers)│  │
│  │ (node     │   │ runtime    │   └──────────────────────────────────┘  │
│  │  agent)   │   │(containerd)│                                         │
│  └───────────┘   └────────────┘   ┌────────────┐                        │
│                                   │ kube-proxy │ (Service networking)   │
│                                   └────────────┘                        │
└─────────────────────────────────────────────────────────────────────────┘
        ▲
        │ kubectl / CI / dashboards / your code (all use the REST API)
      YOU
```

### Key insight
The **API server is the only component that talks to etcd**, and **every other component talks only to the API server**. Components never call each other directly. They *watch* the API server for changes and react. This hub-and-spoke design is why Kubernetes is easy to extend.

---

## 2. Control plane components

The control plane makes global decisions and detects and responds to cluster events. In production it runs on dedicated machines, replicated (usually 3) for high availability. In managed clouds (EKS/GKE/AKS), the provider runs it for you.

### 2.1 kube-apiserver: the front door

**What it is:** A REST API server. The single entry point to the cluster. `kubectl`, the scheduler, the kubelets, controllers and your own tools all use it.

**What it does, in order, for each request:**
```
Request ─▶ 1. Authentication  (Who are you?)
        ─▶ 2. Authorization   (Are you allowed to do this?)       [RBAC]
        ─▶ 3. Admission       (Mutate / validate the object)      [webhooks, policies]
        ─▶ 4. Validation      (Is the object schema-valid?)
        ─▶ 5. Persist to etcd (the only component that does this)
        ─▶ 6. Respond; notify watchers
```
- **Authentication:** client certs, bearer tokens, ServiceAccount tokens, OIDC.
- **Authorization:** RBAC (Role-Based Access Control), plus Node authorizer and webhooks.
- **Admission controllers:** *Mutating* (e.g. inject default values or sidecars) run first, then *Validating* (e.g. reject a privileged Pod).
- **Watch mechanism:** clients open a long-lived HTTP stream and get pushed events (`ADDED`, `MODIFIED`, `DELETED`). This is how everything stays in sync without polling.
- **Stateless:** can be scaled horizontally behind a load balancer. All state is in etcd.
- **Serves** OpenAPI schema, which powers `kubectl explain` and validation.

### 2.2 etcd: the memory

**What it is:** A distributed, consistent, highly available **key-value store**. It holds **all cluster state**: every object (Pods, Deployments, Secrets, ConfigMaps…).

- Uses the **Raft** consensus algorithm. Needs a **quorum** (majority) of members to accept writes. With 3 members you can lose 1; with 5 you can lose 2. Always use an odd number.
- Keys look like `/registry/pods/default/my-pod`.
- Only the API server talks to it, over mTLS.
- **If etcd is lost and not backed up, the cluster state is gone.** (Your running containers keep running for a while, but you can't manage them.) Backing up etcd is a core production task (Phase 11).
- Performance-sensitive: needs fast disks (SSD), low latency between members.
- Secrets are stored in etcd, **base64-encoded, not encrypted by default**. Enable encryption at rest (Phase 7).

### 2.3 kube-scheduler: the matchmaker

**What it does:** Watches for Pods that have **no node assigned** (`spec.nodeName` empty), and picks the best node. It **does not run** the Pod. It only writes the decision (a *binding*) to the API server.

**Two phases:**
1. **Filtering (predicates):** remove nodes that *can't* run the Pod:
   - Not enough CPU/memory (based on **requests**, not actual usage)
   - Node has a taint the Pod doesn't tolerate
   - Doesn't match `nodeSelector` or affinity
   - Requested port or volume not available
2. **Scoring (priorities):** rank the remaining nodes (spread Pods, prefer nodes that already have the image, balanced resource usage, affinity preferences…). Highest score wins; ties are broken randomly.

If no node passes filtering, the Pod stays `Pending` with an event explaining why (`0/3 nodes are available: 3 Insufficient cpu`). You'll see that often.

### 2.4 kube-controller-manager: the autopilot

**What it is:** One binary running **many controllers**, each a control loop watching one kind of resource and driving actual state toward desired state.

| Controller | Job |
|---|---|
| **Deployment** | Creates/updates ReplicaSets for rollouts |
| **ReplicaSet** | Ensures N Pods exist |
| **Node** | Notices nodes going down (heartbeat), marks `NotReady`, evicts Pods |
| **Job / CronJob** | Runs Pods to completion / on a schedule |
| **EndpointSlice** | Maps Services to the Pod IPs behind them |
| **ServiceAccount / Token** | Creates default ServiceAccounts and tokens |
| **Namespace** | Cleans up when a namespace is deleted |
| **PersistentVolume** | Binds PVCs to PVs |
| **StatefulSet, DaemonSet, HPA…** | Manage their own resource types |

The pattern is always the same (more in [1.3](../1.3-declarative-model-and-reconciliation/README.md)):
```
loop forever:
    observe actual state
    compare with desired state
    act to reduce the difference
```

### 2.5 cloud-controller-manager (cloud clusters only)

Splits cloud-specific logic from core Kubernetes. Contains controllers that talk to your cloud's API:
- **Node controller:** checks if a VM that stopped responding was deleted in the cloud.
- **Route controller:** sets up network routes.
- **Service controller:** creates a cloud **load balancer** when you create a `Service` of type `LoadBalancer`.

On local clusters (kind, minikube) and bare metal, it's absent.

---

## 3. Node components

These run on **every** node (including control-plane nodes in many setups).

### 3.1 kubelet: the node agent

The most important node component. A process (a systemd service, **not** a container) that:
- **Registers** the node with the API server.
- **Watches** the API server for Pods assigned to its node.
- Tells the **container runtime** (via CRI) to pull images and start/stop containers.
- Calls the **CNI** plugin for Pod networking, and **CSI** for volumes.
- Runs **probes** (liveness/readiness/startup) and restarts failing containers.
- **Reports** Pod and node status back (CPU/memory, conditions, heartbeat via `Lease` objects).
- Enforces **resource limits** (via cgroups) and handles **eviction** under node pressure.
- Runs **static Pods** from `/etc/kubernetes/manifests` (how kubeadm runs the control plane itself).

If the kubelet dies, the node turns `NotReady` and its Pods are eventually rescheduled elsewhere.

### 3.2 kube-proxy: Service networking

Runs on each node and implements the **Service** abstraction (virtual IPs):
- Watches Services and EndpointSlices.
- Programs the node's kernel so traffic to a Service's ClusterIP is load-balanced to one of the backing Pod IPs.
- **Modes:** `iptables` (default), `ipvs` (faster at scale), `nftables` (newer). Some CNIs (e.g. Cilium) can replace kube-proxy entirely using eBPF.
- It is **not** a real proxy in the data path in iptables/IPVS mode. It only writes rules. The kernel does the forwarding.

### 3.3 Container runtime

The software that actually runs containers. Kubernetes talks to it through the **CRI**.
- **containerd** (most common; default in kind, EKS, GKE, AKS)
- **CRI-O** (lightweight, used by OpenShift)
- Under them, a low-level runtime (**runc**) creates the Linux namespaces and cgroups.
- **Docker Engine** is no longer supported directly (since v1.24), but images built with Docker run fine.

Node-level debugging tool: `crictl` (like `docker` CLI but for CRI).

---

## 4. The three interfaces: CRI, CNI, CSI

Kubernetes defines **plug-in interfaces** so vendors can supply implementations:

| Interface | Stands for | Purpose | Examples |
|---|---|---|---|
| **CRI** | Container Runtime Interface | kubelet ↔ runtime | containerd, CRI-O |
| **CNI** | Container Network Interface | Pod networking: assigns Pod IPs, wires up routes | Calico, Cilium, Flannel, Weave |
| **CSI** | Container Storage Interface | Provision/attach/mount volumes | AWS EBS CSI, GCE PD, Ceph, Longhorn |

**Why it matters:** Kubernetes does not ship its own network or storage. **A cluster without a CNI plugin has Nodes stuck `NotReady` and Pods stuck `ContainerCreating`.** (Common trap when building a cluster with kubeadm.)

---

## 5. Add-ons

Features implemented as Pods inside the cluster (usually namespace `kube-system`):
- **CoreDNS:** cluster DNS (required in practice)
- **CNI plugin** pods (e.g. `calico-node`, `kindnet`)
- **metrics-server:** resource metrics for `kubectl top` and HPA
- **Ingress controller**, **Dashboard**, logging/monitoring agents

---

## 6. Full request flow: `kubectl apply` to running container

Scenario: `kubectl apply -f deployment.yaml` (a Deployment with 2 replicas of nginx).

```
 1  kubectl reads ~/.kube/config, finds server URL + credentials
 2  kubectl sends HTTPS  POST/PATCH /apis/apps/v1/namespaces/default/deployments
 3  API server: authenticate → authorize (RBAC) → admission → validate
 4  API server writes the Deployment object to etcd. Returns 201 Created.
        ── from here, nobody has been told to "do" anything. Everyone just WATCHES. ──
 5  Deployment controller (in controller-manager) sees a new Deployment
        → creates a ReplicaSet (via API server)
 6  ReplicaSet controller sees the new ReplicaSet (replicas: 2)
        → creates 2 Pod objects (spec.nodeName is empty)
 7  Scheduler sees 2 unscheduled Pods
        → filters + scores nodes → writes binding (nodeName=worker-1 / worker-2)
 8  kubelet on worker-1 sees a Pod bound to its node
        a) asks CNI to create the Pod sandbox network and assign an IP
        b) asks CRI (containerd) to pull the image and start containers
        c) mounts volumes via CSI if needed
        d) runs probes
 9  kubelet reports Pod status (Running, IP, conditions) → API server → etcd
10  EndpointSlice controller adds the Pod IP to matching Services (once Ready)
11  kube-proxy on every node updates iptables/IPVS rules accordingly
12  Deployment/ReplicaSet controllers see 2/2 Pods ready, update status
```

**Observe this live** in Lab 1.2.3 below.

### What if something dies mid-way?
| Failure | Result |
|---|---|
| Scheduler is down | Pods stay `Pending`; running workloads unaffected. When it's back, it catches up. |
| Controller-manager is down | No new self-healing/rollouts; existing Pods keep running. |
| API server is down | `kubectl` fails; **running Pods keep running**; kubelets keep local state. |
| etcd is down | API server can't read/write; same as above. |
| kubelet is down | Node becomes `NotReady`; Pods rescheduled after the eviction timeout (about 5 minutes by default). |

The **data plane** (your running containers) is deliberately decoupled from the **control plane**.

---

## 7. Design principles worth memorising
1. **API-centric:** everything is an API object; every component is an API client.
2. **Declarative, level-triggered:** controllers react to the *current state*, not just events. They recover even if they missed an event.
3. **Loose coupling:** components communicate via the API server, not directly.
4. **Watch, don't poll.**
5. **Stateless components, stateful store:** only etcd holds state.
6. **Pluggable:** CRI, CNI, CSI, admission webhooks, CRDs.
7. **Eventual consistency:** things converge; they are not instantaneous.

---

## 8. Labs

### Lab 1.2.1: Meet the control plane
Requires a kind cluster (see 1.4).

```bash
# 1. List every component Pod
kubectl get pods -n kube-system -o wide

# Expected (names vary): etcd-*, kube-apiserver-*, kube-controller-manager-*,
# kube-scheduler-*, kube-proxy-* (one per node), coredns-* (2), kindnet-* (one per node)

# 2. Notice the node-name suffix on control-plane Pods. These are STATIC PODS.
kubectl get pod -n kube-system -l component=kube-apiserver -o yaml | head -60

# 3. Where do static Pod manifests live? Look inside the control-plane node container.
docker exec -it <cluster>-control-plane ls /etc/kubernetes/manifests
#   etcd.yaml  kube-apiserver.yaml  kube-controller-manager.yaml  kube-scheduler.yaml

# 4. Read the API server's flags
docker exec <cluster>-control-plane cat /etc/kubernetes/manifests/kube-apiserver.yaml | grep -- '--'
```
**Questions:** Which flag sets the etcd address? Which sets the Service CIDR? Which sets the authorization mode?

### Lab 1.2.2: Inspect the node components
```bash
# kubelet is a systemd service on the node (not a Pod)
docker exec <cluster>-worker systemctl status kubelet --no-pager
docker exec <cluster>-worker journalctl -u kubelet --no-pager | tail -20

# The container runtime
docker exec <cluster>-worker crictl ps          # running containers (CRI view)
docker exec <cluster>-worker crictl images      # images on the node
docker exec <cluster>-worker crictl pods        # Pod sandboxes

# kube-proxy config
kubectl -n kube-system get cm kube-proxy -o yaml | grep -i mode

# Node details: capacity, conditions, runtime version, kubelet version
kubectl describe node <cluster>-worker
kubectl get node -o wide      # note CONTAINER-RUNTIME column (containerd://…)
```
**Find in `describe node`:** `Capacity` vs `Allocatable`, `Conditions` (Ready, MemoryPressure, DiskPressure, PIDPressure), `Taints`, `Non-terminated Pods`, `Allocated resources`.

### Lab 1.2.3: Watch the full request flow live
Open **three terminals.**

```bash
# Terminal 1: watch events across the cluster
kubectl get events -w --sort-by=.metadata.creationTimestamp

# Terminal 2: watch Pods, with node and IP
kubectl get pods -o wide -w

# Terminal 3: create a Deployment
kubectl create deployment web --image=nginx:1.27 --replicas=2
```
**In Terminal 1, identify the events in order:**
`ScalingReplicaSet` (Deployment controller) → `SuccessfulCreate` (ReplicaSet controller) → `Scheduled` (scheduler) → `Pulling` / `Pulled` → `Created` → `Started` (kubelet).

**In Terminal 2, watch the status progression:** `Pending` → `ContainerCreating` → `Running`.

Now inspect who owns what:
```bash
kubectl get deployment,replicaset,pod -l app=web
kubectl get pod -l app=web -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}{"\n"}'
#  → ReplicaSet
kubectl get rs -l app=web -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}{"\n"}'
#  → Deployment
kubectl describe pod -l app=web | sed -n '/Events:/,$p'
```
**Draw** the chain: `Deployment → ReplicaSet → Pod → Container`.

### Lab 1.2.4: Look inside etcd
```bash
ETCD_POD=$(kubectl -n kube-system get pod -l component=etcd -o jsonpath='{.items[0].metadata.name}')

kubectl -n kube-system exec "$ETCD_POD" -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/pods/default --prefix --keys-only
```
You should see keys like `/registry/pods/default/web-xxxxx-yyyyy`. This is Kubernetes' entire state.

Try fetching a Secret value (it is stored in plain, base64-style form. Binary protobuf wrapped around your data):
```bash
kubectl create secret generic demo --from-literal=password=hunter2
kubectl -n kube-system exec "$ETCD_POD" -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/demo | strings
```
You should see `hunter2` in clear text. This is why encryption at rest matters (Phase 7). Delete the secret afterwards: `kubectl delete secret demo`.

### Lab 1.2.5: Break the control plane (safely)
Run on a **disposable** kind cluster.

```bash
# Part A: stop the scheduler
docker exec <cluster>-control-plane mv /etc/kubernetes/manifests/kube-scheduler.yaml /tmp/
kubectl -n kube-system get pods -l component=kube-scheduler   # disappears after a few seconds

kubectl create deployment sched-test --image=nginx
kubectl get pods -l app=sched-test            # Pending forever
kubectl describe pod -l app=sched-test | tail # no "Scheduled" event

# Existing workloads still serve traffic: the data plane is unaffected.
# Restore:
docker exec <cluster>-control-plane mv /tmp/kube-scheduler.yaml /etc/kubernetes/manifests/
kubectl get pods -l app=sched-test -w         # now it gets scheduled
```
```bash
# Part B: stop the controller-manager
docker exec <cluster>-control-plane mv /etc/kubernetes/manifests/kube-controller-manager.yaml /tmp/
kubectl delete pod -l app=web --wait=false    # delete Deployment-managed pods
kubectl get pods -l app=web                   # no replacements are created
# Restore:
docker exec <cluster>-control-plane mv /tmp/kube-controller-manager.yaml /etc/kubernetes/manifests/
kubectl get pods -l app=web -w                # self-healing resumes
```
**Takeaway:** each component has a single responsibility. Failure of one stops only *its* function.

### Lab 1.2.6: Draw it from memory
On paper or in a drawing tool (excalidraw.com), without looking:
1. Control plane (4 components + where state lives)
2. One worker node (3 components)
3. Arrows for `kubectl apply -f deployment.yaml`, numbered 1–12
Then compare with Section 6 and fix gaps. Repeat in 3 days.

---

## 9. Common mistakes and misconceptions
| Misconception | Reality |
|---|---|
| "The scheduler starts my Pod." | The scheduler only **assigns a node**. The **kubelet** starts containers. |
| "kubectl talks to nodes." | `kubectl` only talks to the **API server**. |
| "Components call each other." | They only watch/write via the API server. |
| "If the control plane dies my app dies." | Running Pods **keep running**; you just can't change anything. |
| "Secrets in etcd are encrypted." | Not by default. |
| "kube-proxy proxies all traffic." | In iptables/IPVS mode it only programs rules. |
| "Docker runs my Pods." | Usually containerd or CRI-O. |
| "Scheduling uses actual CPU usage." | It uses **requests**. |

---

## 10. Self-check questions
1. Which component is the only one that talks to etcd?
2. Name the two scheduler phases.
3. A Pod is `Pending` and has no events about a node. Which component is the likely culprit?
4. Where does `kubelet` run: as a Pod, or as a host process?
5. What happens to running Pods if the API server goes down for 10 minutes?
6. What do CRI, CNI, and CSI each plug in?
7. Why does etcd need an odd number of members?
8. Which controller creates Pods for a Deployment? (Trick: it's two.)
9. What does `cloud-controller-manager` do when you create a `type: LoadBalancer` Service?
10. In Lab 1.2.3, which component emitted the `Scheduled` event, and which emitted `Started`?

<details><summary>Answers</summary>

1. kube-apiserver.
2. Filtering, then scoring.
3. kube-scheduler (not running or unable to act).
4. A host process (systemd service).
5. They keep running; kubelets continue managing local containers. No changes or self-healing at cluster level are possible.
6. Container runtime, networking, storage.
7. Quorum is a majority: 3 tolerates 1 failure, and 4 also tolerates only 1. An even number adds cost without adding fault tolerance.
8. Deployment controller creates a ReplicaSet; ReplicaSet controller creates the Pods.
9. Provisions a cloud load balancer and writes its address back into the Service status.
10. `default-scheduler`; `kubelet`.
</details>

---

## Checklist
- [ ] Can name and describe all 5 control-plane components
- [ ] Can name and describe the 3 node components
- [ ] Can explain CRI, CNI, CSI
- [ ] Can recite the 12-step request flow
- [ ] Has inspected static Pods, kubelet, crictl, and etcd on a real cluster
- [ ] Has broken and restored the scheduler and the controller-manager
- [ ] Can draw the architecture from memory

## Resources
- https://kubernetes.io/docs/concepts/architecture/
- https://kubernetes.io/docs/concepts/overview/components/
- https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/
- https://etcd.io/docs/latest/learning/
- Video: *Kubernetes Architecture explained* (TechWorld with Nana)
- Deep dive: *Kubernetes in Action*, chapter "Understanding Kubernetes internals"
