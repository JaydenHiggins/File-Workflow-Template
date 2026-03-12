# Prisma ORM Skills

## Schema Design
- Models map to tables: `model User { id Int @id @default(autoincrement()) name String }`.
- Relations use `@relation`: `posts Post[]` on one side, `author User @relation(fields: [authorId], references: [id])` on the other.
- Use `@@unique([tenantId, email])` for composite unique constraints.
- Enums: `enum Role { USER ADMIN }` -- maps to DB enums on PostgreSQL, text on others.
- Use `@map("column_name")` and `@@map("table_name")` to decouple Prisma names from DB names.
- Optional fields: `bio String?`. Default values: `@default(now())`, `@default(uuid())`.

## Migration Workflow
- `npx prisma migrate dev --name add_posts_table`: creates migration SQL, applies it, regenerates client.
- `npx prisma migrate deploy`: applies pending migrations in production (no interactive prompts).
- `npx prisma db push`: syncs schema without migrations -- only for prototyping, never production.
- Handling drift: if the DB schema diverges from migrations, run `prisma migrate resolve` to mark as applied or `prisma migrate reset` in dev.
- To modify a migration before applying: edit the generated SQL file in `prisma/migrations/` before running again.
- Squash old migrations by resetting dev DB and running `prisma migrate dev` from clean state.

## Client Usage (CRUD)
- Create: `prisma.user.create({ data: { name: "Alice", email: "a@b.com" } })`.
- Read: `prisma.user.findUnique({ where: { id: 1 } })`, `findFirst`, `findMany`.
- Update: `prisma.user.update({ where: { id: 1 }, data: { name: "Bob" } })`.
- Delete: `prisma.user.delete({ where: { id: 1 } })`.
- Upsert: `prisma.user.upsert({ where: { email }, create: { ... }, update: { ... } })`.
- Filtering: `where: { name: { contains: "ali", mode: "insensitive" }, age: { gte: 18 } }`.
- Pagination: `skip`, `take`, `cursor`-based for large datasets.

## Eager Loading and Selection
- `include`: loads relations. `prisma.user.findMany({ include: { posts: true } })`.
- Nested includes: `include: { posts: { include: { comments: true } } }`.
- `select`: limits returned fields. `select: { id: true, name: true }`.
- Cannot mix `include` and `select` at the same level -- use `select` with nested `select` or `include`.

## Transactions
- Sequential: `prisma.$transaction([prisma.user.create(...), prisma.post.create(...)])`.
- Interactive: `prisma.$transaction(async (tx) => { const user = await tx.user.create(...); await tx.post.create({ data: { authorId: user.id } }); })`.
- Interactive transactions have a default timeout of 5s -- increase with `timeout` option for long operations.

## Type Safety
- After `npx prisma generate`, import types: `import { User, Post, Prisma } from '@prisma/client'`.
- Use `Prisma.UserCreateInput` for function parameters that accept creation data.
- Use `Prisma.UserGetPayload<{ include: { posts: true } }>` for typed results with relations.
- Typed raw queries: `prisma.$queryRaw<User[]>\`SELECT * FROM "User" WHERE id = ${id}\``.

## Performance
- Avoid N+1: use `include` to batch-load relations instead of querying in a loop.
- Use `select` to fetch only needed fields -- reduces data transfer and memory.
- For bulk operations: `createMany`, `updateMany`, `deleteMany` are single queries.
- Raw queries when ORM is limiting: `prisma.$queryRaw` for read, `$executeRaw` for write.
- Use `prisma.$queryRawUnsafe` only when dynamic table/column names are needed -- parameterize values.
- Add `@@index([columnName])` in schema for frequently queried columns.

## Common Mistakes
- Over-including relations: loading the entire object graph when you need two fields.
- Not using `select` to limit fields -- fetching 20 columns when you need 3.
- Forgetting `prisma generate` after schema changes -- stale client types cause runtime errors.
- Migration conflicts in teams: coordinate schema changes, rebase migrations on main before merging.
- Not using connection pooling in serverless: set `?connection_limit=1` in DATABASE_URL or use Prisma Accelerate.
- Ignoring the query log: set `log: ['query']` in PrismaClient constructor during development.
