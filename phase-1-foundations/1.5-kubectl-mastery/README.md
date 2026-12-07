# 1.5 kubectl Mastery

`kubectl` is your main tool for the next several months. Speed and fluency here pay off in daily work, in debugging at 3 AM, and in the CKA/CKAD exams.

## Table of Contents
1. [How kubectl works](#1-how-kubectl-works)
2. [Command anatomy](#2-command-anatomy)
3. [Viewing resources: get, describe](#3-viewing-resources)
4. [Creating and changing resources](#4-creating-and-changing-resources)
5. [Deleting resources](#5-deleting-resources)
6. [Debugging commands](#6-debugging-commands)
7. [Discovery: explain, api-resources](#7-discovery-explain-api-resources-api-versions)
8. [Output formats](#8-output-formats)
9. [Dry-run, diff, and generating YAML](#9-dry-run-diff-and-generating-yaml)
10. [Selecting objects](#10-selecting-objects-labels-fields-namespaces)
11. [Productivity: aliases, completion, plugins, tools](#11-productivity)
12. [Labs](#12-labs)
13. [Common mistakes](#13-common-mistakes)
14. [Cheat sheet](#14-cheat-sheet)
15. [Self-check](#15-self-check-questions)

> All labs assume the kind cluster from [1.4](../1.4-local-cluster-setup/README.md). Use a scratch namespace: `kubectl create ns lab15 && kubectl config set-context --current --namespace=lab15`.

---

## 1. How kubectl works

```
 kubectl get pods
    │ 1. read ~/.kube/config → current context → server URL + credentials
    │ 2. turn the command into a REST call:  GET /api/v1/namespaces/<ns>/pods
    │ 3. send over HTTPS
    ▼
 API server ──▶ JSON response
    │
    ▼ 4. kubectl formats it as a table (or yaml/json/jsonpath)
```
Every `kubectl` command is just a **REST API call**. See it with verbosity:
```bash
kubectl get pods -v=6      # shows URLs called
kubectl get pods -v=8      # also request/response bodies (headers)
kubectl get pods -v=9      # full detail incl. curl equivalent
```
Server-side printing: the "table" columns (`NAME READY STATUS…`) are produced by the **server** (`Accept: application/json;as=Table`) so custom resources can define their own columns.

---

## 2. Command anatomy

```
kubectl  <verb>  <resource-type>  <name>   [flags]
          get     pods             nginx    -n dev -o yaml
          delete  deployment       web
          apply   -f               file.yaml
```

- **Resource type forms:** singular, plural, or short name all work: `pod`, `pods`, `po`. Short names: `po`, `deploy`, `rs`, `svc`, `ns`, `no`, `cm`, `pv`, `pvc`, `sa`, `ing`, `ds`, `sts`, `cj`, `hpa`, `netpol`, `ep`. Find them in `kubectl api-resources`.
- **Multiple types:** `kubectl get pods,svc,deploy`  (comma, no spaces). `kubectl get all` shows only a subset of types ("all" is a legacy category, not truly everything).
- **Multiple names:** `kubectl get pod a b c`
- **Type/name form:** `kubectl get pod/web deploy/api`
- **Global flags:** `-n/--namespace`, `-A/--all-namespaces`, `--context`, `--kubeconfig`, `-o`, `-l`, `--field-selector`, `-v`, `--request-timeout`, `--as` (impersonate).

---

## 3. Viewing resources

### 3.1 `get`: list objects (table)
```bash
kubectl get nodes
kubectl get pods                       # current namespace
kubectl get pods -n kube-system
kubectl get pods -A                    # every namespace
kubectl get pods -o wide               # + IP, NODE, etc.
kubectl get pods --show-labels
kubectl get pods -L app,tier           # labels as columns
kubectl get pods -w                    # watch for changes (stream)
kubectl get pods --sort-by=.metadata.creationTimestamp
kubectl get pods --sort-by=.status.startTime
kubectl get pod web -o yaml            # one object, full YAML
kubectl get deploy,rs,pod,svc          # several kinds
kubectl get events --sort-by=.lastTimestamp
kubectl get pods --no-headers | wc -l  # count
```

### 3.2 `describe`: human-readable detail + **events**
```bash
kubectl describe pod web
kubectl describe node worker1
kubectl describe deploy web
```
The **Events** section at the bottom is the first place to look when something is wrong (scheduling failures, image pull errors, probe failures, OOM).

`get` vs `describe`:
| | `get -o yaml` | `describe` |
|---|---|---|
| Format | Raw object | Summarised, human-friendly |
| Shows events | No | **Yes** |
| Shows related objects | No | Yes (e.g. owners, volumes, node) |
| Good for scripting | Yes | No |

### 3.3 `top`: resource usage (needs metrics-server)
```bash
kubectl top nodes
kubectl top pods -A --sort-by=memory
kubectl top pod web --containers
```
(Install metrics-server on kind; see Lab 1.5.9.)

---

## 4. Creating and changing resources

### 4.1 `apply`: declarative (use this the most)
```bash
kubectl apply -f deploy.yaml
kubectl apply -f ./manifests/              # all files in a folder
kubectl apply -R -f ./manifests/           # recursive
kubectl apply -f https://example.com/x.yaml
kubectl apply -k ./overlay/                # kustomize
cat deploy.yaml | kubectl apply -f -       # from stdin
kubectl apply -f deploy.yaml --server-side
```

### 4.2 `create`: imperative (great for generating YAML)
```bash
kubectl create namespace dev
kubectl create deployment web --image=nginx:1.27 --replicas=3
kubectl create configmap app --from-literal=MODE=prod --from-file=app.conf
kubectl create secret generic db --from-literal=password=s3cr3t
kubectl create job once --image=busybox -- echo hi
kubectl create cronjob tick --image=busybox --schedule="*/1 * * * *" -- date
kubectl create serviceaccount app-sa
kubectl create role / rolebinding / clusterrole ...   # RBAC (Phase 7)
kubectl create ingress ...
```

### 4.3 `run`: a single Pod
```bash
kubectl run nginx --image=nginx:1.27
kubectl run tmp --image=busybox:1.36 --rm -it --restart=Never -- sh      # throw-away shell
kubectl run curl --image=curlimages/curl --rm -it --restart=Never -- curl -s http://web
kubectl run web --image=nginx --port=80 --labels="app=web,tier=fe" --env="A=1"
```
Modern kubectl: `run` creates only Pods (older versions created Deployments).

### 4.4 `expose`: create a Service
```bash
kubectl expose deployment web --port=80 --target-port=80 --type=ClusterIP
kubectl expose pod nginx --port=80 --name=nginx-svc
```

### 4.5 `scale`, `set`, `rollout`
```bash
kubectl scale deployment web --replicas=5
kubectl scale deployment web --current-replicas=5 --replicas=3     # conditional
kubectl set image deployment/web nginx=nginx:1.27.1
kubectl set env deployment/web LOG_LEVEL=debug
kubectl set resources deployment/web --limits=cpu=500m,memory=256Mi --requests=cpu=100m,memory=128Mi
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout history deployment/web --revision=2
kubectl rollout undo deployment/web
kubectl rollout undo deployment/web --to-revision=1
kubectl rollout restart deployment/web          # rolling restart (new Pods)
kubectl rollout pause deployment/web
kubectl rollout resume deployment/web
```

### 4.6 `edit`: open live object in `$EDITOR`
```bash
KUBE_EDITOR="vim" kubectl edit deployment web
```
Saving applies the change immediately. Quick for debugging, but it **bypasses Git**, so don't make it a habit in real environments.

### 4.7 `patch`: surgical changes
```bash
# strategic merge patch (default): understands lists by key
kubectl patch deployment web -p '{"spec":{"replicas":4}}'
# JSON merge patch
kubectl patch deployment web --type=merge -p '{"metadata":{"labels":{"team":"a"}}}'
# JSON patch (RFC 6902), precise operations
kubectl patch deployment web --type=json -p '[{"op":"replace","path":"/spec/template/spec/containers/0/image","value":"nginx:1.27.1"}]'
```

### 4.8 `label`, `annotate`, `taint`, `cordon`
```bash
kubectl label pod web tier=frontend
kubectl label pod web tier-                 # trailing '-' removes
kubectl label pod web tier=backend --overwrite
kubectl annotate pod web note="hello"
kubectl cordon node1 ; kubectl uncordon node1 ; kubectl drain node1 --ignore-daemonsets
kubectl taint nodes node1 key=value:NoSchedule
```

### 4.9 `replace` and `apply --force`
```bash
kubectl replace -f deploy.yaml              # whole-object replace; must exist
kubectl replace --force -f pod.yaml         # delete + create (needed to change immutable fields)
```

---

## 5. Deleting resources
```bash
kubectl delete pod web
kubectl delete -f deploy.yaml
kubectl delete deployment,svc -l app=web
kubectl delete pods --all                           # all in current namespace (careful!)
kubectl delete pod web --grace-period=0 --force     # last resort; skips graceful shutdown
kubectl delete pod web --wait=false                 # return immediately
kubectl delete ns lab                               # deletes EVERYTHING inside it
kubectl delete deploy web --cascade=orphan          # keep children
```
Defaults: Pods get `terminationGracePeriodSeconds` (30 s) after `SIGTERM` before `SIGKILL`. `--force` is dangerous for StatefulSets (can cause two Pods with the same identity).

---

## 6. Debugging commands

### 6.1 `logs`
```bash
kubectl logs web                          # single-container pod
kubectl logs web -c sidecar               # specific container
kubectl logs web -f                       # follow
kubectl logs web --tail=50
kubectl logs web --since=10m
kubectl logs web --timestamps
kubectl logs web --previous               # LAST (crashed) container instance. Key for CrashLoopBackOff
kubectl logs deploy/web                   # picks a Pod of the deployment
kubectl logs -l app=web --all-containers --prefix --tail=20
```

### 6.2 `exec`: run a command in a container
```bash
kubectl exec web -- ls /usr/share/nginx/html
kubectl exec -it web -- sh                # interactive shell (use bash if available)
kubectl exec -it web -c sidecar -- sh
kubectl exec deploy/web -- env
```
Everything after `--` is the command (the `--` separates kubectl flags from the container command).

### 6.3 `port-forward`: reach a Pod/Service from your laptop
```bash
kubectl port-forward pod/web 8080:80      # localhost:8080 → pod:80
kubectl port-forward svc/web 8080:80
kubectl port-forward deploy/web 8080:80
kubectl port-forward --address 0.0.0.0 svc/web 8080:80
```
Debug/dev only: it is a tunnel via the API server for one Pod, not a production access method.

### 6.4 `cp`: copy files
```bash
kubectl cp web:/etc/nginx/nginx.conf ./nginx.conf
kubectl cp ./index.html web:/usr/share/nginx/html/index.html -c nginx
```
Needs `tar` inside the container.

### 6.5 `debug`: ephemeral containers and node debugging
```bash
kubectl debug -it web --image=busybox:1.36 --target=nginx          # attach a debug container to a running Pod
kubectl debug web -it --image=busybox --copy-to=web-debug          # copy of the Pod with changes
kubectl debug node/worker1 -it --image=ubuntu                       # shell on a node (host fs at /host)
```
This is essential for **distroless** images that have no shell.

### 6.6 `events`, `auth`, and misc
```bash
kubectl events                                   # newer, nicer than 'get events'
kubectl events --for pod/web
kubectl auth can-i create pods                   # RBAC check
kubectl auth can-i delete nodes --as=jane
kubectl auth whoami
kubectl cluster-info
kubectl cluster-info dump | head
kubectl version
kubectl get --raw /healthz                       # raw API call
kubectl get --raw /readyz?verbose
kubectl wait --for=condition=Ready pod/web --timeout=60s
kubectl wait --for=delete pod/web --timeout=60s
```

---

## 7. Discovery: explain, api-resources, api-versions

### 7.1 `explain`: built-in documentation of every field
```bash
kubectl explain pod
kubectl explain pod.spec
kubectl explain pod.spec.containers
kubectl explain pod.spec.containers.resources
kubectl explain pod.spec.containers.livenessProbe.httpGet
kubectl explain deployment.spec.strategy --recursive     # whole tree
kubectl explain deploy --api-version=apps/v1
```
Reading output: `FIELD`, `TYPE`, `DESCRIPTION`, `-required-` markers. It works for CRDs too, and requires **no internet**, which is why it is allowed (and key) in exams.

**Workflow to write YAML from nothing:**
1. `kubectl explain <kind>`: see top-level fields.
2. Drill down: `kubectl explain <kind>.spec.<field>`.
3. Or generate: `kubectl create … --dry-run=client -o yaml` and edit.

### 7.2 `api-resources`: every resource type your cluster knows
```bash
kubectl api-resources                              # name, shortnames, apiVersion, namespaced, kind
kubectl api-resources --namespaced=true
kubectl api-resources --namespaced=false           # cluster-scoped: nodes, pv, ns, clusterroles…
kubectl api-resources --api-group=apps
kubectl api-resources -o wide                      # includes supported VERBS
kubectl api-resources --verbs=list -o name
```
Use it to find the **short name**, **apiVersion**, and **scope** for a kind.

### 7.3 `api-versions`
```bash
kubectl api-versions                               # e.g. apps/v1, batch/v1, networking.k8s.io/v1
```

---

## 8. Output formats

`-o` / `--output` options:

| Flag | Result |
|---|---|
| (none) | Human table |
| `-o wide` | Table + extra columns |
| `-o name` | `pod/web` (great for scripts) |
| `-o yaml` / `-o json` | Full object |
| `-o jsonpath='…'` | Extract fields with JSONPath |
| `-o jsonpath-file=f` | JSONPath from a file |
| `-o custom-columns=…` | Your own table |
| `-o go-template='…'` | Go templating |
| `-o custom-columns-file=f` | Columns from a file |

### 8.1 JSONPath
```bash
# Single field
kubectl get pod web -o jsonpath='{.status.podIP}'
kubectl get pod web -o jsonpath='{.spec.containers[0].image}'

# All items: .items[*]
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
# One per line with range
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'

# Filter: ?(@.field==value)
kubectl get nodes -o jsonpath='{.items[?(@.status.conditions[-1].type=="Ready")].metadata.name}'
kubectl get svc -o jsonpath='{.items[?(@.spec.type=="NodePort")].metadata.name}'

# Keys with dots must be escaped
kubectl get pod web -o jsonpath='{.metadata.annotations.kubectl\.kubernetes\.io/last-applied-configuration}'
# Decode a secret value
kubectl get secret db -o jsonpath='{.data.password}' | base64 -d
```
JSONPath cheat: `$` root (implicit), `.field`, `[0]`, `[*]`, `[-1]` last, `[?()]` filter, `@` current, `{range}…{end}` loop, `{"\n"}` literal text.

### 8.2 custom-columns
```bash
kubectl get pods -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,IP:.status.podIP,IMAGE:.spec.containers[0].image
kubectl get nodes -o custom-columns=NAME:.metadata.name,CPU:.status.capacity.cpu,MEM:.status.capacity.memory
```

### 8.3 With `jq` (often easier)
```bash
kubectl get pods -o json | jq -r '.items[] | [.metadata.name, .status.phase] | @tsv'
kubectl get pods -A -o json | jq '.items | group_by(.spec.nodeName) | map({node: .[0].spec.nodeName, pods: length})'
```

---

## 9. Dry-run, diff, and generating YAML

### 9.1 `--dry-run`
| Mode | Meaning |
|---|---|
| `--dry-run=client` | kubectl prints what it *would* send; **no API call** |
| `--dry-run=server` | Sent to the API server, goes through validation/admission, **not persisted** |

```bash
kubectl create deployment web --image=nginx:1.27 --replicas=3 --dry-run=client -o yaml > web.yaml
kubectl run tmp --image=busybox --dry-run=client -o yaml -- sleep 3600 > pod.yaml
kubectl expose deploy web --port=80 --dry-run=client -o yaml > svc.yaml
kubectl create cm app --from-literal=a=1 --dry-run=client -o yaml
kubectl create job j --image=busybox --dry-run=client -o yaml -- echo hi
kubectl create cronjob c --image=busybox --schedule="0 * * * *" --dry-run=client -o yaml -- date
kubectl apply -f web.yaml --dry-run=server        # full validation without creating
```
This is the fastest way to write a manifest, and **the** core exam technique: generate, edit, apply.

### 9.2 `diff`
```bash
kubectl diff -f web.yaml          # shows what apply WOULD change. Exit code 1 if differences
```
Use it in CI and before applying to production. Think `git diff` for your cluster.

### 9.3 `kubectl get -o yaml` for existing objects
It includes noise (`status`, `managedFields`, `uid`, `resourceVersion`, `creationTimestamp`). Strip with `yq`:
```bash
kubectl get deploy web -o yaml | yq 'del(.status, .metadata.managedFields, .metadata.uid, .metadata.resourceVersion, .metadata.creationTimestamp, .metadata.generation)'
```
Or install the `neat` plugin: `kubectl neat`.

---

## 10. Selecting objects: labels, fields, namespaces

```bash
# Label selectors
kubectl get pods -l app=web
kubectl get pods -l 'app in (web,api)'
kubectl get pods -l 'tier!=db'
kubectl get pods -l app=web,tier=fe            # AND
kubectl get pods -l '!canary'                  # label absent
# Field selectors (limited fields: metadata.name, metadata.namespace, status.phase, spec.nodeName…)
kubectl get pods --field-selector=status.phase=Running
kubectl get pods -A --field-selector=spec.nodeName=worker1
kubectl get pods --field-selector=status.phase!=Running -A
# Namespaces
kubectl get pods -n dev
kubectl get pods -A
kubectl delete pods -l app=old -n dev
```
Labels are the glue of Kubernetes (Services, Deployments, NetworkPolicy…), so you'll use selectors constantly.

---

## 11. Productivity

### 11.1 Shell completion
```bash
# bash
source <(kubectl completion bash)
echo 'source <(kubectl completion bash)' >> ~/.bashrc
# zsh
source <(kubectl completion zsh)
echo 'source <(kubectl completion zsh)' >> ~/.zshrc
```

### 11.2 Aliases (exam-proven)
```bash
alias k=kubectl
complete -o default -F __start_kubectl k          # bash: keep completion working for `k`
alias kgp='kubectl get pods'
alias kgpa='kubectl get pods -A'
alias kd='kubectl describe'
alias kaf='kubectl apply -f'
alias kdel='kubectl delete'
alias kx='kubectl exec -it'
alias kl='kubectl logs'
export do="--dry-run=client -o yaml"              # then: k run x --image=nginx $do
export now="--force --grace-period 0"             # exam speed trick
```

### 11.3 Tools worth installing
| Tool | What it gives you | Install |
|---|---|---|
| **kubectx / kubens** | Fast context and namespace switching | `brew install kubectx` or from github.com/ahmetb/kubectx |
| **k9s** | Terminal UI for exploring and managing the cluster | `brew install k9s` / releases page |
| **krew** | Plugin manager for kubectl | krew.sigs.k8s.io |
| **stern** | Tail logs from multiple Pods (regex) | `brew install stern` |
| **kubectl-neat** | Clean up exported YAML | `kubectl krew install neat` |
| **kube-ps1** | Show context/namespace in shell prompt | github.com/jonmosco/kube-ps1 |
| **kubecolor** | Coloured kubectl output | github.com/kubecolor/kubecolor |
| **Lens / Headlamp** | GUI | lens.dev / headlamp.dev |

**kubectx / kubens:**
```bash
kubectx                  # list contexts
kubectx lab              # switch
kubectx -                # previous context
kubens                   # list namespaces
kubens dev               # set default namespace
kubens -                 # previous
```

**k9s basics:** `:pods`, `:deploy`, `:svc`, `:ns`, `:nodes` to switch views; `/` to filter; `d` describe; `l` logs; `s` shell; `y` yaml; `ctrl-d` delete; `?` help; `:q` quit.

### 11.4 Plugins
Any executable named `kubectl-foo` on your `PATH` becomes `kubectl foo`.
```bash
kubectl plugin list
# install krew, then:
kubectl krew search
kubectl krew install ctx ns neat tree
kubectl tree deployment web       # shows ownership hierarchy
```

### 11.5 Context in the prompt (safety)
Install `kube-ps1`, so prompts show `(⎈|lab:default)`. This habit prevents "wrong cluster" accidents.

---

## 12. Labs

```bash
kubectl create ns lab15 && kubectl config set-context --current --namespace=lab15
```

### Lab 1.5.1: Set up your shell
1. Enable completion and the `k` alias (11.1, 11.2).
2. Verify: type `k get po<TAB>` and `k get pods -n kube-s<TAB>`.
3. Install `kubectx`, `kubens`, `k9s`, and `stern` (or at least k9s).

### Lab 1.5.2: See the REST calls behind kubectl
```bash
kubectl get pods -v=6
kubectl create deployment v --image=nginx:1.27 -v=6 2>&1 | grep -E 'POST|GET'
```
Write down the HTTP verb and URL for: list Pods, create Deployment, get a single Pod.

### Lab 1.5.3: Master `get` and output formats
```bash
kubectl create deployment web --image=nginx:1.27 --replicas=3
kubectl get pods -o wide
kubectl get pods --show-labels
kubectl get pods -o name
kubectl get pods -o yaml | head -50
```
Now solve with **one command each** (using `jsonpath` or `custom-columns`):
1. Print only the Pod IPs, space-separated.
2. Table: `POD`, `NODE`, `IMAGE`, `PHASE`.
3. Print the name of the node each Pod is on, one `pod -> node` per line.
4. Find the node with the largest `allocatable.memory`.
5. List all container images used by every Pod in all namespaces, unique and sorted.
6. Print the `Ready` condition status of every node.

<details><summary>Solutions</summary>

```bash
# 1
kubectl get pods -o jsonpath='{.items[*].status.podIP}'
# 2
kubectl get pods -o custom-columns=POD:.metadata.name,NODE:.spec.nodeName,IMAGE:.spec.containers[0].image,PHASE:.status.phase
# 3
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{" -> "}{.spec.nodeName}{"\n"}{end}'
# 4
kubectl get nodes -o custom-columns=NAME:.metadata.name,MEM:.status.allocatable.memory
# 5
kubectl get pods -A -o jsonpath='{range .items[*]}{range .spec.containers[*]}{.image}{"\n"}{end}{end}' | sort -u
# 6
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.conditions[?(@.type=="Ready")].status}{"\n"}{end}'
```
</details>

### Lab 1.5.4: Generate YAML with `--dry-run`, edit, apply
```bash
mkdir -p ~/k8s-labs/1.5 && cd ~/k8s-labs/1.5

# 1. A Deployment
kubectl create deployment api --image=nginx:1.27 --replicas=2 --port=80 --dry-run=client -o yaml > api-deploy.yaml
# 2. Expose it
kubectl expose deployment api --port=80 --dry-run=client -o yaml > api-svc.yaml 2>/dev/null \
  || (kubectl apply -f api-deploy.yaml && kubectl expose deployment api --port=80 --dry-run=client -o yaml > api-svc.yaml)
# 3. A one-shot Pod with a command
kubectl run sleeper --image=busybox:1.36 --dry-run=client -o yaml -- sleep 3600 > sleeper.yaml
# 4. A ConfigMap
kubectl create configmap app-config --from-literal=MODE=dev --from-literal=LEVEL=debug --dry-run=client -o yaml > cm.yaml
# 5. A CronJob
kubectl create cronjob tick --image=busybox:1.36 --schedule="*/1 * * * *" --dry-run=client -o yaml -- date > cron.yaml

ls -l
```
Edit `api-deploy.yaml` (add `resources.requests/limits`, `readinessProbe`) using `kubectl explain` to find the field names, **without Googling**:
```bash
kubectl explain deployment.spec.template.spec.containers.resources
kubectl explain deployment.spec.template.spec.containers.readinessProbe.httpGet
```
Then:
```bash
kubectl diff -f api-deploy.yaml      # (first time: shows creation diff)
kubectl apply -f . --dry-run=server  # validate everything server-side
kubectl apply -f .
kubectl get all
```

### Lab 1.5.5: Explain-driven YAML writing
Write a Pod manifest that has: a container `nginx:1.27`, env var `GREETING=hi`, memory limit `128Mi`, and a `livenessProbe` HTTP GET on `/` port 80, using **only** `kubectl explain` (no docs, no copy-paste):
```bash
kubectl explain pod.spec.containers.env
kubectl explain pod.spec.containers.resources.limits
kubectl explain pod.spec.containers.livenessProbe.httpGet
```
Apply, then verify with `kubectl describe pod`. Do it again, timed. Target: under 4 minutes.

### Lab 1.5.6: Edit, patch, set, rollout
```bash
kubectl set image deployment/web nginx=nginx:1.27.1
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl annotate deployment/web kubernetes.io/change-cause="upgrade to 1.27.1"
kubectl set image deployment/web nginx=nginx:broken
kubectl rollout status deployment/web --timeout=20s     # times out
kubectl get pods
kubectl rollout undo deployment/web
kubectl patch deployment web -p '{"spec":{"replicas":5}}'
kubectl patch deployment web --type=json -p '[{"op":"add","path":"/metadata/labels/team","value":"platform"}]'
kubectl get deploy web --show-labels
kubectl rollout restart deployment/web
```

### Lab 1.5.7: Debugging toolkit
```bash
kubectl run broken --image=nginx:doesnotexist
kubectl get pod broken                       # ErrImagePull → ImagePullBackOff
kubectl describe pod broken | tail -15       # read Events
kubectl delete pod broken

kubectl run crash --image=busybox:1.36 -- sh -c 'echo starting; sleep 2; exit 1'
kubectl get pod crash -w                     # CrashLoopBackOff
kubectl logs crash                           # current
kubectl logs crash --previous                # last run
kubectl describe pod crash | grep -A8 'Last State'
kubectl delete pod crash

kubectl exec -it deploy/web -- sh -c 'hostname; ls /usr/share/nginx/html; exit'
kubectl port-forward deploy/web 8080:80 &
curl -sI localhost:8080 | head -1 ; kill %1
kubectl cp deploy/web:/etc/nginx/nginx.conf ./nginx.conf 2>/dev/null || \
  kubectl cp "$(kubectl get pod -l app=web -o name | head -1 | cut -d/ -f2)":/etc/nginx/nginx.conf ./nginx.conf
head -5 nginx.conf
kubectl debug -it "$(kubectl get pod -l app=web -o name | head -1)" --image=busybox:1.36 --target=nginx -- sh
```

### Lab 1.5.8: Selectors and multi-pod logs
```bash
kubectl label pods -l app=web tier=frontend
kubectl get pods -l tier=frontend
kubectl get pods -l 'app in (web,api)' --show-labels
kubectl get pods --field-selector=status.phase=Running
kubectl logs -l app=web --prefix --tail=2
stern web --tail 2        # if stern is installed
```

### Lab 1.5.9: Metrics with `kubectl top`
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
# kind needs --kubelet-insecure-tls because kubelet certs aren't signed by the cluster CA:
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl -n kube-system rollout status deploy/metrics-server
sleep 30
kubectl top nodes
kubectl top pods -A --sort-by=memory | head
```

### Lab 1.5.10: Discover the cluster
```bash
kubectl api-resources | wc -l
kubectl api-resources --namespaced=false -o name
kubectl api-resources --api-group=apps -o wide
kubectl api-versions | sort | head -30
kubectl explain cronjob.spec.concurrencyPolicy
kubectl get --raw /readyz?verbose | head
```
**Answer:** Is `Node` namespaced? Which API group is `Ingress` in? What verbs does `pods/log` support? (Hint: `api-resources -o wide` shows only main resources, so check `kubectl get --raw /api/v1 | jq`.)

### Lab 1.5.11: Speed drill (timed)
Each task: **time yourself**; target is ≤ 60 s each.
1. Create namespace `speed`; run a Pod `p1` (nginx) in it with label `env=test`.
2. Create a Deployment `d1` (image redis:7, 3 replicas) and scale it to 5.
3. Expose `d1` as a ClusterIP Service on port 6379.
4. Output all Pod names in `speed` sorted by creation time.
5. Update `d1` to image `redis:7.2`, check rollout, then undo.
6. Create a Job that prints "done" and read its logs.
7. Get the cluster-wide list of Pods not in the `Running` state.
8. Delete everything in namespace `speed` in one command.

<details><summary>Sample solutions</summary>

```bash
k create ns speed; k -n speed run p1 --image=nginx --labels=env=test
k -n speed create deploy d1 --image=redis:7 --replicas=3; k -n speed scale deploy d1 --replicas=5
k -n speed expose deploy d1 --port=6379
k -n speed get pods --sort-by=.metadata.creationTimestamp -o name
k -n speed set image deploy/d1 redis=redis:7.2; k -n speed rollout status deploy/d1; k -n speed rollout undo deploy/d1
k -n speed create job j1 --image=busybox -- echo done; k -n speed wait --for=condition=complete job/j1; k -n speed logs job/j1
k get pods -A --field-selector=status.phase!=Running
k delete ns speed
```
</details>

### Lab 1.5.12: Clean up
```bash
kubectl config set-context --current --namespace=default
kubectl delete ns lab15
```

---

## 13. Common mistakes
| Mistake | Fix |
|---|---|
| Wrong namespace → "No resources found" | `-n <ns>` or `-A`; check `kubectl config view --minify` |
| Wrong context → changed prod! | Prompt with context; `kubectx`; double-check before delete |
| Forgetting `--` before the container command | `kubectl exec pod -- ls -l` |
| `kubectl get all` "shows everything" | It doesn't (no ConfigMaps, Secrets, Ingress, PVC…) |
| Using `--force --grace-period=0` routinely | Skips graceful shutdown; use only for stuck Pods |
| `kubectl edit` in prod | Config drift; change Git |
| Not using `--previous` on crashing Pods | You see the *new* empty container's logs |
| Piping `get -o yaml` into `apply` | Includes status/uid/resourceVersion; generate clean YAML instead |
| `kubectl cp` fails | Container lacks `tar`; use `exec` + `cat`, or `kubectl debug` |
| Forgetting `base64 -d` on Secret data | Values in `.data` are base64 |

---

## 14. Cheat sheet

```
VIEW        get / describe / logs / events / top / explain / api-resources
CREATE      apply -f / create / run / expose
CHANGE      scale / set / patch / edit / label / annotate / rollout
DELETE      delete (-f / -l / --all)
DEBUG       exec -it / port-forward / cp / debug / logs --previous / describe
CONTEXT     config get-contexts / use-context / set-context --current --namespace=X
GENERATE    ... --dry-run=client -o yaml
VALIDATE    apply --dry-run=server / diff -f
OUTPUT      -o wide|yaml|json|name|jsonpath|custom-columns
SELECT      -l label  --field-selector  -n ns  -A
WAIT        wait --for=condition=Ready  /  rollout status
```

---

## 15. Self-check questions
1. What does `kubectl get pods -v=8` show that the default output doesn't?
2. What is the difference between `create`, `apply`, and `replace`?
3. How do you view logs of the *previous* crashed container?
4. How do you generate a Deployment YAML without creating anything?
5. What's the difference between `--dry-run=client` and `--dry-run=server`?
6. How do you find the short name and API group of `HorizontalPodAutoscaler`?
7. Write a JSONPath command listing every Pod name and its node, one per line.
8. How would you get a shell in a Pod whose image has no shell?
9. What does `kubectl diff` do and when do you use it?
10. Why does `kubectl exec pod -- ls` need the `--`?

<details><summary>Answers</summary>

1. The HTTP requests and responses kubectl sends.
2. `create` fails if the object exists; `apply` creates or updates declaratively; `replace` swaps the whole existing object.
3. `kubectl logs <pod> --previous` (add `-c` for a container).
4. `kubectl create deployment x --image=y --dry-run=client -o yaml`.
5. Client mode makes no API call; server mode runs full validation and admission without persisting.
6. `kubectl api-resources | grep -i horizontal`, which shows `hpa` and `autoscaling`.
7. `kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.spec.nodeName}{"\n"}{end}'`
8. `kubectl debug -it <pod> --image=busybox --target=<container>` (ephemeral container).
9. Shows differences between your local manifest and the live object. Use before applying, and in CI.
10. It separates kubectl's own flags from the command to run in the container.
</details>

---

## Checklist
- [ ] Completion, `k` alias, `kubectx`/`kubens`, and `k9s` set up
- [ ] Can use `get`, `describe`, `logs`, `exec`, `port-forward`, `cp`, `top`, `debug` fluently
- [ ] Can write `jsonpath` and `custom-columns` queries
- [ ] Generate YAML via `--dry-run=client -o yaml` for 5+ resource kinds
- [ ] Can find any field with `kubectl explain` and any kind with `api-resources`
- [ ] Uses `diff` and `--dry-run=server` before applying
- [ ] Completed the timed speed drill in reasonable time
- [ ] Always verifies context and namespace before destructive commands

## Resources
- https://kubernetes.io/docs/reference/kubectl/
- https://kubernetes.io/docs/reference/kubectl/quick-reference/ (bookmark: allowed in exams)
- https://kubernetes.io/docs/reference/kubectl/jsonpath/
- https://k9scli.io/ · https://github.com/ahmetb/kubectx · https://krew.sigs.k8s.io/
- Practice: https://killercoda.com/killer-shell-cka (free labs)
