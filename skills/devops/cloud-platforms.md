# Cloud Platforms Skills

## Platform Overview

### Vercel
- Best for: Next.js, frontend apps, serverless functions, edge functions.
- Preview deploys on every PR. Production deploys on merge to main.
- Serverless functions in `api/` directory. Edge functions for low-latency middleware.
- Limits: 10s serverless timeout (free), 30s (pro). No persistent connections or long-running processes.
- Good for: marketing sites, dashboards, SaaS frontends. Not for: background jobs, WebSocket servers.

### Railway
- Best for: full-stack apps with databases, simple Docker deploys, side projects to small-scale production.
- One-click PostgreSQL, Redis, MongoDB. Connect services by reference variables.
- Deploys from GitHub or Dockerfile. Supports monorepos.
- Sleep on inactivity (free tier). Predictable pricing based on resource usage.
- Good for: MVPs, internal tools, apps that need a database alongside the server.

### Fly.io
- Best for: containers close to users, global deployment, SQLite-based apps (LiteFS).
- Runs Docker containers on Firecracker microVMs. Deploy with `fly launch` and `fly deploy`.
- Built-in PostgreSQL (Fly Postgres) and Redis (Upstash integration).
- Persistent volumes for SQLite or file storage. Multi-region with `fly regions add`.
- Good for: latency-sensitive APIs, globally distributed apps. Not for: apps that need large managed databases.

### AWS (Basics)
- **EC2**: virtual machines. Full control, most operational overhead. Use for legacy or special requirements.
- **ECS/Fargate**: managed containers. Fargate = serverless containers (no server management).
- **RDS**: managed PostgreSQL/MySQL. Handles backups, patches, replicas. Always use this over self-managed DB.
- **S3**: object storage. Use for uploads, static assets, backups. Virtually unlimited.
- **Lambda**: serverless functions. 15min timeout, cold starts. Good for event processing, API endpoints.
- **CloudFront**: CDN. Put in front of S3 or your API for caching and global edge delivery.

### GCP (Basics)
- **Cloud Run**: serverless containers. Scales to zero, pay per request. Easiest container deployment.
- **Cloud SQL**: managed PostgreSQL/MySQL. Similar to RDS.
- **Cloud Storage**: object storage (S3 equivalent).
- **Cloud Functions**: serverless functions (Lambda equivalent).
- Cloud Run is the sweet spot: container flexibility with serverless simplicity.

### DigitalOcean
- **App Platform**: PaaS similar to Railway. Deploy from GitHub, supports Docker.
- **Droplets**: VMs (EC2 equivalent). Simple, predictable pricing.
- **Managed Databases**: PostgreSQL, MySQL, Redis, MongoDB with backups and maintenance.
- Good for: straightforward hosting needs, teams that want simplicity over AWS complexity.

## Decision Framework
- **Complexity vs Control**: Vercel/Railway (least control, least ops) -> Fly.io/Cloud Run (moderate) -> ECS/EC2 (most control, most ops).
- **Cost at scale**: PaaS platforms (Vercel, Railway) get expensive at high traffic. AWS/GCP cheaper at scale but more engineering overhead.
- **Vendor lock-in**: containers (Docker) are portable. Serverless functions and proprietary services lock you in.
- **Team size**: small teams benefit from managed platforms. Larger teams can justify infrastructure engineering.

## Common Architecture Patterns
- **CDN + Static**: put static assets (JS, CSS, images) on CDN (CloudFront, Vercel Edge). Reduces server load.
- **Managed DB + Container App**: Cloud Run/Fargate for app server, managed PostgreSQL for data. Best balance of simplicity and control.
- **Serverless API + Managed DB**: Lambda/Cloud Functions for API, RDS/Cloud SQL for DB. Good for bursty traffic.
- **Static frontend + API backend**: Vercel/Netlify for frontend, Railway/Fly.io for API. Separate scaling and deployment.

## Cost Awareness
- Set billing alerts on every cloud account. AWS, GCP, and Azure all support budget alerts.
- Understand pricing models: per-request (Lambda, Cloud Run), per-hour (EC2, Droplets), per-GB (S3, bandwidth).
- Free tier traps: AWS free tier expires after 12 months. GCP always-free has low limits.
- Bandwidth costs add up: egress (data out) is expensive on all major clouds. Use CDN to reduce origin egress.
- Dev/staging environments: use smaller instances, scale to zero, or shut down outside work hours.
- Reserved instances / committed use: 30-60% savings for predictable workloads on AWS/GCP.

## Common Mistakes
- No billing alerts: surprise bills from forgotten resources or traffic spikes.
- Over-engineering: using Kubernetes when Railway or Cloud Run would suffice.
- Not using a CDN: serving static assets from your app server wastes resources and adds latency.
- Storing secrets in code or environment variables visible in dashboards: use secret managers (AWS Secrets Manager, GCP Secret Manager).
- Single-region deployment without backups: one outage takes everything down.
- Choosing based on hype instead of requirements: pick the simplest platform that meets your actual needs.
