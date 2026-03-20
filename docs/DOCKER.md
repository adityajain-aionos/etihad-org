# Docker setup

## Quick start

From the project root:

```bash
docker compose up -d --build
```

- **Frontend:** http://localhost:3000 (nginx serves the app and proxies `/api` to the backend)
- **Backend API:** http://localhost:3001
- **PostgreSQL:** localhost:5432 (user `claimuser`, db `claims_db`)

## Environment variables

Create a `.env` file in the project root (optional) to override defaults:

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_USER` | claimuser | PostgreSQL user |
| `POSTGRES_PASSWORD` | claimpass | PostgreSQL password |
| `POSTGRES_DB` | claims_db | Database name |
| `POSTGRES_PORT` | 5432 | Host port for Postgres |
| `JWT_SECRET` | change-me-in-production | Backend JWT signing secret |
| `JWT_EXPIRES` | 1d | JWT expiry |
| `GEMINI_API_KEY` | (empty) | Google AI key for receipt OCR |
| `API_PORT` | 3001 | Host port for backend |
| `FRONTEND_PORT` | 3000 | Host port for frontend |

## Services

- **postgres:** PostgreSQL 16 Alpine; data persisted in volume `postgres_data`.
- **backend:** Node 20 Alpine; runs `node dist/apiServer.js`; waits for Postgres to be healthy.
- **frontend:** Builds Vite app with `VITE_API_BASE_URL=/api`, then serves with nginx; proxies `/api/` to the backend container.

## Build only

```bash
docker compose build
```

## Run in foreground (logs)

```bash
docker compose up --build
```

## Stop and remove

```bash
docker compose down
# Remove volume as well:
docker compose down -v
```
