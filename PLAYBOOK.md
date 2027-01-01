# From Direction Sheet to Manim Code: the playbook

The one-page companion to the NaNo script video "From Direction Sheet to Manim Code".
It is written for Manim Community v0.21 (`from manim import *`), not ManimGL.

## The five words Manim speaks
| Word | In code | Remember |
|---|---|---|
| **Stage** | `class MyScene(Scene):` and `def construct(self):` | `construct` runs top to bottom, like a script read aloud |
| **Actors** | Mobjects: `Dot`, `Circle`, `RoundedRectangle`, `Text`, `MathTex`, `DecimalNumber`, ... | Actors that move together go in one `VGroup` |
| **Board** | 8 units tall, about 14.2 wide, with (0, 0) at the centre; up and right are positive | Give real numbers to the anchor only, and place the rest with `next_to` / `arrange` |
| **Action** | `self.add(m)` appears instantly; `self.play(anim)` plays over time; `self.wait(t)` holds | `m.animate.<change>` moves or recolours. An animation lasts 1 s with `rate_func=smooth` by default. One `play` runs its animations together; two plays run in sequence |
| **Render** | `manim -ql file.py MyScene` while working, `manim -qh ...` once at the end | `-s` renders only the last frame (a still) |

## A direction sheet
- **Obj** is the cast: every object, what it is, and where it stands.
- **Beats** says what happens and when. Each beat is written `word → what happens on that word`. Things on the same line happen together.
- **Review** lists 2 to 4 checks you can see with your own eyes.

## The seven steps (plus step zero)
| Step | Do | Done when |
|---|---|---|
| **0 Essence** | Finish the sentence "The viewer must understand that ..." and write it as a comment at the top of the file. When the sheet is silent or unclear, the essence decides. | A shortcut that breaks the essence is a different scene, so you refuse it |
| **1 Inventory** | Turn every noun into a Mobject. Read the **Beats** for nouns too, because sheets forget things. Ask "what moves together?", and put those actors in one `VGroup`. Build the whole cast in one function, `build()`, that returns it. | Nothing moves yet, and every actor exists |
| **2 Layout** | Give the anchor real numbers. Place everything else relative to it. | A still (`-s`) shows everything inside the frame with a margin, text ≥ 24 and code ≥ 28 |
| **3 Verbs** | Find each beat's verb in the dictionary below. One beat is one `self.play`. | Every beat has its code |
| **4 Timing** | Start each beat on its narration word: wait for the gap (`self.wait(t_word - self.renderer.time)`), then play. Anchor on sentence starts, which are exact. Choose run times that leave room before the next beat. | Nothing is shorter than one frame (0.067 s at 15 fps) |
| **5 Bookkeeping** | After every beat, write one comment line saying what is on stage. | Every name in your code is the object that is really on stage |
| **6 Review** | Render `-ql`. Make a contact sheet (one frame per second, plus one on every anchor) and check each Review line. Fix the meaning first and the looks second. | Every Review line passes on the contact sheet |
| **7 Extract** | Move whatever is no longer specific to this sheet into its own class or function, and put it in your kit. | The next sheet that needs it costs one line |

## The verb dictionary
| Verb | Code |
|---|---|
| appears | `FadeIn`, `Create` (outlines), `Write` (text) |
| moves | `m.animate.move_to(...)`, `.shift(...)`, `.next_to(...)` |
| counts | a `ValueTracker` (a dial), turned with `tracker.animate.set_value(v)` |
| follows | an updater: `m.add_updater(lambda m: ...)` redraws `m` from the dial on every frame |
| becomes | `ReplacementTransform(old, new)`: afterwards `new` is on stage and `old` is gone |
| attention | `Indicate`, `Circumscribe` |
| error | the colour red, `Wiggle` |
| new topic | `FadeOut(...)` everything that is left |
| no single verb | a small helper function named after the beat, with one `play` per move, called on that word |

## When something looks wrong, ask which step owns it
| Symptom | Step |
|---|---|
| wrong place | 2 Layout |
| wrong moment | 4 Timing |
| something left behind, or a ghost | 5 Bookkeeping |
| wrong idea | 0 Essence |

## Worked example: the phone sheet
**Narration:** "Your phone is at twenty percent. Plug it in. Watch it climb. Full. But it's too hot. Unplug."

**Beats:**
- Your → the phone and bar appear, and the percentage writes 20%
- Plug → the plug moves up and the status fades in
- Watch → the level goes from 20 to 100
- Full → the status becomes Full, and the percentage pulses
- But → the outline turns red, the phone wiggles, and the warning fades in
- Unplug → everything fades out

**Review:**
1. The bar always matches the number.
2. The bar fills from the bottom.
3. Nothing is left on stage after "Unplug".

```python
from manim import *

# Essence: the bar and the number are one value.
# When each word starts in the narration (seconds):
T = {"Your": 0.12, "Plug": 2.87, "Watch": 4.43,
     "Full": 6.25, "But": 7.56, "Unplug": 9.29}


def build():                     # step 1: the cast
    c = dict(
        phone=RoundedRectangle(corner_radius=0.3,
                               width=2, height=3.6),
        level=ValueTracker(20),
        bar=Rectangle(width=1.6, height=0.66,
                      fill_color=GREEN, stroke_width=0,
                      fill_opacity=0.85),
        pct=DecimalNumber(20, num_decimal_places=0,
                          unit=r"\%", font_size=48),
        plug=RoundedRectangle(corner_radius=0.08,
                              width=0.7, height=0.5,
                              fill_opacity=1),
        status=Text("Charging", font_size=36),
        full=Text("Full", font_size=36, color=GREEN),
        warn=Text("Too hot!", font_size=36, color=RED))
    c["body"] = VGroup(c["phone"], c["bar"])
    return c


def layout(c):                   # step 2: one anchor
    c["phone"].move_to(ORIGIN)
    c["pct"].next_to(c["phone"], UP, buff=0.3)
    c["status"].next_to(c["phone"], RIGHT, buff=0.5)
    c["full"].move_to(c["status"], aligned_edge=LEFT)
    c["warn"].next_to(c["status"], DOWN, buff=0.4,
                      aligned_edge=LEFT)
    # fully below the frame, on purpose
    c["plug"].next_to(c["phone"], DOWN, buff=2.5)

    bottom_in = c["phone"].get_bottom() + UP * 0.15
    def follow_bar(m):           # pinned to the bottom
        h = 3.3 * c["level"].get_value() / 100
        m.stretch_to_fit_height(max(h, 0.01))
        m.move_to(bottom_in, aligned_edge=DOWN)

    def follow_pct(m):
        m.set_value(c["level"].get_value())

    c["bar"].add_updater(follow_bar)
    c["pct"].add_updater(follow_pct)


class Charging(Scene):
    def construct(self):
        c = build()
        layout(c)
        # self.add_sound("charging.wav")

        def hold_until(word):    # step 4: wait for it
            gap = T[word] - self.renderer.time
            if gap > 1 / 15:
                self.wait(gap)

        def too_hot():           # one play per move
            self.play(c["phone"].animate.set_stroke(RED),
                      run_time=0.4)
            self.play(Wiggle(c["body"]),
                      FadeIn(c["warn"], shift=UP * 0.2),
                      run_time=0.8)

        hold_until("Your")
        self.play(Create(c["phone"]), FadeIn(c["bar"]),
                  Write(c["pct"]), run_time=1.0)
        # on stage: phone, bar, pct
        hold_until("Plug")
        self.play(c["plug"].animate.next_to(
                      c["phone"], DOWN, buff=0.1),
                  FadeIn(c["status"]), run_time=0.8)
        # on stage: phone, bar, pct, plug, status
        hold_until("Watch")
        self.play(c["level"].animate.set_value(100),
                  run_time=1.5)
        # on stage: the same; level = 100
        hold_until("Full")
        self.play(ReplacementTransform(c["status"],
                                       c["full"]),
                  Indicate(c["pct"]), run_time=0.8)
        # on stage: phone, bar, pct, plug, full
        hold_until("But")
        too_hot()
        # on stage: the same, phone red, and warn
        hold_until("Unplug")
        self.play(FadeOut(c["phone"], c["bar"], c["pct"],
                          c["plug"], c["full"], c["warn"]),
                  run_time=0.5)
        # on stage: nothing
        self.wait(1)
```
Run it with `manim -ql charging.py Charging`. Without the sound file the timing still works: the waits come from `T`.

**Why `build()` writes the dict out:** Python's `return locals()` would also return a dict of the names, in one shorter line. We don't use it. It returns *every* local name: the function's parameters (`build(scale, center)` would put `scale` and `center` in the cast), any helper or loop variable, and `self` inside a method. The explicit `dict(...)` holds exactly the actors you listed, and you can read the cast at a glance.

**Two bugs the video shows, and their fixes:**
- **`Transform(status, full)`:** the object on stage stays `status`, now wearing Full's letters. `FadeOut(full)` then removes the wrong object, so "Full" stays on screen. Use `ReplacementTransform`.
- **A bar that only stretches:** `stretch_to_fit_height` keeps the bar's centre, so it fills from the middle. Re-pin its bottom edge on every frame, as in `follow_bar`.

- **A pin that follows a wiggling phone:** if `follow_bar` asked the phone for its bottom edge on every frame, the bar would move twice during the `Wiggle`: once with the phone, and once because `Wiggle` moves it too. So `bottom_in` is worked out once, before the updater.

**Step 7 for this sheet:** the phone outline, the bottom-pinned bar, the dial and the number together are a battery. Make a `Battery(level)` class, and the next sheet that says battery, progress, fuel or loading costs you one line.

## Practice
The [`exercises/`](exercises/README.md) folder holds three sheets, from easy to hard, each with its narration and a full solution: a traffic light, a download, and one bubble pass. The exam sheet from the video is there too. For each one, do steps 0 to 4 on paper first, then render and review.

Sources: the Manim Community documentation (docs.manim.community) and the v0.21.0 source code (github.com/ManimCommunity/manim).
