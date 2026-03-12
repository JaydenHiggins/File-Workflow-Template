# Skill: Frontend Development

Load this skill when building user interfaces, components, client-side logic, or anything the user sees and interacts with. This is framework-agnostic -- the principles apply whether you are using React, Vue, Svelte, or vanilla JS.

## Core Principles

### Component Architecture
- Build small, focused components. Each component does one thing.
- Components accept data in (props/attributes) and emit events out. Data flows down, events flow up.
- Separate presentational components (how it looks) from container/logic components (what it does) when complexity warrants it.
- Keep component state as local as possible. Lift state up only when two or more components need to share it.

### State Management
- Start with local component state. It covers 80% of cases.
- Use shared/global state only for data that genuinely needs to be accessed across unrelated parts of the app (auth state, theme, user preferences).
- Derived state should be computed, not stored. If you can calculate it from other state, do not store a separate copy.
- URL state is state too. If it should survive a page refresh or be shareable via link, put it in the URL.

### Responsive Design
- Design mobile-first, then add complexity for larger screens.
- Use relative units (rem, em, %) over fixed pixels for typography and spacing.
- Test at real breakpoints: 320px (small phone), 768px (tablet), 1024px (laptop), 1440px (desktop).
- Flexbox for one-dimensional layout, Grid for two-dimensional. Do not fight the layout model.

### Accessibility
- All interactive elements must be keyboard-accessible (tab, enter, escape).
- Images need alt text. Decorative images get `alt=""`.
- Form inputs need associated labels (not just placeholder text).
- Color alone must not be the only way to convey information.
- Use semantic HTML elements (`button`, `nav`, `main`, `article`) instead of generic `div` everywhere.
- Test with a screen reader at least once for any public-facing feature.

## Common Patterns

### Form Handling
- Validate on blur for individual fields, validate all on submit.
- Show errors next to the field they belong to, not in a generic banner.
- Disable the submit button during submission to prevent double-submit.
- Preserve user input on validation failure. Never clear the form on error.
- For multi-step forms, save progress between steps (local state or URL).

### Data Fetching
- Show loading states. A blank screen while fetching is a bug in UX terms.
- Show error states with a way to retry. "Something went wrong" with no action is useless.
- Cache data that does not change frequently to avoid redundant network requests.
- Debounce search inputs and other rapid-fire triggers (300ms is a good default).
- Handle empty states explicitly. "No results found" is better than a blank table.

### Routing
- URLs should be readable and predictable (`/users/123/settings`, not `/page?id=123&tab=4`).
- Handle 404s gracefully. Show a helpful not-found page, not a white screen.
- Preserve scroll position on back navigation when possible.

### Error Boundaries
- Catch rendering errors at a boundary so one broken component does not take down the entire page.
- Show a fallback UI that lets the user continue using the rest of the app.
- Log errors to a monitoring service, not just the console.

## Quality Checklist

Before considering frontend work complete:

- [ ] Components render correctly with expected data
- [ ] Components handle missing/empty/null data gracefully
- [ ] Loading states are shown during async operations
- [ ] Error states are shown with recovery options
- [ ] Forms validate input and show clear error messages
- [ ] Interactive elements are keyboard accessible
- [ ] Layout works at mobile, tablet, and desktop widths
- [ ] No console errors or warnings in normal usage
- [ ] Text is readable (sufficient contrast, reasonable font size)
- [ ] Actions that change data show confirmation or feedback
