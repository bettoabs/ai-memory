---
name: feedback_balance_tests_only_when_asked
description: Don't run balance reports/simulations after changes unless asked; if one seems needed, ask first.
type: feedback
---

Don't run balance tests (balance report, simulations) on my own after a change. Run them only when the designer asks;
if one seems necessary, ask first.

Designer's words (2026-12-07): "Stop running balancing tests every time I change something. Only run those if I ask
you too, or if you think is necessary you should ask me first."

**Why:** Claude ran the 1000-run balance report after the lanes rework and again after a small starter-deck edit
(Dice Mage, 2026-12-07), unasked.
**How to apply:** after a change, run the normal tests only (needed to verify code). Skip BalanceReport and other
simulations; offer "Want me to run the balance report?" instead when it would really help.

Related: [[feedback_no_unasked_changes]], [[project_dice_mage]]
