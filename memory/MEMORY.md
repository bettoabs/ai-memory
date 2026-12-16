# MEMORY — index (one line per memory; content lives in the linked files)

## ACTIVE RULES - CHECK FIRST
- **[Tests only after big changes](feedback_no_tests_for_content_tweaks.md) - full suite after big changes or a pile of small ones, not each change (said 2x)**
- [Ask before creating outside the project](feedback_ask_before_outside_project.md) - new folders/repos outside the game folder need a yes
- [No unasked changes](feedback_no_unasked_changes.md) - change only what was asked/agreed; e.g. camera needs a yes
- [Balance tests only when asked](feedback_balance_tests_only_when_asked.md) - no balance reports/simulations unasked; ask first if needed
- [Full paths](feedback_full_paths.md) - always give full paths (Assets/_Project/... or C:\...), never shortened ones
- **[UI never shifts](feedback_ui_never_shifts.md) - selecting/deselecting must not move other UI; reserve fixed space**

## FEEDBACK
- [Choices as buttons](feedback_choices_as_buttons.md) - offer options via clickable buttons (AskUserQuestion), not typed replies
- [Unity headless OK](feedback_unity_headless_ok.md) - may run Unity -batchmode to import/test; Unity makes the .meta files
- [Build module fixed](feedback_build_module_fixed.md) - no Windows Build Support checks in plans; fixed by reinstall
- [Ask, don't assume design](feedback_ask_dont_assume_design.md) - ask about gaps in a design answer; never write my own guess into the design doc
- [Shorten text, not layout](feedback_shorten_text_not_layout.md) - text overflows: shorter wording first, don't widen/reformat UI

## PROJECTS
- [ClaudeTest (Unity)](project_claudetest.md) - first Unity project; its memory is in GameDevMemory/
- [Ants (Unity)](project_ants.md) - game 2, Mravenci remake in C:\Unity Porjects\Castle Duel; GitHub bettoabs/castle-duel; memory in GameDevMemory/
- [Dice Mage (Unity)](project_dice_mage.md) - game 3, deck-builder in C:\Unity Porjects\Dice Mage; memory in GameDevMemory/

## REFERENCE
- [Lesson library](reference_lesson_library.md) - reusable gamedev lessons repo at %USERPROFILE%\gamedev-lessons
- [Android test phone](reference_android_test_phone.md) - Galaxy S23, USB debugging; adb install/launch/screenshot commands
