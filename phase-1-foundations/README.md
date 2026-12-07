# Phase 1: Foundations

*Time: 1–2 weeks.* This phase builds the mental model for everything that follows. Do the topics **in order**, and do every lab. Reading is not enough.

| # | Topic | Folder | Time |
|---|---|---|---|
| 1.1 | What is Kubernetes and Why | [1.1-what-is-kubernetes-and-why](./1.1-what-is-kubernetes-and-why/README.md) | 1 day |
| 1.2 | Architecture | [1.2-architecture](./1.2-architecture/README.md) | 2–3 days |
| 1.3 | Declarative Model and Reconciliation | [1.3-declarative-model-and-reconciliation](./1.3-declarative-model-and-reconciliation/README.md) | 1–2 days |
| 1.4 | Local Cluster Setup | [1.4-local-cluster-setup](./1.4-local-cluster-setup/README.md) | 1 day |
| 1.5 | kubectl Mastery | [1.5-kubectl-mastery](./1.5-kubectl-mastery/README.md) | 2–3 days |
| 1.6 | Kubernetes API | [1.6-kubernetes-api](./1.6-kubernetes-api/README.md) | 1–2 days |

> **Tip:** Labs in 1.2 and 1.3 need a running cluster. If you want to follow along live, do **1.4 first** (it takes about 30 minutes), then return to 1.2 and 1.3.

## How each topic is organised
1. **Theory:** concepts explained from first principles
2. **Deep dive:** internals and edge cases
3. **Hands-on:** commands you run and what to observe
4. **Labs:** step-by-step exercises with expected results
5. **Common mistakes**
6. **Self-check questions**
7. **Checklist and resources**

## Exit criteria
- [ ] Explain, without notes, what each control-plane and node component does
- [ ] Trace `kubectl apply` from your terminal to a running container
- [ ] Explain why deleting a Pod managed by a Deployment brings it back
- [ ] Create, inspect, and delete a multi-node local cluster
- [ ] Generate, diff, and apply manifests using only `kubectl` and `explain`
- [ ] Call the Kubernetes API with `curl` and read an object's metadata
