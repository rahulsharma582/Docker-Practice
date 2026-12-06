# Docker Practice Lab

[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/)
[![Learning](https://img.shields.io/badge/Type-Hands--on%20Lab-blue)](#lab-roadmap)

A hands-on learning repository for Docker fundamentals, image building, container lifecycle, networking, volumes, Compose and container security.

## Labs

| Lab | Location | Objective |
|---|---|---|
| 01 — NGINX basics | [Quick command reference](#quick-command-reference) | Pull, run, inspect and publish a container port |
| 02 — Python HTTP | [labs/02-python-http](labs/02-python-http/README.md) | Build a non-root image, add health checks and run with Compose |

## Lab roadmap

| Topic | Learning objective |
|---|---|
| Images | Pull, inspect, tag and remove images |
| Containers | Run, inspect, exec, logs, stop and remove containers |
| Dockerfile | Build a small application image |
| Storage | Use named volumes and bind mounts |
| Networking | Create networks and connect containers |
| Compose | Run multi-container applications |
| Security | Use non-root users, minimal images and secret-safe configuration |
| Troubleshooting | Diagnose port mapping, DNS, logs and health checks |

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

## License

See repository license information.
