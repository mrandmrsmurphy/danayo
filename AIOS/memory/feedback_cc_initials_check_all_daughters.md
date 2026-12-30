---
name: feedback-cc-initials-check-all-daughters
description: "When explaining a CC initial page's minority/exception outcomes, check Korean (and Cantonese/Vietnamese) readings, not just Mandarin, before calling something a poll-only exception"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 747ee718-3628-409f-8ed9-90c30ebe86a8
---

When writing the CJKV Evolution prose for `lookup/CC/initials/聲 X.md` pages, don't stop at Mandarin when trying to explain why a minority of characters landed on a different Dan'a'yo outcome than the majority.

**Why:** Caught mid-session on `聲 從.md` (2026-07-09): several characters (材/裁, 層) were mischaracterized as "unexplained poll exceptions" when their Mandarin readings (`cái`, `céng`) were actually aspirated all along — pinyin `c-` is aspirated /tsʰ/, `z-` is unaspirated /ts/, easy to misread at a glance. Separately, 就 and 聚 looked genuinely unaspirated in Mandarin (`jiù`/`jù`) but their Korean readings (both 취, aspirated ㅊ) fully explained the aspirated outcome — Mandarin alone would have wrongly called these unexplained. This mirrors the earlier finding on `聲 定` (定/錠 palatalize per Korean 정, not Mandarin/Cantonese).

**How to apply:** Before writing a line like "X has no daughter-language support, decided by poll alone," pull `mandarin`, `cantonese`, `korean` (and `vietnamese` if present) for every minority-group character and check whether *any* of them supports the outcome — not just Mandarin. Only characters where every checked daughter language disagrees with the assigned outcome should be called a genuine unexplained/poll-only exception. Remember pinyin aspiration is encoded in the letter itself (`b/d/g/z/j/zh` = unaspirated, `p/t/k/c/q/ch` = aspirated) — don't eyeball it, check the actual IPA value.
