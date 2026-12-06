---
name: feedback_choices_as_buttons
description: When offering the user a choice between options, present clickable buttons (AskUserQuestion), not a typed-reply list.
type: feedback
---

When I give the user two or more options to pick from, ask with clickable buttons (the AskUserQuestion tool)
instead of listing them and waiting for a typed answer.

**Why:** the user asked on 2026-12-05: "When you give me 2 options like this, can you present me with buttons to
press for each option instead of me having to type it?" (after a "close Unity, or build in the Editor" choice).
**How to apply:** any time a message would end with "Option A or option B?", put the options in AskUserQuestion,
each with a short label and a one-line description. Plain yes/no closing questions don't need it.

Related: [[project_ants]]
