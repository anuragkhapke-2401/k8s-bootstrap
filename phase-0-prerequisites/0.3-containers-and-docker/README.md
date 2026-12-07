# 0.3 Containers and Docker

Kubernetes orchestrates containers. You must be fluent in building and running them first.

## What to learn

### Container concepts
- A container is a normal Linux process isolated with **namespaces** (pid, net, mnt, uts, ipc, user) and limited with **cgroups** (CPU, memory).
- Containers vs virtual machines: shared kernel, fast start, small size.
- OCI standard, runtimes (`runc`, `containerd`, CRI-O). Kubernetes no longer uses Docker as its runtime, but Docker images still work.

### Images vs containers
Image = read-only template made of layers. Container = running instance with a writable layer. Tags vs digests, why `latest` is bad.

### Dockerfile instructions
`FROM`, `WORKDIR`, `COPY`, `ADD`, `RUN`, `ENV`, `ARG`, `EXPOSE`, `CMD`, `ENTRYPOINT` (and how `CMD`/`ENTRYPOINT` map to `args`/`command` in Kubernetes), `USER`, `HEALTHCHECK`, `.dockerignore`.

### Image best practices
- Layer caching and instruction order.
- Multi-stage builds to keep images small.
- Small bases (`alpine`, `distroless`, `slim`).
- Run as non-root.
- No secrets in images.
- Pin versions.

### Registries
Docker Hub, GHCR, ECR/GCR/ACR, private registries, `docker login`, tagging (`name:tag`), `docker push/pull`.

### Volumes and storage
Bind mounts vs named volumes, container filesystem is ephemeral (why Kubernetes needs PVs).

### Docker networking
Bridge network, port mapping (`-p 8080:80`), container-to-container by name on a user-defined network, host network.

### Docker commands
`docker run` (`-d -it --rm -p -v -e --name --network`), `build`, `ps`, `images`, `logs -f`, `exec -it`, `stop`, `rm`, `rmi`, `inspect`, `stats`, `system prune`, `history`.

### docker-compose
`compose.yaml` with services, ports, env, volumes, `depends_on`, `up -d`, `down`, `logs`. A good stepping stone to Kubernetes manifests.

### Optional but useful
`podman`, `buildah`, `dive` (inspect layers), `trivy image` (scan).

## Practice
1. Write a small web app (Python Flask, Node Express, or Go) with a `/health` endpoint.
2. Write a Dockerfile, build it, and run it with `-p 8080:80`.
3. Convert it to a multi-stage build and compare image sizes with `docker images`.
4. Run it as a non-root user.
5. Push it to Docker Hub and pull it on another machine.
6. Write a `compose.yaml` with the app plus Redis or PostgreSQL, with a named volume.
7. Kill the container, restart it, and confirm what data survives with and without a volume.

## Starter Dockerfile
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd -r appuser
USER appuser
EXPOSE 8000
CMD ["python", "app.py"]
```

## Checklist
- [ ] Can explain what namespaces and cgroups do
- [ ] Can write a Dockerfile with caching in mind
- [ ] Can explain `CMD` vs `ENTRYPOINT`
- [ ] Can debug a container with `logs` and `exec`
- [ ] Can push an image to a registry
- [ ] Can run a multi-container app with compose

## Resources
- https://docs.docker.com/get-started
- *Docker Deep Dive* (Nigel Poulton)
- https://labs.play-with-docker.com
- https://iximiuz.com (container internals)
