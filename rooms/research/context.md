# Research Room

Purpose: Deep technical research, technology comparison, feasibility analysis, bug investigation, and learning new topics. This is where you gather evidence before making decisions.

## Workflow

1. **Define the question.** Write it down explicitly. "Should we use X?" is too vague. "Is X suitable for Y given constraints A, B, C?" is actionable.
2. **Search broadly.** Cast a wide net. Official docs, blog posts, GitHub issues, benchmarks, case studies. Load skills/web-search/ for external sources.
3. **Deep dive on promising leads.** When something looks relevant, go deep. Read the source code, run the benchmarks yourself, check the issue tracker for known problems.
4. **Compare and contrast.** Put options side by side with the same criteria. Do not evaluate one option in detail and handwave the others.
5. **Synthesize findings.** Distill everything into a clear recommendation with supporting evidence.
6. **Document.** Write it up so someone else (or future you) can understand the reasoning without redoing the research.

## Research Sub-Task Routing

| Research Type | Skills to Load | Approach |
|--------------|----------------|---------|
| Technology comparison | skills/web-search/, relevant tech skill | Define evaluation criteria first. Score each option against the same criteria. Include hands-on testing. |
| Feasibility study | skills/web-search/, relevant tech skill | Define success criteria. Build a minimal proof-of-concept (use prototyping room if needed). Identify blockers. |
| Bug investigation | Relevant tech skill | Reproduce first. Read error messages carefully. Check issue trackers. Bisect if needed. |
| Learning a new tool/framework | skills/web-search/, relevant tech skill | Start with official docs. Build the "hello world." Then build something real. Note gotchas. |
| Market research | skills/web-search/, skills/business/ | Identify the market. Size it. Find competitors. Analyze pricing. Look for underserved segments. |
| Performance analysis | Relevant tech skill | Define what you are measuring. Establish a baseline. Test one variable at a time. Use real-world data. |
| Security research | skills/web-search/, skills/backend/ | Check CVE databases, OWASP guidelines, dependency audit tools. Test with real attack vectors. |

## Research Quality Standards

- **Cite your sources.** Link to docs, posts, repos, benchmarks. "I read somewhere that..." is not research.
- **Be specific with numbers.** "It is faster" means nothing. "Handles 12k req/s vs 8k req/s on the same hardware" is useful.
- **Date your findings.** Technology changes fast. A benchmark from 2022 may not apply in 2026.
- **Test claims yourself.** Blog posts lie. Docs are optimistic. Benchmarks are cherry-picked. Verify anything critical with your own tests.
- **Acknowledge limitations.** State what you did not test, what you are uncertain about, and what conditions might change the conclusion.

## Research Output Template

```
# Research: {Question}
**Date:** YYYY-MM-DD
**Status:** Complete / In Progress / Abandoned

## Question
{The specific question you set out to answer.}

## Methodology
{How you researched this. What sources, what tests, what criteria.}

## Findings

### {Finding 1 Title}
{Detail with evidence and sources.}

### {Finding 2 Title}
{Detail with evidence and sources.}

## Comparison Matrix
| Criteria | Option A | Option B | Option C |
|----------|----------|----------|----------|
| {Criterion 1} | {Value} | {Value} | {Value} |
| {Criterion 2} | {Value} | {Value} | {Value} |
| {Criterion 3} | {Value} | {Value} | {Value} |

## Recommendation
{What to do, and why. Be decisive -- "it depends" without specifics is not a recommendation.}

## Open Questions
{What you still do not know. What would change the recommendation.}

## Sources
- {Link 1}: {What it contributed}
- {Link 2}: {What it contributed}
```

## Output

Research documents go to `output/research/`:

```
output/research/{YYYY-MM-DD}-{short-descriptor}.md
```

Examples:
- `output/research/2026-03-12-sqlite-vs-postgres-comparison.md`
- `output/research/2026-03-12-websocket-library-evaluation.md`
- `output/research/2026-03-12-memory-leak-investigation.md`
- `output/research/2026-03-12-llm-pricing-analysis.md`

## Common Mistakes

- Starting to build before finishing research. If you catch yourself writing implementation code, stop and go to the building room.
- Researching indefinitely. Set a time limit. Diminishing returns hit fast. Two hours of focused research beats two days of unfocused browsing.
- Confirmation bias. Actively look for reasons your preferred option is wrong. Read the GitHub issues, not just the README.
- Ignoring operational concerns. A tool that is perfect in benchmarks but has no community, no docs, and one maintainer is a liability.
