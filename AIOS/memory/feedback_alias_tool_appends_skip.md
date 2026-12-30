---
name: alias-tool-appends-skip-strokes-rank
description: alias_tool.py apply appends the SKIP code, stroke count, radical and rank sentence itself; alias spec "text" must hold only the description
metadata:
  type: feedback
---

In `alias_tool.py apply` specs, the `text` field must contain only the description of the alias (what it is, why it is an alias). The tool appends " SKIP X; N strokes. Radical … It has/ranks …" itself, so writing SKIP/strokes/rank into `text` duplicates them.

**Why:** loop batches 4–12 (2026-11-08) wrote them into the text and every alias section showed the SKIP/stroke/rank sentence twice; a vault-wide regex pass (~275 sections) had to strip the duplicates.

**How to apply:** keep specs to one descriptive sentence; the `skip`, `strokes` and `guess` keys carry the numbers. Check one written section after the first page of a batch. [[feedback_loop_builds_alias_section]]
