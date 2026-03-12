# Realtime Skill

## Technology Selection

| Technology | Direction | Complexity | Use when |
|-----------|-----------|------------|----------|
| Server-Sent Events (SSE) | Server to client only | Low | Notifications, feeds, live scores |
| WebSockets | Bidirectional | Medium | Chat, collaboration, gaming |
| WebRTC | Peer-to-peer | High | Video/audio calls, P2P data |
| Long Polling | Simulated server push | Low | Fallback when SSE/WS not available |

**Default choice:** SSE for server-to-client updates. WebSockets only when you need client-to-server messages over the same connection.

## WebSocket Patterns

**Connection lifecycle:**
```
Client                          Server
  |--- HTTP Upgrade Request ------>|
  |<--- 101 Switching Protocols ---|
  |<========= Messages ==========>|
  |--- Ping ---------------------->|
  |<--- Pong ---------------------|
  |--- Close --------------------->|
  |<--- Close --------------------|
```

**Heartbeat/keep-alive:** Send a ping every 30 seconds. If no pong within 10 seconds, consider the connection dead and reconnect. This detects dead connections that TCP hasn't caught yet.

**Reconnection with backoff:**
```javascript
let attempt = 0;
function connect() {
  const ws = new WebSocket(url);
  ws.onopen = () => { attempt = 0; };
  ws.onclose = () => {
    const delay = Math.min(1000 * Math.pow(2, attempt) + Math.random() * 1000, 30000);
    attempt++;
    setTimeout(connect, delay);
  };
}
```

**Message format:** Use JSON with a `type` field for routing:
```json
{"type": "chat.message", "payload": {"text": "hello", "room": "general"}}
{"type": "user.typing", "payload": {"room": "general"}}
```

## Server-Sent Events (SSE)

Simpler than WebSockets for most cases. Built-in browser reconnection. Works through HTTP proxies and CDNs.

```python
# FastAPI SSE endpoint
@app.get("/events")
async def events():
    async def generate():
        while True:
            data = await get_next_event()
            yield f"data: {json.dumps(data)}\n\n"
    return StreamingResponse(generate(), media_type="text/event-stream")
```

```javascript
// Client - browser handles reconnection automatically
const source = new EventSource("/events");
source.onmessage = (event) => {
  const data = JSON.parse(event.data);
  handleUpdate(data);
};
```

## Pub/Sub Patterns

**Channels/rooms:** Group connections by topic. Users subscribe to channels they care about. Messages are broadcast only to subscribers of that channel.

**Patterns:**
- **Broadcast**: Message goes to all connected clients (system announcements)
- **Room/channel**: Message goes to all subscribers of a specific room (chat room)
- **Direct**: Message goes to a specific user (DMs, targeted notifications)
- **Presence**: Track who is online/in a room (typing indicators, online status)

## State Synchronization

**Optimistic updates:** Apply the change locally immediately, send to server, roll back if server rejects.

**Conflict resolution strategies:**
- **Last-write-wins (LWW)**: Simplest. Latest timestamp wins. Fine for most use cases.
- **Operational Transform (OT)**: Complex. Used by Google Docs. Transform operations against concurrent edits.
- **CRDTs**: Data structures that merge automatically without conflicts. Good for distributed counters, sets, text.

For most apps, last-write-wins with optimistic updates is sufficient. Only reach for OT/CRDTs if you're building collaborative editing.

## Scaling Realtime

**Problem:** WebSocket connections are stateful. If you have multiple servers, a client connected to Server A won't receive messages published on Server B.

**Solutions:**
- **Sticky sessions**: Route the same client to the same server (load balancer config). Simple but limits scaling.
- **Redis Pub/Sub**: All servers subscribe to Redis. Messages published to Redis are forwarded to all servers, then to connected clients.
- **Dedicated message broker**: NATS, RabbitMQ, or Kafka for high-throughput scenarios.

**Connection limits:** A single server can handle 10k-100k WebSocket connections depending on hardware and message frequency. Plan capacity accordingly.

## Tools and Libraries

| Tool | Language | Notes |
|------|----------|-------|
| Socket.io | JS (Node + browser) | Auto-reconnect, rooms, fallback to polling |
| ws | Node.js | Lightweight, no frills, fast |
| Django Channels | Python | Integrates with Django ORM and auth |
| FastAPI WebSockets | Python | Native async support, lightweight |
| Supabase Realtime | Any (hosted) | Postgres changes as realtime events |
| Ably/Pusher | Any (hosted) | Managed service, handles scaling |
