# Building Room

Purpose: Code implementation. This is where plans become working software.

## Workflow

1. **Read the spec.** Check `output/specs/` for any relevant planning documents before writing code. If there is no spec and the task is non-trivial, go to the planning room first.
2. **Set up structure.** Create files, folders, and scaffolding. Follow existing project conventions. If this is a new project, establish conventions now and document them.
3. **Implement incrementally.** Work in small, testable steps. Get something working, then refine. Do not write 500 lines before running anything.
4. **Verify as you go.** Run the code. Check for errors. Test edge cases. Do not leave verification for the review room if you can catch issues now.

## Implementation Sub-Task Routing

| Building Task | Skills to Load | Start By |
|--------------|----------------|----------|
| Build UI components | skills/frontend/context.md | Reading the spec, checking existing components |
| Build API endpoints | skills/backend/context.md | Defining routes, request/response shapes |
| Build data layer | skills/database/context.md | Reviewing schema, writing migrations |
| Build AI/LLM feature | skills/ai-automation/context.md | Defining prompts, setting up client |
| Build CLI tool | skills/backend/context.md | Defining commands, argument parsing |
| Refactor code | skills relevant to the code | Understanding current behavior first |
| Integrate systems | All relevant skills | Mapping the interface between systems |

## Conventions

### File Organization

Follow whatever convention the project already uses. If starting fresh, prefer feature-based organization over layer-based:

```
# Prefer this (feature-based):
src/
  auth/
    auth.routes.ts
    auth.service.ts
    auth.model.ts
  users/
    users.routes.ts
    users.service.ts
    users.model.ts

# Over this (layer-based):
src/
  routes/
    auth.ts
    users.ts
  services/
    auth.ts
    users.ts
  models/
    auth.ts
    users.ts
```

Feature-based grouping means you can look at one folder to understand one feature. Layer-based grouping means you have to jump across multiple folders for every change.

### Naming

- **Files:** lowercase with hyphens or dots (`user-service.ts`, `user.service.ts`). Match the project convention.
- **Functions:** describe the action (`getUserById`, `validate_email`, `parse_config`). Verb first.
- **Variables:** describe the content (`user_count`, `activeConnections`, `raw_input`). Noun or adjective+noun.
- **Booleans:** phrase as a question (`is_valid`, `hasPermission`, `should_retry`).
- **Constants:** UPPER_SNAKE_CASE for true constants, regular naming for config values.

### Code Quality During Implementation

- Write the obvious thing first. Optimize later if needed.
- Handle errors at the boundary where you have enough context to do something useful. Do not swallow errors silently.
- Add comments for "why" decisions, not "what" the code does. The code already says what it does.
- If you copy-paste code more than twice, extract it.
- Keep functions short enough to understand in one screen. If you scroll, consider splitting.

## Output

Implementation artifacts go to `output/builds/` or directly into the project source tree, depending on the task.

For standalone artifacts:
```
output/builds/{YYYY-MM-DD}-{short-descriptor}.{ext}
```

For project code, put it where it belongs in the project's source tree and note what was created.

## Key Principle

Always check `output/specs/` for existing plans before starting implementation. Building without a plan is fine for small tasks. Building without a plan for anything that takes more than an hour is how you end up rebuilding.
