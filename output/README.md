# Output

This is where finished artifacts from all rooms land. Every file produced by a room's workflow ends up here, organized by category.

## Subfolder Structure

```
output/
  specs/      -- Planning room outputs: requirements, architecture docs, design specs, decision records
  builds/     -- Building room outputs: standalone code artifacts, implementation notes
  reviews/    -- Review room outputs: code review reports, security audits, test results, bug analyses
  releases/   -- Shipping room outputs: release notes, deploy plans, runbooks, CI/CD configs
```

## Naming Convention

All output files follow this pattern:

```
{YYYY-MM-DD}-{short-descriptor}.{ext}
```

Use lowercase, hyphens between words, and keep the descriptor short but specific enough to find later.

Examples:
- `specs/2026-03-12-user-auth-architecture.md`
- `builds/2026-03-12-auth-middleware.py`
- `reviews/2026-03-12-payment-security-audit.md`
- `releases/2026-03-12-v2.1.0-release-notes.md`

## Notes

- Code that belongs in the project's source tree should go there, not here. This folder is for standalone artifacts and documentation.
- Old outputs are kept for reference. Do not delete them unless they are superseded by a newer version (in which case, note the replacement in the newer file).
