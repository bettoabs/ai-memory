---
name: feedback_unity_headless_ok
description: OK to run Unity headless (batchmode) to import, generate .meta files and run tests when the Editor is closed.
type: feedback
---

Running Unity in `-batchmode` (e.g. `-runTests`) is allowed. Unity generating `.meta` files this way
is fine; hand-writing them is still not.

**Why:** on 2026-12-05 (Ants M0) the user answered "Yes, go ahead and run unity headless."
**How to apply:** after script changes, if the Editor is closed, run the tests headless and report the
result instead of only asking the user to check the Console. If the Editor is open, ask them.

Related: [[project_ants]]
