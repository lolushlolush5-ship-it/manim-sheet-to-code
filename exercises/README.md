# Practice sheets

Three direction sheets, from easy to hard, for the NaNo script video "From Direction Sheet to Manim Code". Each has its narration as a sound file, and a full solution. You need Manim Community v0.21 and LaTeX (for the numbers in sheet 2).

| Sheet | Level | What it trains | Solution |
|---|---|---|---|
| [1 Traffic light](sheet_1_traffic_light.md) | easy | five verbs, and a noun the sheet forgot | [solution](solutions/solution_1_traffic_light.md) |
| [2 The download](sheet_2_download.md) | medium | one value, two followers, an error helper | [solution](solutions/solution_2_download.md) |
| [3 One bubble pass](sheet_3_bubble_pass.md) | hard | a helper used twice, and real bookkeeping | [solution](solutions/solution_3_bubble_pass.md) |
| [The exam from the video](exam_stack_of_apple.md) | real sheet | steps 0 to 3 on a sheet we really used | in the same file |

## How to work
1. Read the sheet and do steps 0 to 4 on paper, with [the playbook](../PLAYBOOK.md) beside you.
2. Write your file in this folder, so `self.add_sound("ex1_traffic_light.wav")` finds the sound. Copy the word times from the sheet.
3. Render it: `manim -ql my_scene.py MyScene`.
4. Check every Review line on your own frames.
5. Only then open the solution. Yours can look different. What must match is the essence, the verbs and the Review.
