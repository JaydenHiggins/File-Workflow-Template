# API Integration Skill

## Before You Start

1. Read the API docs completely. Skim every endpoint, not just the one you need.
2. Check for an official SDK. Use it if it's well-maintained (recent commits, good issues triage).
3. Get API credentials and test them with a simple request before writing integration code.
4. Understand rate limits, pagination, and error responses before designing your integration.

## Authentication Patterns

| Pattern | How it works | Use when |
|---------|-------------|----------|
| API Key | Send key in header or query param | Simple server-to-server calls |
| Bearer Token | `Authorization: Bearer <token>` | OAuth flows, JWT-based auth |
| OAuth 2.0 | Redirect flow to get access/refresh tokens | User-delegated access (act on behalf of user) |
| Webhook Signature | HMAC verification of payload | Receiving webhooks |
| mTLS | Client certificate authentication | High-security B2B integrations |

**OAuth 2.0 flows:**
- Authorization Code + PKCE: web apps, mobile apps (use this by default)
- Client Credentials: server-to-server, no user involved
- Never use Implicit flow (deprecated and insecure)

## Error Handling

**Retry strategy by status code:**
- `429 Too Many Requests`: Retry. Respect `Retry-After` header. Use exponential backoff.
- `500, 502, 503, 504`: Retry with exponential backoff. Max 3-5 retries.
- `400, 401, 403, 404, 422`: Do NOT retry. Fix the request or handle the error.
- `409 Conflict`: Maybe retry after fetching fresh state. Depends on context.

**Exponential backoff:**
```
delay = base_delay * (2 ^ attempt) + random_jitter
```
Base delay: 1 second. Jitter: random 0-1 second. Max delay: 30-60 seconds.

**Circuit breaker pattern:** After N consecutive failures, stop calling the API for a cooldown period. Prevents cascading failures and wasting rate limit quota on a down service.

## Rate Limiting

- Check response headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- Implement client-side throttling: token bucket or sliding window
- Batch requests when the API supports it (e.g., batch endpoints, GraphQL)
- Cache responses to reduce redundant calls
- If you're close to limits, prioritize essential requests over nice-to-have ones

## Webhook Handling

```python
# 1. Verify the signature FIRST
signature = request.headers.get("X-Signature")
expected = hmac.new(secret, request.body, hashlib.sha256).hexdigest()
if not hmac.compare_digest(signature, expected):
    return Response(status=401)

# 2. Respond quickly (return 200 OK immediately)
# 3. Process the payload asynchronously (queue, background task)
# 4. Handle duplicates (store event IDs, check before processing)
```

**Idempotency:** Webhooks can be delivered more than once. Use the event ID to deduplicate. Design your handler so processing the same event twice has the same effect as processing it once.

## SDK Wrapper Pattern

Wrap external SDKs in your own client class:

```python
class PaymentClient:
    """Wraps Stripe SDK for testability and abstraction."""

    def __init__(self, api_key: str):
        self._client = stripe.Client(api_key)

    def charge(self, amount_cents: int, customer_id: str) -> ChargeResult:
        try:
            result = self._client.charges.create(
                amount=amount_cents, customer=customer_id
            )
            return ChargeResult(success=True, charge_id=result.id)
        except stripe.RateLimitError:
            raise ServiceUnavailableError("Payment provider rate limited")
        except stripe.AuthenticationError:
            raise ConfigurationError("Invalid payment API key")
```

Benefits: testable (mock PaymentClient, not stripe), swappable (change providers without changing callers), consistent error handling, single place to add logging/metrics.

## Pagination

Common patterns:
- **Offset/limit**: `?offset=20&limit=10`. Simple but slow for large offsets.
- **Cursor-based**: `?cursor=abc123`. More efficient, use when available.
- **Link headers**: Follow `rel="next"` links. Most RESTful approach.

Always paginate through ALL results. Don't assume the first page is enough. Watch for infinite loops if the API returns the same cursor.

## Testing Integrations

- Use recorded HTTP responses (VCR pattern) for unit tests
- Hit a sandbox/test environment in integration tests
- Never hit production APIs in automated tests
- Test error paths: what happens when the API returns 500? Times out? Returns malformed JSON?
