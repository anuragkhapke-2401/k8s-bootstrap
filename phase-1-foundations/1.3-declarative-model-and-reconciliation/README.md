# 1.3 Declarative Model and Reconciliation

This is the **most important idea in Kubernetes**. Everything else is an application of it.

## Table of Contents
1. [Imperative vs declarative](#1-imperative-vs-declarative)
2. [Desired state vs actual state](#2-desired-state-vs-actual-state)
3. [spec vs status](#3-spec-vs-status)
4. [Controllers and control loops](#4-controllers-and-control-loops)
5. [Edge-triggered vs level-triggered](#5-edge-triggered-vs-level-triggered)
6. [Three ways to manage objects](#6-three-ways-to-manage-objects)
7. [How `kubectl apply` works](#7-how-kubectl-apply-works-three-way-merge)
8. [Eventual consistency](#8-eventual-consistency)
9. [Labs](#9-labs)
10. [Common mistakes](#10-common-mistakes)
11. [Self-check](#11-self-check-questions)

---

## 1. Imperative vs declarative

### Everyday analogy
| Imperative | Declarative |
|---|---|
| "Turn left, go 200 m, turn right, park at spot 12." | "Take me to 12 Main Street." |
| *You* specify the steps | *You* specify the destination; the system finds the route |
| Breaks if the starting point changes | Works from wherever you are |

### In Kubernetes
```bash
# IMPERATIVE: tell it what ACTIONS to take
kubectl run nginx --image=nginx
kubectl scale deployment web --replicas=5
kubectl delete pod nginx

# DECLARATIVE: describe the END STATE; Kubernetes works out the actions
kubectl apply -f deployment.yaml
```

### Comparison
| | Imperative commands | Declarative config |
|---|---|---|
| Example | `kubectl create/run/scale/expose/delete` | `kubectl apply -f file.yaml` |
| Record of intent | Only in your shell history | **File in Git** |
| Reproducible | Only if you remember the steps | Yes, apply the same files anywhere |
| Idempotent | No (`create` fails the second time) | **Yes**, apply 10 times and get the same result |
| Reviewable | No | Yes, via pull requests |
| Good for | Quick experiments, exams, debugging | **Everything real** |

> **Rule of thumb:** use imperative commands to *explore and generate YAML*; use declarative apply to *run real systems*.

### Idempotency
Applying the same declaration repeatedly gives the same result. First `apply` creates the object; later `apply`s change only what differs (or nothing). This is what makes automation (CI/CD, GitOps) safe.

---

## 2. Desired state vs actual state

- **Desired state:** what you *want*. Stored in the object's `spec`, in etcd.
- **Actual (observed/current) state:** what *is* the case right now in the world. Reported in the object's `status`.
- **Reconciliation:** the continuous process of making actual = desired.

```
        ┌───────────────┐                    ┌────────────────┐
        │ Desired state │                    │  Actual state  │
        │  replicas: 3  │                    │   2 Pods up    │
        └───────┬───────┘                    └───────┬────────┘
                └──────────────┬─────────────────────┘
                               ▼
                       ┌───────────────┐
                       │  difference?  │── yes ──▶ act (create 1 Pod)
                       └───────────────┘
                               │ no
                               ▼
                      do nothing, keep watching
```

### Thermostat analogy
You set the thermostat to 21 °C (**desired**). It measures the room (**actual**). If it is 19 °C it turns on the heater; at 21 °C it turns it off. It never stops checking. A Kubernetes controller is a thermostat for your infrastructure.

---

## 3. spec vs status

Nearly every Kubernetes object has the same shape:

```yaml
apiVersion: apps/v1          # which API group/version
kind: Deployment             # which type
metadata:                    # identity: name, namespace, labels, annotations, uid…
  name: web
spec:                        # DESIRED state: written by YOU
  replicas: 3
  selector: { matchLabels: { app: web } }
  template: { ... }
status:                      # ACTUAL state: written by CONTROLLERS
  replicas: 3
  readyReplicas: 2
  availableReplicas: 2
  conditions:
    - type: Available
      status: "True"
```

| | `spec` | `status` |
|---|---|---|
| Written by | **You** (or your tooling) | **Kubernetes** (controllers, kubelet) |
| Meaning | "What I want" | "What is happening" |
| Do you apply it? | Yes | **No.** Ignored or overwritten if you try |
| Debugging use | Check your intent | Check reality; **compare to spec** |

**Debugging reflex:** when something is wrong, compare `spec` vs `status`. `replicas: 3` but `readyReplicas: 1` tells you where to look next.

> Exception: a few objects (ConfigMap, Secret, RBAC Roles) have no `spec`/`status`. They just hold `data` or `rules`.

### Subresources
`status` is a **subresource**: it has its own endpoint (`/status`) and its own permissions. This lets controllers update status without being able to change your spec, and vice versa.

---

## 4. Controllers and control loops

### Definition
A **controller** is a process that watches the state of the cluster and makes changes to move the current state toward the desired state. (Official definition.) It is a **control loop**, a concept from robotics and automation.

### The loop
```go
// Pseudocode of a ReplicaSet controller
for {
    rs := watchForChangesToReplicaSets()
    actualPods := listPodsMatching(rs.spec.selector)

    diff := rs.spec.replicas - len(actualPods)
    if diff > 0  { createPods(diff) }
    if diff < 0  { deletePods(-diff) }

    rs.status.replicas = len(actualPods)   // report back
}
```

### Properties of a good controller
- **One job:** a ReplicaSet controller only counts Pods. It doesn't roll out versions. (The Deployment controller does that, *on top of* ReplicaSets.)
- **Idempotent:** running the loop twice does no harm.
- **Self-correcting:** whatever caused the drift (crash, deletion, node failure), the same loop fixes it.
- **Works via the API server only:** reads/writes objects; never talks to other controllers.

### Controllers form layers
```
 You ──▶ Deployment ──▶ ReplicaSet ──▶ Pod ──▶ Containers
          (rollouts)     (count)       (unit)   (kubelet)
          each layer has its own controller watching the layer below it
```
**Ownership:** child objects carry an `ownerReference` to their parent. Delete the parent and the **garbage collector** deletes the children.

### Examples of reconciliation in the wild
| You declare | Controller does |
|---|---|
| `replicas: 3` | Keeps exactly 3 Pods alive |
| Service selector `app=web` | Updates endpoint list as Pods come and go |
| `Service type: LoadBalancer` | Creates/updates a cloud load balancer |
| PVC | Finds or provisions a matching volume and binds it |
| Node stops heartbeating | Marks `NotReady`, evicts Pods |
| HPA target 70% CPU | Adjusts `replicas` on the Deployment |
| Job `completions: 5` | Runs Pods until 5 succeeded |

Everything is the same pattern.

---

## 5. Edge-triggered vs level-triggered

A subtle but powerful design choice:

- **Edge-triggered:** react to *events* ("a Pod was deleted"). If you miss the event (crash, network blip), you never learn about it.
- **Level-triggered:** react to the *current level/state* ("I should have 3 Pods; I see 2"). If you miss events, you still fix things on the next pass.

Kubernetes controllers are **level-triggered**: they use events as a *hint* that something changed, but they always compute the diff from current state. That is why Kubernetes recovers after a controller restart or a missed notification. Controllers also perform a periodic **resync**.

Under the hood, controllers use **informers**: a local cache fed by a **list + watch** against the API server, plus a **work queue** of object keys to reconcile. (You'll write one in Phase 13.)

---

## 6. Three ways to manage objects

Official docs name three techniques. **Do not mix them on the same object.**

| Technique | Commands | Notes |
|---|---|---|
| **Imperative commands** | `kubectl create deployment …`, `scale`, `expose`, `run` | Quick; no file; no history |
| **Imperative object config** | `kubectl create -f f.yaml`, `replace -f f.yaml`, `delete -f f.yaml` | You choose the verb; `create` fails if it exists; `replace` overwrites whole object |
| **Declarative object config** | `kubectl apply -f f.yaml` (or `-f dir/`, `-k kustomize/`) | Kubernetes computes the diff; supports directories; the production standard |

### `create` vs `apply` vs `replace`
```bash
kubectl create -f web.yaml    # 1st run OK
kubectl create -f web.yaml    # ERROR: AlreadyExists
kubectl apply  -f web.yaml    # OK (idempotent). Creates or patches
kubectl replace -f web.yaml   # fails if missing; replaces whole object
```

### Client-side apply vs server-side apply
- **Client-side apply** (default `kubectl apply`): kubectl computes the patch using the `kubectl.kubernetes.io/last-applied-configuration` annotation.
- **Server-side apply** (`kubectl apply --server-side`): the API server tracks **field ownership** per manager in `metadata.managedFields` and flags **conflicts** when two tools fight over a field. This is the future, and it's what GitOps tools increasingly use.

---

## 7. How `kubectl apply` works (three-way merge)

Client-side apply compares **three** things:
1. **Last applied:** what you applied previously (stored in an annotation)
2. **New config:** the file you're applying now
3. **Live state:** what's in the cluster now

Rules of thumb:
- Field **in new file** → set it.
- Field **in last-applied but missing from new file** → *delete* it from live (you removed it on purpose).
- Field **only in live** (set by someone/something else, like an HPA changing `replicas`, or defaulting) → **leave it alone**.

This is why `kubectl apply` plays well with controllers that also modify objects, while `replace` would clobber them.

Gotcha: if your manifest sets `replicas: 3` but an HPA has scaled to 8, every `apply` resets it to 3. Fix: omit `replicas` from the manifest when using an HPA.

See the annotation yourself in Lab 1.3.4.

---

## 8. Eventual consistency

When you run `kubectl apply`, the call returns as soon as the **desired state is saved**. It does not wait for the result.

```
t=0s   apply → API server stores spec.replicas=3 → "deployment.apps/web created"
t=1s   ReplicaSet created, 3 Pods created, still Pending
t=3s   Pods scheduled, containers pulling image
t=10s  Pods Running; status.readyReplicas=3
```

- **"Applied" ≠ "working".** Use `kubectl rollout status` or `kubectl wait` to wait for convergence.
- **Transient errors are normal:** Pods can be `Pending`/`ContainerCreating` for a moment.
- **Failed reconciliations retry** with exponential backoff (hence `CrashLoopBackOff`: the kubelet keeps retrying with longer delays).
- If a controller can't reach the goal (e.g. the image doesn't exist), it keeps trying and records the problem in `status` and events. It doesn't give up silently.

```bash
kubectl apply -f web.yaml
kubectl rollout status deployment/web --timeout=120s
kubectl wait --for=condition=Available deployment/web --timeout=120s
```

---

## 9. Labs

> Requires a cluster (see [1.4](../1.4-local-cluster-setup/README.md)).
> Work in a scratch namespace: `kubectl create ns lab13 && kubectl config set-context --current --namespace=lab13`

### Lab 1.3.1: Imperative → declarative
```bash
# 1. Imperative: works but leaves no record
kubectl create deployment hello --image=nginx:1.27 --replicas=2
kubectl get deploy hello

# 2. Run it again: error, because create isn't idempotent
kubectl create deployment hello --image=nginx:1.27 --replicas=2     # AlreadyExists

# 3. Export what exists as YAML (strip noise manually or with yq)
kubectl get deploy hello -o yaml > hello-live.yaml
wc -l hello-live.yaml          # tons of auto-added fields: status, managedFields, uid…

# 4. Generate a CLEAN manifest without touching the cluster
kubectl create deployment hello2 --image=nginx:1.27 --replicas=2 --dry-run=client -o yaml > hello2.yaml
cat hello2.yaml

# 5. Apply it twice. Notice the output change
kubectl apply -f hello2.yaml    # deployment.apps/hello2 created
kubectl apply -f hello2.yaml    # deployment.apps/hello2 unchanged

# 6. Edit replicas to 4 in the file and apply again
sed -i 's/replicas: 2/replicas: 4/' hello2.yaml
kubectl apply -f hello2.yaml    # deployment.apps/hello2 configured
kubectl get deploy hello2
```
**Observe:** `created` → `unchanged` → `configured`. That is idempotency.

### Lab 1.3.2: Watch self-healing (reconciliation in action)
```bash
kubectl create deployment heal --image=nginx:1.27 --replicas=3

# Terminal A
kubectl get pods -l app=heal -w

# Terminal B: kill a Pod
kubectl delete pod -l app=heal --field-selector=status.phase=Running --wait=false | head -1
# or delete one specific Pod:
POD=$(kubectl get pod -l app=heal -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$POD"
```
**Observe in Terminal A:** the deleted Pod goes `Terminating`, a **new Pod with a different name** appears immediately, and the count returns to 3. Pods are *cattle, not pets*: replaced, never repaired.

Now delete **all** of them:
```bash
kubectl delete pod -l app=heal
kubectl get pods -l app=heal       # 3 new Pods already being created
```

### Lab 1.3.3: Spec vs status
```bash
kubectl get deploy heal -o yaml | sed -n '/^spec:/,/^status:/p' | head -40    # desired
kubectl get deploy heal -o jsonpath='{.status}' | jq                           # actual

# Break reality and compare:
kubectl set image deployment/heal nginx=nginx:does-not-exist
kubectl get deploy heal -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'  # spec: bad image
kubectl get deploy heal -o jsonpath='{.status.readyReplicas}/{.spec.replicas}{"\n"}'   # status: fewer ready
kubectl get pods -l app=heal                                                          # ErrImagePull / ImagePullBackOff
kubectl describe deploy heal | grep -A5 Conditions
```
**Observe:** desired state (new image) is recorded and Kubernetes keeps trying, while old Pods stay up (rolling update safety). Fix it:
```bash
kubectl rollout undo deployment/heal
kubectl rollout status deployment/heal
```

### Lab 1.3.4: See the `last-applied` annotation and the three-way merge
```bash
kubectl apply -f hello2.yaml
kubectl get deploy hello2 -o jsonpath='{.metadata.annotations.kubectl\.kubernetes\.io/last-applied-configuration}' | jq

# A "foreign" change by another actor: imperative scale
kubectl scale deploy hello2 --replicas=7
kubectl get deploy hello2

# Re-apply unchanged file: file says 4, so it is reset to 4
kubectl apply -f hello2.yaml
kubectl get deploy hello2

# Now remove 'replicas' from hello2.yaml, scale to 7 again, and apply:
yq -i 'del(.spec.replicas)' hello2.yaml
kubectl scale deploy hello2 --replicas=7
kubectl apply -f hello2.yaml
kubectl get deploy hello2          # because last-applied had replicas, apply may reset to default 1.
```
**Think:** what happened and why? (Hint: field in last-applied but missing from the new file → deleted → default of 1. This is the same trap as the HPA conflict.)

### Lab 1.3.5: Drift correction on a different resource: Service endpoints
```bash
kubectl create deployment api --image=nginx:1.27 --replicas=2
kubectl expose deployment api --port=80
kubectl get endpointslices -l kubernetes.io/service-name=api

kubectl scale deployment api --replicas=4
kubectl get endpointslices -l kubernetes.io/service-name=api -o jsonpath='{.items[0].endpoints[*].addresses}{"\n"}'
```
**Observe:** you never edited the Service, yet its endpoints updated. A different controller reconciled.

### Lab 1.3.6: Ownership and garbage collection
```bash
kubectl get deploy,rs,pod -l app=api
kubectl get pod -l app=api -o jsonpath='{.items[0].metadata.ownerReferences}' | jq

# Orphan the children:
kubectl delete deploy api --cascade=orphan
kubectl get rs,pod -l app=api              # still there! owner is gone
kubectl delete rs,pod -l app=api           # clean up manually

# Normal cascade:
kubectl create deployment api2 --image=nginx:1.27
kubectl delete deploy api2
kubectl get rs,pod -l app=api2             # all gone
```

### Lab 1.3.7: Wait for convergence
```bash
kubectl apply -f hello2.yaml
kubectl rollout status deploy/hello2
kubectl wait --for=condition=Available deploy/hello2 --timeout=60s && echo READY
```
Use these in scripts and CI instead of `sleep`.

### Lab 1.3.8: Clean up
```bash
kubectl config set-context --current --namespace=default
kubectl delete ns lab13
```

---

## 10. Common mistakes
| Mistake | Why it hurts | Do instead |
|---|---|---|
| Mixing `create` and `apply` on the same object | Missing `last-applied` → odd diffs | Pick `apply` |
| Editing live objects with `kubectl edit` in production | Drift from Git, lost on next apply | Edit file, apply (or let GitOps do it) |
| Manifest sets `replicas` while an HPA manages it | Each apply resets scale | Omit `replicas` |
| Treating `kubectl apply` returning as "done" | Rollout may be failing | `rollout status` / `wait` |
| Trying to set `status` in YAML | Ignored | Only write `spec` |
| Fixing a Pod by hand | Replaced by its controller | Fix the template/controller |
| Applying `kubectl get -o yaml` output | Contains `status`, `uid`, `resourceVersion` (can conflict) | Generate clean YAML with `--dry-run=client -o yaml` |

---

## 11. Self-check questions
1. What is the difference between imperative and declarative management? Give one command of each.
2. What does *idempotent* mean, and why does it matter for CI/CD?
3. Who writes `spec`? Who writes `status`?
4. Why does a deleted Pod owned by a ReplicaSet come back, but a bare Pod doesn't?
5. What does *level-triggered* mean, and why is it more robust than edge-triggered?
6. `kubectl apply` returned successfully but the app is down. How is that possible?
7. What are the three inputs to a client-side apply three-way merge?
8. Why shouldn't you set `replicas` in a manifest that also has an HPA?
9. What does `--cascade=orphan` do?
10. Name three controllers and what each reconciles.

<details><summary>Answers</summary>

1. Imperative = tell steps (`kubectl scale`); declarative = declare end state (`kubectl apply -f`).
2. Applying repeatedly gives the same result, so pipelines can safely re-run.
3. You write spec; Kubernetes controllers/kubelet write status.
4. A controller continuously reconciles the owned count; a bare Pod has no controller.
5. It computes actions from current state rather than reacting only to events, so missed events are harmless.
6. Apply only stores desired state; reconciliation (image pull, scheduling, probes) happens afterwards and may fail.
7. Last-applied annotation, new manifest, live object.
8. Each apply would reset the HPA-chosen count.
9. Deletes the parent but leaves children running with their ownerReference removed.
10. e.g. ReplicaSet → Pod count; Node → node health/eviction; EndpointSlice → Service backends; HPA → replicas; Job → completions.
</details>

---

## Checklist
- [ ] Can explain declarative vs imperative with examples
- [ ] Can explain desired vs actual state, and spec vs status
- [ ] Can describe a control loop and name five controllers
- [ ] Understands level-triggered reconciliation
- [ ] Knows `create` vs `apply` vs `replace`, and what the last-applied annotation does
- [ ] Watched self-healing and ownership/garbage collection live
- [ ] Uses `rollout status` / `wait` instead of assuming apply = done

## Resources
- https://kubernetes.io/docs/concepts/architecture/controller/
- https://kubernetes.io/docs/tasks/manage-kubernetes-objects/ (imperative vs declarative)
- https://kubernetes.io/docs/reference/using-api/server-side-apply/
- Blog: *Kubernetes Controllers: level-triggered vs edge-triggered* (search "level triggered Kubernetes")
- Book: *Programming Kubernetes* (Hausenblas & Schimanski), early chapters
