# Docker Compose: Healthchecks and Startup Order with depends_on

**Date:** 2026-12-16 · **Category:** DevOps

## What it is
Docker Compose runs a multi-container app (API + database + cache) from one
`compose.yaml` file. Two features work together to start things in the right order:

- **`healthcheck`**: a command Docker runs inside a container to decide if it is
  `healthy`, `unhealthy` or still `starting`.
- **`depends_on` with a `condition`**: tells Compose to wait for another service
  to reach a state (for example `service_healthy`) before starting this one.

## Why it matters
A plain `depends_on: [db]` only waits for the database **container to start**,
not for Postgres to accept connections. The API boots, fails to connect and
crashes. Healthchecks fix this "works on the second try" problem in local dev
and CI.

## Key points
- Healthcheck fields: `test`, `interval`, `timeout`, `retries`, `start_period`.
- `depends_on` conditions:
  - `service_started` – default, container is running.
  - `service_healthy` – the dependency's healthcheck passes.
  - `service_completed_successfully` – a one-off job (e.g. migrations) exited with 0.
- The top-level `version:` key is obsolete in Compose v2; you can leave it out.
- The healthcheck command must exist inside the image (`pg_isready` ships with
  the Postgres image; slim images may not have `curl`).
- Your app should still retry connections. Healthchecks help at startup, but a
  database can restart later too.

## Example: API waits for Postgres and a migration job
```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: devpassword
      POSTGRES_DB: appdb
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s
    volumes:
      - pgdata:/var/lib/postgresql/data

  migrate:
    build: .
    command: ["python", "manage.py", "migrate"]
    depends_on:
      db:
        condition: service_healthy

  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgres://app:devpassword@db:5432/appdb
    depends_on:
      db:
        condition: service_healthy
      migrate:
        condition: service_completed_successfully

volumes:
  pgdata:
```
Useful commands:
```bash
docker compose up -d --build        # build and start in the background
docker compose ps                   # STATUS column shows (healthy) / (health: starting)
docker compose logs -f api          # follow the API logs
docker inspect --format '{{json .State.Health}}' <container>   # last healthcheck results
docker compose down -v              # stop and also delete the named volume
```

## Takeaway
`depends_on` alone only orders container starts. Add a healthcheck to the
dependency and use `condition: service_healthy` (or
`service_completed_successfully` for one-off jobs) so services start only when
what they need is really ready.
