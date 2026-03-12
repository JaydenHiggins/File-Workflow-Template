# Skill: Database

Load this skill when designing schemas, writing queries, creating migrations, setting up database connections, or troubleshooting data-layer issues. The principles here apply across SQLite, PostgreSQL, MySQL, and most relational databases. Notes on document databases are included where patterns diverge.

## Core Principles

### Schema Design
- Start from the access patterns. What queries will you run? Design tables to serve those queries efficiently.
- Each table should represent one entity. If a table has columns that only apply to some rows, you may need to split it.
- Use explicit primary keys. Auto-incrementing integers are simple and fast. UUIDs are better when you need to generate IDs client-side or across distributed systems.
- Use foreign keys to enforce relationships at the database level. Do not rely on application code alone to maintain referential integrity.
- Add `created_at` and `updated_at` timestamps to every table. You will need them for debugging, auditing, and data analysis.

### Normalization
- Normalize to third normal form (3NF) by default. Each non-key column depends on the key, the whole key, and nothing but the key.
- Denormalize deliberately when query performance requires it, not out of laziness. Document why you denormalized.
- Common acceptable denormalization: storing a computed count, caching a name alongside an ID to avoid a join on every read.

### Indexing Strategy
- Index columns that appear in WHERE, JOIN, and ORDER BY clauses.
- Composite indexes: put the most selective (most unique values) column first.
- Do not over-index. Every index speeds up reads but slows down writes. Start with what you need.
- Monitor slow queries in production and add indexes based on actual usage, not guesses.
- Unique indexes enforce uniqueness better than application code.

### Migration Patterns
- Every schema change goes through a migration. Never modify production schemas by hand.
- Migrations must be reversible. Every `up` should have a `down`.
- Separate destructive migrations (dropping columns, tables) from additive ones (adding columns, tables). Deploy additive first, then remove old code, then deploy destructive.
- For zero-downtime deploys: add the new column (nullable), deploy code that writes to both old and new, backfill, deploy code that reads from new, drop old column.

## Common Patterns

### Relationships
- **One-to-many:** Foreign key on the "many" side. A user has many orders: `orders.user_id` references `users.id`.
- **Many-to-many:** Junction table. Users and roles: `user_roles` table with `user_id` and `role_id`.
- **One-to-one:** Foreign key with a unique constraint. Usually means the data could be in the same table, but is split for clarity or access control.
- **Self-referential:** A table references itself. Employees with managers: `employees.manager_id` references `employees.id`.

### Query Patterns
- Select only the columns you need. `SELECT *` is fine for debugging, not for production code.
- Use pagination for any query that could return unbounded results. Offset-based is simple; cursor-based scales better.
- Use transactions for any operation that modifies multiple rows or tables.
- Use `EXISTS` instead of `COUNT(*)` when you only need to know if something is there.
- Avoid N+1 queries: do not run a query inside a loop. Use joins or batch queries instead.

### Transactions
- Wrap related writes in a transaction. Either all succeed or none do.
- Keep transactions short. Long-running transactions hold locks and block other operations.
- Handle deadlocks with retry logic (retry the entire transaction, not just the failed query).
- Use the appropriate isolation level. READ COMMITTED is the default for most use cases. SERIALIZABLE for financial operations where correctness beats performance.

### Connection Management
- Use connection pooling. Opening a new database connection per request is slow and wasteful.
- Set a maximum pool size appropriate for your database and workload (10-20 connections is a common starting point for small apps).
- Always return connections to the pool when done. Use try/finally or context managers.
- Set connection timeouts to avoid hanging on a dead database.

## Quality Checklist

Before considering database work complete:

- [ ] Schema has appropriate primary keys and foreign keys
- [ ] Columns have correct types and constraints (NOT NULL, UNIQUE, CHECK where appropriate)
- [ ] Indexes exist for frequently queried columns
- [ ] Migrations are reversible and tested
- [ ] Queries use parameterized inputs (no string concatenation)
- [ ] N+1 query patterns are avoided
- [ ] Transactions are used for multi-step writes
- [ ] Connection pooling is configured
- [ ] Timestamps (created_at, updated_at) exist on all tables
- [ ] Sensitive data is encrypted or hashed (passwords, PII)
