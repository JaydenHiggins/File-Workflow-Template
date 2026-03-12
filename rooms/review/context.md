# Review Room

Purpose: Testing, debugging, code review, and quality assurance. This is where you verify that what was built actually works and meets requirements.

## Workflow

1. **Read the code.** Understand what it does before judging it. Read the spec if one exists.
2. **Check against requirements.** Does it do what it is supposed to do? Are there edge cases missed?
3. **Test.** Run it. Break it. Feed it garbage inputs. Check boundaries.
4. **Debug.** When something is wrong, isolate the cause before changing code. Reproduce first, then fix.
5. **Document findings.** Write down what you found, whether it passes or fails. Future you will thank present you.

## Review Sub-Task Routing

| Review Task | Skills to Load | Focus On |
|-------------|----------------|----------|
| General code review | Relevant skill for the code's domain | Readability, correctness, maintainability |
| Security review | skills/backend/context.md | Input validation, auth, injection, secrets exposure |
| Performance review | Relevant skill for the code's domain | N+1 queries, unnecessary renders, memory leaks, O(n) analysis |
| Frontend review | skills/frontend/context.md | Accessibility, responsiveness, state management, error states |
| API review | skills/backend/context.md | REST conventions, error responses, validation, auth |
| Database review | skills/database/context.md | Query efficiency, indexes, migration safety, data integrity |
| Infrastructure review | skills/devops/context.md | Security, scalability, secrets handling, failure modes |
| Bug investigation | Relevant skill for the code's domain | Reproduction steps, root cause, regression risk |

## Review Checklists

### General Code Review

- [ ] Code does what the spec/ticket says it should do
- [ ] No obvious bugs (off-by-one, null references, race conditions)
- [ ] Error cases are handled, not swallowed
- [ ] No hardcoded secrets, URLs, or credentials
- [ ] No unnecessary complexity (simpler approach possible?)
- [ ] Functions are focused (one job, clear name)
- [ ] Edge cases considered (empty input, huge input, concurrent access)
- [ ] Existing tests still pass
- [ ] New code has tests for non-trivial logic

### Security Review

- [ ] All user input is validated and sanitized
- [ ] Authentication is checked on protected routes
- [ ] Authorization is checked (user can only access their own data)
- [ ] No SQL injection vectors (parameterized queries used)
- [ ] No XSS vectors (output is escaped)
- [ ] Secrets are not logged or exposed in error messages
- [ ] CORS is configured correctly
- [ ] Rate limiting exists on public endpoints
- [ ] File uploads are validated (type, size, name)
- [ ] Dependencies have no known critical vulnerabilities

### Performance Review

- [ ] No N+1 query patterns (check any loop that makes DB calls)
- [ ] Large datasets are paginated, not loaded entirely into memory
- [ ] Expensive computations are cached where appropriate
- [ ] Database queries use indexes for filtered/sorted columns
- [ ] No unnecessary re-renders or re-computations on the frontend
- [ ] Assets are appropriately sized (images, bundles)
- [ ] Network requests are minimized (batching, deduplication)

### Pre-Merge Checklist

- [ ] All tests pass
- [ ] No lint errors
- [ ] Reviewed by at least one other person (or reviewed carefully yourself)
- [ ] Spec/requirements are met
- [ ] No debug/console.log statements left in
- [ ] Changelog or documentation updated if needed

## Debugging Approach

When something is broken, resist the urge to start changing code immediately. Follow this process:

1. **Reproduce.** Can you make it fail consistently? What are the exact steps?
2. **Isolate.** Is it the frontend, backend, database, or infrastructure? Narrow down.
3. **Read the error.** Actually read it. The stack trace usually points at the problem.
4. **Form a hypothesis.** "I think X is happening because Y." Then verify.
5. **Fix and verify.** Make the smallest change that fixes the issue. Confirm the fix. Check for regressions.
6. **Write a test.** If the bug was non-trivial, add a test so it cannot come back.

## Output

Review findings go to `output/reviews/`:

```
output/reviews/{YYYY-MM-DD}-{short-descriptor}.md
```

Examples:
- `output/reviews/2026-03-12-auth-security-review.md`
- `output/reviews/2026-03-12-payment-bug-investigation.md`
- `output/reviews/2026-03-12-api-performance-audit.md`

Bug fixes go to `output/builds/` (or directly into the source tree), since the fix itself is a build artifact.

## Review Report Format

```
# Review: {Title}
**Date:** YYYY-MM-DD
**Scope:** What was reviewed
**Verdict:** Pass / Pass with notes / Fail

## Summary
One paragraph on overall assessment.

## Findings
### [Critical/Major/Minor] Finding title
**Location:** file path and line range
**Issue:** What is wrong
**Recommendation:** How to fix it

## Checklist Results
(paste applicable checklist with marks)
```
