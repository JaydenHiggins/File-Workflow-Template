# Performance Skill

## Frontend Performance

**Core Web Vitals (what Google measures):**
- **LCP** (Largest Contentful Paint): < 2.5s. Optimize: preload hero image, server-side render above the fold, fast TTFB.
- **INP** (Interaction to Next Paint): < 200ms. Optimize: break long tasks, use `requestIdleCallback`, keep JS execution under 50ms per task.
- **CLS** (Cumulative Layout Shift): < 0.1. Optimize: set dimensions on images/videos, don't inject content above the fold after load.

**Bundle size:** Every 100KB of JS adds ~300ms on a mid-range phone. Tree-shake, code-split, lazy load routes.

**Image optimization:** Use WebP/AVIF, serve responsive sizes (`srcset`), lazy load below-fold images, use `loading="lazy"` and `decoding="async"`.

**Critical rendering path:** Inline critical CSS, defer non-critical JS, preload fonts with `<link rel="preload">`.

## Backend Performance

**Response time budgets:**
- API endpoints: < 200ms p95 for reads, < 500ms p95 for writes
- Page renders (SSR): < 400ms p95
- Background jobs: depends on SLA, but track and alert on anomalies

**N+1 queries:** The most common backend perf issue. Fetch related data in a single query (JOIN or batch load), not one query per item. Use `select_related`/`prefetch_related` (Django), eager loading (SQLAlchemy), `include` (Prisma).

**Caching layers (check in order):**
1. In-memory (process cache): fastest, lost on restart, good for hot config
2. Redis/Memcached: shared across processes, survives restarts, sub-ms reads
3. CDN: edge cache for static assets and cacheable API responses
4. Browser cache: `Cache-Control` headers, ETags, service workers

## Database Performance

**EXPLAIN ANALYZE everything slow.** Look for:
- Sequential scans on large tables (need an index)
- High row estimates vs actual rows (stats need updating)
- Nested loops on large sets (consider hash join hints or restructuring)

**Index strategy:**
- Index columns in WHERE, JOIN, and ORDER BY clauses
- Composite indexes: put the most selective column first
- Don't over-index: each index slows writes and uses storage
- Partial indexes for queries that filter on a constant (e.g., `WHERE active = true`)
- Cover queries with covering indexes to avoid table lookups

**Connection pooling:** Don't open/close connections per request. Use PgBouncer, SQLAlchemy pool, Prisma connection pool. Size the pool to ~2-3x CPU cores.

## Caching Strategy

**What to cache:**
- Expensive computations with stable inputs
- External API responses (respect their cache headers)
- Database query results that don't change every request
- Static assets (aggressively, with content hashing for busting)

**Cache invalidation patterns:**
- **TTL**: simplest, set expiry time, tolerate staleness
- **Event-based**: invalidate when data changes (pub/sub, webhooks)
- **Versioned keys**: `user:123:v5` - increment version on change
- **Write-through**: update cache on every write

**Rule of thumb:** If you're unsure about invalidation, use short TTLs (30s-5min) and iterate.

## Profiling Tools

| Context | Tool | What it shows |
|---------|------|--------------|
| Browser | DevTools Performance tab | JS execution, layout, paint timing |
| Browser | Lighthouse | Actionable perf audit with scores |
| Node.js | clinic.js (doctor/flame/bubbleprof) | Event loop delays, flamegraph, async bottlenecks |
| Python | py-spy | Sampling profiler, flamegraph, no code changes needed |
| Python | cProfile + snakeviz | Deterministic profiler with visual call graph |
| Database | EXPLAIN ANALYZE | Query execution plan and actual timing |
| Any | load testing tool (k6, locust) | Behavior under concurrent load |

## Load Testing Process

1. **Baseline**: measure current performance at normal load
2. **Target**: test at 2x expected peak load
3. **Find bottleneck**: CPU? Memory? DB connections? External API? Network?
4. **Fix the bottleneck** (only the bottleneck, not everything)
5. **Re-test**: verify improvement, find the next bottleneck
6. **Repeat** until you meet your SLA at target load

Don't optimize without measuring. Don't measure without a target.
