---
name: feedback_build_module_fixed
description: Don't add "check Windows Build Support module" steps to plans; the user fixed it by reinstalling Unity.
type: feedback
---

The partly-installed Windows Build Support module (lesson `pipeline/unity-build-fails-copying-windowsplayer-exe.md`)
is fixed on this PC. Don't put module checks in setup plans for this or future projects.

**Why:** on 2026-12-06 (Dice Mage Phase 0 plan) the user said: "The issue with the missing module have been fixed when
I re-installed the Unity editor, so let's not worry about that one anymore for this and for future projects."
**How to apply:** skip the Unity Hub module check. Only revisit if a build actually fails with that copy error.

Related: [[project_dice_mage]], [[reference_lesson_library]]
