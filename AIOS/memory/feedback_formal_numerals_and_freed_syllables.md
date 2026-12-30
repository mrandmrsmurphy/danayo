---
name: formal-numerals-and-freed-syllables
description: "Anti-forgery (大寫) numerals must share the ordinary numeral's reading; how the `hapax` tag works and how a freed syllable slot gets reassigned"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 8ea07438-c9c0-4b2d-a111-b30a79dadb2e
  modified: 2026-10-09T17:28:40.741Z
---

Anti-forgery / financial numerals (壱 貳 参 肆 伍 陸 漆 捌 玖 拾 萬) are meant to be read exactly like the ordinary numeral they replace, so the ordinary numeral is fixed and the formal one follows it. 捌 was moved from ㄆㄚㄊ to 八's ㄅㄚㄊ (2026-10-09) for this reason; 拾 was likewise brought back to 十's ㄙㄧㄆ (2026-10-09) by correcting its MC initial from 船 to 禪 — Wiktionary gives 拾 and 十 identical Middle Chinese (是執切, 常 緝A三); this left ㄙㄜㄆ with 習 and 襲, so no syllable was emptied. 参拾/肆拾 are now homophones of 三十/四十 (callouts both ways).

**Why:** the user realised that giving 捌 a unique reading (making it a `hapax`, the sole bearer of its syllable) defeated its purpose as the financial form of 八. 幫-initial ㄆ/ㄈ outcomes are decided per character by polling daughter readings, so an odd ㄆ is documented, not necessarily right.

**How to apply:** the `hapax` tag on a character page means it is the only character on its syllable. When a syllable is freed, give it to whichever character most "wants to be a solo word" — a bound character (its `stand_in` is a compound) that is a high-frequency free word — not to a high-frequency character already doing fine (抜 got ㄆㄚㄊ over 別/鉢/叭/跋). Giving a character its own syllable makes it its own `stand_in`, so the character file is renamed `X (char).md` and a word `X.md` is created, with all links, `characters:` lists, rubies, lookup lists and homophone callouts updated.
