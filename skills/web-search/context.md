# Web Search Skill

## When to Search vs Use Existing Knowledge

Search when you need:
- Current versions, release dates, or changelogs
- Specific API signatures or config options you're unsure about
- Pricing, availability, or comparison data that changes
- Troubleshooting obscure error messages
- Anything time-sensitive (best practices evolve)

Don't search when:
- You know the concept well and it hasn't changed recently
- The question is about fundamental CS/math/logic
- You're writing original content (search for facts, not opinions)

## Query Patterns

**Be specific.** Bad: "react state management". Good: "zustand vs jotai comparison 2025 bundle size performance".

Useful operators:
- `site:docs.python.org asyncio gather` - search within a specific site
- `"exact phrase"` - find exact matches
- `intitle:benchmark` - term must be in the page title
- `-pinterest` - exclude noise sites
- `after:2024-01-01` - recent results only (Google)

**Multi-step research flow:**
1. Broad query to map the landscape (identify key players, terms, docs)
2. Narrow queries using discovered terminology
3. Deep dive into 2-3 best sources
4. Cross-reference claims across sources
5. Synthesize into actionable summary

## Evaluating Sources

**Tier 1 (trust):** Official documentation, RFCs, peer-reviewed papers, official blog posts from the maintainers.

**Tier 2 (mostly trust):** Well-known tech blogs (web.dev, Smashing Magazine), reputable developers with track records, conference talks from core contributors.

**Tier 3 (verify):** Stack Overflow answers (check votes AND date), Medium/Dev.to posts (quality varies wildly), tutorial sites.

**Tier 4 (skeptical):** AI-generated content farms, outdated docs, forum posts without context.

**Red flags:** No date on the article. Uses deprecated APIs. Copy-pasted from another source. "Works on my machine" without explaining why.

## Checking Currency

- Look at publish date AND last updated date
- Check the version numbers mentioned against current releases
- For frameworks: docs from 2+ major versions ago are often actively harmful
- For security: anything older than 12 months needs verification

## Citing and Referencing

When presenting research findings:
- Link to the primary source, not a secondary summary
- Note the date of the source
- Distinguish between "the docs say" vs "a blog post claims"
- If multiple sources disagree, present the disagreement rather than picking one

## Research Deliverable Format

```
## Summary
[1-2 sentence answer]

## Key Findings
- Finding 1 (source: [link], [date])
- Finding 2 (source: [link], [date])

## Recommendation
[What to do based on findings]

## Caveats
[What might change, what's uncertain]
```
