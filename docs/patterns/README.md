# Code Patterns

This is where battle-tested patterns accumulate over time. Each pattern has been used in real projects and solves a real problem. Add new patterns as you discover them.

Format for each pattern: Name, When to Use, The Pattern, Example, Gotchas.

---

## Error Handling with Context

### When to Use
Any time you catch an error and need to either recover, log, or re-throw. Especially important at service boundaries (API handlers, background jobs, external API calls).

### The Pattern
Catch errors at the layer where you have enough context to do something useful. Add context when re-throwing. Never swallow errors silently.

Three levels:
1. **Recover:** You know how to handle this. Do so and continue.
2. **Enrich and re-throw:** You cannot handle it, but you can add context for whoever can.
3. **Log and fail:** This is the top level. Log everything and return an error response.

### Example

```python
# BAD: swallowing the error
def get_user(user_id):
    try:
        return db.query(User, user_id)
    except Exception:
        return None  # Caller has no idea what happened

# BAD: catching too broadly, losing context
def get_user(user_id):
    try:
        return db.query(User, user_id)
    except Exception as e:
        raise Exception("Failed to get user")  # Original error is gone

# GOOD: adding context, preserving the original error
def get_user(user_id):
    try:
        return db.query(User, user_id)
    except DatabaseError as e:
        raise UserServiceError(f"Failed to fetch user {user_id}") from e
```

```javascript
// GOOD: context at the API boundary
app.get('/users/:id', async (req, res) => {
  try {
    const user = await userService.getById(req.params.id);
    if (!user) return res.status(404).json({ error: 'User not found' });
    return res.json(user);
  } catch (err) {
    logger.error('Failed to fetch user', { userId: req.params.id, error: err });
    return res.status(500).json({ error: 'Internal server error' });
  }
});
```

### Gotchas
- Do not catch exceptions you cannot handle just to log and re-throw at every layer. One catch at the boundary is usually enough.
- In async code, unhandled promise rejections can crash the process. Always have a top-level catch.
- Be careful with error types in typed languages -- catch specific exceptions, not the base `Exception` class.

---

## Configuration Pattern

### When to Use
Any application that has settings that vary between environments (local, staging, production) or that you might want to change without redeploying.

### The Pattern
Environment variables flow into a single configuration object at startup. The rest of the application reads from the config object, never directly from `process.env` or `os.environ`. This gives you one place to validate, set defaults, and document all configuration.

### Example

```python
# config.py
import os
from dataclasses import dataclass

@dataclass
class Config:
    database_url: str
    redis_url: str
    log_level: str
    port: int
    debug: bool

    @classmethod
    def from_env(cls) -> "Config":
        return cls(
            database_url=os.environ["DATABASE_URL"],  # required, will fail if missing
            redis_url=os.environ.get("REDIS_URL", "redis://localhost:6379"),
            log_level=os.environ.get("LOG_LEVEL", "info"),
            port=int(os.environ.get("PORT", "3000")),
            debug=os.environ.get("DEBUG", "false").lower() == "true",
        )

# Usage: config = Config.from_env() at startup, then pass config around
```

```javascript
// config.js
const config = {
  databaseUrl: requireEnv('DATABASE_URL'),
  redisUrl: process.env.REDIS_URL || 'redis://localhost:6379',
  logLevel: process.env.LOG_LEVEL || 'info',
  port: parseInt(process.env.PORT || '3000', 10),
  debug: process.env.DEBUG === 'true',
};

function requireEnv(name) {
  const value = process.env[name];
  if (!value) throw new Error(`Missing required environment variable: ${name}`);
  return value;
}

module.exports = config;
```

### Gotchas
- Validate config at startup, not on first use. Fail fast if a required variable is missing.
- Do not use environment variables for complex data structures. If you need a list, use comma-separated values and parse them. If you need a nested object, use a config file.
- Keep the config object immutable after creation. Mutating config at runtime leads to hard-to-trace bugs.

---

## Repository / Service Layer Pattern

### When to Use
Any application with business logic that touches a database or external services. Especially valuable when you want to test business logic without a running database.

### The Pattern
Three layers, each with a single responsibility:

1. **Handler/Controller:** Parses HTTP input, calls the service, formats the HTTP response. Knows about HTTP, knows nothing about business rules.
2. **Service:** Contains business logic. Orchestrates calls to repositories and external APIs. Knows about rules, knows nothing about HTTP.
3. **Repository:** Talks to the database. Knows about SQL/ORM, knows nothing about business rules.

Data flows: Handler -> Service -> Repository -> Database.

### Example

```python
# repository
class UserRepository:
    def __init__(self, db):
        self.db = db

    def find_by_id(self, user_id: int) -> User | None:
        return self.db.query(User).filter(User.id == user_id).first()

    def find_by_email(self, email: str) -> User | None:
        return self.db.query(User).filter(User.email == email).first()

    def save(self, user: User) -> User:
        self.db.add(user)
        self.db.commit()
        return user

# service
class UserService:
    def __init__(self, user_repo: UserRepository, email_service: EmailService):
        self.user_repo = user_repo
        self.email_service = email_service

    def register(self, email: str, name: str) -> User:
        existing = self.user_repo.find_by_email(email)
        if existing:
            raise ValueError("Email already registered")
        user = User(email=email, name=name)
        saved = self.user_repo.save(user)
        self.email_service.send_welcome(saved.email)
        return saved

# handler
@app.post("/users")
def create_user(request: CreateUserRequest):
    user = user_service.register(request.email, request.name)
    return {"id": user.id, "email": user.email}
```

### Gotchas
- Do not skip the service layer for "simple" CRUD and put queries directly in the handler. It starts simple and then business rules creep into the handler and it becomes untestable.
- The service should not import anything HTTP-related (no Request objects, no response formatting).
- Repositories return domain objects, not raw database rows or ORM-specific objects when possible.
