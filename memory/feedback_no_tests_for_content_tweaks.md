---
name: feedback_no_tests_for_content_tweaks
description: Skip the full test run for data-only tweaks like renaming cards; test only real system changes.
type: feedback
---

The "run EditMode tests after every system change" rule is for system changes, not small content edits.
User (2026-12-14, after I held a 28-card rename waiting for tests): "You don't have to run full tests after every
small changes, we are just changing names here this shouldn't require full tests."

**Why:** waiting on Unity to close for a name change slowed things down for no real risk.
**How to apply:** renames, text, numbers in assets → commit and push without a test run (mention it wasn't run).
New code or rules → still run the tests.

Related: [[feedback_balance_tests_only_when_asked]], [[project_deckbuilder]]
