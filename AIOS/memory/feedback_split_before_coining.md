---
name: feedback_split_before_coining
description: When the Dan'a'yo text needs a term that decomposes into existing words, write it as two words instead of coining a compound — e.g. 無声音 → 無声 + 子音; only coin when no stem+head split exists
metadata:
  type: feedback
---

**Prefer two words to a coined compound (user, 2026-10-02).** On `文法 - 02音韻論`, a red link like 無声音 ("voiceless sound") is really "voiceless consonant", so write it as two ruby'd words, 無声子音 — don't coin the compound. The user's gloss: "we're really talking about voiceless consonants, so [[無声]][[子音]]".

**Why:** the semi-productive-suffix policy (see [[feedback_affix_naming_and_productivity]]) makes each `-音`/`-語` coinage an authority-reviewed decision, and many are better said with a head noun the vault already has. It also keeps the word inventory smaller.

**How to apply:** before proposing a coinage for a red link, test for a split into existing words: X音 meaning "X consonant" → X子音; "X stop" → X塞音 (塞音 is the vault's word for stop; also 声門塞音 not 声門閉鎖音); a stray 音 inside a longer term just drops (無声音歯擦音 → 無声歯擦音); use an existing near-synonym already on the page (拗音 → 介音). Coin only when no split exists (kept coined on 音韻論: 弾音, 流音, 内破音). Bold goes on the definition site, not the first incidental occurrence.

**Burst-mode system (user + assistant, 2026-10-02):** 破裂音 (plain outward plosive) / 入破音 (implosive, inward burst) / 喉破音 (ejective, throat burst). 入 not 内 because Japanese 内破音 means the *unreleased* stop (Chinese 內爆音 and Korean 내파음 do use 内 for the implosive, so it is a Japanese-only clash); Dan'a'yo's unreleased coda stop is 無放出無声塞音, and 内破音 is deliberately left unused. 放出音 (Japanese ejective) is avoided because 放出 is inside 無放出; 外破音 not used. The user does not take Chinese 爆. All three coined 2026-10-02; Dan'a'yo itself has no ejectives.

**Check the grammar chapters for an established term before listing a coinage (2026-10-02).** I listed 文末詞 and 終助詞 as coinings for "sentence-final particle" although `文法 - 04句法`, `06語用` and `97品詞` already use **語気助詞** (and `words/語気助詞.md` exists). Before proposing any term, `git grep` the grammar chapters (esp. 97品詞, 04句法, 05形態) and `words/` for the concept; the page's wording may simply be a source-language term that Dan'a'yo already replaced. Page text like "文末詞 (終助詞)" is the user's draft translation, not necessarily Dan'a'yo's settled term.

**Replacements applied to 音韻論 (2026-10-02)** after a check of the grammar chapters: 分界→境界, 子音群→子音連続, 下降調→下降, 初字→第一字, 単音節→一音節, 清塞音→無声塞音, 音節式→音節構造, 音節間同化→同化, 狭母音→高母音, 音位的→音位, 包摂的→包括, 調音法→発音方法. Pattern: the page had two words for one concept in several places (分界/境界, 子音群/子音連続, 音節式/音節構造), so unify on the one already in the vault. 放出 (and so 無放出 = 無 + 放出) is a real coinage the user wants.

**任意 → 随意 (2026-10-02):** the established-term check printed `synonym words present: ['随意', ...]` for 任意 and I still listed 任意 as a "real coinage" — `words/随意.md` ("optional, voluntary", modifier) already covered it across all five languages (Vietnamese *tuỳ ý*). **When the check lists a present synonym, open that word's page before calling the term a coinage.** 任意 stays uncoined; if ever wanted, define it as "at one's own free choice; arbitrary/any" (math/logic), distinct from 随意 "optional".

**Look up the compound's existing meaning before coining it (2026-10-02):** the chapter's 無類字 ("unclassified characters") collided with the real word 無類 = "peerless, unrivalled" (Vietnamese vô loại "worthless"). Before coining any new compound, check how each source language already reads that exact string. Replacement chosen: 未分類字 (未 + 分類 + 字); 表外字 was rejected because `joyo_level: 表外字` already means "outside the Jōyō list only".

**正体 dropped (2026-10-02):** coined for the chapter's 正体字 ("the standardized glyph") and then removed — the vault already has 正字 "correct character" (the chapter also uses 正字改革, 日本正字折衷), and the string clashes: 正体 = "natural shape or identity" (Japanese しょうたい), and 正体字 = the regular/traditional forms, which is *not* what Dan'a'yo's Shinjitai standard is. Chapter now says 正字. Third coinage (after 無類字, and the 任意→随意 case) caught by the pre-coin "existing meaning of this exact string" check — that check must run before the agents are launched, not after.
