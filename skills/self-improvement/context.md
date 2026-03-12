# Skill: Self-Improvement (Meta-Skill)

This is the most important skill in the workspace. It improves all other skills over time. Load this after completing any significant task, project, or when something went wrong or took longer than expected.

## When to Trigger

- End of a project or major feature
- After solving a hard problem (the solution likely taught something reusable)
- When a skill file led you astray or was missing critical information
- When the routing table sent you to the wrong room
- When you discovered a pattern you keep repeating
- When something took way too long (process problem, not just hard problem)

## What to Look For

Run through these questions after each session:

### Routing
- Did the routing table in CLAUDE.md match the task correctly? If not, **update the routing table**.
- Was the room's context.md workflow useful? If steps were missing or wrong, **update the room context**.
- Did I load skills I did not need? Or miss skills I did need? **Update the routing table**.

### Skills
- Did a skill file give bad or outdated advice? **Fix the specific guidance.**
- Was I missing knowledge that should have been in a skill? **Add it to the relevant skill file, or create a new skill.**
- Did I discover a framework/tool-specific pattern? **Add it as a sub-skill** (e.g., skills/frontend/react.md).
- Did I use an external source (docs, tutorial, Stack Overflow) repeatedly? **Distill the key info into a skill.**

### Patterns and Standards
- Did I solve a problem that I (or someone else) will likely face again? **Add to docs/patterns/.**
- Did naming conventions cause confusion? **Update docs/standards/.**
- Did I establish a project convention worth keeping? **Add to docs/standards/.**

### Workspace Structure
- Does a new room make sense for a type of work not covered? **Create rooms/{name}/context.md.**
- Is an output subfolder missing? **Add it and update CLAUDE.md.**
- Did I need to reference files across rooms? **Consider adding cross-references to room context files.**

## Session Retrospective Template

After a significant task, fill this out (mentally or in a scratch file):

```
### Retrospective: {task description}
**Date:** YYYY-MM-DD

**What went well:**
- (what worked, what was efficient, what skills helped)

**What was slow or frustrating:**
- (where did I get stuck, what was confusing, what was missing)

**What I learned:**
- (new patterns, tools, techniques, gotchas)

**Workspace improvements made:**
- [ ] Updated: {file} -- {what changed}
- [ ] Created: {file} -- {why it was needed}
- [ ] No changes needed this session
```

## Rules for Self-Improvement

1. **Based on real experience only.** Do not optimize for hypothetical scenarios. Every change should trace back to a real task where the current workspace fell short.
2. **Small, specific changes.** Update one section of one file. Do not rewrite an entire skill because one paragraph was wrong.
3. **Do not over-generalize.** One bad experience with a tool does not mean the tool is bad. Wait for a pattern (2-3 occurrences) before making sweeping changes.
4. **Improvements go into workspace files directly.** Not into output/. The goal is to make the next session better, not to produce a document about it.
5. **Delete stale content.** If a skill section is no longer accurate, remove it. Outdated guidance is worse than no guidance.
6. **Compound interest.** Small improvements every session add up. A workspace that is 1% better each week is dramatically better after a year.

## Anti-Patterns

- Updating skills based on a single edge case (wait for a pattern of 2-3 occurrences)
- Adding speculative content that has not been validated by real usage
- Making the workspace more complex without making it more useful
- Optimizing for completeness over utility (a shorter, accurate skill beats a longer, comprehensive one)
- Changing things just because you can (if it works, leave it alone)

## Quality Checklist for Changes

Before committing a workspace improvement:

- [ ] The change is based on a real experience, not a guess
- [ ] The change is in the right file (skill, room, pattern, standard, or router)
- [ ] The change is specific enough to be actionable
- [ ] The change does not contradict other parts of the workspace
- [ ] The change would actually help next time (not just documenting what happened)

## Success Metric

The workspace is improving if: tasks that were hard become easier, mistakes that happened once do not repeat, and new tasks can leverage documented patterns instead of starting from scratch.
