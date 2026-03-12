# Planning Room

Purpose: Research, requirements gathering, architecture decisions, and technical design. This is where you think before you build.

## Workflow

1. **Understand the problem.** Read any existing context, user requirements, or issue descriptions. Ask clarifying questions before assuming.
2. **Research approaches.** Look at trade-offs between options. Consider what already exists in the codebase.
3. **Define requirements.** Write down what "done" looks like. Be specific about functional requirements and constraints.
4. **Design architecture.** Map out components, data flow, interfaces. Decide on patterns.
5. **Document decisions.** Write it down in a spec. Include what you chose and why you rejected alternatives.

## Planning Sub-Task Routing

| Planning Task | Skills to Load | Key Questions to Answer |
|--------------|----------------|----------------------|
| Plan an API | skills/backend/context.md | What resources? What operations? Auth model? Error format? |
| Plan a UI/feature | skills/frontend/context.md | What screens? What state? What interactions? Responsive needs? |
| Plan a database | skills/database/context.md | What entities? Relationships? Query patterns? Migration path? |
| Plan AI/LLM integration | skills/ai-automation/context.md | What model? What prompts? Fallback behavior? Cost budget? |
| Plan infrastructure | skills/devops/context.md | What environment? Scaling needs? Secrets? Monitoring? |
| Plan a full-stack feature | All relevant skills | Start with data model, then API, then UI. Top-down or bottom-up? |
| Pure research / exploration | None initially | What are we optimizing for? What constraints exist? |

## What Belongs in a Spec

A good spec answers these questions:

- **What** are we building? (One paragraph, plain language.)
- **Why** are we building it? (The problem it solves.)
- **For whom?** (Who uses it, what they expect.)
- **How** does it work? (Architecture, data flow, key interfaces.)
- **What are the boundaries?** (What it does NOT do. Explicit scope.)
- **What are the risks?** (What could go wrong, what we are unsure about.)
- **How do we know it works?** (Acceptance criteria, test scenarios.)

## Output

All planning outputs go to `output/specs/` using the naming convention:

```
output/specs/{YYYY-MM-DD}-{short-descriptor}.md
```

Examples:
- `output/specs/2026-03-12-user-auth-architecture.md`
- `output/specs/2026-03-12-payment-api-design.md`
- `output/specs/2026-03-12-migration-plan-v2.md`

## What to Skip

- Do not load frontend or backend skill files during pure research or early brainstorming. Load them when you start designing concrete interfaces.
- Do not write code in this room. If you find yourself writing implementation code, move to the building room.
- Do not over-specify. A spec that is 80% right and 100% clear beats one that is 100% detailed and unreadable.

## Decision Record Format

When making architecture decisions, use this lightweight format:

```
### Decision: {Title}
**Context:** What situation are we in?
**Options considered:**
1. Option A -- pros, cons
2. Option B -- pros, cons
**Decision:** We chose Option X because...
**Consequences:** What this means going forward.
```

Accumulate these in the spec document. They are the most valuable part of the planning process because they capture the reasoning, not just the conclusion.
