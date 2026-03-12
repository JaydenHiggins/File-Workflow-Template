# Animation Skill

## Tool Selection Guide

| Tool | Use When | Language | Output |
|------|----------|----------|--------|
| CSS transitions/animations | Simple UI motion (hover, fade, slide) | CSS | Browser |
| GSAP | Complex timelines, scroll-triggered, morphing | JS | Browser |
| Framer Motion | React component enter/exit/layout animations | React | Browser |
| Three.js | 3D scenes, WebGL, interactive 3D | JS | Browser |
| p5.js | Creative coding, generative art, sketches | JS | Browser/canvas |
| Lottie | Playing pre-made After Effects animations | JS | Browser/mobile |
| Manim | Mathematical/educational explainers | Python | MP4/GIF |
| Remotion | Programmatic video from React components | React | MP4 |

## Animation Principles

**Easing (the most important choice):**
- `ease-out` (decelerate) for elements ENTERING the screen. Feels like arriving.
- `ease-in` (accelerate) for elements LEAVING the screen. Feels like departing.
- `ease-in-out` for elements moving WITHIN the screen. Feels natural.
- `linear` almost never. Only for continuous rotation or progress bars.
- Custom cubic-bezier for personality: `cubic-bezier(0.34, 1.56, 0.64, 1)` for a springy overshoot.

**Duration reference:**
- 100ms: feels instant. Toggles, color changes.
- 150-200ms: feels responsive. Button presses, small UI state changes.
- 200-300ms: standard UI. Menus opening, modals appearing, tooltips.
- 300-500ms: deliberate. Page transitions, large layout shifts.
- 500ms-1s: dramatic. Hero animations, storytelling reveals.
- Over 1s: only for decorative/narrative. Users will not wait longer for UI.

**Staggering for lists:**
- 30-50ms between items for a cascade effect
- Never stagger more than 8-10 items (total time gets too long)
- Start animating items as they appear, don't wait for all to be ready

## Performance Rules

**GPU-accelerated (animate freely):** `transform` (translate, scale, rotate), `opacity`.

**Triggers layout (avoid animating):** `width`, `height`, `top`, `left`, `margin`, `padding`, `font-size`.

**Triggers paint (use cautiously):** `background-color`, `box-shadow`, `border-radius`.

Use `will-change: transform` sparingly and only on elements about to animate. Remove it after.

Use `transform: translateZ(0)` to force GPU layer if needed, but don't blanket-apply it.

## Accessibility

Always respect `prefers-reduced-motion`:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

In JS (GSAP/Framer Motion): check `window.matchMedia('(prefers-reduced-motion: reduce)').matches` and skip or simplify animations.

Never convey critical information only through animation. It should enhance, not carry, meaning.

## Common Patterns

**Fade + slide in:** `opacity: 0` + `translateY(20px)` to `opacity: 1` + `translateY(0)`. Works for almost everything.

**Scale on hover:** `transform: scale(1.05)` with `transition: transform 150ms ease-out`. Add on the resting state, not the hover state.

**Skeleton loading:** Animate a gradient shimmer across placeholder shapes. `background: linear-gradient(90deg, #eee 25%, #ddd 50%, #eee 75%)` with `background-size: 200%` and a sliding animation.

**Page transitions:** Use View Transitions API where supported. Fallback: crossfade with opacity on route change.
