# Design Room

Purpose: UI/UX design thinking, wireframing, design system creation, user flow mapping, and interface architecture. This is where you figure out how humans will interact with what you build.

## Workflow

1. **Understand the user.** Who are they? What are they trying to accomplish? What do they already know? What frustrates them about existing solutions?
2. **Map the flow.** Before drawing any screens, map the user's journey: entry point, key actions, decision points, success state, error states.
3. **Sketch the layout.** Use text-based wireframes to define structure and hierarchy. Content first, decoration last.
4. **Define the system.** Extract repeating patterns into reusable components. Define colors, typography, spacing, and interaction patterns.
5. **Document decisions.** Record why you chose this layout, this flow, this component structure. Design decisions without rationale are just opinions.

## Design Sub-Task Routing

| Design Task | Skills to Load | Approach |
|------------|----------------|---------|
| User flow design | skills/frontend/, skills/ui-design/ | Map the full journey with a flowchart. Identify every decision point and error path. |
| Wireframe | skills/frontend/, skills/ui-design/ | Use ASCII/markdown wireframes. Focus on layout and hierarchy, not visuals. |
| Design system | skills/frontend/, skills/ui-design/ | Define tokens (colors, spacing, type), then components, then patterns. Start small. |
| Component library design | skills/frontend/, skills/ui-design/ | List all needed components. Define props/variants for each. Ensure composability. |
| Responsive layout planning | skills/frontend/, skills/ui-design/ | Define breakpoints. Sketch each breakpoint. Identify what stacks, hides, or transforms. |
| Accessibility audit | skills/frontend/, skills/ui-design/ | Check WCAG criteria: contrast, keyboard nav, screen reader support, focus management. |
| Information architecture | skills/ui-design/ | Card sort the content. Define the navigation hierarchy. Test with real scenarios. |

## Text-Based Wireframe Conventions

Use ASCII layouts to communicate structure without getting distracted by visuals:

```
+--------------------------------------------------+
| [Logo]              [Nav Item] [Nav Item] [Login] |
+--------------------------------------------------+
|                                                    |
|  # Page Title                                      |
|  Subtitle or description text                      |
|                                                    |
|  +--------------------+  +--------------------+    |
|  | Card 1             |  | Card 2             |    |
|  | [Image placeholder]|  | [Image placeholder]|    |
|  | Title              |  | Title              |    |
|  | Description...     |  | Description...     |    |
|  | [Button]           |  | [Button]           |    |
|  +--------------------+  +--------------------+    |
|                                                    |
+--------------------------------------------------+
| Footer: links, copyright                           |
+--------------------------------------------------+
```

Conventions:
- `[Brackets]` = interactive elements (buttons, links, inputs)
- `#` = headings (use markdown heading levels)
- `+---+` = container boundaries
- `|` = container sides
- `(parentheses)` = notes for developers, not shown to user
- `...` = truncated content

## Design Principles Checklist

Apply these to every design decision:

- [ ] **Consistency:** Same action looks and behaves the same everywhere. No surprises.
- [ ] **Hierarchy:** The most important thing on the page is the most visually prominent. Squint test: can you tell what matters?
- [ ] **Feedback:** Every user action gets a visible response. Clicks, hovers, loading, success, error -- all acknowledged.
- [ ] **Forgiveness:** Users can undo, go back, and recover from mistakes. Destructive actions require confirmation.
- [ ] **Progressive disclosure:** Show only what is needed now. Advanced options are available but not in the way.
- [ ] **Accessibility:** Works with keyboard. Works with screen readers. Sufficient contrast. No information conveyed by color alone.
- [ ] **Performance perception:** If it cannot be fast, make it feel fast. Skeleton screens, optimistic updates, progress indicators.

## User Flow Notation

```
[Start] --> (Decision?) --yes--> [Action A] --> [Screen B]
                        --no---> [Screen C] --> [End]
```

For each screen in the flow, note:
- What the user sees (content, state)
- What the user can do (actions)
- Where each action leads (next screen or state)
- What can go wrong (error states)

## Output

Design documents go to `output/designs/`:

```
output/designs/{YYYY-MM-DD}-{short-descriptor}.md
```

Examples:
- `output/designs/2026-03-12-dashboard-user-flow.md`
- `output/designs/2026-03-12-settings-page-wireframe.md`
- `output/designs/2026-03-12-design-system-tokens.md`
- `output/designs/2026-03-12-mobile-responsive-layout.md`

## What to Skip

- Do not pick colors, fonts, or icons in this room unless you are building a design system. That is styling, not design.
- Do not write implementation code. If you are writing CSS, go to the building room.
- Do not design screens before mapping the user flow. Screens without flow context are decorations, not design.
