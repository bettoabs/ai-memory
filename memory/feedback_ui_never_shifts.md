---
name: feedback_ui_never_shifts
description: UI elements must stay put when things are selected or deselected; reserve fixed space instead of letting layouts grow or shrink.
type: feedback
---

"Elements on the UI should not be shifted around when things are selected and deselected, the UI should stay
consistently in place unless the player moves it. UI auto adjusting looks buggy."

**Why:** 2026-12-15, Dice Mage's Purge tab: picking cards of all 3 rarities wrapped the Essence gain icons onto a second
row, and the left column squeezed and pushed everything above it up.
**How to apply:** give anything whose content changes with a selection (counts, gains, hints, status lines) a fixed-size
box sized for its largest content, keep it in the layout when empty (hide its content, not the box), and stop siblings
from shrinking. Check the worst case (everything selected) before saying it fits.

Related: [[feedback_shorten_text_not_layout]], [[project_dice_mage]]
