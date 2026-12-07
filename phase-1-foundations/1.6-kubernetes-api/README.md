# 1.6 Kubernetes API

> Everything in Kubernetes is an API object, and everything you do is an API call. Understand the API and the rest of Kubernetes stops being magic.

## Table of Contents
1. [The API in one picture](#1-the-api-in-one-picture)
2. [Resources, kinds, verbs](#2-resources-kinds-and-verbs)
3. [API groups and versions](#3-api-groups-and-versions)
4. [URL structure](#4-url-structure-of-the-rest-api)
5. [Talking to the API directly](#5-talking-to-the-api-directly)
6. [Object metadata in depth](#6-object-metadata-in-depth)
7. [resourceVersion, generation, and optimistic concurrency](#7-resourceversion-generation-and-optimistic-concurrency)
8. [Watch](#8-watch)
9. [API deprecation and versioning policy](#9-api-deprecation-and-versioning-policy)
10. [Subresources](#10-subresources)
11. [Namespaced vs cluster-scoped](#11-namespaced-vs-cluster-scoped-resources)
12. [Extending the API](#12-extending-the-api-crds-preview)
13. [Labs](#13-labs)
14. [Common mistakes](#14-common-mistakes)
15. [Self-check](#15-self-check-questions)

---

## 1. The API in one picture

```
   kubectl ─┐
   curl ────┤
   CI/CD ───┤──▶  kube-apiserver  ──▶ etcd
   scheduler┤     (REST over HTTPS,
   kubelet ─┤      JSON/YAML/Protobuf)
   operators┘
```
- Transport: **HTTPS REST**, resources as URLs, standard HTTP verbs.
- Formats: **JSON** (default), **YAML** (kubectl converts), **Protobuf** (internal, faster).
- Self-describing: the server publishes its schema via **OpenAPI** (`/openapi/v2`, `/openapi/v3`), which powers `kubectl explain`, validation, and IDE completion.
- Consistent: every resource follows the same conventions, so learn one and you know them all.

---

## 2. Resources, kinds, and verbs

| Term | Meaning | Example |
|---|---|---|
| **Resource** | A REST endpoint collection: lowercase **plural** | `pods`, `deployments` |
| **Kind** | The object **type name** in YAML: `CamelCase` singular | `Pod`, `Deployment` |
| **Object / instance** | One persisted entity | the Pod named `web` |
| **Verb** | The action | `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection` |
| **Subresource** | Extra endpoint on an object | `pods/log`, `pods/exec`, `deployments/scale`, `*/status` |

### HTTP verb to Kubernetes verb
| HTTP | Path | Kubernetes verb | kubectl |
|---|---|---|---|
| `GET` | `/…/pods` | `list` | `get pods` |
| `GET` | `/…/pods/web` | `get` | `get pod web` |
| `GET` | `/…/pods?watch=true` | `watch` | `get pods -w` |
| `POST` | `/…/pods` | `create` | `create -f` |
| `PUT` | `/…/pods/web` | `update` (replace) | `replace -f` |
| `PATCH` | `/…/pods/web` | `patch` | `patch`, `apply` |
| `DELETE` | `/…/pods/web` | `delete` | `delete pod web` |
| `DELETE` | `/…/pods` | `deletecollection` | `delete pods --all` |

**RBAC** (Phase 7) is expressed in exactly these terms: *"user X may `list` `pods` in namespace Y."*

---

## 3. API groups and versions

### 3.1 Why groups
A single flat API couldn't evolve. Kubernetes splits resources into **groups** that version independently.

| Group | `apiVersion` in YAML | Examples |
|---|---|---|
| **core** (legacy, "") | `v1` | Pod, Service, ConfigMap, Secret, Namespace, Node, PersistentVolume(Claim), ServiceAccount |
| `apps` | `apps/v1` | Deployment, ReplicaSet, StatefulSet, DaemonSet |
| `batch` | `batch/v1` | Job, CronJob |
| `networking.k8s.io` | `networking.k8s.io/v1` | Ingress, NetworkPolicy, IngressClass |
| `rbac.authorization.k8s.io` | `rbac.authorization.k8s.io/v1` | Role, ClusterRole, RoleBinding |
| `storage.k8s.io` | `storage.k8s.io/v1` | StorageClass, CSIDriver |
| `autoscaling` | `autoscaling/v2` | HorizontalPodAutoscaler |
| `policy` | `policy/v1` | PodDisruptionBudget |
| `apiextensions.k8s.io` | `apiextensions.k8s.io/v1` | CustomResourceDefinition |
| `admissionregistration.k8s.io` | `…/v1` | Validating/MutatingWebhookConfiguration |
| *your CRDs* | `example.com/v1alpha1` | any |

`apiVersion` = `<group>/<version>` (core group: only `<version>`).

### 3.2 Version maturity levels
| Level | Example | Meaning |
|---|---|---|
| **Alpha** | `v1alpha1` | Off by default (feature gate), may be buggy, can change/disappear without notice. Don't use in prod. |
| **Beta** | `v1beta1` | On/off by default depending on release, tested, will be supported through deprecation window; semantics may change slightly. |
| **Stable (GA)** | `v1`, `v2` | Safe; long-term compatibility guarantees. |

### 3.3 Storage version vs served versions
A resource can be served in multiple versions (e.g. `v1beta1` and `v1`). Etcd stores one **storage version**; the API server **converts** between versions on the fly. That's how clients using old versions keep working.

### 3.4 Discovering what exists
```bash
kubectl api-versions
kubectl api-resources -o wide
kubectl get --raw /api            # core group versions
kubectl get --raw /apis | jq '.groups[].name'
```

---

## 4. URL structure of the REST API

```
Core group (legacy):
   /api/v1/namespaces/{ns}/pods/{name}
   /api/v1/nodes/{name}                      (cluster-scoped: no namespaces/ segment)

Named groups:
   /apis/{group}/{version}/namespaces/{ns}/{resource}/{name}
   /apis/apps/v1/namespaces/default/deployments/web
   /apis/batch/v1/namespaces/default/jobs
   /apis/rbac.authorization.k8s.io/v1/clusterroles
```
Subresources: `…/pods/web/log`, `…/pods/web/exec`, `…/deployments/web/scale`, `…/deployments/web/status`.

Useful query parameters:
| Param | Effect |
|---|---|
| `labelSelector=app=web` | Filter by labels |
| `fieldSelector=status.phase=Running` | Filter by fields |
| `limit=50&continue=<token>` | Pagination |
| `watch=true&resourceVersion=N` | Stream changes after version N |
| `dryRun=All` | Server-side dry run |
| `fieldManager=me` | Name for server-side apply ownership |
| `propagationPolicy=Foreground\|Background\|Orphan` | Delete cascade |

Special endpoints: `/healthz`, `/livez`, `/readyz`, `/version`, `/metrics`, `/openapi/v2`, `/openapi/v3`, `/apis`, `/api`.

---

## 5. Talking to the API directly

### 5.1 Option A: `kubectl proxy` (easiest, authenticated for you)
```bash
kubectl proxy --port=8001 &
curl -s http://localhost:8001/api/v1/namespaces/default/pods | jq '.items[].metadata.name'
curl -s http://localhost:8001/version
curl -s http://localhost:8001/apis/apps/v1 | jq '.resources[].name'
kill %1
```
`kubectl proxy` runs a local proxy that adds your credentials, so `curl` needs none. It binds to `127.0.0.1` by default. **Don't expose it broadly.**

### 5.2 Option B: `kubectl get --raw`
```bash
kubectl get --raw /api/v1/namespaces/kube-system/pods | jq '.items | length'
kubectl get --raw /readyz?verbose
```

### 5.3 Option C: direct `curl` with a token
```bash
# Create an SA and a short-lived token (kubectl 1.24+)
kubectl create serviceaccount api-demo
kubectl create clusterrolebinding api-demo-view --clusterrole=view --serviceaccount=default:api-demo
TOKEN=$(kubectl create token api-demo)
APISERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
CA=$(mktemp); kubectl config view --raw --minify -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d > "$CA"

curl -s --cacert "$CA" -H "Authorization: Bearer $TOKEN" "$APISERVER/api/v1/namespaces/default/pods" | jq '.items[].metadata.name'
# Without permission → 403 Forbidden (try creating something)
curl -s --cacert "$CA" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST "$APISERVER/api/v1/namespaces/default/configmaps" \
  -d '{"apiVersion":"v1","kind":"ConfigMap","metadata":{"name":"x"}}' | jq '.reason, .message'
```
The `403` message tells you precisely which verb/resource was denied. This is how RBAC errors look everywhere.

### 5.4 From inside a Pod
Every Pod gets a ServiceAccount token mounted at `/var/run/secrets/kubernetes.io/serviceaccount/{token,ca.crt,namespace}` and env vars `KUBERNETES_SERVICE_HOST/PORT`. That's how controllers and operators call the API:
```bash
curl --cacert /var/run/secrets/kubernetes.io/serviceaccount/ca.crt \
     -H "Authorization: Bearer $(cat /var/run/secrets/kubernetes.io/serviceaccount/token)" \
     https://kubernetes.default.svc/api/v1/namespaces/default/pods
```

### 5.5 Client libraries
Official: Go (`client-go`), Python, Java, JavaScript, C#, Ruby, Rust (community), etc. You'll use them in Phase 13.

---

## 6. Object metadata in depth

Every object has `metadata` (type `ObjectMeta`). The fields you must know:

```yaml
metadata:
  name: web-7d4b9c8f6-x2x9q          # unique per resource type within a namespace
  namespace: default
  uid: 4c1f0a9e-...                  # unique across space and time; changes if recreated
  resourceVersion: "184523"          # opaque; changes on every write (for concurrency/watch)
  generation: 3                      # increments when spec changes
  creationTimestamp: "2026-01-01T10:00:00Z"
  deletionTimestamp: ...             # set when deletion is requested (object is "terminating")
  deletionGracePeriodSeconds: 30
  labels:       { app: web, tier: fe }
  annotations:  { note: "..." }
  ownerReferences: [ ... ]
  finalizers:   [ ... ]
  managedFields: [ ... ]             # field ownership for server-side apply
  generateName: web-                 # prefix; server appends random suffix
```

### 6.1 `name`
- Unique within (resource type + namespace) for namespaced resources, or cluster-wide for cluster-scoped ones.
- Format rules depend on type (most: DNS-1123 subdomain: lowercase alphanumerics, `-`, `.`, ≤ 253 chars; Pods names are DNS subdomains, Services are DNS labels ≤ 63).
- `generateName` makes the server pick a unique suffix (`kubectl create -f` with `generateName` in a manifest).

### 6.2 `namespace`
Scope boundary for names, quotas, RBAC, and policies. See Section 11.

### 6.3 `uid`
System-assigned and **never reused**. Delete and recreate an object with the same name and the `uid` changes. Owners/children are linked by UID (so a re-created owner doesn't wrongly adopt old children).

### 6.4 `labels`
Key/value pairs for **identifying and selecting** objects. Used by Services, ReplicaSets, NetworkPolicies, kubectl `-l`, scheduling and more.
- Key: optional prefix (`example.com/`) + name (≤ 63 chars: alphanumeric, `-`, `_`, `.`).
- Value: ≤ 63 chars, alphanumeric, `-`, `_`, `.`; can be empty.
- Prefixes `kubernetes.io/` and `k8s.io/` are reserved for core components.
- **Recommended labels** (`app.kubernetes.io/name`, `…/instance`, `…/version`, `…/component`, `…/part-of`, `…/managed-by`).

### 6.5 `annotations`
Key/value metadata for **non-identifying** information: tool configuration, build info, URLs, change-cause, controller hints (`nginx.ingress.kubernetes.io/rewrite-target`). Values can be large (up to ~256 KB total) and arbitrary. **Not selectable.**

| | Labels | Annotations |
|---|---|---|
| Purpose | Identify, group, **select** | Attach arbitrary info |
| Queryable via selectors | **Yes** | No |
| Size limits | Small | Large |
| Used by | Kubernetes core logic | Tools, humans, controllers |

### 6.6 `ownerReferences`
```yaml
ownerReferences:
  - apiVersion: apps/v1
    kind: ReplicaSet
    name: web-7d4b9c8f6
    uid: 9b2c...
    controller: true
    blockOwnerDeletion: true
```
- Declares "I am owned by that object".
- The **garbage collector** deletes dependents when the owner is deleted (cascading).
- `controller: true`: the managing controller. Only one controller owner is allowed.
- Deletion modes: **Background** (default: owner removed immediately, GC removes children), **Foreground** (children first, owner blocked by finalizer `foregroundDeletion`), **Orphan** (children survive, their ownerReference is removed).

### 6.7 `finalizers`
A list of strings that **block deletion** until removed.
```
 kubectl delete obj
    ▼
 API server sets deletionTimestamp (object NOT removed, enters "Terminating")
    ▼
 Controller sees deletionTimestamp, performs cleanup (delete cloud LB, detach disk…)
    ▼
 Controller removes its finalizer from metadata.finalizers
    ▼
 When the list is empty → object is actually deleted
```
- Examples: `kubernetes.io/pvc-protection` (blocks deleting a PVC in use), `foregroundDeletion`, `kubernetes.io/pv-protection`, operators' own finalizers.
- **A stuck `Terminating` object almost always has a finalizer whose controller is gone or failing.** Diagnose with `kubectl get X -o yaml | grep -A3 finalizers`. As a last resort remove it manually: `kubectl patch X --type=merge -p '{"metadata":{"finalizers":null}}'`. This skips the cleanup, which can leak external resources.

### 6.8 `managedFields`
Used by **server-side apply** to record which manager owns which field. Noise in `-o yaml` (hide with `--show-managed-fields=false`, which is the default in modern kubectl).

### 6.9 Other fields
- `creationTimestamp`, `deletionTimestamp`, `deletionGracePeriodSeconds`
- `generateName`
- `selfLink` (removed in 1.24)

### 6.10 Quick tour
```bash
kubectl get pod <name> -o json | jq '.metadata'
kubectl explain pod.metadata
kubectl explain pod.metadata.ownerReferences
kubectl explain pod.metadata.finalizers
```

---

## 7. resourceVersion, generation, and optimistic concurrency

### 7.1 `resourceVersion`
- An **opaque string** (it comes from etcd's revision) that changes on **every** modification of the object.
- Treat it as an opaque token. Don't parse or compare numerically.

**Two uses:**
1. **Optimistic concurrency control** on writes:
```
 Client A: GET web          → resourceVersion=100
 Client B: GET web          → resourceVersion=100
 Client B: PUT web (rv=100) → OK, new rv=101
 Client A: PUT web (rv=100) → 409 Conflict: "the object has been modified; please apply your changes to the latest version"
```
   Client A must re-GET, re-apply its change, and retry. This is how Kubernetes avoids lost updates **without locks**. You'll see this error in real life ("Operation cannot be fulfilled… the object has been modified").
2. **Watch resume point:** `?watch=true&resourceVersion=100` streams every change after version 100.

On `list`, the response has its own `metadata.resourceVersion` representing the snapshot, which you pass to a following `watch`.

### 7.2 `generation` vs `observedGeneration`
- `metadata.generation`: incremented by the API server whenever the **spec** changes (not for status/metadata changes).
- `status.observedGeneration`: the generation the **controller last processed**.
- If `generation != observedGeneration`, the controller hasn't caught up with your latest change yet. `kubectl rollout status` uses this.

```bash
kubectl get deploy web -o jsonpath='gen={.metadata.generation} observed={.status.observedGeneration}{"\n"}'
```

---

## 8. Watch

```
 GET /api/v1/namespaces/default/pods?watch=true&resourceVersion=100
 ← {"type":"ADDED",    "object":{...Pod...}}
 ← {"type":"MODIFIED", "object":{...Pod...}}
 ← {"type":"DELETED",  "object":{...Pod...}}
 ← {"type":"BOOKMARK", ...}                  (progress marker)
 (connection stays open: chunked HTTP stream)
```
- This is how `kubectl get pods -w`, the scheduler, the kubelet, and **every controller** learn about changes with no polling.
- **Informer pattern** (client-go): `LIST` once to fill a local cache → `WATCH` from that `resourceVersion` → keep the cache updated → handlers enqueue keys → workers reconcile. If the watch breaks or the version is too old (`410 Gone`), re-list.
- Watch history is kept for a limited window (compaction in etcd), so a client that falls too far behind must relist.

---

## 9. API deprecation and versioning policy

- **Kubernetes versions:** `1.MINOR.PATCH` (e.g. 1.31.2). ~3 minors a year. Patch releases for ~14 months of each minor.
- **API deprecation rules** (the official policy). Minimum support after deprecation announcement:
  | API level | Minimum lifetime |
  |---|---|
  | **GA (v1)** | 12 months or 3 releases (whichever is longer) |
  | **Beta** | 9 months or 3 releases |
  | **Alpha** | 0 (can vanish any release) |
- **Removed APIs break manifests.** Famous ones: `extensions/v1beta1` Ingress/Deployment (removed 1.22), `networking.k8s.io/v1beta1` Ingress (1.22), `policy/v1beta1` PodSecurityPolicy (removed 1.25), `batch/v1beta1` CronJob (removed 1.25), `autoscaling/v2beta2` HPA (removed 1.26), `flowcontrol…/v1beta2` (1.29).
- **Before upgrading a cluster**, scan for removed APIs:
  - `kubectl get --raw /metrics | grep apiserver_requested_deprecated_apis` shows deprecated APIs that clients are still calling.
  - Tools: **pluto** (`pluto detect-files -d ./manifests`), **kubent** (kube-no-trouble), **kubectl convert** plugin.
  - Warnings: kubectl prints `Warning: … is deprecated in v1.x+, unavailable in v1.y+` on apply. Don't ignore them.
- Check which versions your cluster serves: `kubectl api-versions`, `kubectl explain <kind>` shows the preferred version.

---

## 10. Subresources

Extra endpoints on a resource with separate RBAC.

| Subresource | Purpose | kubectl |
|---|---|---|
| `pods/log` | Read logs | `logs` |
| `pods/exec` | Exec into container | `exec` |
| `pods/portforward` | Port forwarding | `port-forward` |
| `pods/attach` | Attach to process | `attach` |
| `pods/ephemeralcontainers` | Add debug container | `debug` |
| `*/status` | Update only `status` | controllers |
| `*/scale` | Read/write replicas generically (Deployment, ReplicaSet, StatefulSet…) | `scale`, HPA |
| `nodes/proxy`, `services/proxy`, `pods/proxy` | Proxy through API server | `kubectl proxy` paths |
| `pods/eviction` | Graceful eviction honoring PDBs | `drain` |
| `serviceaccounts/token` | Mint a token | `create token` |
| `certificatesigningrequests/approval` | Approve a CSR | `certificate approve` |

Why it matters: you can give someone `pods/log` permission without giving `pods/exec`. Restricting `pods/exec` and `secrets` access is a core security hygiene.

---

## 11. Namespaced vs cluster-scoped resources

```bash
kubectl api-resources --namespaced=true  | head
kubectl api-resources --namespaced=false
```
| Namespaced | Cluster-scoped |
|---|---|
| Pod, Deployment, ReplicaSet, StatefulSet, DaemonSet, Job, CronJob | Node |
| Service, Ingress, NetworkPolicy, Endpoints(Slices) | Namespace |
| ConfigMap, Secret, ServiceAccount | PersistentVolume, StorageClass |
| PersistentVolumeClaim | ClusterRole, ClusterRoleBinding |
| Role, RoleBinding, ResourceQuota, LimitRange | CustomResourceDefinition, IngressClass, PriorityClass |
| HPA, PodDisruptionBudget | Validating/MutatingWebhookConfiguration |

Namespaces provide: scope for names, RBAC boundaries, quotas, network policy targeting, and cleanup (delete namespace = delete contents). They are **not** a hard security/network boundary by themselves.

---

## 12. Extending the API (CRDs preview)

You can add new resource types to the API without changing Kubernetes:
```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata: { name: widgets.example.com }
spec:
  group: example.com
  scope: Namespaced
  names: { plural: widgets, singular: widget, kind: Widget }
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                size: { type: integer }
```
After applying, `kubectl get widgets` works, and you can create `Widget` objects. A custom **controller (operator)** can then reconcile them. This is how Prometheus Operator, cert-manager, Argo CD, and Istio extend Kubernetes. Full coverage in Phase 13.

Related mechanism: **API aggregation**, where a separate API server (e.g. metrics-server → `metrics.k8s.io`) registers via an `APIService` object and the main server proxies requests to it.

---

## 13. Labs

> Cluster from [1.4](../1.4-local-cluster-setup/README.md) required. Scratch namespace: `kubectl create ns lab16 && kubectl config set-context --current --namespace=lab16`.

### Lab 1.6.1: Explore groups and versions
```bash
kubectl api-versions | sort
kubectl api-resources -o wide | head -40
kubectl api-resources --api-group=apps
kubectl api-resources --api-group=""            # core group
kubectl get --raw /apis | jq -r '.groups[] | "\(.name)\t\(.preferredVersion.groupVersion)"'
kubectl explain deployment | head -5            # shows GROUP, KIND, VERSION
```
**Answer in your notes:** Which `apiVersion` do you write for Deployment, Ingress, CronJob, HPA, ClusterRole, StorageClass, Pod? Verify each via `api-resources`.

### Lab 1.6.2: Call the API with `kubectl proxy` and `curl`
```bash
kubectl create deployment web --image=nginx:1.27 --replicas=2
kubectl proxy --port=8001 &
sleep 1

# 1. list
curl -s localhost:8001/api/v1/namespaces/lab16/pods | jq -r '.items[].metadata.name'
# 2. get one
POD=$(kubectl get pod -l app=web -o jsonpath='{.items[0].metadata.name}')
curl -s localhost:8001/api/v1/namespaces/lab16/pods/$POD | jq '.status.phase, .status.podIP'
# 3. named group
curl -s localhost:8001/apis/apps/v1/namespaces/lab16/deployments/web | jq '.spec.replicas'
# 4. label selector
curl -s "localhost:8001/api/v1/namespaces/lab16/pods?labelSelector=app%3Dweb" | jq '.items | length'
# 5. field selector
curl -s "localhost:8001/api/v1/pods?fieldSelector=status.phase%3DRunning" | jq '.items | length'
# 6. logs subresource
curl -s localhost:8001/api/v1/namespaces/lab16/pods/$POD/log | tail -3
# 7. cluster-scoped
curl -s localhost:8001/api/v1/nodes | jq -r '.items[].metadata.name'
# 8. discovery & health
curl -s localhost:8001/version
curl -s localhost:8001/readyz?verbose | head
```
**Create and delete via REST**
```bash
curl -s -X POST -H 'Content-Type: application/json' localhost:8001/api/v1/namespaces/lab16/configmaps \
  -d '{"apiVersion":"v1","kind":"ConfigMap","metadata":{"name":"made-by-curl"},"data":{"hello":"world"}}' | jq '.metadata.name'
kubectl get cm made-by-curl -o yaml
curl -s -X DELETE localhost:8001/api/v1/namespaces/lab16/configmaps/made-by-curl | jq '.status'
```
Then scale a Deployment through the **scale subresource**:
```bash
curl -s -X PATCH -H 'Content-Type: application/merge-patch+json' \
  localhost:8001/apis/apps/v1/namespaces/lab16/deployments/web/scale -d '{"spec":{"replicas":4}}' | jq '.spec'
kubectl get deploy web
kill %1
```

### Lab 1.6.3: Map every kubectl command to a REST call
```bash
kubectl get pods -n lab16 -v=8 2>&1 | grep -E 'GET|Response Status'
kubectl delete pod -l app=web --wait=false -v=8 2>&1 | grep -E 'DELETE|GET|Status'
kubectl apply -f - -v=8 --dry-run=server <<'EOF' 2>&1 | grep -E 'PATCH|POST|GET'
apiVersion: v1
kind: ConfigMap
metadata: { name: probe }
EOF
```
Fill in a table: kubectl command → HTTP verb → path.

### Lab 1.6.4: Watch the API stream
```bash
kubectl proxy --port=8001 &
sleep 1
# Terminal A (this one): open a watch and leave it
curl -N -s "localhost:8001/api/v1/namespaces/lab16/pods?watch=true" | jq -c '{type:.type, name:.object.metadata.name, phase:.object.status.phase}'
```
In **another terminal**:
```bash
kubectl scale deploy web --replicas=0
kubectl scale deploy web --replicas=3
```
Observe the stream of `ADDED`, `MODIFIED`, `DELETED` events as Pods change phase. This is **exactly** what controllers see. Stop with `Ctrl-C`, then `kill %1`.

### Lab 1.6.5: Metadata field tour
```bash
kubectl get pod -l app=web -o json | jq '.items[0].metadata | {name, namespace, uid, resourceVersion, generateName, creationTimestamp, labels, ownerReferences}'
```
Now answer from the output:
1. Which object owns the Pod? Is `controller: true`?
2. What is the `generateName`, and how does it relate to `name`?
3. What does the `pod-template-hash` label do? (Look at the ReplicaSet's selector.)

Compare `uid` and `resourceVersion` before/after deleting and recreating:
```bash
kubectl create cm demo --from-literal=a=1
kubectl get cm demo -o jsonpath='uid={.metadata.uid} rv={.metadata.resourceVersion}{"\n"}'
kubectl patch cm demo -p '{"data":{"a":"2"}}'
kubectl get cm demo -o jsonpath='uid={.metadata.uid} rv={.metadata.resourceVersion}{"\n"}'     # rv changed, uid same
kubectl delete cm demo && kubectl create cm demo --from-literal=a=1
kubectl get cm demo -o jsonpath='uid={.metadata.uid} rv={.metadata.resourceVersion}{"\n"}'     # new uid
```

### Lab 1.6.6: Labels vs annotations
```bash
kubectl label deploy web tier=frontend team=platform
kubectl annotate deploy web description="Customer-facing nginx" owner-email="team@example.com"
kubectl get deploy -l tier=frontend            # label selector works
kubectl get deploy -o jsonpath='{.items[0].metadata.annotations}' ; echo
# Can you select by annotation? Try, and note the result.
kubectl get deploy -l description="Customer-facing nginx"       # no match: annotations aren't selectable
kubectl label deploy web tier-                                   # remove a label
```
Try an invalid label to see validation:
```bash
kubectl label deploy web 'bad key=x'
kubectl label deploy web team="has spaces and is way too long......................................................"
```

### Lab 1.6.7: Optimistic concurrency conflict (see 409)
```bash
kubectl create cm conflict --from-literal=v=1
kubectl get cm conflict -o yaml > /tmp/cm-old.yaml                # holds an old resourceVersion
kubectl patch cm conflict -p '{"data":{"v":"2"}}'                 # bumps resourceVersion
sed -i 's/v: "1"/v: "99"/' /tmp/cm-old.yaml
kubectl replace -f /tmp/cm-old.yaml
# Error: Operation cannot be fulfilled on configmaps "conflict": the object has been modified; please apply your changes to the latest version and try again
```
**Explain** why it failed, and how a client should recover (re-GET, reapply change, retry).
Next, remove the resourceVersion from the file and replace again (it will succeed and overwrite). Think about why that is the "dangerous" choice.

### Lab 1.6.8: `generation` vs `observedGeneration`
```bash
kubectl get deploy web -o jsonpath='gen={.metadata.generation} observed={.status.observedGeneration}{"\n"}'
kubectl set image deploy/web nginx=nginx:1.27.1
kubectl get deploy web -o jsonpath='gen={.metadata.generation} observed={.status.observedGeneration}{"\n"}'
kubectl rollout status deploy/web
kubectl label deploy web foo=bar          # metadata change
kubectl get deploy web -o jsonpath='gen={.metadata.generation}{"\n"}'     # unchanged
```
**Observe:** only a **spec** change bumps `generation`.

### Lab 1.6.9: Owner references and cascading deletion
```bash
kubectl get rs -l app=web -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}/{.items[0].metadata.ownerReferences[0].name}{"\n"}'
kubectl delete deploy web --cascade=foreground --wait=false
kubectl get deploy,rs,pod -l app=web          # note 'Terminating' & deletionTimestamp
kubectl create deployment web --image=nginx:1.27 --replicas=2
kubectl delete deploy web --cascade=orphan
kubectl get rs,pod -l app=web                  # children remain
kubectl get pod -l app=web -o jsonpath='{.items[0].metadata.ownerReferences}'   # empty/removed
kubectl delete rs,pod -l app=web
```

### Lab 1.6.10: Finalizers (create, observe a stuck delete, fix)
```bash
kubectl create cm sticky --from-literal=a=1
kubectl patch cm sticky --type=merge -p '{"metadata":{"finalizers":["example.com/protect"]}}'
kubectl delete cm sticky --wait=false
kubectl get cm sticky -o jsonpath='deletionTimestamp={.metadata.deletionTimestamp} finalizers={.metadata.finalizers}{"\n"}'
kubectl get cm sticky                                  # still there; effectively "Terminating"
# Nobody is going to clear this finalizer. Simulate the controller finishing cleanup:
kubectl patch cm sticky --type=merge -p '{"metadata":{"finalizers":null}}'
kubectl get cm sticky                                  # NotFound: now deleted
```
Real-world: reproduce with a PVC held by a Pod:
```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: pvc-fin }
spec:
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 100Mi } }
EOF
kubectl get pvc pvc-fin -o jsonpath='{.metadata.finalizers}{"\n"}'     # kubernetes.io/pvc-protection
kubectl delete pvc pvc-fin
```
(On kind with the default `WaitForFirstConsumer`, the PVC stays `Pending`. Note the protection finalizer is still present.)

### Lab 1.6.11: Authenticate to the API with a ServiceAccount token
Follow Section 5.3. Then:
1. Confirm `list pods` is allowed (200) and `create configmaps` is denied (403).
2. Read the 403 body and identify the denied *verb*, *resource*, and *namespace*.
3. Check with kubectl: `kubectl auth can-i create configmaps --as=system:serviceaccount:lab16:api-demo -n lab16`.
4. Clean up: `kubectl delete clusterrolebinding api-demo-view; kubectl delete sa api-demo`.

### Lab 1.6.12: Call the API from inside a Pod
```bash
kubectl run apicall --image=curlimages/curl:8.8.0 --restart=Never --command -- sleep 3600
kubectl wait --for=condition=Ready pod/apicall
kubectl exec apicall -- sh -c '
  SA=/var/run/secrets/kubernetes.io/serviceaccount
  curl -s --cacert $SA/ca.crt -H "Authorization: Bearer $(cat $SA/token)" \
       https://kubernetes.default.svc/api/v1/namespaces/$(cat $SA/namespace)/pods | head -c 300; echo
  curl -s --cacert $SA/ca.crt https://kubernetes.default.svc/version'
```
**Observe:** the `default` ServiceAccount is typically forbidden (403) from listing Pods. Compare with the earlier, permitted SA. (RBAC details in Phase 7.) Then clean up: `kubectl delete pod apicall`.

### Lab 1.6.13: Deprecated APIs
```bash
cat <<'EOF' > /tmp/old-cronjob.yaml
apiVersion: batch/v1beta1
kind: CronJob
metadata: { name: old }
spec:
  schedule: "*/5 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never
          containers: [{ name: c, image: busybox:1.36, command: ["date"] }]
EOF
kubectl apply -f /tmp/old-cronjob.yaml        # error: no matches for kind "CronJob" in version "batch/v1beta1"
sed -i 's#batch/v1beta1#batch/v1#' /tmp/old-cronjob.yaml
kubectl apply -f /tmp/old-cronjob.yaml        # works
kubectl get --raw /metrics 2>/dev/null | grep apiserver_requested_deprecated_apis | head   # may need RBAC; try it
```
Optionally install `pluto` and run `pluto detect-files -d /tmp`.

### Lab 1.6.14: Discover a CRD-backed API (preview)
```bash
kubectl get crd                                  # likely empty on a fresh kind cluster
kubectl get apiservices | head                   # aggregated APIs (e.g. metrics.k8s.io if metrics-server installed)
cat <<'EOF' | kubectl apply -f -
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata: { name: widgets.example.com }
spec:
  group: example.com
  scope: Namespaced
  names: { plural: widgets, singular: widget, kind: Widget, shortNames: [wd] }
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties: { size: { type: integer } }
EOF
kubectl api-resources | grep widget
kubectl explain widget.spec
cat <<'EOF' | kubectl apply -f -
apiVersion: example.com/v1
kind: Widget
metadata: { name: w1 }
spec: { size: 3 }
EOF
kubectl get wd
kubectl get --raw /apis/example.com/v1/namespaces/lab16/widgets | jq '.items[].spec'
kubectl delete widget w1; kubectl delete crd widgets.example.com
```
You have just extended the Kubernetes API, and it behaves like any built-in resource.

### Lab 1.6.15: Clean up
```bash
pkill -f "kubectl proxy" 2>/dev/null
kubectl config set-context --current --namespace=default
kubectl delete ns lab16
```

---

## 14. Common mistakes
| Mistake | Fix |
|---|---|
| Wrong `apiVersion` (`apps/v1beta1`, `extensions/v1beta1`) | `kubectl explain <kind>` / `api-resources` shows current version |
| Using `kind: deployment` (lowercase) in YAML | Kind is `CamelCase`: `Deployment` |
| Confusing label and annotation | Need selection → label; arbitrary info → annotation |
| Putting `resourceVersion` in manifests under version control | Remove it; it causes conflicts |
| Deleting a Terminating object's finalizer without understanding it | May leak cloud resources; find the stuck controller first |
| Expecting namespace deletion to be instant | Finalizers/stuck resources can block it |
| Ignoring deprecation warnings | They become hard failures after upgrade |
| Parsing `resourceVersion` as a number | It's opaque |
| Exposing `kubectl proxy` to `0.0.0.0` | It gives your full permissions to anyone who connects |

---

## 15. Self-check questions
1. What is the URL to list Deployments in namespace `shop`?
2. What's the difference between a *resource* and a *kind*?
3. What does the `apiVersion` of a Deployment look like, and why isn't it just `v1`?
4. Alpha vs beta vs GA: which should you run in production?
5. How do labels differ from annotations?
6. What happens when you delete an object that has a finalizer?
7. What is `resourceVersion` for? What error do you get on a stale write?
8. What is `ownerReference` used for?
9. How do `generation` and `observedGeneration` help you?
10. How does a controller learn about changes without polling?
11. Which subresource lets you read logs but not exec? Why does separation matter?
12. How do you call the API from inside a Pod?

<details><summary>Answers</summary>

1. `GET /apis/apps/v1/namespaces/shop/deployments`.
2. Resource = REST endpoint collection (plural, e.g. `deployments`); kind = object type name in manifests (`Deployment`).
3. `apps/v1` because it belongs to the `apps` group at version `v1`; only the legacy core group uses bare `v1`.
4. GA (stable). Beta only knowingly; avoid alpha.
5. Labels identify and are selectable; annotations hold arbitrary non-identifying data, with no selectors.
6. It gets a `deletionTimestamp` and stays Terminating until controllers finish cleanup and remove the finalizer.
7. Optimistic concurrency and watch resume. A stale write gives `409 Conflict` ("the object has been modified…").
8. Declares ownership so the garbage collector can cascade deletes.
9. They show whether the controller has processed your latest spec change.
10. Watch (long-lived HTTP stream, wrapped in informers).
11. `pods/log` vs `pods/exec`; least-privilege RBAC.
12. Use the mounted ServiceAccount token and CA, with the in-cluster address `https://kubernetes.default.svc` (or a client library's in-cluster config).
</details>

---

## Checklist
- [ ] Can build the REST path for any resource (core vs named group, namespaced vs cluster-scoped)
- [ ] Knows alpha, beta, and GA and the deprecation policy
- [ ] Called the API with `kubectl proxy`, `--raw`, and a token
- [ ] Can explain each metadata field: name, namespace, uid, labels, annotations, ownerReferences, finalizers, resourceVersion, generation
- [ ] Reproduced a `409 Conflict` and a finalizer-blocked delete
- [ ] Watched a live API watch stream
- [ ] Created a CRD and used it like a built-in resource
- [ ] Knows how to detect deprecated APIs before an upgrade

## Resources
- https://kubernetes.io/docs/concepts/overview/kubernetes-api/
- https://kubernetes.io/docs/reference/using-api/
- https://kubernetes.io/docs/reference/using-api/deprecation-policy/
- https://kubernetes.io/docs/reference/using-api/api-concepts/ (resourceVersion, watch, pagination)
- https://kubernetes.io/docs/concepts/overview/working-with-objects/ (labels, annotations, finalizers, owners)
- https://kubernetes.io/docs/reference/kubernetes-api/ (full API reference)
- Tools: pluto (FairwindsOps), kubent (doitintl)
