---
name: docker-and-production-ops
description: >-
  Use when writing or reviewing Dockerfiles, Docker Compose stacks, container
  entrypoints, healthchecks, or production runtime/observability configuration
  for backend, frontend, worker, or ML services.
---

# Docker & Production Ops Standards

## 1. Minimal, Reproducible Multi-Stage Images
- Use multi-stage builds to keep compilers, package managers, and build tools out of the final runtime image (e.g., Next.js `standalone` output, compiled binaries, or slim Python/PHP runtime stages).
- Install strictly from lockfiles (`uv sync --frozen --no-dev`, `npm ci`, `bun install --frozen-lockfile`, `composer install --no-dev`) and leverage BuildKit cache mounts for fast rebuilds.
- Order `Dockerfile` instructions from least-frequently to most-frequently changed (dependency manifests before source copy) to maximize layer caching.
- Always maintain a tight `.dockerignore` excluding `.git`, `node_modules`, `.venv`, `.env*`, caches, logs, and large local datasets/weights.
- Pin explicit base image versions (e.g., `python:3.13-slim`, `node:22-alpine`)—avoid unpinned `:latest`.

## 2. Container Security & Process Hygiene
- Run application processes as a dedicated **non-root** user (`USER appuser`) with minimal filesystem write permissions.
- Use JSON **`exec` form** (`CMD ["..."]` / `ENTRYPOINT ["..."]`) so the application (or tini/init) receives `SIGTERM` cleanly for graceful shutdown—avoid shell-wrapped commands that trap signals.
- Never bake secrets, API keys, SSH keys, or `.env` files into image layers; inject configuration via runtime environment variables or mounted secrets.

## 3. Compose & Service Readiness
- Define explicit `healthcheck` probes on databases, brokers, caches, and API services (MySQL, Postgres, Redis, Kafka, RabbitMQ, Weaviate).
- Use `depends_on` with `condition: service_healthy` instead of `sleep` hacks so multi-service stacks start deterministically.
- Separate development overrides (`compose.override.yaml` with bind mounts/hot reload) from production-like base configs.

## 4. Observability & Resource Hygiene
- Emit structured JSON logs to `stdout`/`stderr` (never rely on local container log files).
- Expose distinct liveness (`/healthz`) and dependency-aware readiness (`/readyz`) endpoints, plus metrics (e.g., Prometheus `/metrics`) for workers and APIs.
- Configure sensible memory/CPU limits and restart policies (`unless-stopped` / `on-failure`) to prevent OOM cascades.

## 5. Verification
- Validate Compose syntax with `docker compose config --quiet`.
- Build images cleanly, verify non-root execution (`id`), inspect image size/layers, and confirm services pass healthchecks and handle `SIGTERM` cleanly.
