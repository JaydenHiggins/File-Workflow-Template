# Skill: DevOps and Infrastructure

Load this skill when working on CI/CD pipelines, containerization, deployment, environment management, monitoring, or any infrastructure concern. The principles here are platform-agnostic but reference common tools (Docker, GitHub Actions) for concrete examples.

## Core Principles

### Containerization
- Containers should do one thing. One process per container. If you need a web server and a worker, that is two containers.
- Use specific base image tags, not `latest`. `python:3.11-slim` is reproducible. `python:latest` breaks randomly.
- Order Dockerfile instructions from least to most frequently changing. Dependencies before source code, so Docker layer caching works.
- Do not run containers as root. Create a non-root user and switch to it.
- Keep images small. Use multi-stage builds to separate build dependencies from runtime dependencies.

### CI/CD Pipelines
- Pipelines should be fast. If your CI takes more than 10 minutes, find out what is slow and fix it.
- Run linting and type checking first (fast, catches obvious issues), then unit tests, then integration tests, then deploy.
- Cache dependencies between runs (npm cache, pip cache, Docker layer cache).
- Fail fast. If linting fails, do not bother running tests.
- Pin action versions in CI configs. `uses: actions/checkout@v4` not `uses: actions/checkout@main`.

### Environment Management
- Maintain at least two environments: development (local) and production. Three is better: add staging.
- Environment differences should be configuration only (environment variables), not code branches.
- The same artifact (container image, build output) should deploy to every environment. Never rebuild for production.
- Document what environment variables each service needs, their expected format, and sensible defaults.

### Secrets Handling
- Never commit secrets to version control. Not even "temporarily." Git history is permanent.
- Use your platform's secret management: GitHub Secrets, AWS Secrets Manager, Vault, etc.
- Rotate secrets on a schedule and immediately if compromised.
- Application code should read secrets from environment variables, not files in the repo.
- If you accidentally commit a secret, rotate it immediately. Removing it from git history is not enough (it may already be cached/cloned).

## Common Patterns

### Dockerfile Structure

```dockerfile
# Stage 1: Build
FROM node:20-slim AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Runtime
FROM node:20-slim
WORKDIR /app
RUN addgroup --system app && adduser --system --group app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
USER app
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

Key points: multi-stage build, non-root user, dependency layer cached separately from source code.

### GitHub Actions Structure

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint

  test:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm test

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # Deploy steps here
```

Key points: lint before test, deploy only from main, dependencies cached, actions pinned to versions.

### Environment Variables Pattern

```
# .env.example (committed to repo -- no real values)
DATABASE_URL=postgresql://localhost:5432/myapp
REDIS_URL=redis://localhost:6379
API_KEY=your-api-key-here
LOG_LEVEL=info
PORT=3000

# .env (not committed -- real values for local dev)
# .env.production (not committed -- managed by deployment platform)
```

Always commit a `.env.example` with placeholder values. Never commit `.env` files with real values.

### Health Checks

Every deployed service should have a health check endpoint:

```
GET /health
Response: 200 OK
{
  "status": "healthy",
  "version": "1.2.3",
  "uptime": 3600
}
```

For deeper checks (database connectivity, external service availability), add a `/health/ready` endpoint that checks dependencies. Use `/health` for load balancer liveness checks (is the process running?) and `/health/ready` for readiness checks (can it serve traffic?).

## Quality Checklist

Before considering DevOps/infrastructure work complete:

- [ ] Dockerfile uses multi-stage build and non-root user
- [ ] Base images use specific version tags
- [ ] CI pipeline runs lint, test, and deploy in order
- [ ] CI caches dependencies between runs
- [ ] Secrets are stored in the platform's secret manager, not in code
- [ ] Environment variables are documented with examples
- [ ] Health check endpoints exist
- [ ] Rollback procedure is documented
- [ ] Monitoring and alerting are configured for production
- [ ] SSL/TLS is enabled for all public endpoints
