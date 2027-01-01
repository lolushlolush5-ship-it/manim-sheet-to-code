# The exam sheet: Stack of Apple

The sheet from the video, from our episode on stacks and queues (scene 11).

**Given parts from our kit:** `StackColumn` (a column that can push and pop), `CodePanel` (code in a panel), `Sticker` (a rule card).

**Obj**
- column: a "Stack<Apple>" column
- orange: an orange chip
- wall: a green barrier, labelled "compile error: caught by you"
- rule: a Sticker, "welcome compile-time errors, avoid run-time errors"
- diff: a CodePanel, the stack class

**Beats**
- Attempt → the column appears
- Now → the orange flies at the column and bounces off the wall
- And → an apple comes out; "no cast"
- That's → the rule card
- A → a "you" icon, then a "users" icon
- The → clear the stage; the code
- Take → each String turns into Item, in place
- That's → the new <Item> pulses

**Review**
1. The orange never goes in.
2. Changes are orange, not red or green.

**Your task:** steps 0 to 3. Write the essence, the `build()` function and the verb for every beat.

## Our solution
This is the code from the video. It uses our own kit and our storyboard engine, so read it, don't run it. Compare your inventory and your verbs with it.

```python
STR = ["public class Stack {",
       "  private Node first = null;",
       "  private class Node {",
       "    String item;",
       "    Node next;",
       "  }",
       "  public void push(String item)",
       "  public String pop()",
       "}"]
ITEM = [l.replace("String", "Item") for l in STR]
ITEM[0] = "public class Stack<Item> {"
CHANGED = [3, 6, 7]
def build(sb):
    col = StackColumn("Stack<Apple>", Palette.NO, x=-3.2,
        base_y=-2.3, w=1.8, h=0.62)
    wall = Line([-4.5, -0.75, 0], [-1.9, -0.75, 0],
        color=Palette.YES, stroke_width=10)
    glow(wall, Palette.YES, width=24, opacity=0.35)
    wall_lab = _txt("compiler", 26, Palette.YES).next_to(
        wall, LEFT, buff=0.15).shift(DOWN * 0.35)
    orange = _StackCell("orange", 1.8, 0.62, Palette.WRITE,
        34).move_to([-3.2, 1.6, 0])      # the S10 block
    return dict(
        col=col, wall=VGroup(wall, wall_lab), orange=orange,
        caught=VGroup(chip("compile error", Palette.YES, 30),
            _txt("caught before it runs", 26, Palette.YES))
        .arrange(DOWN, buff=0.15).move_to([2.6, -0.7, 0]),
        nocast=chip("no cast", Palette.YES, 30)
        .move_to([2.6, -1.8, 0]),
        rule=Sticker(
            "welcome compile-time errors\navoid run-time errors",
            accent=Palette.GOLD, font_size=32)
        .move_to([0.6, 2.2, 0]),
        you=VGroup(icon("user", 0.8, Palette.YES),
            _txt("found by you", 28, Palette.YES))
        .arrange(DOWN, buff=0.15).move_to([-2.6, -1.0, 0]),
        users=VGroup(icon("users", 0.8, Palette.NO),
            _txt("found by your users", 28, Palette.NO))
        .arrange(DOWN, buff=0.15).move_to([3.0, -1.0, 0]),
        use=CodePanel(["Stack<Apple> s = new Stack<>();",
            "s.push(orange);   // compile error"],
            top=2.6, left=-1.2),
        diff=CodePanel(STR, top=2.4, left=-5.8),
        new=CodePanel(ITEM, top=2.4, left=-5.8),
        note=_txt("the code barely changes", 30, Palette.WRITE)
        .move_to([3.4, -2.6, 0]),
    )
def bounce(sb):
    """The orange drops onto the compiler lid over Stack<Apple>
    and bounces off: rejected before anything runs."""
    o = sb.o
    orange, wall = o["orange"], o["wall"]
    hit = [wall[0].get_center()[0],
        wall[0].get_center()[1] + 0.42, 0]
    sb.play(orange.animate(rate_func=rush_into).move_to(hit),
        run_time=0.5)
    sb.play(Flash(wall[0].get_center(), color=Palette.YES,
        flash_radius=0.8), Indicate(wall[0], color=Palette.YES),
        FadeIn(o["caught"], shift=LEFT * 0.3), run_time=0.5)
    sb.play(orange.animate(path_arc=-1.2, rate_func=rush_from)
        .move_to([0.2, 0.6, 0]).rotate(-0.5), run_time=0.7)
def apple_out(sb):
    col = sb.o["col"]
    sb.play(col.pop(to=[0.6, -1.8, 0], run_time=0.8))
    sb.play(FadeIn(sb.o["nocast"], shift=LEFT * 0.3),
        run_time=0.5)

def to_item(sb, k=1.0):
    """Each String line becomes its Item line, highlighted
    orange; the class line last."""
    o = sb.o
    d, n = o["diff"], o["new"]
    anims = [Succession(Transform(d.rows[i], n.rows[i],
        run_time=0.8 * k), Indicate(d.rows[i],
        color=Palette.WRITE, scale_factor=1.05,
        run_time=0.6 * k)) for i in CHANGED]
    sb.play(LaggedStart(*anims, lag_ratio=0.6))
TIMELINE = """
attempt    GrowFromEdge(col, DOWN)                       | 0.7
declare    col.push("apple", color=Palette.NO)           | 0.6
parameter  Write(use.rows[0])                            | 0.9
apple      Create(wall[0]) ; fadein wall[1] ;
           pulse(col.label, Palette.NO)                  | 0.9
now        FadeIn(orange, shift=DOWN * 0.3) ;
           FadeIn(use.rows[1], shift=RIGHT * 0.2)        | 0.6
-          call bounce
compiler   pulse(caught[0], Palette.YES)                 | 0.9
runs       Indicate(wall[0], color=Palette.YES)          | 1.0
pops       FadeOut(caught) ; FadeOut(orange)             | 0.4
-          call apple_out
that's     FadeOut(nocast) ; FadeOut(col) ;
           FadeOut(wall) ; FadeOut(col.popped) ;
           FadeOut(use.rows)                             | 0.5
-          FadeIn(rule, scale=1.1)                       | 0.6
welcome    pulse(rule, Palette.YES)                      | 1.0
avoid      pulse(rule, Palette.NO)                       | 1.0
compile-time#2 FadeIn(you, shift=UP * 0.3)               | 0.6
run-time#2 FadeIn(users, shift=UP * 0.3)                 | 0.6
users      Indicate(users[0], color=Palette.NO,
           scale_factor=1.3)                             | 0.9
code       FadeOut(rule) ; FadeOut(you) ; FadeOut(users) | 0.5
-          diff.write(1.2) ; fadein note                 | 1.2
replace    call to_item
declare#2  Transform(diff.rows[0], new.rows[0]) ;
           diff.select(0)                                | 0.8
brackets   Indicate(diff.rows[0], color=Palette.GOLD,
           scale_factor=1.06)                            | 1.0
that's#2   pulse(note, Palette.WRITE)                    | 1.0
"""
```
