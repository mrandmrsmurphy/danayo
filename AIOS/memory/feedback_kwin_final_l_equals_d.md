---
name: kwin-final-l-equals-d
description: For kwin purposes, a Korean final ㄹ counts as equivalent to a final ㄷ (e.g. 諺文 삳 matches korean 살) and 읫 counts as 의 (user 2026-10-29), so don't flag such mismatches as kwin errors
metadata:
  type: feedback
---

When comparing 諺文 to the `korean` field for `kwin`, a final ㄹ is treated as equal to a final ㄷ (Dan'a'yo writes MC -t as ㄷ, Korean reads it ㄹ). So 殺 with 諺文 삳 and korean 살 is correctly `kwin: true`.

**Why:** User correction 2026-10-03 after I wrongly flagged 殺 (`kwin: true`) as inconsistent.
**How to apply:** Before calling a kwin value wrong, normalize final ㄷ/ㄹ as the same; only other differences (initial, vowel, other finals) make kwin false. Related: [[feedback_korean_reading_north]].

**Sweep done 2026-10-09:** the user approved flipping all word pages that were kwin:false only because of the ㄷ/ㄹ final (100 words, plus the 3 fixed individually); each affected page with a Notes mention got a short "kwin update" paragraph. Character pages with the same pattern were not part of that approval and still carry kwin:false.

**Second exception, 2026-10-29:** 諺文 읫 counts as equal to korean 의 (倚 儀 椅 誼 議 are `kwin: true`). `AIOS/scripts/lint_characters.py` implements both rules.
