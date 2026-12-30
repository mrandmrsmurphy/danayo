---
name: feedback_reduplication_is_ideophonic
description: "Reduplication in Dan'a'yo is a grammatical/ideophonic derivation (diminutive, intensifier, iterative), not literal semantic doubling — don't flag a reduplicated word's real-idiom cross-linguistic fields as a bug"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 9f610e42-fd08-4202-8f1a-9ccbf1fdd048
  modified: 2026-09-15T23:46:18.612Z
---

Reduplication (重複) in Dan'a'yo is a productive **morphological/ideophonic process**, documented in `grammar/文法 - 05形態.md` §Reduplication — not a simple "repeat the meaning twice" compounding.

Per the grammar:
- Reduplicating a **noun** produces a **diminutive** (小辭): 弟弟 "little brother," 母母 "mommy," 女児女児 "little daughter" (since 女児 is inseparable, the whole word doubles).
- Reduplicating a **verb** produces **repetitive/habitual action**: 咬咬 "keeps biting," 走走 "to run about repeatedly."
- Reduplicating an **adjective** produces **maximum degree / emotional superlative**: 白白 "as white as possible."
- Some words (人人 "everyone") are already inherently doubled and cannot reduplicate again.

**Why this matters for word-page correctness**: a reduplicated word names a *derived sense* (diminutive, intensified, iterative), not the literal doubled meaning of its base character. Its cross-linguistic fields (`japanese`, `korean`, etc.) should therefore hold **each language's own real, idiomatic word for that derived sense** — e.g. 妹妹's japanese field correctly holds いもうと ("little sister," the real Japanese word), not some artificial doubled reading of 妹. This was flagged as a suspected "corpus contamination" bug during the 2026-09-15 word-sweep data-quality pass (see an earlier note) and the user corrected it: it's expected, correct behavior given reduplication's ideophonic nature, not an error.

**How to apply**: when auditing a reduplicated word page (any 字字 or XX形 form), do not flag its cross-linguistic reading fields as wrong just because they look like an unrelated "real word" rather than a compositional doubling of the base character's own readings — check first whether the word is a diminutive/intensifier/iterative derivation, and if so, a real idiomatic equivalent is exactly what's expected there.
