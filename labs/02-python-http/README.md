# Lab 02 — Python HTTP Container

## Build and run

From this directory:

```bash
docker build -t python-http-lab:local .
docker run --rm -d --name python-http -p 8080:8080 python-http-lab:local
```

Verify:

```bash
curl http://localhost:8080/
curl http://localhost:8080/health
docker inspect --format='{{.State.Health.Status}}' python-http
```

Run with Compose:

```bash
docker compose up --build -d
docker compose ps
docker compose logs -f
docker compose down
```

## What this lab demonstrates

- Minimal Python slim base image
- Non-root container user
- Health check
- Read-only root filesystem and no-new-privileges with Compose
- Small Docker build context via `.dockerignore`
