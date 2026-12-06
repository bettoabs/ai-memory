---
name: feedback_ask_dont_assume_design
description: When a design decision leaves a gap, ask about it; don't write my own guess into GAME_DESIGN.md.
type: feedback
---

When the user's design answer leaves a sub-case open, ask about that case (buttons) before writing it into the
design doc. Don't fill the gap with my own rule, even if I mention it afterwards.

**Why:** on 2026-12-06 (Dice Mage D6 "exact enemy intent") I added "enemy dice are rolled before the intent is shown".
The user corrected it: "if the opponent has a card that has randomness on it ... show the possible range instead of
showing the result of the dice roll."
**How to apply:** when recording a decision, list the edge cases it doesn't cover and ask them in the same
AskUserQuestion call. Code may use a `// TODO(design):` placeholder, but the design doc gets only the user's rules.

Related: [[project_dice_mage]], [[feedback_no_unasked_changes]], [[feedback_choices_as_buttons]]
