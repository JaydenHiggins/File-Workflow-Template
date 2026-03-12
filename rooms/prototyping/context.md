# Prototyping Room

Purpose: Quick proof-of-concept builds, MVPs, spike explorations, and throwaway experiments. You are here to answer a question fast, not to build production software.

## Workflow

1. **Define the hypothesis.** Write one sentence: "We believe that {X} will work because {Y}." If you cannot state the hypothesis, you are not ready to prototype.
2. **Pick the simplest stack.** Use whatever gets you to an answer fastest. Single file scripts, codepens, notebooks -- all fair game. Do not set up build tools, linters, or CI.
3. **Time-box it.** Set a hard limit before you start. Suggested defaults:
   - Quick spike: 30 minutes
   - Small prototype: 2 hours
   - Full MVP: 4 hours
   - If you hit the limit and it is not working, stop. That is itself an answer.
4. **Build the minimum thing.** Only build what proves or disproves the hypothesis. Skip error handling, skip edge cases, skip styling, skip tests. Hardcode values. Copy-paste freely.
5. **Evaluate.** Does it work? Did we learn what we needed? Write down the verdict.
6. **Keep or kill.** Either promote the idea to the planning room for a real implementation, or kill it and document why.

## Prototype Sub-Task Routing

| Prototype Type | Skills to Load | Suggested Approach |
|---------------|----------------|-------------------|
| UI prototype | skills/frontend/context.md | Single HTML file with inline CSS/JS. Or a framework playground (CodeSandbox-style). |
| API prototype | skills/backend/context.md | Single file server. FastAPI, Express, or Flask with no project structure. |
| AI/LLM prototype | skills/ai-automation/context.md | Script that calls the API directly. Hardcode the prompt. Log raw responses. |
| Data pipeline prototype | skills/database/context.md | Jupyter notebook or single Python script. Pandas, not ORMs. |
| Integration prototype | Relevant integration skill | Minimal script that hits the third-party API and prints the response. |
| Algorithm prototype | None | Pure logic in a script. Print statements for debugging. No framework needed. |

## Rules of Engagement

- **Speed over quality.** This is the one room where ugly code is not just acceptable, it is expected. If you are refactoring a prototype, you have lost the plot.
- **No project structure.** One file is ideal. Two files is fine. A `src/` directory means you are over-engineering.
- **Hardcode everything.** Config files, environment variables, and abstractions are for production. Prototypes use string literals.
- **Steal shamelessly.** Copy from Stack Overflow, docs, examples, previous projects. Attribution is not required in throwaway code.
- **Delete without guilt.** Prototypes are disposable by definition. If the idea works, you will rebuild it properly in the building room.

## What a Prototype is NOT

- It is not production code. Do not deploy it.
- It is not a spec. It informs the spec.
- It is not a commitment. Building a prototype does not mean you are building the feature.
- It is not a shortcut to skip planning. If the prototype succeeds, go to the planning room before building the real thing.

## Output

Prototype artifacts go to `output/prototypes/`:

```
output/prototypes/{YYYY-MM-DD}-{short-descriptor}/
```

Each prototype folder should contain:
- The prototype code (however messy)
- A `VERDICT.md` with: hypothesis, what was built, result, recommendation (keep/kill/pivot)

## Verdict Template

```
# Prototype: {Title}
**Date:** YYYY-MM-DD
**Time spent:** X hours
**Hypothesis:** We believed that {X} would work because {Y}.

## What was built
One paragraph describing what the prototype does.

## Result
Did it work? What did we learn?

## Verdict: Keep / Kill / Pivot
Next step: {go to planning room / try different approach / abandon}
```
