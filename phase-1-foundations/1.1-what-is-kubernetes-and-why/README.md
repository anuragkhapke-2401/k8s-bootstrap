# 1.1 What is Kubernetes and Why

## Table of Contents
1. [The problem before orchestration](#1-the-problem-before-orchestration)
2. [What Kubernetes is](#2-what-kubernetes-is)
3. [Problems Kubernetes solves](#3-problems-kubernetes-solves)
4. [History: Borg to Kubernetes](#4-history-borg-to-kubernetes)
5. [CNCF and the ecosystem](#5-cncf-and-the-ecosystem)
6. [Kubernetes vs Docker Swarm vs Nomad](#6-kubernetes-vs-docker-swarm-vs-nomad)
7. [Monolith vs microservices](#7-monolith-vs-microservices)
8. [What Kubernetes is NOT](#8-what-kubernetes-is-not)
9. [When you should (and shouldn't) use it](#9-when-you-should-and-shouldnt-use-it)
10. [Labs](#10-labs)
11. [Self-check](#11-self-check-questions)

---

## 1. The problem before orchestration

### The deployment evolution
```
 Physical servers  →  Virtual machines  →  Containers  →  Orchestrated containers
 (1 app/server)       (many VMs/server)    (many apps    (thousands of containers,
                                            per kernel)   managed automatically)
```

| Era | Pros | Cons |
|---|---|---|
| **Bare metal** | Full performance | One app per server for isolation, wasted capacity, slow provisioning |
| **Virtual machines** | Isolation, better utilisation | Each VM runs a full OS: heavy, slow boot, big images |
| **Containers** | Lightweight, fast, portable ("works on my machine" solved) | Running them at scale by hand is chaos |

### Why containers alone are not enough
Docker lets you run `docker run nginx` on **one machine**. In production you face questions Docker alone does not answer:

- A container crashes at 3 AM. **Who restarts it?**
- One server dies. **Who moves its containers to another server?**
- Traffic spikes. **Who starts 10 more copies, and who spreads traffic across them?**
- You deploy v2. **How do you update without downtime, and roll back if it breaks?**
- You have 200 containers on 20 servers. **Which server has free CPU/RAM for the next one?**
- Container A needs to find container B, but IPs change on every restart. **How?**
- Database passwords must reach containers **without baking them into images.**
- Data must survive container restarts, **even when the container moves to another machine.**

Answering these questions automatically is called **container orchestration**.

---

## 2. What Kubernetes is

> **Kubernetes (K8s)** is an open-source platform that automates the deployment, scaling, networking, and management of containerised applications across a cluster of machines.

- The name is Greek for "helmsman" or "pilot" (the person steering a ship).
- **K8s** = K + 8 letters (`ubernete`) + s.
- Written in **Go**. Originally from Google. Now governed by the CNCF.
- Release cadence: roughly **3 minor releases per year** (e.g. `1.31`, `1.32`). Each minor version gets about 14 months of patch support.

### The core idea in one picture
```
        You declare:                         Kubernetes makes it true,
   "I want 3 copies of my app,               and keeps it true forever.
    each with 256 MB RAM, version 2"
                │                                       ▲
                ▼                                       │
        ┌───────────────┐   compares desired   ┌────────────────┐
        │ Desired state │ ───── vs actual ───▶ │  Controllers   │
        └───────────────┘                      └────────────────┘
                                                        │ acts
                                                        ▼
                                            Nodes running containers
```
You describe **what** you want. Kubernetes figures out **how** and continuously corrects any drift.

### A cluster
A **cluster** is a set of machines (physical or virtual) called **nodes**, managed as one big pool of CPU, memory, and storage.
- **Control plane:** the brain (decides, stores state).
- **Worker nodes:** the muscle (run your containers).

You deploy to "the cluster", not to individual servers.

---

## 3. Problems Kubernetes solves

### 3.1 Scheduling (bin packing)
You say how much CPU/memory a container needs. Kubernetes picks a node with room. If no node fits, the workload waits as `Pending`.

### 3.2 Self-healing
- Container crashes → restarted.
- Node dies → its workloads are rescheduled onto healthy nodes.
- Container fails its health check → killed and replaced, and removed from load balancing until ready.

### 3.3 Horizontal scaling
Manual (`kubectl scale --replicas=10`) or automatic (HPA scales on CPU or custom metrics). Cluster autoscalers can add nodes too.

### 3.4 Rolling updates and rollbacks
Replace Pods gradually (e.g. 1 at a time) so the app stays available. If the new version is unhealthy, the rollout stalls, and `kubectl rollout undo` reverts it.

### 3.5 Service discovery and load balancing
Pods get short-lived IPs. A **Service** gives a group of Pods one **stable name and virtual IP**, with built-in load balancing. Built-in DNS means `http://backend` just works inside the cluster.

### 3.6 Configuration and secrets
Inject config and credentials at runtime (ConfigMaps, Secrets) instead of baking them into images. The same image runs in dev, staging, and prod.

### 3.7 Storage orchestration
Mount local disks, cloud disks (EBS, GCE PD), or network storage (NFS, Ceph) into Pods automatically. Storage follows the Pod.

### 3.8 Batch and scheduled work
Jobs run to completion. CronJobs run on a schedule.

### 3.9 Declarative infrastructure
All of the above is described in YAML files in Git, reviewed, versioned, and reproducible.

### 3.10 Extensibility
You can add your own resource types (CRDs) and controllers (Operators). This is why Kubernetes became a **platform for building platforms**.

---

## 4. History: Borg to Kubernetes

| Year | Event |
|---|---|
| ~2003–2004 | Google builds **Borg**, an internal cluster manager running billions of containers per week (Google used Linux cgroups long before Docker). |
| ~2013 | Google builds **Omega**, a research successor with a shared-state scheduler. |
| 2013 | **Docker** released: makes containers easy for everyone. |
| mid-2014 | Google open-sources **Kubernetes**, created by Joe Beda, Brendan Burns, and Craig McLuckie, with lessons from Borg and Omega. |
| 2015 | **Kubernetes 1.0** released; Google donates it to the newly founded **CNCF**. |
| 2016–2018 | Wins the "orchestrator wars". Every major cloud launches managed Kubernetes (GKE, AKS, EKS). |
| 2020–2022 | **Dockershim removed** (v1.24): Kubernetes talks to runtimes via **CRI** (containerd, CRI-O). Docker images still work, since they follow the OCI standard. |
| Today | De-facto standard for container orchestration. |

### What Borg taught Kubernetes
- **Declarative** specs and **controllers** as the core pattern.
- **Labels** (rather than rigid hierarchies) to group things.
- **One IP per Pod** (Borg shared the host IP and port-mapped them, which was painful).
- **Services** for naming and load balancing.
- API-server-centric design: every component talks only to the API server.

Read the papers if curious: *Large-scale cluster management at Google with Borg* (2015) and *Borg, Omega, and Kubernetes* (ACM Queue, 2016).

---

## 5. CNCF and the ecosystem

The **Cloud Native Computing Foundation** (part of the Linux Foundation) hosts Kubernetes and hundreds of related projects, so no single company controls them.

### Project maturity levels
`Sandbox` → `Incubating` → `Graduated` (Kubernetes, Prometheus, Envoy, containerd, Helm, Argo, Cilium, etcd, CoreDNS, Fluentd and others are Graduated).

### What "cloud native" means
Applications built to be containerised, dynamically orchestrated, and microservice-oriented, on infrastructure that is treated as disposable and automated.

### Ecosystem map (what you'll learn in later phases)
| Category | Examples |
|---|---|
| Runtime | containerd, CRI-O |
| Networking | Calico, Cilium, Flannel |
| Ingress / Mesh | NGINX, Traefik, Istio, Linkerd |
| Storage | Rook/Ceph, Longhorn, cloud CSI drivers |
| Observability | Prometheus, Grafana, Loki, OpenTelemetry |
| Packaging | Helm, Kustomize |
| GitOps / CD | Argo CD, Flux |
| Security | Falco, Kyverno, OPA Gatekeeper, Trivy |

Browse the landscape: https://landscape.cncf.io (it is overwhelming. Don't try to learn it all.)

---

## 6. Kubernetes vs Docker Swarm vs Nomad

| | **Kubernetes** | **Docker Swarm** | **HashiCorp Nomad** |
|---|---|---|---|
| Complexity | High learning curve | Very simple | Simple to moderate |
| Scope | Containers only, huge feature set | Containers | Containers, VMs, binaries, Java jars |
| Ecosystem | Enormous | Small, mostly stagnant | Medium, integrates with Consul and Vault |
| Scalability | Thousands of nodes | Hundreds | Thousands |
| Autoscaling | Built-in (HPA/VPA/CA) | None built-in | Via autoscaler plugin |
| Extensibility | CRDs, operators, webhooks | Limited | Plugins |
| Managed offerings | Every major cloud | Rare | HashiCorp Cloud |
| Job market | Dominant | Low | Niche |
| Best for | Production at any scale; platform building | Small teams, quick setups | Mixed workloads, simplicity |

**Verdict:** For learning and for careers, Kubernetes is the clear choice. The others are good to know exist.

---

## 7. Monolith vs microservices

### Monolith
One deployable unit containing the whole app (UI, business logic, data access).

| Pros | Cons |
|---|---|
| Simple to develop, test, deploy at first | One bug can crash everything |
| Easy local debugging | Scales as a whole (can't scale just the hot part) |
| No network calls between modules | Large codebase, slow builds, hard for big teams |
| | One tech stack, risky upgrades |

### Microservices
The app is split into small services, each owning one capability and deployed independently.

```
 Monolith                         Microservices
 ┌──────────────────┐             ┌──────┐ ┌───────┐ ┌─────────┐
 │ UI + Orders +    │     →       │ Web  │→│Orders │→│Payments │
 │ Payments + Users │             └──────┘ └───────┘ └─────────┘
 └──────────────────┘                  ↘     ↓           ↓
        1 database                       ┌──────┐   separate DBs
                                         │Users │
                                         └──────┘
```

| Pros | Cons |
|---|---|
| Independent deploys and scaling | Distributed-systems complexity (latency, partial failure) |
| Teams own services end-to-end | Needs service discovery, observability, tracing |
| Mixed tech stacks | Data consistency is hard |
| Fault isolation | Operational overhead: **this is where Kubernetes helps** |

### How this connects to Kubernetes
Kubernetes does not require microservices. You can run a monolith on it and still gain self-healing, rolling updates, and scaling. But microservices without orchestration are painful, which is why the two grew up together.

> **Honest advice:** Start with a well-structured monolith. Split into services when team size or scaling needs justify it.

---

## 8. What Kubernetes is NOT
- **Not a PaaS** like Heroku: it gives building blocks, not a ready-made developer workflow.
- **Does not build your code or images:** use CI for that.
- **Does not provide app-level services** (databases, message buses) as built-ins. You run them on top.
- **Not a replacement for good architecture:** it will happily restart a badly written app forever.
- **Not a VM manager:** it manages containers (though KubeVirt can run VMs on it).
- **Does not dictate logging, monitoring, or alerting solutions.**
- **Not automatically secure:** defaults are permissive.

---

## 9. When you should (and shouldn't) use it

**Good fit**
- Many services or many teams
- Need for autoscaling, zero-downtime deploys, multi-cloud/hybrid portability
- You are building an internal platform

**Think twice**
- A single small app or a static site (use a PaaS, serverless, or one VM with Docker Compose)
- A tiny team with no operations experience (consider managed services: Cloud Run, ECS Fargate, App Service)
- Latency-critical, bare-metal-tuned workloads

> Kubernetes is powerful but has real operational cost. Use it when the problems in Section 1 are your problems.

---

## 10. Labs

> These labs need no cluster. Labs with a live cluster begin in 1.4.

### Lab 1.1.1: Feel the pain of manual orchestration
Prerequisite: Docker installed.

```bash
# 1. Run three copies of nginx by hand
docker run -d --name web1 -p 8081:80 nginx
docker run -d --name web2 -p 8082:80 nginx
docker run -d --name web3 -p 8083:80 nginx
docker ps

# 2. Simulate a crash
docker kill web2
docker ps               # web2 is gone. Nothing restarts it.

# 3. Notice the problems
#    - Three different ports: who load-balances between them?
#    - web2 is dead: who noticed? who restarts it?
#    - How would you roll out nginx:1.27 to all three without downtime?

# 4. Clean up
docker rm -f web1 web2 web3
```
**Write down** five things you would have to build yourself to make this production-ready. Then compare your list with Section 3. Each item you wrote is something Kubernetes provides.

### Lab 1.1.2: Map problems to features
Copy this table into a notes file and fill the right column.

| Problem | Kubernetes feature (fill in after Phases 2–4) |
|---|---|
| Container crashed | |
| Node died | |
| Need more replicas | |
| Safe new-version rollout | |
| Stable address for changing Pods | |
| Inject DB password | |
| Run nightly job | |

### Lab 1.1.3: Read a primary source
Read the first three sections of the official overview: https://kubernetes.io/docs/concepts/overview/. In your own words (3 sentences), answer: *What does Kubernetes do that Docker does not?*

### Lab 1.1.4: Explore the landscape
Open https://landscape.cncf.io, filter by **Graduated**, and list 10 projects with a one-line description of what each does (you'll meet many of them later).

---

## 11. Self-check questions
1. Name four problems you face running containers in production without an orchestrator.
2. What is the difference between **declarative** and **imperative** management? (Preview of 1.3.)
3. What is a node? What is a cluster?
4. What did Kubernetes inherit from Borg?
5. Why did Docker Swarm lose to Kubernetes in adoption?
6. Is Kubernetes tied to microservices? Explain.
7. Give two situations where Kubernetes is **not** the right tool.
8. What does the CNCF do and why does it matter?

<details><summary>Answers (try first!)</summary>

1. Restarts, rescheduling after node failure, scaling, rollouts/rollbacks, service discovery, load balancing, secrets, storage.
2. Imperative = tell the system *steps* ("run this, then that"). Declarative = describe *desired outcome*, and the system works out the steps and maintains it.
3. Node = one machine (VM/physical). Cluster = a set of nodes managed together.
4. Declarative API and controllers, labels, one-IP-per-Pod, Services, API-server-centric architecture.
5. Smaller feature set and ecosystem, no strong autoscaling or extensibility, and every major cloud backed Kubernetes.
6. No. A monolith can run on it. They simply complement each other.
7. Tiny single apps, static sites, teams without ops capacity, where a PaaS or serverless is enough.
8. A vendor-neutral foundation hosting Kubernetes and related projects, ensuring open governance.
</details>

---

## Checklist
- [ ] Can explain the "why" of orchestration to a non-expert in 2 minutes
- [ ] Can list 8 problems Kubernetes solves
- [ ] Knows the Borg to Kubernetes to CNCF story
- [ ] Can compare Kubernetes, Swarm, and Nomad
- [ ] Understands the monolith vs microservices trade-off
- [ ] Knows when **not** to use Kubernetes

## Resources
- https://kubernetes.io/docs/concepts/overview/
- https://kubernetes.io/docs/concepts/overview/components/
- Paper: *Borg, Omega, and Kubernetes* (ACM Queue)
- https://www.cncf.io/about/who-we-are/
- Illustrated Children's Guide to Kubernetes (Phippy): https://www.cncf.io/phippy/
