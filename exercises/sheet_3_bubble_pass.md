# Sheet 3: One bubble pass (hard)

**Narration** (`ex3_bubble_pass.wav`, 20.2 s): "Four numbers, out of order. Compare the first two. Already in order. Next pair. Eight is bigger, so they swap. Last pair. Swap again. The biggest number is at the end."

| Word | Four | Compare | Already | Next | Eight | Last | Swap | The |
|---|---|---|---|---|---|---|---|---|
| Spoken at (s) | 0.20 | 3.27 | 5.64 | 7.88 | 9.91 | 13.25 | 15.30 | 17.78 |

**Obj**
- cards: four number cards in a row: 3, 8, 5, 2
- frame: a yellow frame around two neighbours

**Beats**
- Four → the cards appear, one after another
- Compare → the frame appears around the first two
- Already → the frame pulses
- Next → the frame moves to the middle pair
- Eight → the two cards in the frame swap places
- Last → the frame moves to the last pair
- Swap → the two cards in the frame swap places
- The → the frame leaves; the biggest card turns green and pulses

**Review**
1. At the end the row reads 3, 5, 2, 8.
2. Two cards never pass through each other.
3. The frame always holds exactly two places.
4. Only the 8 is green, and only at the end.

**Practises:** a helper used twice, a loop-free layout, and bookkeeping that can really go wrong.

**Before you code, answer on paper:**
- The frame stays while the cards move. So should it follow cards, or places?
- After the first swap, which card is `cards[2]`?
- The sheet doesn't say how two cards swap. What does Review line 2 allow?

Then open `solutions/solution_3_bubble_pass.md`.
