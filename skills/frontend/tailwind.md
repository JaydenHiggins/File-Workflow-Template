# Tailwind CSS Patterns

## Utility-First Workflow

### Core Principle
Apply small, single-purpose utility classes directly in markup. Avoid premature abstraction.

### When to Use Utilities vs @apply Extraction
- **Utilities in markup**: Default choice. Most elements only appear once or twice.
- **@apply in CSS**: Only when you have 5+ identical elements that cannot be generated from a loop/map (rare). Prefer component extraction (React/Vue/Svelte component) over @apply.
- **Never**: Create a `.btn` class with @apply that just wraps `px-4 py-2 bg-blue-500 text-white rounded`. Make a `<Button>` component instead.

## Responsive Design

### Mobile-First Breakpoints
Unprefixed utilities apply to all screens. Prefixed utilities apply at that breakpoint and above:
```
sm: 640px   md: 768px   lg: 1024px   xl: 1280px   2xl: 1536px
```
```html
<!-- Full width on mobile, half on medium, third on large -->
<div class="w-full md:w-1/2 lg:w-1/3">
```
Design mobile layout first, then layer on wider breakpoints. Never do it the other way around.

### Container Queries
Use `@container` for component-level responsive design that does not depend on viewport width:
```html
<div class="@container">
  <div class="@sm:flex @sm:gap-4">...</div>
</div>
```

## Dark Mode

### Class Strategy (Recommended)
Toggle dark mode via a `dark` class on `<html>`. Gives full user control:
```html
<div class="bg-white dark:bg-gray-900 text-gray-900 dark:text-gray-100">
```
Set in `tailwind.config.js`: `darkMode: "class"`

### Media Strategy
Follows the OS preference automatically. No JS needed but no user override:
`darkMode: "media"`

### Pattern
Define semantic color tokens via CSS custom properties for complex apps:
```css
:root { --color-surface: 255 255 255; }
.dark { --color-surface: 17 24 39; }
```
Then use with `bg-[rgb(var(--color-surface))]` or extend the theme.

## Common Layout Patterns

### Flexbox
```html
<!-- Horizontal center -->
<div class="flex items-center justify-center">

<!-- Space between with wrap -->
<div class="flex flex-wrap items-center justify-between gap-4">

<!-- Sticky footer layout -->
<div class="flex min-h-screen flex-col">
  <main class="flex-1">...</main>
  <footer>...</footer>
</div>
```

### Grid
```html
<!-- Responsive grid: 1 col mobile, 2 tablet, 3 desktop -->
<div class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">

<!-- Sidebar layout -->
<div class="grid grid-cols-[250px_1fr] gap-4">
```

### Spacing System
Tailwind uses a 4px base: `1` = 0.25rem (4px), `4` = 1rem (16px), `8` = 2rem (32px).
Use consistent spacing scales. Stick to `4`, `6`, `8`, `12`, `16` for most gaps and padding.

## Typography

```html
<h1 class="text-3xl font-bold tracking-tight text-gray-900">
<p class="text-base leading-7 text-gray-600">
<span class="text-sm font-medium text-gray-500">
```
Use `prose` class from `@tailwindcss/typography` for rendered Markdown/HTML content.

## Custom Theme Extension

### Extend vs Override
- **Extend** (preferred): Adds to defaults. Existing utilities remain available.
- **Override**: Replaces defaults entirely. Use only when you want a strict design system.

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: { brand: { 500: "#6366f1", 600: "#4f46e5" } },
      fontFamily: { sans: ["Inter", "system-ui", "sans-serif"] },
      spacing: { 18: "4.5rem" },
    },
  },
};
```

## Accessibility

### Focus States
Always style focus states for keyboard navigation:
```html
<button class="focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-500">
```
Use `focus-visible` (keyboard only), not `focus` (which includes mouse clicks).

### Screen Reader Utilities
```html
<span class="sr-only">Close navigation menu</span>
```
Use `sr-only` for text that screen readers need but sighted users do not.

### ARIA Integration
Tailwind supports ARIA attribute selectors:
```html
<div class="aria-expanded:bg-gray-100" aria-expanded="true">
<button class="aria-disabled:opacity-50" aria-disabled="true">
```

### Color Contrast
Ensure text meets WCAG AA contrast ratios (4.5:1 for normal text, 3:1 for large text). Use `text-gray-900` on white, not `text-gray-400`.

## Performance

### Content Configuration
Tailwind v4 auto-detects content sources. For v3, configure `content` paths precisely to ensure unused classes are purged:
```js
content: ["./src/**/*.{js,ts,jsx,tsx,html,svelte,vue}"]
```

### Avoid Bloat
- Do NOT use string interpolation for class names (`bg-${color}-500`). Tailwind cannot detect these at build time.
- Use complete class names: `bg-red-500`, `bg-blue-500` — mapped via an object or ternary.
- Avoid generating utilities dynamically. If you need arbitrary values, use bracket notation: `w-[137px]`.

### JIT (Just-In-Time)
Default in Tailwind v3+. Generates only the utilities you use. Arbitrary values like `text-[#1a2b3c]` and `grid-cols-[1fr_2fr]` are supported without config changes.

## Common Mistakes

1. **@apply addiction**: Extracting every repeated set of utilities defeats the purpose. Use components.
2. **Forgetting mobile-first**: Writing `lg:hidden` without a base visible state. Always define the mobile state first.
3. **Dynamic class names**: Template literals and string concatenation break purging. Use complete static strings.
4. **Ignoring design tokens**: Randomly using `p-3` here and `p-4` there. Pick a consistent spacing scale and stick to it.
5. **Missing dark mode variants**: Always test the full page in dark mode. Borders, shadows, and dividers often get overlooked.
