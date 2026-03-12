# Coding Standards

This is where coding conventions live for the project. These are defaults -- override them if the project already has established conventions. Consistency within a project matters more than following these standards to the letter.

---

## Git Conventions

### Branch Naming

```
{type}/{short-description}

Types:
  feature/   -- new functionality
  fix/       -- bug fix
  refactor/  -- code restructuring without behavior change
  docs/      -- documentation only
  chore/     -- tooling, dependencies, CI, config
  test/      -- adding or updating tests

Examples:
  feature/user-authentication
  fix/login-redirect-loop
  refactor/extract-payment-service
  chore/upgrade-node-20
```

Keep branch names lowercase, use hyphens to separate words, and keep them short enough to read in a git log.

### Commit Messages

Follow the conventional commits format:

```
{type}: {short summary in imperative mood}

{optional body explaining why, not what}

{optional footer with references}
```

The summary line should be under 72 characters, written in imperative mood ("add feature" not "added feature" or "adds feature").

```
# Good
feat: add password reset flow
fix: prevent duplicate form submissions on slow connections
refactor: extract email validation into shared utility
docs: document API authentication requirements
chore: upgrade pytest to 8.x

# Bad
updated stuff
fix bug
WIP
asdf
```

The body explains **why** the change was made, not what changed (the diff shows that). Include ticket/issue references in the footer if applicable.

### Pull Requests

- One logical change per PR. If you fixed a bug and also refactored something unrelated, that is two PRs.
- Write a description that explains what the PR does and why. Reviewers should not have to read every line of code to understand the purpose.
- Keep PRs small enough to review in one sitting (under 400 lines changed is a good target).
- Link to the relevant issue or spec.

---

## Code Organization

### Feature-Based vs Layer-Based

Prefer feature-based organization for applications. Group files by what they do, not what they are.

```
# Feature-based (preferred for applications)
src/
  auth/
    auth.controller.ts
    auth.service.ts
    auth.repository.ts
    auth.test.ts
  orders/
    orders.controller.ts
    orders.service.ts
    orders.repository.ts
    orders.test.ts
  shared/
    database.ts
    logger.ts

# Layer-based (acceptable for libraries or very small projects)
src/
  controllers/
  services/
  repositories/
  tests/
```

Feature-based means you can open one folder and see everything related to one feature. Layer-based means you jump between folders for every change.

### File Placement Rules

- Tests go next to the code they test, not in a separate `tests/` tree. Exception: integration/e2e tests that span features can go in a top-level `tests/` folder.
- Shared utilities go in a `shared/`, `common/`, or `lib/` folder. If something is used by more than two features, it belongs there.
- Configuration files go at the project root.
- Types/interfaces shared across features go in a `types/` or `shared/types/` folder.

---

## Naming Conventions

### Files

| Language | Convention | Example |
|----------|-----------|---------|
| Python | snake_case | `user_service.py` |
| JavaScript/TypeScript | camelCase or kebab-case | `userService.ts` or `user-service.ts` |
| CSS | kebab-case | `user-profile.css` |
| React components | PascalCase | `UserProfile.tsx` |

Match whatever the project already uses. If starting fresh, use the convention for the language.

### Functions and Methods

- Start with a verb: `get`, `create`, `update`, `delete`, `validate`, `parse`, `format`, `calculate`, `check`, `is`, `has`, `should`.
- Be specific: `getUserById` is better than `getUser`. `validateEmail` is better than `validate`.
- Boolean-returning functions start with `is`, `has`, `can`, `should`: `isValid`, `hasPermission`, `canDelete`.

### Variables

- Describe the content, not the type: `userCount` not `num`, `activeUsers` not `list`.
- Use plural for collections: `users`, `orderItems`.
- Use singular for single items: `user`, `currentOrder`.
- Booleans read as questions: `isLoading`, `hasError`, `shouldRetry`.
- Avoid abbreviations unless universally understood: `req`/`res` are fine, `usrSvc` is not.

### Constants

- True constants (values that never change at runtime): `UPPER_SNAKE_CASE`.
- Configuration values loaded from environment: regular naming (`databaseUrl`, not `DATABASE_URL` -- the env var is uppercase, the config property is not).

---

## Comment Philosophy

### When to Comment

- **Why**, not **what.** The code says what it does. Comments explain why it does it that way.
- **Constraints.** "This must run before X" or "This assumes Y is sorted."
- **Workarounds.** "Working around a bug in library Z, see issue #123."
- **Public APIs.** Document parameters, return values, and side effects for functions others will call.

### When Not to Comment

- Do not restate the code: `// increment counter` above `counter++`.
- Do not comment out code and leave it. Delete it. Version control remembers.
- Do not write TODOs without a ticket number or name. `// TODO: fix this` is noise. `// TODO(#342): handle rate limit response` is actionable.

### Documentation Comments

For public APIs and library code, use the language's documentation format:

```python
def calculate_shipping(weight_kg: float, destination: str) -> Decimal:
    """Calculate shipping cost based on package weight and destination.

    Args:
        weight_kg: Package weight in kilograms. Must be positive.
        destination: ISO 3166-1 alpha-2 country code.

    Returns:
        Shipping cost in USD.

    Raises:
        ValueError: If weight is not positive or destination is not a valid country code.
    """
```

```typescript
/**
 * Calculate shipping cost based on package weight and destination.
 *
 * @param weightKg - Package weight in kilograms. Must be positive.
 * @param destination - ISO 3166-1 alpha-2 country code.
 * @returns Shipping cost in USD.
 * @throws {ValueError} If weight is not positive or destination is invalid.
 */
```

For internal code, skip the formal docstring unless the function's purpose is non-obvious from its name and parameters.
