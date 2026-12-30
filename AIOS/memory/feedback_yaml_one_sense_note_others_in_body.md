---
name: yaml-one-sense-note-others-in-body
description: Word YAML reading fields hold the reading for the Dan'a'yo sense only; other languages' second readings for other senses go in the body, not the YAML
metadata:
  type: feedback
---

User decision 2026-12-24 on 朝 (Dan'a'yo "morning"): "the YAML can take only one, so go with the 'morning' sense there, but note them all in the body. D has only one sense and one sound per character allowed, but I know other languages don't honor that."

**Why:** Dan'a'yo allows one sense and one sound per character; Chinese, Japanese etc. have several readings per character tied to different senses. The word page's `mandarin`/`cantonese`/`vietnamese` fields must match the sense Dan'a'yo uses (朝 = morning: zhāo, ziu1, triêu, not cháo, ciu4, triều).

**How to apply:** when a headword's sources give different readings per sense, put the reading for the Dan'a'yo sense in the YAML and list the other readings and their senses in the Notes prose. Check the Dan'a'yo sense against the reading when perfecting a word; do not change the character page without asking. Related: [[feedback_one_sound_per_character]], [[feedback_cross_linguistic_field_convention]].

User decisions 2026-12-28:
- **Word follows sense** applies even against the character page (看 kān, 応 yìng, 着 zhuó, 長 cháng, 切 qiē, 両 loeng5, 佛 fó); the character page keeps its own reading.
- **Compose, don't borrow:** word reading fields read the page's own characters, as on their character pages, never another spelling's word (中性子 ≠ 中子, 予習 ≠ 預習, 病院 ≠ 醫院); the languages' real words go in Notes.

