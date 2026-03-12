# Skill: Manim (Mathematical Animations)

Load this skill when creating mathematical or educational animations using Python's Manim library. Manim renders scenes to video files.

## Setup

- Install: `pip install manim` (Community Edition)
- Verify: `manim checkhealth`
- CE vs ManimGL: Use Community Edition (CE) for most cases. ManimGL is Grant Sanderson's fork for live rendering. Import difference: `from manim import *` (CE) vs `from manimlib import *` (ManimGL). Do not mix them.

## Core Pattern

Every animation is a class inheriting from Scene with a `construct(self)` method:

```python
from manim import *

class MyScene(Scene):
    def construct(self):
        circle = Circle(color=BLUE)
        self.play(Create(circle))
        self.wait(1)
```

Run: `manim -pql scene.py MyScene` (-p preview, -ql low quality)

## Quality Flags

- `-pql` -- 480p, 15fps (fast drafts)
- `-pqm` -- 720p, 30fps (previewing)
- `-pqh` -- 1080p, 60fps (production)
- `-pqk` -- 4K, 60fps (final render)

## Key Objects

- **Text, MathTex, Tex** -- text and LaTeX math
- **Circle, Square, Rectangle, Line, Arrow, Dot** -- geometric shapes
- **NumberLine, Axes, NumberPlane** -- coordinate systems
- **Axes.plot()** -- function plotting on axes
- **VGroup** -- group objects for batch transforms
- **Table** -- tabular data display
- **Integer, DecimalNumber** -- animated numeric displays

## Animation Types

- **Create, Write** -- draw objects on screen
- **FadeIn, FadeOut** -- opacity transitions
- **Transform** -- morph one object into another (original is consumed)
- **ReplacementTransform** -- like Transform but keeps the target reference
- **MoveToTarget** -- set `obj.target = ...` then animate to it
- **AnimationGroup** -- run multiple animations in parallel
- **Succession** -- run animations sequentially in one `self.play()` call
- **Indicate, Circumscribe, Flash** -- emphasis animations
- **GrowFromCenter, SpinInFromNothing** -- entrance effects

## ValueTracker Pattern (Dynamic/Reactive)

Use `ValueTracker` with `always_redraw` for animations that update continuously:

```python
tracker = ValueTracker(0)
number = always_redraw(lambda: DecimalNumber(tracker.get_value()).move_to(ORIGIN))
self.add(number)
self.play(tracker.animate.set_value(5), run_time=2)
```

This is the go-to pattern for animating graphs, counters, or any value that changes over time.

## Positioning and Layout

- **Directions:** UP, DOWN, LEFT, RIGHT, ORIGIN, UL, UR, DL, DR
- **Placement:** `.move_to()`, `.next_to()`, `.align_to()`, `.to_edge()`, `.to_corner()`
- **Relative:** `.shift(RIGHT * 2)`, `.scale(0.5)`, `.rotate(PI / 4)`
- **The .animate syntax:** `self.play(circle.animate.shift(RIGHT * 2).set_color(RED))`

## Scene Organization

- One concept per scene. Build complexity incrementally.
- Use `self.wait()` between conceptual steps -- give the viewer time to absorb.
- Group related objects with `VGroup` for batch operations.
- Use `self.play(*animations)` to run multiple animations simultaneously.
- Clean up with `FadeOut(*self.mobjects)` before transitioning to a new topic.

## Common Mistakes

- Forgetting `self.play()` -- using `self.add()` places objects instantly with no animation.
- Not waiting between steps -- viewer cannot follow rapid-fire animations.
- Importing from the wrong Manim (CE vs ManimGL) -- they have different APIs.
- Using `Transform` when you want `ReplacementTransform` -- Transform consumes the original mobject.
- Rendering at high quality during development -- use `-ql` until final render.
- Using raw strings in `MathTex` without escaping -- double backslashes in Python strings or use raw strings.
- Trying to reuse a mobject after `Transform` consumed it -- create a new copy instead.

## Quality Checklist

- [ ] Each scene demonstrates one clear concept
- [ ] Animations have appropriate pacing (wait between steps)
- [ ] Colors are distinct and purposeful
- [ ] Text is readable at the target resolution
- [ ] LaTeX renders correctly (preview with `-pql` first)
- [ ] Final render uses `-pqh` or `-pqk`
- [ ] Scene file is named descriptively (not `scene.py`)
