---
name: feedback_word_alias_no_real_word
description: "A word file's `aliases` field must never list another word that itself has its own independent words/*.md file — aliases are for orthographic variants (simplified/traditional/old glyph forms) with no file of their own, not for synonyms. Backlog CLOSED 2026-09-28, 0 violations remain."
metadata:
  node_type: memory
  type: feedback
  originSessionId: 6cbba16a-c977-43bc-a118-bb10598151de
  modified: 2026-09-29T00:30:14.380Z
---

No `words/*.md` file's `aliases` list may contain a string that is itself the filename stem of another real, independent word file. `aliases` exists for orthographic variants of the *same* word (simplified/traditional characters, old variant glyphs) that have no page of their own — not for a different, separately-legitimized word that happens to be a near-synonym.

**Why**: found live 2026-09-28 — `words/火炎.md` listed `火焰` in its `aliases`, but `words/火焰.md` is a fully independent word with its own frontmatter, its own Dan'a'yo reading (⼶ㄇ vs. 炎's ㄝㄇ — genuinely different pronunciations, not spelling variants of one reading), and its own `stand_in` relationship to the character 焰. Treating it as a mere alias of 火炎 would have hidden a real, separately-perfected word behind another word's frontmatter. Fixed by removing `火焰` from `火炎`'s aliases (kept `火焔`, which has no file of its own and is a genuine variant). User correction: "No word should have another existing word as an alias."

**How to apply**: before adding anything to a word's `aliases` field, check whether `words/<that string>.md` exists. If it does, it is a separate word, not an alias — link to it in prose (like the 火焰/火炎 Semantic Range-style note now in both files) rather than folding it into `aliases`. This check should also run whenever perfecting or re-touching any word that carries an `aliases` field, not just when creating one.

**Backlog CLOSED 2026-09-28.** A vault-wide scan against the full `words/` filename inventory found 18 more live violations beyond the original 火炎 catch. All 19 total are now fixed, and a fresh comprehensive re-scan confirms **zero remaining violations**:
- `今朝安 → 早晨`, `海粛 → 津波`, `収集 → 聚集` (fixed in an earlier pass)
- `中国語 → 中文`, `卵白 → 蛋白`, `営養 → 栄養`, `囲棋 → 囲碁`, `妨害 → 妨碍`, `樹袋熊 → 袋熊`, `母母 → 媽媽`, `汎濫 → 泛濫`, `疲困 → 疲労`, `病院 → 医院`, `皆人 → 大家`, `系詞 → 繋辞`, `雰囲 → 雰囲気`, `麻雀鳥 → 麻雀`, `黄海 → 西海`

Two of these turned out to be more than a one-line strip:
- `妨害` had also been carrying `妨礙` (the traditional form of `妨碍`, not of `妨害`) — moved off `妨害` entirely (it was already correctly present on `妨碍`'s own aliases).
- `雰囲` had been carrying three items, but all three (`雰圍氣`/`氛囲気`/`雰囲気`) are actually 3-character forms belonging to `雰囲気`, not the 2-character `雰囲` — cleared `雰囲`'s aliases entirely and added the two genuine variants (`雰圍氣`/`氛囲気`) to `雰囲気`'s own aliases instead.

Every other case followed the established pattern: remove the real-word entry from `aliases`, add or adjust a cross-reference in prose instead. If this class of bug resurfaces, re-run the same check (compare every word's `aliases` entries against the full `words/` filename stem set) rather than assuming the list above is still current.
