---
name: feedback-syllable-placement-override
description: "User will deliberately override strict Middle Chinese phonological derivation to keep a scaffolded syllable page non-empty, rather than let it go unattested"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 747ee718-3628-409f-8ed9-90c30ebe86a8
---

When a character's correct Middle Chinese derivation (same initial+final as an existing vault character, per [[AIOS/skills/skill_character_creation.md]]) would place it on a *different* syllable page than the one it was being created to justify, don't assume the mechanical derivation wins by default — ask. The user may choose to force the placement onto the target syllable anyway, treating the syllable page's continued existence as more important than strict phonological consistency for that one character.

**Why:** Evaluating `syllables/ㄌㄜㄇ.md` (2026-07-09), 懍 ("fear, awe") was the last of three candidate characters left to justify the syllable's existence. Its Guangyun fanqie (力稔切) gives MC initial l- + 侵-rhyme, which by the vault's own established rule (confirmed via 林/淋, both l+侵A) would derive to ㄌㄧㄇ, not ㄌㄜㄇ — colliding with the existing 林 page. Presented with "place at ㄌㄧㄇ as a homophone of 林" vs "force onto ㄌㄜㄇ anyway," the user chose to force it, explicitly to keep ㄌㄜㄇ non-empty rather than let strict derivation win.

**How to apply:** When a `lint Syllables` pass or new-character evaluation surfaces a similar mismatch (a candidate character's correct MC-derived syllable differs from the page it's meant to legitimize), surface the conflict and both options rather than silently either forcing the placement or silently redirecting it. If forced, document the exception explicitly in the character's own Notes bullet 3 (see `characters/懍.md` for the established phrasing pattern: state the mechanical derivation, name what it would actually predict, and say this was a deliberate exception).
