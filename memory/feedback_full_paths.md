---
name: feedback_full_paths
description: Always give full paths (from Assets/ for Unity files, absolute for anything else), never shortened ones.
type: feedback
---

When pointing the user at a file or folder, give the full path: `Assets/_Project/Scripts/Core/Ants.Core`,
not `Scripts/Core/Ants.Core`. Outside the Unity project, give the absolute Windows path.

**Why:** on 2026-12-05 (Ants M0 checklist) I wrote `Scripts/Core/Ants.Core`. The user: "you should have
specified Assets/_Project/Scripts/Core/Ants.Core. From now on give me the full path to things."
**How to apply:** in every instruction, checklist and summary, write each path from the project root
(`Assets/...`) or as an absolute path, even if I named the parent folder a line earlier.

Related: [[project_ants]]
