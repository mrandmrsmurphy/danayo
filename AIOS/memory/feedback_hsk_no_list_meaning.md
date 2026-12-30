---
name: feedback-hsk-no-list-meaning
description: "Lookup/HSK/HSK No.md lists characters confirmed to have NO genuine HSK level, not ones that do — read the filename as \"HSK: No\""
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 87618801-dba6-4d9b-a9fe-541934762249
  modified: 2026-08-18T00:50:52.283Z
---

`Lookup/HSK/HSK No.md` is the checklist of characters confirmed to have **no** genuine HSK level (i.e. `hsk_level: 無` is correct for them). The filename is "HSK No" as in "HSK: No" (boolean), not "HSK Number." A character's *presence* on this list means its `hsk_level` should be `無`; *absence* means it genuinely does have some HSK level (look to `Old HSK N.md` files' plain numbered entries — not colon-count frequency entries — to find which level).

**Why:** During an earlier note-style character-perfecting work (2026-08-17, iteration 1918 on 凱), presence on this list was misread as confirming a genuine non-無 `hsk_level`, producing a wrong edit (凱's `hsk_level` wrongly left at `4`). Caught two iterations later (1920, on 腔) by cross-referencing known-good examples: 咸/桂 (both `hsk_level: 無`) are ON the list; 晨/站 (both genuine non-無 levels) are OFF it. 凱's error was then retroactively fixed to `無`.

**How to apply:** During any HSK-level verification step in the character-perfecting checklist, treat list membership as evidence FOR `無`, not against it. Cross-check `Old HSK N.md` files too — plain numbered entries (`825. [[X]]`) indicate genuine level membership; colon-count entries (`[[X]]: 2`) are frequency data only and are not reliable level indicators (established pattern, e.g. 曹, 凱, 腔).
