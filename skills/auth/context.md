# Authentication and Authorization Skills

## Authentication Patterns

### Session-Based
- Server creates a session record (in DB or Redis), sends session ID as httpOnly cookie.
- On each request, server looks up session by ID to get user info.
- Best for: traditional web apps, server-rendered pages. Simple and secure.
- Drawback: requires server-side storage, harder to scale across multiple servers (use Redis for shared sessions).

### JWT-Based
- Server issues a signed token containing user claims. Client sends it in `Authorization: Bearer <token>` header.
- Stateless: server verifies signature without DB lookup. Good for APIs and microservices.
- Access tokens: short-lived (15 minutes). Refresh tokens: longer-lived (7-30 days), stored securely.
- Refresh token rotation: issue a new refresh token with each use, invalidate the old one. Detect reuse as a compromise signal.
- Never store sensitive data in JWTs -- they are base64-encoded, not encrypted. Anyone can read the payload.

### OAuth 2.0 / OpenID Connect
- Use for "Sign in with Google/GitHub/etc." -- delegates authentication to a trusted provider.
- Always use Authorization Code flow (with PKCE for SPAs). Never use Implicit flow (deprecated, tokens in URL).
- Flow: redirect to provider -> user consents -> provider redirects back with code -> exchange code for tokens server-side.
- Store the provider's access token securely; create your own session or JWT for your app.

### Magic Link / Passwordless
- Send a one-time link to the user's email. Clicking it authenticates them.
- Simple UX, no passwords to manage. Security depends entirely on email account security.
- Token in the link should be single-use, short-lived (10-15 minutes), and tied to the requesting device/session.

## Password Handling
- Hash with bcrypt (cost factor 12+) or argon2id (preferred for new projects).
- Never use MD5, SHA-256, or any fast hash -- they are trivially brute-forced.
- Minimum requirements: 8+ characters. Check against breached password lists (HaveIBeenPwned API).
- Do not limit maximum password length (within reason, 128 chars). Do not restrict special characters.
- Salt is built into bcrypt/argon2 -- you do not need to manage it separately.

## Token Management
- **Access tokens**: 15 minutes, stored in memory (SPA) or httpOnly cookie (SSR).
- **Refresh tokens**: 7-30 days, stored in httpOnly secure cookie or secure storage. Never in localStorage.
- Rotation: every time a refresh token is used, issue a new one and invalidate the old one.
- Token revocation: maintain a deny-list in Redis for logged-out tokens (check on each request), or use short access tokens and revoke refresh tokens.
- For APIs: use opaque tokens that reference server-side sessions when you need instant revocation.

## Session Security
- `httpOnly`: prevents JavaScript access (blocks XSS token theft).
- `Secure`: only sent over HTTPS.
- `SameSite=Lax`: prevents CSRF for most cases. Use `Strict` for sensitive actions.
- Set `Path=/` and appropriate `Domain`.
- CSRF protection: for `SameSite=None` or older browsers, use synchronizer token pattern or double-submit cookie.
- Regenerate session ID after login to prevent session fixation attacks.

## Multi-Factor Authentication
- **TOTP** (authenticator apps): generate shared secret, user scans QR code. Verify 6-digit code with time window. Use `otpauth://` URI format.
- **WebAuthn / Passkeys**: hardware-backed, phishing-resistant. Best security. Supported by all modern browsers.
- **SMS**: least secure (SIM swapping, SS7 attacks). Use only as fallback, never as primary MFA.
- Store recovery codes (hashed) for account recovery when MFA device is lost. Generate 8-10 single-use codes.
- Allow users to register multiple MFA methods for redundancy.

## Authorization (Beyond Authentication)
- Check authorization on every request, not just at login. Authentication (who are you) is not authorization (what can you do).
- RBAC (Role-Based): assign roles (admin, editor, viewer), check role on each endpoint.
- ABAC (Attribute-Based): decisions based on user attributes, resource attributes, and context (time, IP).
- Always enforce authorization server-side. Client-side checks are for UX only, never security.
- For APIs: validate that the authenticated user owns or has access to the specific resource being requested.

## Common Mistakes
- Storing passwords in plain text or with reversible encryption.
- Long-lived JWTs (hours/days) with no revocation mechanism -- a leaked token grants access until expiry.
- Not checking authorization on every request -- relying on "the UI hides the button" is not security.
- Putting secrets (API keys, DB passwords) in JWT claims -- JWTs are readable by anyone.
- Not using HTTPS: tokens sent over HTTP can be intercepted trivially.
- Rolling your own crypto: use established libraries (bcrypt, jose, passport) instead of custom implementations.
- Storing tokens in localStorage: vulnerable to XSS. Use httpOnly cookies or in-memory storage.
- Not rate-limiting login attempts: enables brute-force attacks. Use exponential backoff or account lockout.
