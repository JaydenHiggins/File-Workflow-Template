# UI Design Skill

## Design Principles

**Hierarchy:** Size, weight, color, and spacing guide the eye. The most important element should be the most visually prominent. If everything is bold, nothing is bold.

**Consistency:** Same action should look the same everywhere. Same spacing between same types of elements. Same color means the same thing throughout the app.

**Feedback:** Every user action gets a visible response. Button clicked? Show a state change. Form submitted? Show loading then result. Error occurred? Say what happened and what to do.

**Simplicity:** Remove elements until something breaks. Every pixel should earn its place. "Can I remove this?" is the best design question.

## Color

Use a constrained palette:
- 1 primary color (brand, main actions)
- 1-2 neutral colors (text, backgrounds, borders)
- 1 accent color (highlights, secondary actions)
- Semantic colors: success (green), error (red), warning (amber), info (blue)

**Contrast rules:**
- Body text on background: minimum 4.5:1 ratio (WCAG AA)
- Large text (18px+): minimum 3:1 ratio
- Interactive elements: minimum 3:1 against adjacent colors
- Use WebAIM contrast checker to verify

**Dark mode:** Don't invert colors. Use dark grays (not pure black) for backgrounds. Reduce saturation of colors. Increase contrast for text.

## Typography

- Max 2 font families (1 for headings, 1 for body, or just 1 for everything)
- Size scale: 12 / 14 / 16 / 20 / 24 / 32 / 40 / 48 (or similar ratio-based scale)
- Body text: 16px minimum on web, line-height 1.4-1.6
- Headings: line-height 1.1-1.3
- Line length: 50-75 characters for comfortable reading
- Weight: use 2-3 weights max (regular, medium, bold)

## Spacing

Use a consistent scale based on a 4px unit:
```
4px   - tight: between icon and label
8px   - compact: within a component
12px  - default: between related elements
16px  - comfortable: between form fields
24px  - section: between groups of related content
32px  - large: between distinct sections
48px  - major: between page regions
64px  - page: top/bottom page padding
```

Spacing communicates relationships. Elements close together are related. Elements far apart are separate. This is more important than lines or borders for grouping.

## Layout Patterns

| Pattern | Use for |
|---------|---------|
| Sidebar + content | Dashboards, admin panels, docs |
| Top nav + content | Marketing sites, simple apps |
| Card grid | Browsing collections (products, articles) |
| List/detail | Email, messaging, data management |
| Wizard/steps | Multi-step forms, onboarding |
| Split screen | Comparison, editor + preview |

## States to Design

For every component, design ALL of these:
1. **Empty state**: No data yet. Tell the user what to do to populate it.
2. **Loading state**: Data is being fetched. Skeleton screens > spinners > blank space.
3. **Populated state**: Normal state with data. The one everyone designs first.
4. **Error state**: Something went wrong. Say what happened and offer a recovery action.
5. **Edge cases**: Very long text, very short text, single item, maximum items.

Skipping any of these leads to a jarring user experience in production.

## Responsive Design

**Mobile-first approach:**
1. Design the mobile layout first (single column, stacked)
2. Add complexity at larger breakpoints
3. Common breakpoints: 640px (tablet), 1024px (desktop), 1280px (wide)

**Responsive patterns:**
- Stack columns vertically on mobile, side-by-side on desktop
- Hide secondary navigation in a hamburger menu on mobile
- Replace data tables with card layouts on mobile
- Touch targets: minimum 44x44px on mobile (Apple HIG)

## Common Mistakes

- Using too many colors (stick to your palette)
- Inconsistent spacing (pick a scale and follow it)
- Text too small or too low contrast (16px min, 4.5:1 ratio)
- No loading or error states (users see broken experiences)
- Centering everything (left-align text, it's easier to scan)
- Decorative elements that add visual noise but not meaning
