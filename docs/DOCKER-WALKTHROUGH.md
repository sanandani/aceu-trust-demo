# Docker walkthrough

This image runs the FastAPI synthetic-profile demo from `main.py`. It is built from `python:3.12-slim`, installs the dependencies listed in `requirements.txt`, and copies only the API and its scoring module. The process runs as the unprivileged `appuser` account.

Start the API from the repository root:

```bash
docker compose up --build -d
docker compose ps
curl -sS http://localhost:8000/health
curl -sS http://localhost:8000/profiles/builder/aceu
```

Open http://localhost:8000/docs to explore the endpoints. Docker's health check calls `/health`. Stop the service with `docker compose down`.

The API uses only fictional profiles. Its four indices are separate teaching examples, not a combined trust score or a validated assessment.
