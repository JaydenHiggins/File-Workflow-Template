# Animation Room

Purpose: Creating coded animations -- CSS animations, SVG animations, Manim (math animations), Three.js scenes, GSAP timelines, Lottie/Rive, p5.js creative coding, Remotion videos, and D3.js data transitions.

## Workflow

1. **Define the story/concept.** What is the animation communicating? Every animation should have a purpose: explain a concept, guide attention, provide feedback, or create an atmosphere.
2. **Choose the tool.** Match the tool to the output format and complexity. See the routing table below.
3. **Build scene by scene.** Break the animation into discrete scenes or keyframes. Get each one working before connecting them.
4. **Preview and iterate.** Watch it at full speed. Watch it at half speed. Does the timing feel right? Is the pacing clear?
5. **Polish timing.** Adjust easing curves, durations, and delays. Timing is what separates amateur animation from professional animation.
6. **Export.** Render to the target format (video file, GIF, web embed, code component).

## Animation Sub-Task Routing

| Animation Type | Tool | Skills to Load | Output Format |
|---------------|------|----------------|---------------|
| Mathematical / educational | Manim (Python) | skills/animation/ | MP4, GIF |
| Web UI animations | CSS @keyframes / GSAP | skills/animation/, skills/frontend/ | CSS/JS (inline or component) |
| SVG animation | CSS / SMIL / GSAP | skills/animation/, skills/frontend/ | SVG + CSS/JS |
| 3D scenes / objects | Three.js | skills/animation/, skills/frontend/ | JS (web embed) |
| Creative / generative art | p5.js | skills/animation/ | JS (web embed), PNG sequence |
| Data visualization animation | D3.js transitions | skills/animation/, skills/frontend/ | JS (web embed) |
| Production video / motion | Remotion (React) | skills/animation/, skills/frontend/ | MP4 |
| Interactive motion | Rive / Lottie | skills/animation/ | .riv / .json (Lottie) |
| Particle effects / physics | p5.js / Three.js | skills/animation/ | JS (web embed) |
| Scroll-driven animation | GSAP ScrollTrigger / CSS | skills/animation/, skills/frontend/ | CSS/JS |

## Timing and Easing Principles

### Duration Guidelines
| Animation Type | Duration | Notes |
|---------------|----------|-------|
| Micro-interaction (button hover, toggle) | 100-200ms | Should feel instant but visible |
| UI transition (panel slide, modal appear) | 200-400ms | Fast enough to not block, slow enough to track |
| Content transition (page change, card flip) | 300-500ms | User needs to understand what changed |
| Emphasis animation (bounce, pulse) | 400-800ms | Needs to be noticed but not annoying |
| Storytelling scene | 1-5s per scene | Paced for comprehension, not speed |
| Manim educational sequence | 2-10s per concept | Viewer needs time to read and understand |

### Easing Functions
- **ease-out** (deceleration): Use for elements entering the screen. Things arrive and settle.
- **ease-in** (acceleration): Use for elements leaving the screen. Things pick up speed and exit.
- **ease-in-out**: Use for elements that move from one position to another on screen.
- **linear**: Almost never correct for UI. Use only for continuous rotation or progress indicators.
- **spring/bounce**: Use sparingly for playful interfaces. Never for serious/professional contexts.
- **custom cubic-bezier**: When the defaults feel wrong, tune it. `cubic-bezier(0.16, 1, 0.3, 1)` is a good aggressive ease-out.

### Stagger and Orchestration
- When animating multiple items (list, grid), stagger by 50-100ms per item.
- Never animate more than 3-4 things simultaneously -- the eye cannot track them.
- Lead the viewer's eye: animate the most important element first.
- Exit animations should be faster than enter animations (get out of the way quickly).

## Manim Quick Reference

```python
from manim import *

class MyScene(Scene):
    def construct(self):
        title = Text("Title").to_edge(UP)
        self.play(Write(title))
        self.wait(1)

        equation = MathTex(r"E = mc^2")
        self.play(FadeIn(equation))
        self.wait(2)

        self.play(FadeOut(title), equation.animate.to_edge(LEFT))
```

Key Manim commands: `Write`, `FadeIn`, `FadeOut`, `Transform`, `ReplacementTransform`, `Create`, `Indicate`, `self.wait()`.

## Output

Animation artifacts go to `output/animations/`:

```
output/animations/{YYYY-MM-DD}-{short-descriptor}/
```

Each animation folder should contain:
- Source code (the script, component, or scene file)
- Rendered output if applicable (MP4, GIF, or instructions to render)
- A brief `README.md` noting the tool used, how to run/render, and the concept

Examples:
- `output/animations/2026-03-12-elo-rating-explainer/` (Manim scene)
- `output/animations/2026-03-12-dashboard-page-transitions/` (GSAP/CSS)
- `output/animations/2026-03-12-data-flow-visualization/` (D3.js)
- `output/animations/2026-03-12-particle-background/` (p5.js)

## Common Mistakes

- Animating everything. Restraint is the hardest animation skill. If everything moves, nothing stands out.
- Wrong easing. Linear movement looks robotic. Ease-out for entrances, ease-in for exits.
- Too fast. When in doubt, slow it down. You already know what is going to happen; the viewer does not.
- No purpose. "It looks cool" is not a reason. Every animation should communicate, guide, or provide feedback.
- Forgetting performance. CSS transforms and opacity are cheap. Animating width, height, top, left triggers layout recalculation and will stutter.
