# PostgreSQL Skills

## JSONB, Arrays, and Advanced Types
- Use `jsonb` over `json` -- it supports indexing and is faster for reads.
- Array columns (`text[]`, `int[]`) are useful for tags or small lists; avoid for large or relational data.
- Access JSONB fields: `data->>'name'` (text), `data->'address'->'city'` (nested jsonb).
- Containment queries: `WHERE data @> '{"status": "active"}'::jsonb`.

## CTEs and Window Functions
- CTEs (`WITH`) improve readability; use `WITH RECURSIVE` for tree/graph traversal.
- CTEs are optimization fences in PG < 12; in 12+ the planner can inline them.
- Window functions: `ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC)` for "latest per group".
- `LAG`, `LEAD`, `RANK`, `DENSE_RANK`, `SUM() OVER (ORDER BY ...)` for running totals.

## Full-Text Search
- `tsvector` + `tsquery`: `WHERE to_tsvector('english', body) @@ plainto_tsquery('english', 'search term')`.
- Create a generated column: `search_vector tsvector GENERATED ALWAYS AS (to_tsvector('english', title || ' ' || body)) STORED`.
- Add a GIN index on the generated column for fast lookups.

## Essential Extensions
- `pg_trgm`: fuzzy/similarity search with `%` operator and GIN/GiST indexes. Good for typo-tolerant search.
- `uuid-ossp` or `pgcrypto`: generate UUIDs with `gen_random_uuid()` (pgcrypto is built-in since PG 13).
- `postgis`: geospatial queries, `ST_DWithin`, `ST_Distance`, geography vs geometry types.
- `pg_stat_statements`: tracks query performance -- essential for finding slow queries in production.

## Indexing Strategy
- **B-tree** (default): equality and range queries on scalar columns.
- **GIN**: JSONB containment (`@>`), array overlap (`&&`), full-text search (`@@`).
- **GiST**: geometric/range types, PostGIS, nearest-neighbor queries.
- **Partial indexes**: `CREATE INDEX idx ON orders(status) WHERE status = 'pending'` -- smaller and faster.
- Always index foreign key columns; PostgreSQL does NOT auto-create them.
- Use `INCLUDE` columns to make index-only scans possible: `CREATE INDEX idx ON orders(user_id) INCLUDE (total)`.

## Performance
- Read `EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)` output: watch for sequential scans on large tables, nested loops with high row counts, and sorts spilling to disk.
- `VACUUM` reclaims dead tuples; `ANALYZE` updates planner statistics. Autovacuum handles both but tune thresholds for high-write tables.
- Connection pooling with PgBouncer: use transaction mode for most apps. Set `pool_size` based on `max_connections / number_of_services`.
- Set `work_mem` appropriately (4-64MB) to avoid sorts spilling to disk.

## Row-Level Security (RLS)
- Enable: `ALTER TABLE posts ENABLE ROW LEVEL SECURITY`.
- Policy: `CREATE POLICY user_posts ON posts USING (user_id = current_setting('app.user_id')::uuid)`.
- Set context per request: `SET LOCAL app.user_id = 'uuid-here'` inside a transaction.
- Multi-tenant: `USING (tenant_id = current_setting('app.tenant_id')::int)`.
- Always test policies -- a missing policy means zero rows returned (not an error).

## Common Mistakes
- Not wrapping related writes in transactions -- partial updates corrupt data.
- Missing indexes on foreign keys causes slow joins and cascading deletes.
- Unbounded queries (`SELECT * FROM big_table`) without `LIMIT` -- always paginate.
- Using `SERIAL` instead of `GENERATED ALWAYS AS IDENTITY` (modern preferred).
- Running `ALTER TABLE` with locks on busy tables -- use `CREATE INDEX CONCURRENTLY`.
- Not setting `statement_timeout` for application connections.
