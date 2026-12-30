# Exercise 2.11 — Containerized Development Environment (Followup)

## Project
**Followup** ([https://github.com/shehanish/JobFollowUp](https://github.com/shehanish/JobFollowUp)) — a multi-user Next.js + Prisma + PostgreSQL job application tracker with Google OAuth and Gmail sync.

## What I Containerized

I added a multi-stage `Dockerfile`, `.dockerignore`, and a 3-service `docker-compose.yml` so the entire local stack (database, schema migrations, and Next.js application) can be started with a single command without touching the production Neon database.

### 1. Multi-stage `Dockerfile`
- **`deps` stage (`node:20-alpine`):** Installs dependencies with `npm ci` so the layer is cached unless `package*.json` changes.
- **`builder` stage (`node:20-alpine`):** Generates the Prisma client and builds the Next.js standalone production bundle (`npm run build`).
- **`runner` stage (`node:20-alpine`):** Copies only the standalone output and static assets, runs as a dedicated non-root user (`nextjs`, UID `1001`) on port `3000`, and defines a `HEALTHCHECK` against `/api/health`.
- **`.dockerignore`:** Excludes `.env*`, `.neon`, `.git`, `node_modules`, `.next`, and local DB files so secrets and build artifacts never leak into images.

### 2. `docker-compose.yml` Services
1. **`db` (`postgres:16-alpine`):**
   - Runs a local PostgreSQL database (`followup`) for development instead of connecting to production Neon Postgres.
   - Persists data in a named Docker volume (`pgdata:/var/lib/postgresql/data`).
   - Publishes `5433:5432` so local tools (such as `npx prisma studio`) can inspect the database without conflicting with any host Postgres on port `5432`.
   - Defines a `pg_isready` healthcheck so dependent services wait until Postgres accepts connections.
2. **`migrate` (one-shot init container, `target: builder`):**
   - Waits for `db` (`condition: service_healthy`), runs `npx prisma migrate deploy` to apply all Prisma migrations automatically, and exits (`restart: "no"`).
3. **`app` (`target: runner`):**
   - Waits for both `db` (`service_healthy`) and `migrate` (`service_completed_successfully`).
   - Loads OAuth and app configuration from `.env` via `env_file`, while overriding `DATABASE_URL` and `DATABASE_URL_UNPOOLED` to connect to `db:5432` over Compose's internal network.
   - Exposes the app at `http://localhost:3000`.

## Usage

### Run the full containerized stack
```bash
docker compose up --build
```
The application is available at `http://localhost:3000` (health check at `http://localhost:3000/api/health`).

### Run only Postgres in Docker while developing with Next.js hot reload
```bash
docker compose up -d db
```
Then run `npm run dev` on the host pointing `DATABASE_URL` at `postgresql://postgres:postgres@localhost:5433/followup`.

### Tear down / reset
```bash
docker compose down      # stop and remove containers (keeps pgdata volume)
docker compose down -v   # stop, remove containers, and reset the local database
```

## Key Benefits
- **Isolated local database:** Eliminates accidental writes to production Neon during development and makes resetting state as simple as `docker compose down -v`.
- **Reproducible onboarding:** New setups need only Docker and `.env` — no local PostgreSQL installation or manual migration steps required.
- **Production parity:** Running the multi-stage non-root `runner` stage locally catches standalone build, migration, and healthcheck issues early.
