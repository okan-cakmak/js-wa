# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
Jetsocket is a SaaS platform for real-time WebSocket applications (Pusher alternative), built with **Wasp 0.18.1**, React 18, Tailwind CSS, and PostgreSQL. See `README.md` for standard dev commands.

### Running the application
- **PostgreSQL**: Must run before starting the app. Use `wasp start db` (requires Docker) or run Postgres manually. Note: `wasp start db` uses `postgres:latest` which is now v18+ and may fail with volume mount errors. Workaround: run Postgres 16 directly:
  ```
  docker run --name wasp-dev-db -d --rm -p 5432:5432 \
    -v wasp-dev-db-data:/var/lib/postgresql/data \
    -e POSTGRES_PASSWORD=postgresWaspDevPass \
    -e POSTGRES_USER=postgresWaspDevUser \
    -e POSTGRES_DB=OpenSaaS-f2cbe9efc4 \
    postgres:16
  ```
- **DATABASE_URL**: Must be set in `.env.server` when running Postgres manually: `postgresql://postgresWaspDevUser:postgresWaspDevPass@localhost:5432/OpenSaaS-f2cbe9efc4`
- **Migrations**: If `wasp db migrate-dev` hangs during SDK build, run Prisma directly: `cd .wasp/out/db && npx prisma migrate dev`
- **Start**: `wasp start` launches both the backend (port 3001) and Vite frontend (port 3000)

### Required environment variables (`.env.server`)
The server crashes at startup without these (even with dummy values):
- `LEMONSQUEEZY_API_KEY`, `LEMONSQUEEZY_STORE_ID`, `LEMONSQUEEZY_WEBHOOK_SECRET` (eagerly loaded at module level)
- `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` (Google OAuth)
- `MAILGUN_API_KEY`, `MAILGUN_DOMAIN` (Wasp's Mailgun email sender validation)
- `PAYMENTS_HOBBY_SUBSCRIPTION_PLAN_ID`, `PAYMENTS_STARTUP_SUBSCRIPTION_PLAN_ID`, `PAYMENTS_SCALE_SUBSCRIPTION_PLAN_ID` (lazily loaded but needed for payment operations)
- `ADMIN_EMAILS` (comma-separated admin email list)

Dummy values are sufficient for local dev (the server starts), but Google OAuth login won't work without real credentials.

### Lint / Typecheck / Build
- No ESLint config exists. TypeScript checking: `npx tsc --noEmit` (or `wasp start` validates types during compilation).
- Prettier is available: `npx prettier --check src/`

### Docker in cloud VM
Docker requires `fuse-overlayfs` storage driver, `iptables-legacy`, and `chmod 666 /var/run/docker.sock` after starting dockerd.
