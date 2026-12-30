---
name: feedback-cantonese-field-spaced
description: word-page `cantonese` field is written with a space between syllables (cung1 fan6), never run together; normalised vault-wide 2026-12-26
metadata:
  node_type: memory
  type: feedback
---

The `cantonese` frontmatter field on word pages uses one space between Jyutping syllables (`cung1 fan6`, `daai6 hok6 jyun2`). 358 pages that ran the syllables together were normalised on 2026-12-26 after the user said "normalise them" (the question had said 29; the true count was 358, so recount before quoting a number).

**Why:** the other 6,000+ pages are spaced; the unspaced ones were an inconsistency, not a convention.

**How to apply:** when perfecting a word page, space any run-together Cantonese; the 院 reading is `jyun2` (the character page), not the changed-tone `jyun6-2`. Check with a regex for a digit followed by a letter in the field.
