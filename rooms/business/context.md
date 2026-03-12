# Business Room

Purpose: Client proposals, project scoping, invoicing, business planning, marketing strategy, competitive analysis, and client communication. This is where technical capability meets business value.

## Business Sub-Task Routing

| Business Task | Skills to Load | Workflow |
|--------------|----------------|---------|
| Write a proposal | skills/business/, skills/content-writing/ | Understand the client's problem, define your solution, scope the work, price it, write it up. |
| Scope a project | skills/business/ | Break the project into phases, estimate effort per phase, identify risks and unknowns, define deliverables. |
| Competitive analysis | skills/business/, skills/web-search/ | Identify competitors, analyze features/pricing/positioning, find gaps, summarize findings. |
| Marketing plan | skills/business/, skills/web-search/ | Define audience, choose channels, plan content calendar, set measurable goals. |
| Client communication | skills/business/ | Be specific, be professional, lead with what matters to the client (results, timelines, costs). |
| Business planning | skills/business/ | Define the opportunity, market size, revenue model, costs, timeline to profitability. |
| Pricing strategy | skills/business/, skills/web-search/ | Research market rates, calculate your costs, define value-based pricing tiers. |

## Proposal Template

```
# Proposal: {Project Name}
**Prepared for:** {Client Name}
**Date:** YYYY-MM-DD

## Understanding Your Problem
{Restate the client's problem in your own words. Show that you listened.}

## Proposed Solution
{What you will build/do. Focus on outcomes, not technology choices.}

## Scope of Work
### Phase 1: {Name} ({estimated duration})
- Deliverable 1
- Deliverable 2

### Phase 2: {Name} ({estimated duration})
- Deliverable 3
- Deliverable 4

## What is NOT Included
{Explicit exclusions. This prevents scope creep and mismatched expectations.}

## Timeline
{Start date, milestones, end date. Be realistic -- pad by 20% minimum.}

## Investment
{Pricing. Fixed price, hourly, or retainer. Include payment terms.}

## Next Steps
{What happens if they say yes.}
```

## Scope of Work Template

```
# Scope of Work: {Project Name}

## Deliverables
| # | Deliverable | Description | Acceptance Criteria | Estimated Effort |
|---|------------|-------------|--------------------|--------------------|
| 1 | {Name} | {What it is} | {How we know it is done} | {Hours or days} |

## Assumptions
- {List what you are assuming to be true}

## Risks and Unknowns
| Risk | Impact | Mitigation |
|------|--------|-----------|
| {Risk} | {What happens} | {How to prevent or handle it} |

## Out of Scope
- {Things you are explicitly not doing}
```

## Competitive Analysis Template

```
# Competitive Analysis: {Market/Product}
**Date:** YYYY-MM-DD

## Competitors Analyzed
| Competitor | URL | Category | Pricing |
|-----------|-----|----------|---------|
| {Name} | {URL} | Direct / Indirect | {Price range} |

## Feature Comparison
| Feature | Us | Competitor A | Competitor B |
|---------|-----|-------------|-------------|
| {Feature} | Y/N/Partial | Y/N/Partial | Y/N/Partial |

## Positioning Map
{Where each competitor sits on key axes: price vs. quality, simplicity vs. power, etc.}

## Gaps and Opportunities
- {What competitors are missing that you could provide}

## Recommendation
{What to do with these findings}
```

## Pricing Guidelines

- **Hourly:** Good for uncertain scope. Track time diligently. Set a cap if the client wants predictability.
- **Fixed price:** Good for well-defined scope. Price in the risk of unknowns (add 20-30% buffer).
- **Value-based:** Price based on the value delivered to the client, not your time. Best for high-impact projects.
- **Retainer:** Monthly fee for ongoing availability. Define included hours and overage rate.

Always separate "what it costs you" from "what it is worth to them." Price on the latter.

## Output

Business documents go to `output/business/`:

```
output/business/{YYYY-MM-DD}-{type}-{descriptor}.md
```

Examples:
- `output/business/2026-03-12-proposal-acme-dashboard.md`
- `output/business/2026-03-12-scope-mobile-app-v2.md`
- `output/business/2026-03-12-competitive-analysis-scheduling-tools.md`
- `output/business/2026-03-12-marketing-plan-q2.md`

## Key Principles

- **Lead with the client's problem, not your solution.** They care about their pain, not your tech stack.
- **Be specific about scope boundaries.** Vague scope is the number one source of project conflict.
- **Under-promise, over-deliver.** Padding timelines is not dishonest -- it is professional.
- **Put it in writing.** Verbal agreements are worth the paper they are printed on.
