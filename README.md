# sfr-python-fastapi-kafka

Minimal Python FastAPI example with a `/health` endpoint.

## Build & Run

```bash
docker compose up --build
```

## Test

```bash
curl http://localhost:8004/health
# → {"status":"ok"}
```

## Stop

```bash
docker compose down
```
