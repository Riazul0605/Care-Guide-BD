# DevOps Task – FastAPI Application & Containerization

## Features

- `GET /`: application greeting, status and version.
- `GET /health`: liveness/readiness endpoint.
- `GET /metrics`: Prometheus metrics (`http_requests_total`,
  `http_errors_total`, and `http_request_duration_seconds` histogram).
- Environment-based configuration: `PORT`, `LOG_LEVEL`, `ENVIRONMENT`,
  and `APP_VERSION`.
- JSON application logs to stdout.
- Uvicorn handles SIGTERM and performs graceful application lifespan shutdown.

## Requirements

- Docker Engine with Compose plugin, or Python 3.12 for local development.

## Run locally without Docker

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt

export PORT=8080
export LOG_LEVEL=INFO
export ENVIRONMENT=local
export APP_VERSION=1.0.0

uvicorn app.main:app --host 0.0.0.0 --port "$PORT" --log-level info
```

In another terminal:

```bash
curl http://localhost:8080/
curl http://localhost:8080/health
curl http://localhost:8080/metrics
```

## Run tests

```bash
pip install -r requirements-dev.txt
pytest -v
```

## Build and run with Docker Compose

```bash
cp .env.example .env
docker compose up --build -d
docker compose ps
docker compose logs -f app
```

Test the endpoints:

```bash
curl http://localhost:8080/
curl http://localhost:8080/health
curl http://localhost:8080/metrics
```

Stop:

```bash
docker compose down
```

## Docker design and security

- Multi-stage build: dependencies are installed into a virtual environment in
  the builder stage; only the virtual environment and application code are
  copied into the runtime stage.
- Base image is pinned to `python:3.12.8-alpine3.21` in both stages.
  For stricter supply-chain reproducibility, resolve and pin the approved
  image digest in your registry/build pipeline.
- Runtime runs as the unprivileged `app` user.
- Docker HEALTHCHECK probes `/health`.
- OCI image labels are included.
- `.dockerignore` excludes tests, Git metadata, virtual environments and
  local secrets.
- Uvicorn receives SIGTERM through Docker's exec-form startup (`exec`) and
  runs the FastAPI lifespan shutdown hook.

### Expected image size

The exact image size depends on the platform and Docker image metadata.
The Python Alpine runtime image plus FastAPI/Uvicorn dependencies is expected
to be approximately **55–75 MB compressed**, but this is an estimate, not a
measured build result. Record the actual result after building:

```bash
docker image ls devops-task-service:1.0.0
docker image inspect devops-task-service:1.0.0 \
  --format='{{.Size}} bytes'
```

## Configuration

| Variable | Default | Description |
|---|---|---|
| `PORT` | `8080` | HTTP listen port |
| `LOG_LEVEL` | `INFO` | Python/Uvicorn log level |
| `ENVIRONMENT` | `production` | Environment label in JSON logs |
| `APP_VERSION` | `1.0.0` | Version returned by `/` |

## Prometheus scrape configuration

```yaml
scrape_configs:
  - job_name: devops-task
    metrics_path: /metrics
    static_configs:
      - targets: ["app:8080"]
```

When Prometheus runs outside the Compose network, use the Docker host address
and published port instead of `app:8080`.

## Notes

- `/metrics` is excluded from its own request instrumentation to avoid
  inflating application request metrics on every scrape.
- HTTP responses with status codes >= 400 increment the error counter.
- Unhandled exceptions increment the error counter and are logged with
  exception details.
- This sample has a single-process metrics registry. If you run multiple
  Uvicorn workers or replicas, use a Prometheus-compatible multiprocess
  strategy or scrape each replica independently.
- The Compose `deploy.resources` section is honored by modern Docker Compose
  implementations; verify limits with `docker inspect` on your target engine.
