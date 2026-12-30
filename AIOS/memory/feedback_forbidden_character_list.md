---
name: feedback-forbidden-character-list
description: "When a phonetic/semantic component has no character page, check grammar/文法 - 98違法字.md before assuming it just hasn't been created yet"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: a1ae9ad4-0920-4ee3-8657-f6bc9a11554c
  modified: 2026-09-26T16:11:08.879Z
---

Before describing a pageless component (in a character's graphemic bullet) as simply "no character page of its own in this vault," check [[grammar/文法 - 98違法字]] — the vault's master list of permanently forbidden characters (355 as of this memory's writing 2026-07-22; grown substantially since via dedicated enrichment/wiki-cleanup passes, see an earlier note and an earlier note — check the file's own master-list count line for the current true number rather than trusting any number cited here). A component may lack a page not because it hasn't been gotten to yet, but because it's deliberately, permanently excluded by vault policy.

**Why:** Discovered while perfecting [[characters/祿]] — its phonetic component 彔 has no page, and the natural assumption (matching precedent from 丂, 㠯, 𠂤, 巤, 豖 earlier in the same session) was that it was just another not-yet-created component. But 彔 turned out to have its own entry in `文法 - 98違法字.md` (stroke count, SKIP code, radical, gloss, and even a "Descendants: 祿, 緑, 録" note matching its real siblings) — confirming it will *never* get a page here, a stronger and different claim than "not yet."

**How to apply:** Whenever a character-perfection graphemic bullet needs to describe a pageless component, search `文法 - 98違法字.md` for that glyph alongside the usual alias/variant search (checking whether some other real character's `aliases:` field claims it, e.g. 丂→[[考]], 㠯→[[以]], 𠂤→[[堆]]). If it's on the forbidden list, cite that explicitly and link to the list entry rather than writing the generic "no character page of its own" phrasing — the forbidden-list case is worth flagging distinctly since it explains *why*, not just *that*.
