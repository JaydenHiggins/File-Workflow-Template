# Docker Compose Skills

## Multi-Service Setup
- Define each component as a service: web (app server), db (database), cache (Redis), worker (background jobs).
- Use official images for infrastructure: `postgres:16-alpine`, `redis:7-alpine`. Build custom images for app code.
- Pin image tags to specific versions, never use `latest` in production.
- Build from Dockerfile: `build: { context: ., dockerfile: Dockerfile }`.

## Networking
- Compose creates a default network; services reference each other by service name: `DATABASE_URL=postgresql://user:pass@db:5432/myapp`.
- Custom networks isolate groups: frontend services cannot reach the database directly.
  ```yaml
  networks:
    frontend:
    backend:
  services:
    web:
      networks: [frontend, backend]
    db:
      networks: [backend]
  ```
- `ports: ["3000:3000"]` exposes to host. `expose: ["5432"]` only exposes within the Docker network.
- Never expose database ports to host in production.

## Volumes
- **Named volumes** for persistent data: `volumes: { pgdata: {} }` and `db: { volumes: [pgdata:/var/lib/postgresql/data] }`.
- **Bind mounts** for development: `volumes: ["./src:/app/src"]` for live reload.
- Named volumes survive `docker compose down`. Use `docker compose down -v` to destroy them (intentionally).
- Database data must always use named volumes, never bind mounts (permission and performance issues).

## Environment Configuration
- `.env` file is auto-loaded for variable interpolation in the compose file: `image: myapp:${VERSION}`.
- `environment:` sets vars directly in the compose file (committed to repo, no secrets).
- `env_file: [.env.local]` loads vars into the container (not committed, use for secrets).
- Variable precedence: shell env > `.env` file > default values in compose file.

## Health Checks
- Define health checks so dependent services wait properly:
  ```yaml
  db:
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5
  web:
    depends_on:
      db:
        condition: service_healthy
  ```
- Without health checks, `depends_on` only waits for the container to start, not for the service to be ready.
- Common health checks: `pg_isready` (Postgres), `redis-cli ping` (Redis), `curl -f http://localhost:3000/health` (web).

## Development vs Production
- Base file `docker-compose.yml` with common config.
- Override for dev: `docker-compose.override.yml` (auto-loaded) adds bind mounts, debug ports, hot reload.
- Production: `docker compose -f docker-compose.yml -f docker-compose.prod.yml up` adds resource limits, restart policies, no bind mounts.
- Dev override example: mount source code, expose debug ports, set `NODE_ENV=development`.
- Prod additions: `restart: unless-stopped`, `deploy: { resources: { limits: { memory: 512M } } }`, logging config.

## Useful Commands
- `docker compose up -d`: start detached. `docker compose logs -f web`: follow logs for one service.
- `docker compose exec web sh`: shell into running container. `docker compose run web npm test`: one-off command.
- `docker compose build --no-cache web`: rebuild without cache after Dockerfile changes.
- `docker compose ps`: see running containers and their ports.
- `docker compose config`: validate and view the resolved compose file.

## Common Mistakes
- Not using named volumes for database data: `docker compose down` destroys anonymous volumes and your data.
- Running containers as root: add `user: "1000:1000"` or use a non-root user in your Dockerfile.
- No health checks: app starts before DB is ready, crashes, restarts in a loop.
- Hardcoding secrets in the compose file: use `env_file` or Docker secrets for sensitive values.
- Large build contexts: add `.dockerignore` to exclude `node_modules`, `.git`, `data/`, etc.
- Not using multi-stage builds: production image includes build tools and dev dependencies unnecessarily.
- Forgetting `depends_on` with `condition: service_healthy`: services start in random order.
