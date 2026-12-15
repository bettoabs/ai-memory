---
name: feedback_no_tests_for_content_tweaks
description: Don't run the full test suite after every change; only after big changes or a batch of small ones.
type: feedback
---

Run the full tests only after big changes or after several small changes have piled up, not after each one.
User, 2026-12-14 (a 28-card rename): "You don't have to run full tests after every small changes, we are just changing
names here this shouldn't require full tests."
User, 2026-12-14 (map island nudge, a small code change): "We don't have to run every test after every change, just
after big changes or lots of small changes."

**Why:** waiting for Unity to close (or asking the user to run the Test Runner) slowed small changes for little risk.
**How to apply:** small changes (renames, numbers, a small visual tweak, even small code) → add or update the test
if it's worth it, commit without running the suite, and say it wasn't run. Run the suite after a big system change,
or once several small changes have piled up since the last run; say so when it's time.

Related: [[feedback_balance_tests_only_when_asked]], [[project_deckbuilder]]
