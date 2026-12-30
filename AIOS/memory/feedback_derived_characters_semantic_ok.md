---
name: feedback-derived-characters-semantic-ok
description: "\"## Derived Characters\" on a character page includes semantic-only (会意) component relationships, not just phonetic (形声) ones — do not exclude a graphemic_classification hit just because it isn't phonetically related"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 1a88efeb-153e-453e-9410-c60f31c59f55
  modified: 2026-09-26T16:10:20.654Z
---

`## Derived Characters` on a character page (per `AIOS/checklists/checklist_characters.md`, currently around line 264/282, line numbers drift as the checklist is edited) covers **any** character that names this one as its `graphemic_classification` — phonetic *or* semantic component. It is not restricted to phono-semantic (形声) derivation.

**Why:** during the 2026-07-16/17 character-perfection `/loop` sweep, a wrong precedent formed: characters whose relationship to the parent was semantic-only (会意, e.g. 表 = 衣+毛 with 毛 purely semantic, no phonetic role) got excluded from the parent's Derived Characters and lumped into a "corpus-error class" alongside genuinely-wrong field values (e.g. 絹's real component is 肙, not 月 — 月 has *no* relationship to 絹 at all). The user corrected this directly: "derived characters" does not require phonological derivation, it's about character pages/components in general. This had already caused real gaps on already-"perfected" pages: 毛 (missing 表), 手 (missing 失 — no Derived Characters section existed at all), 木 (missing 集). All three fixed 2026-07-17.

**How to apply:** when a `graphemic_classification: X` hit turns up during the sweep, only exclude it if Wiktionary/research shows the named character has **no relationship at all** (phonetic or semantic) to the parent — i.e. the field itself is simply wrong (visual lookalike confusion, wrong etymology recorded), like 絹→月 or 翌→立. If the relationship is real but purely semantic (会意), it still belongs in `## Derived Characters`. See [[project_cranberry_transitivity]] for a related but distinct semantic-relationship check (that one is about `stand_in`/word creation, not character derivation).
