---
name: feedback_replace_english_with_gloss
description: In grammar chapters being moved into Dan'a'yo, where an English phrase is followed by a Dan'a'yo gloss in parentheses, delete the English words and the parentheses and keep the gloss — the stated goal is for the whole chapter to be Dan'a'yo one day
metadata:
  type: feedback
---

**Rule (user, 2026-10-02):** "The goal is to get it all into Dan'a'yo one day. Get rid of the English and the parenthesis when the D gloss exists." On `文法 - 03文字法` this removed 156 English phrases: "a phonetic transcription （音訓標）" → "音訓標"; "derived in regular fashion （規則的）" → "derived 規則的".

**How to apply:** English function words and frame sentences stay (as on 音韻論 — the sentence frame is translated later). Choose the span the gloss actually translates, which varies ("regular fashion" → 規則的 but "Visual uniformity across the script" → 文字視覚統一); include a leading article in the span; do not guess with a heuristic. When the gloss follows a different word than the one it translates (字形権威 after 単亜語), move it. Keep a parenthetical that is an annotation with no English before it (毎字明意）（一字一義）). Keep IPA/digit parentheticals. English text with no Dan'a'yo gloss is left alone. Glosses must have been vetted against `words/` first (ruby from word files).

The `.en.md` copy of a chapter stays English (reference copy) and is only corrected, not translated.
