---
name: feedback_bopomofo_not_romanization
description: "This vault's canonical phonetic representation is 注音 (bopomofo), not 羅馬字 (romanization) — don't frame pronunciation checks/fixes around romanization as the primary reference"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 9f610e42-fd08-4202-8f1a-9ccbf1fdd048
  modified: 2026-09-16T11:02:22.555Z
---

Dan'a'yo is represented primarily in 注音 (bopomofo), not romanization. `羅馬字` is a secondary, derived transcription field — useful as a cross-check, but not the source of truth.

**Why**: user correction 2026-09-16, mid-Swadesh-audit, after several turns where fixes were narrated as "romanization typo" or "the table's 羅馬字 doesn't match" — framing 羅馬字 as the primary evidence of correctness. The actual fixes applied were fine (all Swadesh-table ruby fixes used `<rt>` tags with 注音, never romanization), but the explanatory framing was wrong: "we don't romanize, we use bopomofo."

**How to apply**:
- When checking or explaining whether a table ruby / word page is correct, lead with 注音 as the canonical identity, not 羅馬字.
- 羅馬字 can still be cross-checked for internal consistency (e.g. does it match the word's own 諺文/注音 per the vault's own coda-romanization conventions), but describe any resulting fix as correcting the 注音/ruby, not as a "romanization fix."
- In summaries to the user, avoid saying things like "the romanization was wrong" as the headline finding — say "the 注音 was wrong" or "the table's bopomofo didn't match."
