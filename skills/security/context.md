# Security Skill

## OWASP Top 10 Quick Reference

1. **Injection** (SQL, NoSQL, OS, LDAP): Use parameterized queries. Never concatenate user input into queries.
2. **Broken Authentication**: Rate limit login attempts, enforce strong passwords, use MFA.
3. **Sensitive Data Exposure**: Encrypt at rest and in transit. Don't log secrets. Minimize data collection.
4. **XML External Entities (XXE)**: Disable external entity processing in XML parsers.
5. **Broken Access Control**: Check authorization on every request. Default deny.
6. **Security Misconfiguration**: No default credentials, disable directory listing, remove debug endpoints in prod.
7. **XSS**: Escape output by context (HTML, JS, URL, CSS). Use CSP headers. Sanitize rich text input.
8. **Insecure Deserialization**: Don't deserialize untrusted data. Use allowlists for types.
9. **Known Vulnerabilities**: Keep dependencies updated. Run `npm audit` / `pip audit` regularly.
10. **Insufficient Logging**: Log auth events, access control failures, input validation failures. Don't log secrets.

## Input Validation

- **Whitelist over blacklist.** Define what's allowed, reject everything else.
- Validate on the server. Client-side validation is UX, not security.
- Check: type, length, range, format, encoding.
- Reject, don't sanitize. If input is bad, return an error. Don't try to "fix" malicious input.
- Use schema validation (Zod, Pydantic, Joi) at API boundaries.

## Authentication

**Password storage:** bcrypt (cost 12+) or argon2id. Never MD5, SHA-1, or SHA-256 without a salt.

**JWTs:**
- Short-lived access tokens (15 min)
- Long-lived refresh tokens stored in httpOnly cookies
- Always verify signature AND expiration AND issuer
- Don't store sensitive data in JWT payload (it's base64, not encrypted)

**Sessions:**
- Regenerate session ID after login
- Set httpOnly, secure, SameSite=Strict on session cookies
- Expire sessions on the server side, don't rely solely on cookie expiry

## Authorization

- Check on EVERY request. Middleware/decorators, not manual checks in handlers.
- Principle of least privilege: start with no access, grant explicitly.
- RBAC pattern: User -> Role -> Permissions. Check permissions, not roles, in code.
- Don't rely on hiding UI elements. Server must enforce access control.
- Test authorization with: unauthenticated user, wrong role, correct role, resource owner vs non-owner.

## HTTP Security Headers

```
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Strict-Transport-Security: max-age=31536000; includeSubDomains
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

## CORS

- Never use `Access-Control-Allow-Origin: *` with credentials
- Whitelist specific origins you trust
- Be restrictive with allowed methods and headers
- Preflight caching: set `Access-Control-Max-Age` to reduce OPTIONS requests

## Secrets Management

- Never commit secrets to git. Use `.gitignore` for `.env` files.
- Use environment variables or a secret manager (AWS Secrets Manager, Vault, Doppler).
- Rotate secrets regularly. Automate rotation where possible.
- Different secrets per environment (dev/staging/prod).
- If a secret is leaked: rotate immediately, audit access logs, assess impact.

## Dependency Security

- Run `npm audit` / `pip audit` / `cargo audit` in CI
- Enable Dependabot or Renovate for automatic update PRs
- Pin major versions, allow patch updates
- Review changelogs for security-related updates before merging
- Fewer dependencies = smaller attack surface. Evaluate before adding.

## Common Mistakes

- Returning detailed error messages to users in production (leak internals)
- Using `eval()` or equivalent with user input
- Trusting client-side headers (X-Forwarded-For is spoofable without proper proxy config)
- Storing API keys in frontend code (they're visible to anyone)
- Using HTTP in production for any authenticated endpoint
