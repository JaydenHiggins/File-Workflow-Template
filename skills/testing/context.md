# Testing Skill

## Testing Pyramid

```
        /  E2E  \        Few: critical user journeys only
       /----------\
      / Integration \    Some: real DB, real API boundaries
     /----------------\
    /    Unit Tests     \  Many: fast, isolated, focused
   /--------------------\
```

If your unit tests pass but production breaks, you need more integration tests.
If your E2E tests are slow and flaky, you have too many and need to push logic down to unit tests.

## Unit Test Patterns

**Arrange-Act-Assert (AAA):**
```python
def test_calculate_discount_for_premium_user():
    # Arrange
    user = User(tier="premium")
    order = Order(total=100.00)

    # Act
    discount = calculate_discount(user, order)

    # Assert
    assert discount == 15.00
```

**One assertion per concept** (not per test). Testing that a function returns the right shape and the right values is one concept. Testing creation and deletion are two concepts and need two tests.

**Test names describe behavior:** `test_returns_404_when_user_not_found` not `test_get_user_error`. The test name should read as a specification.

**Test edge cases explicitly:**
- Empty inputs (empty string, empty list, None/null)
- Boundary values (0, 1, max, max+1)
- Invalid inputs (wrong type, negative numbers, special characters)

## Integration Test Patterns

- Test real interactions: database queries, HTTP calls, file I/O
- Use test databases (SQLite in-memory, testcontainers, Docker)
- Seed known data before each test, clean up after
- Test the contract between your code and the external system, not the external system itself
- Slower than unit tests. Run them, but don't duplicate what unit tests already cover.

## E2E Test Patterns

- Test the 5-10 most critical user flows (sign up, purchase, core feature)
- Don't test every edge case at this level. That's what unit tests are for.
- Use stable selectors: `data-testid` attributes, not CSS classes or text content
- Handle flakiness: add sensible waits, retry on known transient failures, don't use `sleep`
- Run in CI on every PR. Keep the suite under 10 minutes.

## Mocking Philosophy

**Mock at the boundary.** If your code calls an external API, mock the HTTP client. If it queries a database, mock the repository layer (or use an in-memory DB).

**Don't mock what you own.** If you mock internal classes, you're testing implementation details. Refactor the code instead if it's hard to test.

**Mocking checklist:**
- Am I mocking because the real thing is slow/expensive/external? Good.
- Am I mocking because the code is tightly coupled? Refactor instead.
- Am I mocking more than 2 things in one test? The unit under test might be doing too much.

## What NOT to Test

- Framework internals (don't test that React renders a div)
- Trivial getters/setters with no logic
- Third-party library behavior (trust it or vendor-test it separately)
- Private methods directly (test them through the public API)
- Configuration files (unless they contain logic)

## Coverage

Aim for meaningful coverage of **business logic**, not vanity metrics.

- 80% coverage with thoughtful tests > 100% coverage with trivial tests
- Uncovered lines should be a conscious decision, not an accident
- Use coverage to find blind spots, not as a quality gate
- Critical paths (payment, auth, data integrity) should be near 100%

## Test Data

- Use factories or builders, not raw object construction everywhere
- Keep test data minimal: only set fields relevant to the test
- Avoid shared mutable test state (each test should set up its own data)
- For time-dependent tests: inject a clock, don't mock `Date.now()` globally
