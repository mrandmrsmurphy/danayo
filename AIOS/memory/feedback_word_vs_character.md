---
name: feedback-word-vs-character
description: "When user says \"perfect X\" or \"do X\" with a bare character name, they mean the WORD file, not the character file."
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 3b8ff7d5-d56e-44aa-a763-bbaee7112826
---

When the user says "perfect 太", "do 改", "perfect 台", etc. — they mean the word file in `words/`, not the character file in `characters/`. Do not default to the character file. If a word file exists for that character, go straight to it.

**Why:** User has corrected this three times (太, 改, 台) — it is their consistent intent when perfecting single-character entries.

**How to apply:** On any "perfect X" or "do X" prompt where X is a single character: check `words/X.md` first and work on that unless the user explicitly says "character" or "char page."
