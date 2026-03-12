# Manim (Mathematical Animation Engine)

## What Manim Is

Python library for creating mathematical and educational animations, rendered to video (MP4/GIF). Originally created by Grant Sanderson (3Blue1Brown) for his YouTube channel.

## CE vs ManimGL

| Version | Install | Use when |
|---------|---------|----------|
| Manim Community Edition (CE) | `pip install manim` | Most cases. Better docs, active community, stable API. |
| ManimGL (Grant's fork) | `pip install manimgl` | Real-time preview, interactive scenes. Less documented. |

**Default to CE.** Imports differ: `from manim import *` (CE) vs `from manimlib import *` (ManimGL). Do not mix them.

## Core Pattern

Every animation is a class inheriting from `Scene` with a `construct` method:

```python
from manim import *

class MyScene(Scene):
    def construct(self):
        circle = Circle(radius=1, color=BLUE)
        self.play(Create(circle))
        self.wait(1)
        self.play(FadeOut(circle))
```

Render with: `manim -pql scene.py MyScene`

## Quality Flags

| Flag | Resolution | Use for |
|------|-----------|---------|
| `-pql` | 480p, 15fps | Quick preview during development |
| `-pqm` | 720p, 30fps | Draft review |
| `-pqh` | 1080p, 60fps | Final render |
| `-pqk` | 4K, 60fps | High-quality publication |

The `-p` flag opens the video after rendering. Drop it for CI/batch rendering.

## Key Objects (Mobjects)

```python
# Text and math
text = Text("Hello", font_size=48)
math = MathTex(r"\int_0^1 x^2 \, dx = \frac{1}{3}")
label = Tex(r"Area = $\pi r^2$")  # Mix text and LaTeX

# Shapes
circle = Circle(radius=1, color=BLUE, fill_opacity=0.5)
square = Square(side_length=2, color=RED)
arrow = Arrow(LEFT * 2, RIGHT * 2)

# Graphs and axes
axes = Axes(x_range=[0, 5], y_range=[0, 10], axis_config={"include_numbers": True})
graph = axes.plot(lambda x: x**2, color=YELLOW)
```

## Animation Types

```python
self.play(Create(mob))              # Draw stroke, then fill
self.play(Write(text))              # Handwriting effect for text/math
self.play(FadeIn(mob))              # Fade opacity from 0 to 1
self.play(FadeOut(mob))             # Fade opacity from 1 to 0
self.play(Transform(mob_a, mob_b))  # Morph A into B (A is modified)
self.play(ReplacementTransform(a, b))  # Replace A with B (A removed, B added)
self.play(mob.animate.shift(RIGHT * 2))  # Move using .animate syntax
self.play(mob.animate.set_color(RED).scale(2))  # Chain .animate calls
```

**Transform vs ReplacementTransform**: `Transform(a, b)` changes `a` to look like `b` but `a` is still the object on screen. `ReplacementTransform(a, b)` removes `a` and adds `b`. Use `ReplacementTransform` when you need to reference `b` later.

## ValueTracker + Updater Pattern

For dynamic, reactive animations where objects update continuously:

```python
class DynamicScene(Scene):
    def construct(self):
        tracker = ValueTracker(1)
        axes = Axes(x_range=[0, 5], y_range=[0, 25])

        graph = always_redraw(
            lambda: axes.plot(lambda x: x ** tracker.get_value(), color=BLUE)
        )
        label = always_redraw(
            lambda: axes.get_graph_label(graph, label=f"x^{{{tracker.get_value():.1f}}}")
        )

        self.add(axes, graph, label)
        self.play(tracker.animate.set_value(3), run_time=3)
```

`always_redraw` rebuilds the mobject every frame. Use for objects that depend on changing values.

## Scene Organization

- One concept per scene class. Build complexity incrementally.
- Use `self.wait(1)` between animations to let viewers process.
- Group related objects: `group = VGroup(circle, label).arrange(DOWN)`
- Position with `.next_to()`, `.to_edge()`, `.move_to()`, `.shift()`.

## Verifying Installation

Run `manim checkhealth` to verify LaTeX, FFmpeg, and other dependencies are properly installed. LaTeX is required for `MathTex` and `Tex` objects.

## Common Mistakes

1. **`self.add()` vs `self.play()`**: `add()` places instantly with no animation. `play(Create(...))` animates appearance. Forgetting `play()` means objects appear without transition.
2. **Not waiting between animations**: Viewers need time to read. Add `self.wait(0.5)` to `self.wait(2)` between steps.
3. **CE vs ManimGL import confusion**: `from manim import *` (CE) and `from manimlib import *` (GL) have overlapping but incompatible APIs. Pick one and stick with it.
4. **Transform side effects**: `Transform(a, b)` mutates `a`. If you reference `b` later expecting it to be on screen, use `ReplacementTransform` instead.
5. **Forgetting run_time**: Default animation is 1 second. For complex transforms, `self.play(..., run_time=2)` gives viewers time to follow.
6. **Not using VGroup**: Animating related objects individually is tedious. Group them and animate the group.
