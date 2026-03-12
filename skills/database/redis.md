# Redis Skills

## Data Structures and When to Use Each
- **Strings**: simple key-value, counters (`INCR`), cached JSON blobs. Most common.
- **Lists**: ordered sequences, message queues (LPUSH/BRPOP), recent activity feeds.
- **Sets**: unique collections, tag membership, intersection/union operations (mutual friends).
- **Sorted Sets**: ranked data with scores -- leaderboards, rate limiting windows, priority queues.
- **Hashes**: object-like storage (`HSET user:1 name "Alice" age 30`). Better than serialized JSON when you update individual fields.
- **Streams**: append-only log with consumer groups. Use for event sourcing, reliable message processing. More robust than Pub/Sub.
- **HyperLogLog**: approximate unique counts with tiny memory (12KB per key). Good for unique visitors.

## Key Design
- Use colons as separators: `user:123:profile`, `session:abc`, `cache:posts:page:1`.
- Keep keys short but readable. Prefix with namespace in multi-service environments.
- Use `SCAN` (not `KEYS`) for iterating keys in production -- `KEYS *` blocks the server.

## Caching Patterns
- **Cache-aside**: app checks cache first, on miss reads from DB and writes to cache. Most common pattern.
- **Write-through**: app writes to cache and DB simultaneously. Ensures cache is always fresh.
- **TTL strategy**: set expiration on all cache keys. Short (60s) for frequently changing data, long (1h+) for stable data.
- Avoid thundering herd: use a lock (SETNX) so only one process rebuilds a cold cache key.
- Cache invalidation: delete key on write (`DEL cache:user:123`), or use short TTLs and accept slight staleness.

## Session Storage
- Key: `session:{sessionId}`, value: serialized session data.
- Set TTL matching session lifetime: `SET session:abc data EX 1800` (30 minutes).
- Refresh TTL on activity: `EXPIRE session:abc 1800`.
- Use hashes if you need to read/write individual session fields without deserializing.

## Pub/Sub
- Publisher: `PUBLISH channel:notifications '{"type":"new_message"}'`.
- Subscriber: `SUBSCRIBE channel:notifications` -- blocks and receives messages.
- Pattern subscriptions: `PSUBSCRIBE channel:*` matches all channels with prefix.
- Limitation: messages are fire-and-forget. If subscriber is down, messages are lost. Use Streams for reliability.
- Good for: real-time notifications, cache invalidation broadcasts, chat.

## Rate Limiting
- **Sliding window with sorted sets**: add timestamped entries, count entries in window, remove expired.
  ```
  ZADD ratelimit:user:123 <now> <unique-id>
  ZREMRANGEBYSCORE ratelimit:user:123 0 <now - window>
  ZCARD ratelimit:user:123
  ```
- **Fixed window with INCR**: `INCR ratelimit:user:123:<minute>`, `EXPIRE ratelimit:user:123:<minute> 60`. Simpler but has boundary issues.
- **Token bucket with Lua script**: atomic check-and-decrement for precise control.
- Use Lua scripts (`EVAL`) to make multi-step operations atomic.

## Queue Patterns
- **Simple queue**: producer `LPUSH queue:tasks <job>`, consumer `BRPOP queue:tasks 0` (blocking pop).
- **Reliable queue**: `BRPOPLPUSH queue:tasks queue:processing` -- item stays in processing list until acknowledged. On completion, `LREM queue:processing 1 <job>`.
- **Delayed queue**: use sorted set with score = execution timestamp. Poll with `ZRANGEBYSCORE queue:delayed -inf <now>`.
- For serious workloads, use Redis Streams with consumer groups: built-in acknowledgment, redelivery, and consumer tracking.

## Connection and Performance
- Use connection pooling (most clients support it). One connection per request is wasteful.
- Pipeline multiple commands: reduces round trips. Most clients support `pipeline()` context.
- Avoid large values (>100KB). If you need to store large blobs, use storage and cache the reference.
- Use `MULTI/EXEC` for transactions (all-or-nothing execution), but note they do not support rollback.
- Monitor with `INFO`, `SLOWLOG GET`, `CLIENT LIST`. Set `maxmemory` and an eviction policy (`allkeys-lru` is common).

## Common Mistakes
- Not setting TTL on cache keys: memory grows unbounded until OOM. Always expire cache data.
- Using `KEYS *` in production: scans entire keyspace and blocks the server.
- Storing large serialized objects when you only read one field: use hashes instead.
- Not handling connection failures: Redis is in-memory and can restart. Apps must handle `ConnectionError` gracefully.
- Relying on Pub/Sub for critical messages: use Streams with consumer groups for guaranteed delivery.
- Single point of failure: use Redis Sentinel for HA or Redis Cluster for sharding in production.
