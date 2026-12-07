# 0.5 Git Basics

Kubernetes manifests live in Git. GitOps (ArgoCD, Flux) makes Git the source of truth for the cluster.

## What to learn

### Core concepts
Repository, working tree, staging area, commit, branch, remote, HEAD, the three states (modified, staged, committed).

### Everyday commands
| Task | Command |
|---|---|
| Set identity | `git config --global user.name "..."` / `user.email` |
| Start | `git init`, `git clone <url>` |
| Inspect | `git status`, `git log --oneline --graph`, `git diff`, `git diff --staged` |
| Save | `git add <file>`, `git commit -m "msg"` |
| Sync | `git remote -v`, `git fetch`, `git pull`, `git push -u origin <branch>` |
| Undo | `git restore <file>`, `git restore --staged <file>`, `git revert <sha>`, `git reset` |

### Branching and merging
`git branch`, `git switch -c feature/x`, `git merge`, fast-forward vs merge commit, resolving merge conflicts, deleting branches, `git rebase` (basics), `git stash`.

### Pull requests
Fork vs branch workflow, opening a PR on GitHub/GitLab, code review, squash vs merge, branch protection. This is how changes reach clusters in GitOps.

### .gitignore
Ignore secrets, build output, editor files, `kubeconfig`, `*.tfstate`, `.env`. Never commit secrets: if you do, rotate them (history keeps them).

### Good commit practice
Small focused commits, clear messages (`Add nginx deployment manifest`), conventional prefixes optional (`feat:`, `fix:`).

### Authentication
SSH keys (`ssh-keygen`, add public key to GitHub) or personal access tokens, `gh auth login`.

### Optional
Tags and releases (`git tag v1.0.0`), `git bisect`, `git blame`, pre-commit hooks (useful for linting YAML).

## Practice
1. Create a repo named `k8s-learning` and push it to GitHub.
2. Add the folders `phase-0-prerequisites`, `phase-1-foundations`, etc. and commit them.
3. Create a branch, change a file, and open a PR (even to yourself) and merge it.
4. Create a deliberate merge conflict on two branches and resolve it.
5. Add a `.gitignore` covering `.env`, `*.kubeconfig`, `*.tfstate`, `.DS_Store`.
6. Use `git revert` to undo a bad commit without rewriting history.

## Starter .gitignore
```
.env
*.kubeconfig
kubeconfig
*.tfstate
*.tfstate.backup
.terraform/
.DS_Store
*.swp
```

## Checklist
- [ ] Can clone, commit, push and pull
- [ ] Can create, merge and delete branches
- [ ] Can resolve a merge conflict
- [ ] Can open and merge a pull request
- [ ] Knows never to commit secrets, and what to do if it happens
- [ ] All your manifests are in a Git repo

## Resources
- *Pro Git* (free): https://git-scm.com/book
- https://learngitbranching.js.org (interactive)
- https://ohshitgit.com (fixing mistakes)
- https://docs.github.com/en/get-started
