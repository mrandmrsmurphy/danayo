---
name: feedback-cc-finals-grouping
description: "On lookup/CC/finals/韻 X.md pages, group and label characters by the final only — never fold initial-driven spelling into the final bucket or its label"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 747ee718-3628-409f-8ed9-90c30ebe86a8
---

When building `lookup/CC/finals/韻 X.md` pages (the counterpart to `聲 X.md` initials pages), the grouping axis is the Dan'a'yo **final** only. Two related mistakes to avoid, both caught on `韻 屋三.md` (2026-07-10):

1. **Don't treat initial-driven glide spelling as a final-level exception.** Null/glide-initial characters (MC initial 以/j, 影/ʔ, etc.) fuse their glide into a single bopomofo vowel-letter (e.g. ⼜ = "yu") the same way they do on their own `聲 X.md` initials pages. If a character's only reason for a different-looking spelling (e.g. ⼜ㄎ vs plain ㄨㄎ) is that fusion, its real final is still the plain form — fold it into the main group, don't give it a separate bucket. Confirmed case: 育/郁 (null initials) spell `uk` as `⼜ㄎ`, but that's not an alteration of the final — belongs with the regular `ㄨㄎ` group.

2. **Never include the initial letter in a final-group's label**, even when a character genuinely does show an exceptional final. If a character has a *real* consonant initial and still shows an unexpected glide/final form, that IS a genuine final-level fact worth its own group — but the bucket label must be just the final substring (e.g. `⼜ㄎ`), not the initial+final concatenation (e.g. not `ㄙ⼜ㄎ`, even though that's the character's literal 注音). Confirmed case: 尗 (real initial 書/ɕ, spelled ㄙ) genuinely inserts the glide in its final — group label is `⼜ㄎ`, matching what the final actually is, not `ㄙ⼜ㄎ`.

**How to apply:** Before finalizing a finals page's Characters groups, check each non-majority entry's own `middle_chinese_initial` — if it's null/glide-type, the odd spelling is very likely initial-driven and belongs in the main group; if it's a real consonant, the odd spelling is a genuine final-level exception, but strip the initial letter from the group label regardless.
