---
name: forbidden-list-no-character-pages
description: A character with a characters/ page must not be on the 文法 - 98違法字 forbidden list; delete its entry
metadata:
  node_type: memory
  type: feedback
  originSessionId: a6a06417-38ec-402f-8420-d8a2d8de6780
  modified: 2026-11-08T02:50:07.596Z
---

If a character has an entry in the vault (a `characters/` page), it shouldn't be on `grammar/文法 - 98違法字.md`. Remove its block, and the Master List name.

**Why:** user ruling 2026-11-07, when 厠, 喊, 嘴, 瀬 and 腺 turned up as blank forbidden entries that already had pages; I had asked whether they were stale. A forbidden character cannot also be a character page.

**How to apply:** while working through the forbidden list, check each heading against `characters/X.md` and `characters/X (char).md`; if either exists, delete the block rather than fill it. Other rules for the same project: classes come only from the agreed list in `AIOS/scripts/forbidden_tool.py` (官话, 方言, 中国制造, 国字, 국자, 口訣, 異体字, 幽霊文字, 混乱); no replacement is implied by a Forbidden line; alias redirects belong under `### Aliases`, never `### Forbidden`. See [[feedback_forbidden_character_list]].
