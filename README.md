# Docker Practice Lab

[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/)
[![Learning](https://img.shields.io/badge/Type-Hands--on%20Lab-blue)](#lab-roadmap)

A hands-on learning repository for Docker fundamentals, image building, container lifecycle, networking, volumes, Compose and container security.

## Lab roadmap

| Lab | Objective |
|---|---|
| 01 — Images | Pull, inspect, tag and remove images |
| 02 — Containers | Run, inspect, exec, logs, stop and remove containers |
| 03 — Dockerfile | Build a small application image |
| 04 — Storage | Use named volumes and bind mounts |
| 05 — Networking | Create networks and connect containers |
| 06 — Compose | Run multi-container applications |
| 07 — Security | Use non-root users, minimal images and secret-safe configuration |
| 08 — Troubleshooting | Diagnose port mapping, DNS, logs and health checks |

## Quick command reference

```bash
docker version
docker info
docker pull nginx:alpine
docker image ls
docker run -d --name web -p 8080:80 nginx:alpine
docker ps
docker logs web
docker exec -it web sh
docker stop web
docker rm web
```

Open `http://localhost:8080` to verify the sample NGINX container.

## Best practices

- Prefer small, trusted base images and pin versions or digests for controlled builds.
- Use multi-stage builds where appropriate.
- Run containers as a non-root user.
- Add a `.dockerignore` file.
- Never bake credentials into Dockerfiles or image layers.
- Add health checks and resource limits for long-running services.
- Scan images before publishing them.

## Current status

This repository currently contains a learning guide. Add one folder per lab with its Dockerfile, Compose file, sample application and verification steps.

## License

See repository license information.
