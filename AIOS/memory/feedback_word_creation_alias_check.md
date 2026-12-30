---
name: feedback-word-creation-alias-check
description: "Before flagging a stand_in compound as a missing word, check the constituent characters' own aliases fields and search words/ under every variant form"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 172f3806-81a1-4e9b-8444-821787a94bc7
  modified: 2026-09-26T16:11:39.870Z
---

Before concluding that a character's `stand_in` compound doesn't exist as a word file, search `words/` under every alias/variant form of each constituent character, not just the literal string stored in `stand_in`.

**Why:** Got this wrong twice in the same session (2026-07-17) before the user caught it. `鬚` (itself, self-referentially) cited `stand_in: 鬚髥` (using its own alias glyph 髥) — `words/鬚髯.md` already existed, complete, using the parent form 髯, which `鬚.md`'s own `## Words` section even already linked to; fixed by correcting the frontmatter to `stand_in: "鬚髯"` (confirmed via `git log`, corrected the file's original mislabeling of this character as "熨" — 熨's own `stand_in` has always correctly been 熨斗 and was never part of this bug). Same shape again with `屿`'s `stand_in: 島嶼` (using alias 嶼) — `words/島屿.md` already existed, using parent form 屿, and again `屿.md`'s own Words section already pointed at it correctly (still true as of 2026-09-26: `屿.md`'s `stand_in` reads `島屿`). Both times the actual bug was a `stand_in` field citing the alias instead of the canonical filename — a one-field typo that looked exactly like a missing word.

**How to apply:** Before starting real Wiktionary/WebSearch research to create a "missing" compound, do two cheap checks first: (1) does the constituent character's own `## Words` section already link to something suspiciously similar? (2) search `words/` for the compound built from each constituent's *aliased* forms too, not just its own filename. If a match turns up, the fix is a one-line `stand_in` correction (aliased form → parent form) plus a ruby/citation fix on the syllable page — not a new word file. See [[feedback_alias_parent_form]] for the underlying rule this mistake violates.
