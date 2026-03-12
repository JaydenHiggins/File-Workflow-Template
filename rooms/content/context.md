# Content Room

Purpose: Writing blog posts, technical articles, documentation, social media posts, newsletters, video scripts, and any other written content.

## Workflow

1. **Choose the format.** What are you writing? A blog post, a tweet thread, a tutorial, a newsletter? The format determines the structure, length, and tone.
2. **Research the topic.** Gather facts, examples, data, and references. Do not write from vibes alone. Load skills/web-search/ if you need external information.
3. **Find the angle.** Every piece of content needs a hook -- the reason someone should care. "Here is how X works" is weak. "X is broken and here is how to fix it" is strong.
4. **Write the draft.** Get the full draft down without self-editing. Momentum matters more than perfection on the first pass.
5. **Self-edit.** Cut ruthlessly. Tighten sentences. Remove filler words (very, really, just, basically, actually). Check structure and flow.
6. **Final polish.** Proofread. Check links. Verify code samples run. Format for the target platform.

## Content Sub-Task Routing

| Content Type | Skills to Load | Key Considerations |
|-------------|----------------|-------------------|
| Blog post / article | skills/content-writing/ | 800-2000 words. Needs a hook in the first paragraph. Subheadings every 200-300 words. |
| Technical tutorial | skills/content-writing/, relevant tech skill | Step-by-step structure. Every code block must be runnable. Show the output. |
| Social media thread | skills/content-writing/ | Lead with the strongest point. One idea per post. End with a takeaway or CTA. |
| Video script | skills/content-writing/ | Write for speaking, not reading. Short sentences. Visual cues in brackets. |
| Newsletter | skills/content-writing/ | Personal tone. Curated links with commentary. One main theme per issue. |
| Technical docs | skills/content-writing/, relevant tech skill | Task-oriented. Assume the reader wants to DO something, not learn theory. |
| Case study | skills/content-writing/, skills/web-search/ | Problem, approach, result. Use specific numbers. Quote the customer. |

## Voice and Tone

<!-- Customize this section for your brand or personal voice -->
- **Default tone:** Clear, direct, conversational. Write like you are explaining something to a smart colleague.
- **Avoid:** Jargon without explanation, passive voice, corporate speak, clickbait promises you do not deliver on.
- **Adjust per format:** Social media can be punchier. Docs should be neutral. Blog posts can have personality.

## Content Quality Checklist

Before publishing any content, verify:

- [ ] **Hook:** First paragraph gives the reader a reason to keep reading
- [ ] **Clarity:** A non-expert could follow the main argument
- [ ] **Accuracy:** All facts, numbers, and code samples are correct and verified
- [ ] **Structure:** Logical flow from introduction to conclusion, with clear sections
- [ ] **Scannability:** Subheadings, bullet points, and short paragraphs for skimming
- [ ] **Specificity:** Concrete examples instead of vague claims ("reduced load time by 40%" not "made it faster")
- [ ] **Call to action:** Reader knows what to do next (try it, sign up, reply, share)
- [ ] **Length:** Appropriate for the format -- not padded, not missing key points
- [ ] **Links:** All references and links are working and relevant
- [ ] **Proofread:** No typos, no broken formatting, no orphaned placeholders

## Output

Content files go to `output/content/` with this naming convention:

```
output/content/{YYYY-MM-DD}-{type}-{descriptor}.md
```

Examples:
- `output/content/2026-03-12-blog-elo-rating-systems-explained.md`
- `output/content/2026-03-12-tutorial-fastapi-websockets.md`
- `output/content/2026-03-12-thread-why-sqlite-is-enough.md`
- `output/content/2026-03-12-newsletter-march-week-2.md`
- `output/content/2026-03-12-script-elo-system-demo-video.md`

## Writing Principles

- **Lead with the insight, not the setup.** Do not spend three paragraphs on context before getting to the point.
- **One idea per piece.** If you have two ideas, write two pieces.
- **Show, do not tell.** Code samples, screenshots, examples, and data beat abstract explanations.
- **Delete your darlings.** If a sentence does not advance the argument, remove it regardless of how clever it sounds.
- **Write the headline last.** You will not know the real hook until the piece is finished.
