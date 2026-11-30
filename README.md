# ocnyx-platform

Containerized local stack for Ocnyx, a FastAPI/React IoT SaaS.

This project moves Ocnyx from a single PaaS process (Railway) to a reproducible Docker Compose stack, built as a hands-on DevOps learning project. Production stays on Railway; this repo is a staging and learning environment.

Along the way it fixes a real architectural limitation: the API and background workers ran in one process, which prevented horizontal scaling. They are now separated via `OCNYX_ROLE=api|worker|all` ([ADR 001](docs/adr/001-docker-compose-api-worker-split.md)).

## Goal

The full stack runs locally with one command (`docker compose up`), and the API can be scaled horizontally without duplicate background jobs or MQTT conflicts.

## Status

**Completed.** The goal has been reached and the project is closed. The repository is archived as a reference.

## Results

- Multi-stage Docker image for api and worker: about −28 % on disk, −32 % content size
- Non-root user, `HEALTHCHECK` on `/api/health`, uvicorn as PID 1 with graceful shutdown (`docker stop` in 2.4 s instead of a SIGKILL after 10 s)
- API/worker split with Redis fan-out for websockets, nginx load-balancing the API replicas
- Local stack with MQTT broker (EMQX), Redis and a telemetry simulator

Details and measurements: [docs/learnings.md](docs/learnings.md)

## Quick Start

Requires the app repo checked out next to this one (`../Ocnyx`) and a `.env` with the Supabase and API keys.

```bash
docker compose up --build --scale api=2
```

Dashboard and API: http://localhost:8000 · EMQX dashboard: http://localhost:18083

## Tech Stack

Docker · Docker Compose · nginx · Redis · EMQX (MQTT)

## Repository Layout

```
compose.yml       # local stack: emqx, redis, api, worker, proxy, simulator
docker/
  Dockerfile     # multi-stage image for api and worker
  nginx.conf     # load balancer for the api replicas
docs/
  learnings.md   # what went wrong, why, and how it was fixed
  adr/           # architecture decision records
```

## Security

No secrets are stored in this repository. Credentials are injected at runtime.
