# Kubernetes Syllabus: Beginner to Production-Ready

A complete, topic-by-topic study plan. Each topic lists **what to learn** and a **hands-on exercise**.
Estimated total: 4–6 months at 1–2 hours/day.

---

## Index

- [Phase 0: Prerequisites](#phase-0-prerequisites)
- [Phase 1: Foundations](#phase-1-foundations)
- [Phase 2: Core Workloads](#phase-2-core-workloads)
- [Phase 3: Configuration](#phase-3-configuration)
- [Phase 4: Networking](#phase-4-networking)
- [Phase 5: Storage](#phase-5-storage)
- [Phase 6: Advanced Workloads and Scheduling](#phase-6-advanced-workloads-and-scheduling)
- [Phase 7: Security](#phase-7-security)
- [Phase 8: Packaging and Delivery](#phase-8-packaging-and-delivery)
- [Phase 9: Observability](#phase-9-observability)
- [Phase 10: Scaling and Reliability](#phase-10-scaling-and-reliability)
- [Phase 11: Cluster Operations](#phase-11-cluster-operations)
- [Phase 12: Cloud and Infrastructure as Code](#phase-12-cloud-and-infrastructure-as-code)
- [Phase 13: Advanced Topics](#phase-13-advanced-topics)
- [Phase 14: Troubleshooting](#phase-14-troubleshooting)
- [Phase 15: Capstone Projects](#phase-15-capstone-projects)
- [Production Readiness Checklist](#production-readiness-checklist)
- [Certifications](#certifications)
- [Resources](#resources)

---

## Phase 0: Prerequisites
*Time: 1–2 weeks*

### 0.1 Linux Basics
- **Learn:** shell navigation, file permissions, users/groups, processes (`ps`, `top`, `kill`), systemd services, package managers, text tools (`grep`, `sed`, `awk`, `jq`), `vim`/`nano`.
- **Practice:** write a bash script that checks if a service is running and restarts it.

### 0.2 Networking Basics
- **Learn:** IP addresses, CIDR/subnets, ports, TCP vs UDP, DNS, HTTP/HTTPS, TLS basics, load balancers, NAT, proxies, `curl`, `dig`, `netstat`/`ss`, `tcpdump`.
- **Practice:** use `curl -v` to inspect an HTTPS request; resolve a domain with `dig`.

### 0.3 Containers and Docker
- **Learn:** namespaces and cgroups (concept), images vs containers, layers, Dockerfile instructions, multi-stage builds, image registries, volumes, networks, `docker run/build/push/exec/logs`, docker-compose.
- **Practice:** containerize a small web app and push it to Docker Hub.

### 0.4 YAML and JSON
- **Learn:** YAML syntax (maps, lists, multi-line strings, anchors), indentation rules, JSON equivalence, `yq`/`jq`.
- **Practice:** convert a JSON file to YAML and back.

### 0.5 Git Basics
- **Learn:** clone, commit, branch, merge, pull requests, `.gitignore`.
- **Practice:** keep all your Kubernetes manifests in a Git repo.

---

## Phase 1: Foundations
*Time: 1–2 weeks*

### 1.1 What is Kubernetes and Why
- **Learn:** problems orchestration solves (scaling, self-healing, rollout, service discovery), history (Borg), CNCF, Kubernetes vs Docker Swarm vs Nomad, monolith vs microservices.

### 1.2 Architecture
- **Learn:**
  - Control plane: `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`, `cloud-controller-manager`.
  - Node components: `kubelet`, `kube-proxy`, container runtime (containerd, CRI-O), CRI/CNI/CSI interfaces.
  - How a request flows: `kubectl apply` → API server → etcd → scheduler → kubelet.
- **Practice:** draw the architecture from memory and trace what happens when you create a Pod.

### 1.3 Declarative Model and Reconciliation
- **Learn:** desired state vs actual state, controllers and control loops, imperative vs declarative commands, `spec` vs `status`.

### 1.4 Local Cluster Setup
- **Learn:** minikube, kind, k3d, k3s, Docker Desktop Kubernetes; multi-node kind clusters; kubeconfig, contexts, `kubectl config`.
- **Practice:** create a 3-node kind cluster; switch contexts.

### 1.5 kubectl Mastery
- **Learn:** `get`, `describe`, `apply`, `create`, `delete`, `edit`, `patch`, `logs`, `exec`, `port-forward`, `cp`, `top`, `explain`, `api-resources`, `-o yaml/json/wide/jsonpath/custom-columns`, `--dry-run=client -o yaml`, `diff`, aliases, autocompletion, `kubectx`/`kubens`, `k9s`.
- **Practice:** generate YAML with `--dry-run`, and use `kubectl explain pod.spec.containers` to explore fields.

### 1.6 Kubernetes API
- **Learn:** API groups and versions, resources and verbs, `kubectl proxy`, calling the API with `curl`, API deprecation, object metadata (name, namespace, UID, labels, annotations, ownerReferences, finalizers), `resourceVersion`.

---

## Phase 2: Core Workloads
*Time: 2–3 weeks*

### 2.1 Pods
- **Learn:** pod spec, lifecycle phases, container states, restart policies, environment variables, command/args, ports, multi-container patterns (sidecar, ambassador, adapter), init containers, ephemeral containers, native sidecar containers, pod termination and grace periods, `preStop` hooks, DNS policy.
- **Practice:** create a pod with an init container that waits for a service.

### 2.2 Labels, Selectors, Annotations
- **Learn:** equality vs set-based selectors, recommended labels (`app.kubernetes.io/*`), field selectors, how Services and Deployments use selectors.

### 2.3 Namespaces
- **Learn:** purpose, default namespaces (`default`, `kube-system`, `kube-public`, `kube-node-lease`), cross-namespace DNS, namespace-scoped vs cluster-scoped resources.

### 2.4 ReplicaSets
- **Learn:** how they maintain replica count, relationship to Deployments, orphaning pods.

### 2.5 Deployments
- **Learn:** declarative updates, rolling update strategy (`maxSurge`, `maxUnavailable`), `Recreate` strategy, rollout history, `kubectl rollout status/undo/pause/resume`, `revisionHistoryLimit`, `progressDeadlineSeconds`, scaling.
- **Practice:** do a rolling update with a broken image, then roll back.

### 2.6 Resource Management
- **Learn:** requests vs limits, CPU (millicores, throttling), memory (OOMKill), QoS classes (Guaranteed, Burstable, BestEffort), `LimitRange`, `ResourceQuota`, ephemeral storage limits, how requests affect scheduling.
- **Practice:** trigger an OOMKill with a memory limit.

### 2.7 Health Probes
- **Learn:** liveness, readiness, startup probes; HTTP/TCP/exec/gRPC handlers; `initialDelaySeconds`, `periodSeconds`, `failureThreshold`; common mistakes (liveness that depends on downstream services).

---

## Phase 3: Configuration
*Time: 1 week*

### 3.1 ConfigMaps
- **Learn:** creating from literals/files/env files, injecting as env vars and volumes, auto-update behaviour of mounted volumes, immutable ConfigMaps, `subPath` caveats.

### 3.2 Secrets
- **Learn:** types (Opaque, TLS, docker-registry, service-account-token), base64 is not encryption, env vs volume mounting, `imagePullSecrets`, immutable secrets.

### 3.3 Environment and Downward API
- **Learn:** `env`, `envFrom`, `valueFrom`, exposing pod metadata (name, IP, labels, resource limits) to containers.

### 3.4 Configuration Best Practices
- **Learn:** twelve-factor config, separating config from images, rolling pods on config change (checksum annotations).

---

## Phase 4: Networking
*Time: 2–3 weeks*

### 4.1 Cluster Networking Model
- **Learn:** every pod gets an IP, pod-to-pod without NAT, node-to-pod, CNI plugins (Calico, Cilium, Flannel, Weave), pod CIDR vs service CIDR, overlay vs routed networking.

### 4.2 Services
- **Learn:** `ClusterIP`, `NodePort`, `LoadBalancer`, `ExternalName`, headless services, Endpoints and EndpointSlices, session affinity, `kube-proxy` modes (iptables, IPVS, nftables), `externalTrafficPolicy`, services without selectors.
- **Practice:** expose a deployment three different ways.

### 4.3 DNS and Service Discovery
- **Learn:** CoreDNS, `<svc>.<ns>.svc.cluster.local`, pod DNS records, `ndots` and search domains, customizing CoreDNS, debugging DNS with `nslookup`/`dig` in a pod.

### 4.4 Ingress
- **Learn:** Ingress resource, Ingress controllers (NGINX, Traefik, HAProxy), host/path-based routing, TLS termination, annotations, `IngressClass`, rewrite rules, rate limiting.

### 4.5 Gateway API
- **Learn:** `GatewayClass`, `Gateway`, `HTTPRoute`, why it supersedes Ingress, role separation.

### 4.6 TLS and cert-manager
- **Learn:** installing cert-manager, `Issuer`/`ClusterIssuer`, Let's Encrypt (HTTP-01, DNS-01), automatic certificate renewal.

### 4.7 Network Policies
- **Learn:** default allow behaviour, default-deny policies, ingress/egress rules, pod/namespace/IP block selectors, CNI support requirement, testing policies.
- **Practice:** lock down a database so only the backend pods can reach it.

### 4.8 Advanced CNI
- **Learn:** Cilium and eBPF overview, observability with Hubble, Calico policies, multi-network (Multus), IPv6/dual-stack.

---

## Phase 5: Storage
*Time: 1–2 weeks*

### 5.1 Volumes
- **Learn:** `emptyDir`, `hostPath`, `configMap`, `secret`, `projected`, `downwardAPI` volumes, ephemeral volumes.

### 5.2 PersistentVolumes and Claims
- **Learn:** PV, PVC, binding, access modes (RWO, ROX, RWX, RWOP), reclaim policies (Retain, Delete), volume modes, lifecycle.

### 5.3 StorageClasses and Dynamic Provisioning
- **Learn:** provisioners, default StorageClass, `volumeBindingMode` (`WaitForFirstConsumer`), `allowVolumeExpansion`, resizing a PVC.

### 5.4 CSI (Container Storage Interface)
- **Learn:** CSI drivers (EBS, GCE PD, Azure Disk, Ceph, Longhorn, Rook), snapshots (`VolumeSnapshot`), cloning.

### 5.5 Backup and Restore of Volumes
- **Learn:** Velero, snapshot-based backups, restore testing.

---

## Phase 6: Advanced Workloads and Scheduling
*Time: 2 weeks*

### 6.1 StatefulSets
- **Learn:** stable identities, ordered deployment, headless service requirement, `volumeClaimTemplates`, update strategies, `podManagementPolicy`, running databases (and when to use operators instead).
- **Practice:** deploy a 3-replica Redis or PostgreSQL cluster.

### 6.2 DaemonSets
- **Learn:** one pod per node, use cases (log agents, node exporters, CNI), update strategies, tolerations for control plane nodes.

### 6.3 Jobs and CronJobs
- **Learn:** `completions`, `parallelism`, `backoffLimit`, `activeDeadlineSeconds`, TTL after finished, indexed jobs, cron schedule syntax, `concurrencyPolicy`, `startingDeadlineSeconds`, history limits.

### 6.4 Scheduling Fundamentals
- **Learn:** how the scheduler filters and scores, `nodeName`, `nodeSelector`, node labels.

### 6.5 Node and Pod Affinity
- **Learn:** `requiredDuringSchedulingIgnoredDuringExecution` vs `preferred...`, node affinity, pod affinity, pod anti-affinity, topology keys.

### 6.6 Taints and Tolerations
- **Learn:** `NoSchedule`, `PreferNoSchedule`, `NoExecute`, dedicated nodes, built-in taints (not-ready, unreachable).

### 6.7 Topology Spread Constraints
- **Learn:** spreading across zones and nodes, `maxSkew`, `whenUnsatisfiable`.

### 6.8 Priority and Preemption
- **Learn:** `PriorityClass`, preemption behaviour, protecting critical workloads.

### 6.9 Custom Schedulers and Descheduler
- **Learn:** multiple schedulers, scheduler profiles, the Descheduler for rebalancing.

---

## Phase 7: Security
*Time: 2–3 weeks*

### 7.1 Authentication
- **Learn:** client certificates, bearer tokens, OIDC integration, ServiceAccount tokens (projected, bound), webhook authentication, `kubectl auth whoami`.

### 7.2 Authorization and RBAC
- **Learn:** `Role`, `ClusterRole`, `RoleBinding`, `ClusterRoleBinding`, aggregated roles, `kubectl auth can-i`, least-privilege design, auditing overly permissive roles (e.g. `rbac-tool`, `kubectl-who-can`).
- **Practice:** create a read-only user limited to one namespace.

### 7.3 ServiceAccounts
- **Learn:** default SA behaviour, disabling token automount, workload identity (IRSA, GKE Workload Identity).

### 7.4 Pod Security
- **Learn:** `securityContext` (`runAsNonRoot`, `runAsUser`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation`, capabilities drop, `seccompProfile`), Pod Security Standards (Privileged, Baseline, Restricted), Pod Security Admission labels, AppArmor/SELinux.

### 7.5 Secrets Management
- **Learn:** encryption at rest for etcd, KMS providers, External Secrets Operator, HashiCorp Vault (Agent Injector, CSI), Sealed Secrets, SOPS.

### 7.6 Admission Control
- **Learn:** admission controller chain, mutating vs validating webhooks, `ValidatingAdmissionPolicy` (CEL), Kyverno, OPA Gatekeeper; policies such as "no `latest` tag", "require resource limits", "no privileged pods".

### 7.7 Image and Supply Chain Security
- **Learn:** minimal base images (distroless, alpine), vulnerability scanning (Trivy, Grype), image signing (cosign, Sigstore), SBOMs, private registries, admission-time signature verification, pinning by digest.

### 7.8 Runtime Security
- **Learn:** Falco, syscall monitoring, sandboxed runtimes (gVisor, Kata Containers), detecting anomalous behaviour.

### 7.9 Cluster Hardening
- **Learn:** CIS Kubernetes Benchmark, `kube-bench`, API server flags, securing kubelet, etcd TLS and access, audit logging, restricting API server exposure, `kubescape`.

### 7.10 Network Security
- **Learn:** default-deny policies, mTLS via service mesh, egress control, API server access restriction.

---

## Phase 8: Packaging and Delivery
*Time: 2–3 weeks*

### 8.1 Helm
- **Learn:** charts, `values.yaml`, templates (Go templating, `_helpers.tpl`, `include`, `range`, `if`), `helm install/upgrade/rollback/uninstall`, releases, dependencies, hooks, `helm template`, `helm lint`, chart repositories and OCI registries, writing your own chart, testing with `helm test`.
- **Practice:** package your capstone app as a Helm chart.

### 8.2 Kustomize
- **Learn:** `kustomization.yaml`, bases and overlays, patches (strategic merge, JSON 6902), `configMapGenerator`, `secretGenerator`, `kubectl apply -k`; Helm vs Kustomize trade-offs.

### 8.3 CI Pipelines
- **Learn:** build, test, scan, push image, lint manifests (`kubeconform`, `kube-linter`), GitHub Actions or GitLab CI, image tagging strategies (git SHA, semver).

### 8.4 GitOps
- **Learn:** principles, ArgoCD (Applications, ApplicationSets, sync policies, health checks, app-of-apps, projects/RBAC), Flux (GitRepository, Kustomization, HelmRelease), drift detection, repo structure (mono-repo vs multi-repo, environment promotion).
- **Practice:** deploy your app through ArgoCD from a Git repo.

### 8.5 Progressive Delivery
- **Learn:** blue-green, canary, Argo Rollouts, Flagger, analysis-based automated rollback, feature flags.

### 8.6 Multi-Environment Strategy
- **Learn:** dev/staging/prod separation (namespaces vs clusters), promotion workflows, secrets per environment.

---

## Phase 9: Observability
*Time: 2–3 weeks*

### 9.1 Built-in Tools
- **Learn:** `kubectl logs/top/events`, metrics-server, Kubernetes Dashboard, Lens, k9s.

### 9.2 Metrics with Prometheus
- **Learn:** architecture, pull model, exporters, `ServiceMonitor`/`PodMonitor`, kube-prometheus-stack via Helm, PromQL (rates, aggregations, histograms), `kube-state-metrics`, `node-exporter`, recording rules, long-term storage (Thanos, Mimir, VictoriaMetrics).

### 9.3 Dashboards with Grafana
- **Learn:** data sources, building dashboards, variables, importing community dashboards, dashboards as code.

### 9.4 Alerting
- **Learn:** alert rules, Alertmanager routing, grouping, silencing, inhibition, integrations (Slack, PagerDuty, email), writing actionable alerts, avoiding alert fatigue.

### 9.5 Logging
- **Learn:** log architecture (node-level agents), Fluent Bit/Fluentd, Loki + Promtail/Alloy, EFK/ELK, structured JSON logging, retention, log-based alerts.

### 9.6 Tracing
- **Learn:** distributed tracing concepts, OpenTelemetry (SDKs, Collector), Jaeger, Tempo, context propagation.

### 9.7 SLI, SLO, and Error Budgets
- **Learn:** the four golden signals, RED and USE methods, defining SLOs, burn-rate alerts.

### 9.8 Kubernetes Events and Audit Logs
- **Learn:** event lifecycle, exporting events, API server audit policy and analysis.

---

## Phase 10: Scaling and Reliability
*Time: 2 weeks*

### 10.1 Horizontal Pod Autoscaler (HPA)
- **Learn:** CPU/memory metrics, custom and external metrics, `behavior` (scale up/down policies, stabilization window), HPA v2.

### 10.2 Vertical Pod Autoscaler (VPA)
- **Learn:** modes (Off, Initial, Auto), right-sizing recommendations, conflicts with HPA.

### 10.3 Cluster Autoscaling
- **Learn:** Cluster Autoscaler, Karpenter, node pools/groups, scale-to-zero, overprovisioning with pause pods.

### 10.4 Event-Driven Autoscaling
- **Learn:** KEDA, scalers (Kafka, SQS, Prometheus, cron), scale-to-zero.

### 10.5 Availability Patterns
- **Learn:** multi-replica, anti-affinity, multi-AZ, `PodDisruptionBudget`, graceful shutdown (`SIGTERM` handling, `terminationGracePeriodSeconds`, `preStop`), connection draining, readiness gates.

### 10.6 Resilience Testing
- **Learn:** chaos engineering (Chaos Mesh, Litmus), game days, load testing (k6, Locust), failure injection (kill pods, drain nodes, network delay).

### 10.7 Quotas and Cost Control
- **Learn:** `ResourceQuota`, `LimitRange`, right-sizing, spot/preemptible nodes, Kubecost/OpenCost.

---

## Phase 11: Cluster Operations
*Time: 3–4 weeks*

### 11.1 Building a Cluster with kubeadm
- **Learn:** node prerequisites, container runtime install, `kubeadm init/join`, installing a CNI, control-plane HA topology (stacked vs external etcd), load balancing the API server.
- **Practice:** build a multi-node cluster on VMs.

### 11.2 Kubernetes The Hard Way
- **Learn:** certificate authority and PKI, generating all component certificates, configuring each control-plane component by hand.

### 11.3 etcd
- **Learn:** Raft consensus, quorum, `etcdctl` snapshot save/restore, defragmentation, monitoring, performance tuning.
- **Practice:** back up etcd, destroy the cluster, restore it.

### 11.4 Cluster Upgrades
- **Learn:** version skew policy, upgrading control plane then nodes, `kubeadm upgrade`, managed cluster upgrades, handling API deprecations (`pluto`, `kubent`), upgrade runbook.

### 11.5 Node Management
- **Learn:** `cordon`, `drain`, `uncordon`, node lifecycle, kubelet configuration, node problem detector, replacing/adding nodes, OS patching strategies.

### 11.6 Certificates
- **Learn:** certificate expiry, `kubeadm certs check-expiration/renew`, kubelet certificate rotation.

### 11.7 Control Plane Internals
- **Learn:** static pods, component flags, API Priority and Fairness, aggregated API servers, feature gates.

### 11.8 Disaster Recovery
- **Learn:** RPO/RTO, Velero cluster backups, multi-region strategies, restore drills, documented runbooks.

### 11.9 Multi-Tenancy
- **Learn:** namespace-based isolation, quotas, network policies, vCluster, hierarchical namespaces, separate-cluster-per-team trade-offs.

### 11.10 Multi-Cluster
- **Learn:** why multi-cluster, Cluster API, federation concepts, multi-cluster service discovery (Cilium Cluster Mesh, Submariner), fleet management.

---

## Phase 12: Cloud and Infrastructure as Code
*Time: 2–3 weeks*

### 12.1 Managed Kubernetes
- **Learn (choose one cloud first):** EKS, GKE, or AKS: cluster creation, node groups, managed vs self-managed control plane, shared responsibility, upgrades.

### 12.2 Cloud Integrations
- **Learn:** IAM to ServiceAccount mapping (IRSA / Workload Identity), cloud load balancers (ALB/NLB controllers), cloud storage CSI drivers, cloud DNS (`external-dns`), VPC networking and CNI modes, private clusters.

### 12.3 Terraform for Kubernetes
- **Learn:** provisioning VPC + cluster + node pools, Terraform Kubernetes and Helm providers, state management, modules, separating infra and app layers.

### 12.4 Other IaC and Platform Tools
- **Learn:** Crossplane, Pulumi, Cluster API; platform engineering concepts and internal developer platforms (Backstage).

### 12.5 Cost and Governance on Cloud
- **Learn:** tagging, budgets, spot instances, right-sizing, FinOps basics.

---

## Phase 13: Advanced Topics
*Time: 3–4 weeks*

### 13.1 Service Mesh
- **Learn:** sidecar vs ambient/sidecarless, Istio or Linkerd, mTLS, traffic splitting, retries/timeouts/circuit breaking, observability, when a mesh is not worth it.

### 13.2 Custom Resource Definitions (CRDs)
- **Learn:** defining CRDs, OpenAPI schema validation, versioning and conversion, `kubectl` with custom resources, finalizers, status subresource.

### 13.3 Operators and Controllers
- **Learn:** the operator pattern, `controller-runtime`, Kubebuilder, Operator SDK, using existing operators (Prometheus Operator, Postgres operators, cert-manager), the OLM.
- **Practice:** write a simple operator in Go.

### 13.4 Client Libraries and Automation
- **Learn:** `client-go`, Python/JS clients, informers and watches, `kubectl` plugins and `krew`.

### 13.5 Webhooks and Extensibility
- **Learn:** writing admission webhooks, API aggregation, device plugins (GPUs), scheduler framework plugins.

### 13.6 Windows and GPU/ML Workloads
- **Learn:** Windows nodes, NVIDIA device plugin, GPU sharing, Kubeflow, batch schedulers (Volcano, Kueue).

### 13.7 Edge and Lightweight Kubernetes
- **Learn:** k3s, MicroK8s, KubeEdge, running at the edge with limited resources.

### 13.8 Serverless on Kubernetes
- **Learn:** Knative, scale-to-zero, event-driven architectures.

### 13.9 Kubernetes Internals Deep Dive
- **Learn:** the scheduling algorithm, kubelet sync loop, CRI/CNI/CSI call flows, how `kube-proxy` programs iptables, how etcd watches power controllers, reading Kubernetes source code.

---

## Phase 14: Troubleshooting
*Do continuously alongside every phase.*

### 14.1 Systematic Debugging Method
- **Learn:** work from the outside in: Service, then Endpoints, then Pod, then Container, then Node. Always check `describe`, events, logs.

### 14.2 Pod Failures
| Symptom | What to learn |
|---|---|
| `Pending` | insufficient resources, taints, unbound PVC, affinity conflicts |
| `ImagePullBackOff` | wrong image/tag, registry auth, network |
| `CrashLoopBackOff` | app crash, bad config, failed probes, `logs --previous` |
| `OOMKilled` | memory limits, leaks, exit code 137 |
| `Evicted` | node pressure, ephemeral storage |
| `Terminating` stuck | finalizers, volume detach, `--force` caveats |
| `ContainerCreating` stuck | CNI/CSI problems, missing secrets/configmaps |

### 14.3 Networking Failures
- **Learn:** Service with no endpoints (selector mismatch), DNS failures, Ingress 502/503/504, NetworkPolicy blocking, MTU issues; tools: `kubectl debug`, `netshoot`, `nslookup`, `curl`, `tcpdump`.

### 14.4 Node Failures
- **Learn:** `NotReady`, kubelet logs (`journalctl -u kubelet`), disk/memory/PID pressure, container runtime issues, certificate problems.

### 14.5 Control Plane Failures
- **Learn:** API server unavailable, etcd unhealthy, scheduler/controller-manager logs, expired certificates.

### 14.6 Debugging Tools
- **Learn:** `kubectl debug` (ephemeral containers, node debugging), `kubectl events`, `kubectl get events --sort-by`, `crictl`, `stern`, `k9s`, `kubectl-neat`, `popeye`.

### 14.7 Incident Response
- **Learn:** runbooks, postmortems, rollback-first mindset, on-call practices.

---

## Phase 15: Capstone Projects

### Project 1: Beginner
Deploy a 2-tier app (web + database) with Deployments, Services, ConfigMap, Secret, PVC, and Ingress on a kind cluster.

### Project 2: Intermediate
Microservices app (frontend, API, worker, Redis, PostgreSQL):
- Helm chart, HPA, probes, resource limits
- NetworkPolicies, RBAC
- Prometheus + Grafana dashboards and alerts

### Project 3: Production-Grade
On a managed cloud cluster (EKS/GKE/AKS):
- Infrastructure with Terraform
- GitOps with ArgoCD, CI pipeline with image scanning and signing
- Ingress with TLS via cert-manager and external-dns
- Secrets via External Secrets or Vault
- Kyverno/Gatekeeper policies, Pod Security `restricted`
- Full observability (metrics, logs, traces)
- Autoscaling (HPA + Karpenter/Cluster Autoscaler)
- Velero backups with a tested restore
- Canary releases via Argo Rollouts
- **Game day:** kill nodes, ship a bad release, fill a disk, expire a certificate, and recover each time.

---

## Production Readiness Checklist

**Workloads**
- [ ] Resource requests and limits on every container
- [ ] Liveness, readiness, and startup probes tuned
- [ ] 2+ replicas with anti-affinity / topology spread
- [ ] `PodDisruptionBudget` defined
- [ ] Graceful shutdown handled
- [ ] Images pinned to a version or digest (never `latest`)

**Security**
- [ ] Non-root, read-only root filesystem, capabilities dropped
- [ ] Pod Security Standard `restricted` enforced
- [ ] RBAC least privilege, no use of `cluster-admin` for apps
- [ ] Secrets outside Git, encrypted at rest
- [ ] Default-deny NetworkPolicies
- [ ] Image scanning and signature verification
- [ ] Audit logging enabled

**Operations**
- [ ] Everything deployed via GitOps
- [ ] Monitoring, alerting, and centralized logging
- [ ] Autoscaling configured and tested
- [ ] etcd/cluster/volume backups, with restore tested
- [ ] Upgrade and rollback runbooks documented
- [ ] Cost monitoring and quotas in place
- [ ] Multi-AZ deployment

---

## Certifications

| Cert | Level | When to take |
|---|---|---|
| **KCNA** | Entry | After Phase 2 |
| **CKAD** | Developer | After Phase 6 |
| **CKA** | Administrator | After Phase 11 |
| **CKS** | Security | After Phase 7 and Phase 11 |

Exam tips: practice with `killer.sh`, master `kubectl` imperative commands, use aliases, and bookmark the official docs (allowed during the exam).

---

## Resources

**Official**
- https://kubernetes.io/docs/ (concepts, tasks, tutorials, reference)
- https://kubernetes.io/docs/tutorials/kubernetes-basics/

**Books**
- *Kubernetes Up & Running*: Burns, Beda, Hightower
- *Kubernetes in Action*: Marko Lukša
- *Production Kubernetes*: Rosso, Lander, Brand, Harris
- *Kubernetes Patterns*: Ibryam, Huß
- *Kubernetes Security and Observability*: Creane, Gupta

**Courses and Videos**
- TechWorld with Nana (YouTube)
- KodeKloud: CKA/CKAD/CKS courses
- freeCodeCamp Kubernetes course

**Hands-on Labs**
- https://killercoda.com (free)
- https://killer.sh (exam simulator)
- KodeKloud labs
- Play with Kubernetes

**Deep Dives**
- Kubernetes The Hard Way (Kelsey Hightower)
- Learnk8s.io articles
- CNCF landscape: https://landscape.cncf.io

---

## Study Tips
1. **Type everything yourself.** Don't copy-paste YAML. Muscle memory matters for exams and incidents.
2. **Break things on purpose**, then fix them. This is where real skill comes from.
3. **Keep a Git repo** of every manifest and note you write.
4. **Read events and logs first** when something fails.
5. **Learn one tool per category** (one ingress controller, one GitOps tool, one mesh) before comparing others.
6. **Build the capstone** in stages as you finish each phase, instead of leaving it to the end.
