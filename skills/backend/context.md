# Skill: Backend Development

Load this skill when building APIs, server-side logic, authentication, background jobs, or anything that runs on a server. This is framework-agnostic -- the principles apply to Express, FastAPI, Rails, Go net/http, or any other backend framework.

## Core Principles

### API Design (REST)
- Use nouns for resources, not verbs: `/users/123` not `/getUser?id=123`.
- HTTP methods map to operations: GET (read), POST (create), PUT (replace), PATCH (update), DELETE (remove).
- Return appropriate status codes: 200 (ok), 201 (created), 400 (bad request), 401 (not authenticated), 403 (not authorized), 404 (not found), 422 (validation error), 500 (server error).
- Use plural nouns for collections: `/users`, not `/user`.
- Nest related resources: `/users/123/orders`, not `/orders?userId=123` (though query params are fine for filtering).
- Version your API if it is public: `/api/v1/users`.

### Authentication and Authorization
- Authentication = who are you? Authorization = what are you allowed to do? They are separate concerns.
- Never store passwords in plain text. Use bcrypt, scrypt, or argon2.
- Use tokens (JWT or session tokens) for stateless auth. Store secrets server-side.
- Check authorization on every request to a protected resource. Do not rely on the client hiding UI elements.
- Token expiry should be short for access tokens (15 min to 1 hour) and longer for refresh tokens.

### Error Handling
- Return structured error responses with a consistent format:
  ```json
  {
    "error": {
      "code": "VALIDATION_ERROR",
      "message": "Email is required",
      "details": [{"field": "email", "issue": "required"}]
    }
  }
  ```
- Never expose stack traces, internal paths, or database details in production error responses.
- Log errors with full context server-side (request ID, user ID, stack trace).
- Distinguish between client errors (4xx -- the caller did something wrong) and server errors (5xx -- we did something wrong).

### Input Validation
- Validate all input at the boundary (API handler / controller). Do not trust the client.
- Validate types, ranges, formats, and lengths. Reject early.
- Sanitize strings that will be stored or rendered (strip HTML, prevent injection).
- Use a validation library rather than writing regex by hand for common formats (email, URL, phone).

## Common Patterns

### CRUD Operations
- Keep controllers/handlers thin. They parse input, call a service, and format the response.
- Business logic goes in a service layer, not in the route handler.
- Database access goes in a repository or data access layer, not in the service.
- This separation makes testing straightforward: mock the layer below.

### Middleware
- Use middleware for cross-cutting concerns: authentication, logging, rate limiting, CORS.
- Keep middleware focused on one thing. Chain them in the right order.
- Authentication middleware should run before authorization middleware.
- Error-handling middleware should run last to catch everything.

### Service Layer
- Services contain business logic and orchestrate calls to repositories and external APIs.
- Services should not know about HTTP (no request/response objects). They take plain data and return plain data.
- This makes them testable without spinning up a server.

### Database Interactions
- Use parameterized queries or an ORM. Never concatenate user input into SQL strings.
- Wrap multi-step operations in transactions.
- Handle connection pooling (do not open a new connection per request).
- Close/release connections properly. Connection leaks will take down your server.

## Quality Checklist

Before considering backend work complete:

- [ ] All endpoints return correct status codes for success and error cases
- [ ] Input is validated and invalid input returns 400/422 with helpful messages
- [ ] Authentication is enforced on protected endpoints
- [ ] Authorization checks prevent users from accessing others' data
- [ ] Errors return structured responses (not stack traces)
- [ ] Errors are logged server-side with enough context to debug
- [ ] Database queries use parameterized inputs (no SQL injection)
- [ ] Sensitive data is not logged (passwords, tokens, PII)
- [ ] Rate limiting exists on public and authentication endpoints
- [ ] API responses are consistent in structure across endpoints
