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

## Practice questions
1. Your API has `depends_on: [db]` and still crashes with "connection refused" on the first `docker compose up`. Why, and what is the fix?
2. What is `start_period` for, and what happens to failed checks during it?
3. A healthcheck uses `curl -f http://localhost:8000/health` but the container always shows `unhealthy`, even though the app works from your browser. What should you check first?
4. Which `depends_on` condition fits a database migration container, and why not `service_healthy`?

<details>
<summary>Answers</summary>

1. The short form only waits for the database **container to start**, not for Postgres to accept connections. Add a healthcheck (e.g. `pg_isready`) to `db` and use `condition: service_healthy` in the API's `depends_on`. The app should still retry connections.
2. It is a grace period for slow-starting services. Failed checks during it don't count toward `retries`, so the container isn't marked `unhealthy` while it is still booting; a successful check ends the period early.
3. Whether `curl` is **installed in the image** (slim images often lack it), and that the app listens on that port inside the container. Run the command with `docker compose exec <service> ...` and read `docker inspect --format '{{json .State.Health}}' <container>`.
4. `service_completed_successfully`: a migration job runs once and exits, so it is never "healthy". This condition waits until it exits with code 0, and blocks dependents if it fails.
</details>
