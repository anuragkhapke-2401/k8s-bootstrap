# 1.4 Local Cluster Setup

## Table of Contents
1. [Why a local cluster](#1-why-a-local-cluster)
2. [Tool comparison](#2-tool-comparison)
3. [Install kubectl](#3-install-kubectl)
4. [kind (recommended)](#4-kind-recommended)
5. [minikube](#5-minikube)
6. [k3d and k3s](#6-k3d-and-k3s)
7. [Docker Desktop Kubernetes](#7-docker-desktop-kubernetes)
8. [kubeconfig, contexts, and kubectl config](#8-kubeconfig-contexts-and-kubectl-config)
9. [Labs](#9-labs)
10. [Troubleshooting](#10-troubleshooting)
11. [Self-check](#11-self-check-questions)

Files in this folder:
- [`kind-3-node.yaml`](./kind-3-node.yaml): 1 control plane + 2 workers
- [`kind-ha.yaml`](./kind-ha.yaml): 3 control planes + 2 workers (for later phases)
- [`kind-ingress.yaml`](./kind-ingress.yaml): single node with port mappings for Ingress (Phase 4)

---

## 1. Why a local cluster
- Free, fast, safe to break, no cloud bill.
- Same API as production clusters. Skills transfer 1:1.
- Use for learning, testing manifests/Helm charts, and CI pipelines.

Limits: no real cloud load balancers, local storage only, smaller scale, and your laptop's CPU/RAM bound. **Resources:** allow at least 2 CPUs and 4 GB RAM for a small cluster (8 GB+ for multi-node comfort).

---

## 2. Tool comparison

| Tool | How it works | Multi-node | Startup | Best for |
|---|---|---|---|---|
| **kind** | Each "node" is a **Docker container** running kubeadm-based Kubernetes | Yes (easy) | ~30–60 s | Learning, CI, testing multi-node, HA control plane |
| **minikube** | VM or container (driver: docker, kvm2, virtualbox…) | Yes (`--nodes`) | ~1–2 min | Beginners; rich add-ons (`minikube addons`); dashboard |
| **k3d** | Runs **k3s** inside Docker | Yes | ~15–30 s | Fast, light; registry support built in |
| **k3s** | Single-binary lightweight Kubernetes (Rancher/SUSE) | Yes (real hosts) | seconds | Edge, Raspberry Pi, small servers, home labs |
| **Docker Desktop** | Built-in single-node cluster toggle | Limited | ~1–2 min | Quick start on Mac/Windows |
| **MicroK8s** | Snap-based (Canonical) | Yes | ~1 min | Ubuntu users |
| **kubeadm** | Real cluster on VMs/servers | Yes | manual | Learning real cluster build (Phase 11) |

**Recommendation for this course:** **kind** (closest to real kubeadm clusters, easy multi-node), with **minikube** as a second option. Both need Docker (or Podman).

---

## 3. Install kubectl

`kubectl` is the CLI for talking to any cluster.

**Linux (x86-64):**
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check      # expect: kubectl: OK
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```
**macOS:** `brew install kubectl`   **Windows:** `winget install Kubernetes.kubectl` (or `choco install kubernetes-cli`)

> **Version skew:** kubectl should be within **±1 minor version** of the cluster's API server (e.g. kubectl 1.31 works with servers 1.30–1.32).

**Also install now (small, high-value):**
```bash
# Docker: required by kind/minikube/k3d. See https://docs.docker.com/engine/install/
docker version

# jq and yq (used all through the labs)
sudo apt-get install -y jq           # or: brew install jq
# yq: https://github.com/mikefarah/yq#install
```

---

## 4. kind (recommended)

**kind** = **K**ubernetes **IN** **D**ocker. Created for testing Kubernetes itself, so it is robust and fast.

### 4.1 Install
```bash
# Linux (amd64). Check https://kind.sigs.k8s.io/docs/user/quick-start/#installation for the latest version
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
kind version

# macOS: brew install kind     Windows: choco install kind   Go: go install sigs.k8s.io/kind@latest
```

### 4.2 Quick start (single node)
```bash
kind create cluster                       # cluster name defaults to "kind"; context "kind-kind"
kubectl cluster-info --context kind-kind
kubectl get nodes
kind get clusters
kind delete cluster
```
What happened: kind pulled a node image (`kindest/node:vX.Y.Z`, which contains Kubernetes + containerd), started a Docker container from it, ran `kubeadm init` inside, installed the CNI (`kindnet`) and a default StorageClass, and wrote credentials into `~/.kube/config`.

### 4.3 Multi-node cluster
[`kind-3-node.yaml`](./kind-3-node.yaml):
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: k8s-lab
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```
```bash
kind create cluster --config kind-3-node.yaml
kubectl get nodes -o wide
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
```
You'll see 3 Docker containers: `k8s-lab-control-plane`, `k8s-lab-worker`, `k8s-lab-worker2`. **Each container is a "node".**

### 4.4 Pin a Kubernetes version
Pick the image tag from the kind release notes (each kind release lists tested images):
```yaml
nodes:
  - role: control-plane
    image: kindest/node:v1.31.0     # example. Use a tag from the kind release page
```

### 4.5 Useful kind features
| Need | How |
|---|---|
| Expose a port to your host (Ingress, NodePort) | `extraPortMappings` in config (see `kind-ingress.yaml`) |
| Use a locally built image | `kind load docker-image myapp:1.0 --name k8s-lab` |
| Multiple clusters | `kind create cluster --name other` |
| Export logs for debugging | `kind export logs ./logs --name k8s-lab` |
| Get kubeconfig | `kind get kubeconfig --name k8s-lab` |
| Shell into a node | `docker exec -it k8s-lab-worker bash` |

### 4.6 Limitations
- LoadBalancer Services stay `<pending>` unless you add **MetalLB** or **cloud-provider-kind**.
- Restarting Docker/laptop can leave clusters in odd states. Delete and recreate (they're disposable).
- Node "disks" are Docker volumes. Data is lost with the cluster.

---

## 5. minikube

### 5.1 Install
```bash
# Linux
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
# macOS: brew install minikube      Windows: winget install Kubernetes.minikube
```

### 5.2 Use
```bash
minikube start --driver=docker                         # single node
minikube start --driver=docker --nodes 3 -p lab        # 3 nodes, profile named "lab"
minikube status -p lab
minikube dashboard                                     # opens the web UI
minikube addons list
minikube addons enable ingress
minikube addons enable metrics-server
minikube service <svc-name> --url                      # reach NodePort/LB services
minikube tunnel                                        # gives LoadBalancer services an external IP
minikube ssh -p lab
minikube stop -p lab        # keep state
minikube delete -p lab      # remove
```
Tips: `--cpus=4 --memory=6g` to size the node; `--kubernetes-version=v1.31.0` to pin.

---

## 6. k3d and k3s

**k3s:** a CNCF-certified Kubernetes distribution packaged as a single ~70 MB binary. It replaces etcd with SQLite by default (or embedded etcd for HA) and bundles Traefik, CoreDNS, a local-path storage provisioner, and a service load balancer.

**Install k3s on a real Linux host:**
```bash
curl -sfL https://get.k3s.io | sh -
sudo k3s kubectl get nodes
sudo cat /etc/rancher/k3s/k3s.yaml           # kubeconfig
# Add a worker: on another host
#   curl -sfL https://get.k3s.io | K3S_URL=https://<server>:6443 K3S_TOKEN=<token> sh -
#   token is in /var/lib/rancher/k3s/server/node-token on the server
```

**k3d** runs k3s in Docker:
```bash
# install: https://k3d.io  (curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash)
k3d cluster create demo --servers 1 --agents 2 -p "8080:80@loadbalancer"
kubectl get nodes
k3d cluster list
k3d cluster delete demo
```

---

## 7. Docker Desktop Kubernetes
Settings → Kubernetes → **Enable Kubernetes**. Creates one node (context `docker-desktop`). Handy but single-node and hard to customise. Good for quick checks; use kind for the labs.

---

## 8. kubeconfig, contexts, and kubectl config

### 8.1 What is a kubeconfig?
A YAML file telling `kubectl` **which cluster** to talk to and **how to authenticate**. Default location: `~/.kube/config`. Override with the `KUBECONFIG` env var or `--kubeconfig`.

### 8.2 Structure
```yaml
apiVersion: v1
kind: Config
clusters:                         # WHERE: API server address + CA to trust
  - name: kind-k8s-lab
    cluster:
      server: https://127.0.0.1:41233
      certificate-authority-data: LS0tLS1C...
users:                            # WHO: credentials
  - name: kind-k8s-lab
    user:
      client-certificate-data: LS0t...
      client-key-data: LS0t...
contexts:                         # PAIRING: cluster + user (+ default namespace)
  - name: kind-k8s-lab
    context:
      cluster: kind-k8s-lab
      user: kind-k8s-lab
      namespace: default
current-context: kind-k8s-lab     # which pairing kubectl uses right now
```
```
 context  =  cluster  +  user  +  (optional) namespace
```
> **Security:** kubeconfig contains credentials, so treat it like a password. Never commit it to Git.

### 8.3 Commands
```bash
kubectl config get-contexts                       # list; * marks current
kubectl config current-context
kubectl config use-context kind-k8s-lab           # switch
kubectl config view                               # (secrets redacted)
kubectl config view --minify                      # only the current context
kubectl config view --raw                         # include secrets (careful)
kubectl config set-context --current --namespace=dev     # change default namespace
kubectl config set-context mydev --cluster=kind-k8s-lab --user=kind-k8s-lab --namespace=dev
kubectl config rename-context kind-k8s-lab lab
kubectl config delete-context old
kubectl config delete-cluster old
kubectl config unset users.old
```

### 8.4 Multiple kubeconfig files
```bash
export KUBECONFIG=~/.kube/config:~/.kube/work-config      # merged view
kubectl config view --flatten > ~/.kube/merged            # save the merged result
```

### 8.5 Per-command override
```bash
kubectl --context=kind-other get nodes
kubectl --kubeconfig=./other.yaml get pods
kubectl -n kube-system get pods
```

### 8.6 Safety habit: always know your context
The classic disaster is running `kubectl delete` against **production** while thinking you're on dev.
- Show the context in your shell prompt (**kube-ps1**, starship's kubernetes module).
- Use **kubectx / kubens** (see 1.5) for fast, visible switching.
- Name contexts clearly (`prod-eu`, `dev-local`). Be suspicious of `*` on prod.

---

## 9. Labs

### Lab 1.4.1: Verify prerequisites
```bash
docker version && docker run --rm hello-world
kubectl version --client
kind version
jq --version
```
All must succeed.

### Lab 1.4.2: Create a 3-node kind cluster and look inside
```bash
cd phase-1-foundations/1.4-local-cluster-setup
kind create cluster --config kind-3-node.yaml
kubectl get nodes -o wide
```
Expected: 3 nodes, `Ready`, roles `control-plane` and `<none>` (workers), runtime `containerd://…`.

```bash
# The nodes are containers
docker ps --filter "name=k8s-lab"
# Peek inside a node
docker exec -it k8s-lab-worker bash
  ps aux | grep -E 'kubelet|containerd'
  crictl ps
  exit
# Kubernetes system Pods per node
kubectl get pods -A -o wide
```
**Questions:** On which node do `etcd` and `kube-apiserver` run? Where do `kube-proxy` and `kindnet` run? Why one of each per node?

### Lab 1.4.3: Run something and see where it lands
```bash
kubectl create deployment hello --image=nginx:1.27 --replicas=4
kubectl get pods -o wide        # NODE column
```
Note that Pods land on the **workers**, not the control plane. Why? The control-plane node has a taint:
```bash
kubectl describe node k8s-lab-control-plane | grep -i taint
# node-role.kubernetes.io/control-plane:NoSchedule
```
(You'll study taints in Phase 6.)

### Lab 1.4.4: Switch between clusters (contexts)
```bash
# Create a second cluster
kind create cluster --name second
kubectl config get-contexts
#   *   kind-second    ...   (current: kind switches to the newest)
#       kind-k8s-lab   ...

kubectl get nodes                            # shows the 'second' cluster (1 node)
kubectl config use-context kind-k8s-lab
kubectl get nodes                            # 3 nodes again
kubectl --context kind-second get nodes      # one-off without switching

# Rename for clarity
kubectl config rename-context kind-k8s-lab lab
kubectl config rename-context kind-second scratch
kubectl config get-contexts
```
Confirm the Deployment from Lab 1.4.3 exists **only** in the cluster where you created it:
```bash
kubectl --context lab get deploy
kubectl --context scratch get deploy       # No resources found
```

### Lab 1.4.5: Default namespace per context
```bash
kubectl create namespace dev
kubectl config set-context --current --namespace=dev
kubectl config view --minify | grep namespace
kubectl run test --image=nginx:1.27
kubectl get pods                    # shows dev's Pods
kubectl get pods -n default         # the hello Pods
kubectl config set-context --current --namespace=default
```

### Lab 1.4.6: Break and rebuild (build confidence that it's disposable)
```bash
docker stop k8s-lab-worker
kubectl get nodes -w                 # worker turns NotReady after ~40 s
docker start k8s-lab-worker
kubectl get nodes                    # Ready again
kind delete cluster --name second
kind delete cluster --name k8s-lab
kind create cluster --config kind-3-node.yaml      # back in ~1 minute
```

### Lab 1.4.7: Load a local image into kind
```bash
mkdir /tmp/imgdemo && cd /tmp/imgdemo
printf 'FROM nginx:1.27\nRUN echo "hello from my image" > /usr/share/nginx/html/index.html\n' > Dockerfile
docker build -t myweb:1.0 .

kubectl run myweb --image=myweb:1.0 --image-pull-policy=IfNotPresent
kubectl get pod myweb               # ErrImagePull: the cluster can't see your local Docker images

kind load docker-image myweb:1.0 --name k8s-lab
kubectl delete pod myweb && kubectl run myweb --image=myweb:1.0 --image-pull-policy=IfNotPresent
kubectl wait --for=condition=Ready pod/myweb --timeout=60s
kubectl port-forward pod/myweb 8080:80 &
curl -s localhost:8080              # hello from my image
kill %1; kubectl delete pod myweb
```
**Lesson:** the kind nodes have their **own** image store, separate from your host Docker.

### Lab 1.4.8: Do the same with minikube *(optional)*
```bash
minikube start --driver=docker --nodes 3 -p mk
kubectl config get-contexts
kubectl get nodes
minikube addons enable metrics-server -p mk
minikube delete -p mk
```
Compare startup time and features with kind.

### Lab 1.4.9: Back up and inspect your kubeconfig
```bash
cp ~/.kube/config ~/.kube/config.bak
kubectl config view --minify --raw | grep -E 'server|current-context'
# decode the CA cert and look at it:
kubectl config view --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d | openssl x509 -noout -subject -dates
```

---

## 10. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Cannot connect to the Docker daemon` | Docker not running / no permission | `sudo systemctl start docker`; add yourself to `docker` group and re-login |
| `kind create cluster` hangs/fails | Low resources, `inotify` limits | Free memory; `sudo sysctl fs.inotify.max_user_watches=524288 fs.inotify.max_user_instances=512` |
| `The connection to the server localhost:8080 was refused` | No kubeconfig / wrong context | `kubectl config get-contexts`; `kind export kubeconfig --name k8s-lab` |
| `Unable to connect to the server: dial tcp 127.0.0.1:PORT` | Cluster container stopped | `docker ps -a`; restart or recreate |
| Nodes `NotReady` | CNI not ready yet | Wait; `kubectl get pods -n kube-system` |
| Pod `ErrImagePull` for a local image | Image not in the cluster's node | `kind load docker-image …` |
| LoadBalancer `<pending>` | No LB implementation locally | MetalLB, `minikube tunnel`, or use NodePort/port-forward |
| Port already in use | Another process/cluster owns the port | Change `hostPort` or stop the other cluster |
| Weird state after laptop sleep | Docker network/time drift | Delete and recreate |

Get logs: `kind export logs ./kind-logs --name k8s-lab`.

---

## 11. Self-check questions
1. How does kind run Kubernetes "nodes"?
2. What three things make up a **context**?
3. How do you run one command against a different cluster without switching?
4. Why can't a Pod in kind pull an image you built locally, and how do you fix it?
5. Where is your kubeconfig, and why should it never be committed to Git?
6. Why don't regular Pods get scheduled on the kind control-plane node?
7. When would you choose k3s over kind?
8. What is the version skew policy for kubectl?

<details><summary>Answers</summary>

1. Each node is a Docker container running systemd, containerd, and kubelet.
2. A cluster, a user, and (optionally) a default namespace.
3. `kubectl --context <name> …` (or `--kubeconfig`).
4. Nodes have their own container image store; use `kind load docker-image` (or push to a registry).
5. `~/.kube/config`; it contains credentials (client keys/tokens) that grant cluster access.
6. A `NoSchedule` taint on control-plane nodes.
7. Real hosts, edge, Raspberry Pi, small production clusters, or low-resource environments.
8. kubectl may differ by ±1 minor version from the API server.
</details>

---

## Checklist
- [ ] `kubectl`, `docker`, `kind`, `jq`, and `yq` installed
- [ ] Created and deleted a multi-node kind cluster
- [ ] Inspected nodes as Docker containers and ran `crictl` inside one
- [ ] Created two clusters and switched contexts confidently
- [ ] Set a default namespace on a context
- [ ] Loaded a local image into kind
- [ ] Tried (or read about) minikube, k3d, and k3s
- [ ] Understands kubeconfig structure and its security implications

## Resources
- https://kind.sigs.k8s.io/docs/user/quick-start/
- https://minikube.sigs.k8s.io/docs/start/
- https://k3d.io and https://docs.k3s.io
- https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/
- https://kubernetes.io/docs/reference/kubectl/quick-reference/
