---
name: project-overnight-questions
description: Questions saved by the unattended loop for the user to answer later
type: project
---

# Overnight questions

The unattended loop does not stop to ask. It records each question here (batch, page, what was found, the choice to be made) and goes on. A page with an open question is left unstamped.

## Open

- **`chengyu/修飾先行`:** says Mandarin commonly postposes relative clauses; believed wrong, not yet checked against a source.
- **Batch 2.001, `words/柊木`:** its Treeworld source sits behind a bot check I did not pass, and "flowers from October to December" was not confirmed (English Wikipedia says autumn). Unstamped.
- **hvdic refused access at about 01:01 on 2026-12-27** ("truy cập của bạn đã bị từ chối"). No more requests are being sent to it; the site gives thivien.contact@gmail.com for questions. Pages stamped after that check Vietnamese against Wiktionary only and do not cite hvdic. The 490 stamped before it had all loaded their hvdic page.
- **`陳` classification:** `graphemic_classification` says 会意, but Wiktionary analyses it as 阜 + phonetic 東 (形声). The note now says so; change the field?
- **Vocabulary for "exponentiation":** a note on `乗` listed 累乘 / 冪乗 / 指数乗 as candidates, none created. Which, if any? (The note was removed from the page.)
- **藉 is listed as an alias on two pages**, `借 (char)` and `謝`. Should it stay on both, or only one? (借 would be the natural home: Wiktionary gives 借 as the simplified form of 藉 "rely on".)
- **憤 phonetic:** `graphemic_classification` says 奔, but the Wiktionary entry analyzes 憤 as 心 + 賁. The note now reports 賁; the field is unchanged. Should it become 賁?
- **串 pronunciation flag:** a note said "Pronunciation is altered", with no record of what was altered. The sentence was removed from the page. Is there an alteration you want documented?
- **㤅 is listed as an alias on both `愛` and `忌`:** Wiktionary gives it as the original form of 愛, and also as a form of 忌 (modal particle). Which page should keep it? I recommend 愛.
- `沙悟浄`: vietnamese field is "Sa Ngộ Tĩnh", while Wikipedia Sha Wujing gives "Sa Ngộ Tịnh". Follow the 浄 character page, or change both to Tịnh? (Recommend: tịnh, if the character page allows.)
- **Characters still held (reading, 81):** `娃` `笭` `脆` `蹠` `霫` `柿` `妊 (char)` `潗` `虻` `竿` `䏜` `皀` `檬` `汎 (char)` `妥` `劭` `翏` `䒦` `例` `朮` `特` `尼` `嫡 (char)` `院` `印` `品 (char)` `䍃` `金 (char)` `浣` `嵐` `凍` `賄` `錆` `檸` `楊` `軋` `蹲 (char)` `紗` `賃 (char)` `諾 (char)` `嘱` `姫 (char)` `胆` `茎 (char)` `戻` `穂 (char)` `貝` `灯 (char)` `桌 (char)` `橙` `虚 (char)` `𦚖 (char)` `駄 (char)` `瀕` `曽 (char)` `第 (char)` `仮` `番 (char)` `杴` `鹸 (char)` `純` `駅 (char)` `廠` `缶` `喀` `諌` `瀧` `凄` `犠` `屿` `薬 (char)` `汚 (char)` `蛇 (char)` `辺` `𡈼` `𡿺` `鶏 (char)` `尽` `芸` `員` `豊`
- **Characters still held (Korean gloss, 2):** `妠` `唵 (char)`
- **Characters still held (component, 18):** `尖` `企` `阜` `垂` `或 (char)` `行 (char)` `朶` `須` `岳` `眉 (char)` `頁 (char)` `温` `畳 (char)` `覚` `南` `拿` `予` `用`
- `海粛` (tsunami): 粛 stands in for 嘯, so its Mandarin and Cantonese follow 海嘯 while the japanese field is blank and Korean is 해일. Fill japanese with かいしょう (the reading of 海嘯), and give 嘯 its own character page instead of using 粛? Unstamped.
- `万乗`: Wiktionary reads 萬乘 wànshèng in Mandarin (乘 as "chariot" is shèng), while the page has wànchéng from 乗. Keep wànchéng, or change it? Unstamped.
- `灯`: the character page reads Korean 정, while the alias 燈 and ordinary Korean use 등. Keep 정 or change to 등? Unstamped.
- `没` (drown, sink): the word page has Mandarin méi, but for this sense Mandarin reads mò (méi is "not have"). Change to mò? Unstamped.

## 2026-12-28: tier 7 batches 7.045–7.115 need re-checking

My batch command filtered `wcheck.py` output to the headword and English lines, hiding the Wiktionary definitions (`S` lines) and old notes. Pages in batches 7.045–7.115 (about 1,400) were rewritten and stamped without my reading those definitions. Some sense and usage sentences may rest on old notes or recollection, and readings that `wcheck.py` reported as not found on Wiktionary (`MISS`) were often stated as fact. New batches are paused; re-checking starts at 7.045. Re-check completed 2026-12-28.

- 過量: the word page has Cantonese gwo3 loeng4; Wiktionary 過量 gives gwo3 loeng6. Change the word field, or keep it to match the 量 character page?
- 硬口蓋: the word and 蓋 character pages have Cantonese koi3; Wiktionary 硬口蓋 gives goi3. Keep, or change the word?
- 沈黙: the word and 沈 character pages have Cantonese sam2; Wiktionary 沉默 gives cam4 mak6 (sam2 is the surname reading). Change the word field, or the character page too?
- 軟口蓋: same 蓋 conflict as 硬口蓋 (page koi3, Wiktionary goi3).
- Japanese field with native readings: 69 one-character word pages hold the same kun reading as the character page's japanese_native (for example 膿 う, 遅 おく, 猫, 箸, 蟹), though the rule is the Sino-Japanese reading. Change them to on'yomi (膿 のう, 遅 ち), or keep native readings for words that stand alone?
- Same question for Korean: some word fields hold native words, for example 下顎 턱 (Sino-Korean 하악) and 三猿 세 원숭이.
- 烏賊: the Korean field is 오징어, which Wiktionary gives as squid in the South but octopus in North Korea. Keep it, or use the North Korean squid word or the Sino-Korean reading 오적?

### Answered 2026-12-28
Stamps stay; native readings become Sino readings; 沈 Cantonese cam4; 灯 Korean 등.

### Open
- Compounds with native or loanword readings: after the one-character pages and 下顎, 三猿, 烏賊, about 900 Japanese fields (青色 あおいろ, 石川 いしかわ, インターネット, element names) and several hundred Korean fields still differ from the character readings. Apply the Sino-reading rule to them too, or leave names, loanwords and native compounds as they are?
- 蚕: the character page has Korean 천 (the "earthworm" reading) and 諺文 잠; the word page has Korean 잠. Which is right?
- 提: the character page lists Vietnamese chề, dè, dề, nhè, re, rè but not đề, the usual Sino-Vietnamese reading (提案 is đề án), so `提案` reads chề án. Add đề as the first reading?

Answered 2026-12-28: compounds (change native compounds only); 過量/蓋 (keep); 提 (đề first); 没 (mò). Still open: 海粛, 万乗, 蚕.
- Mixed Japanese readings (about 170 compounds, part native and part Sino): 日曜日 にちようび, 七十 ななじゅう, 茶色 ちゃいろ, 豚肉 ぶたにく, 口紅 くちべに. You chose "native compounds only", so these are untouched. Change them too?

Answered 2026-12-28: mixed Japanese readings (leave them); 海粛 (かいしょう, keep 粛); 万乗 (keep wànchéng); 蚕 (잠). No questions open from this list.


Answered 2026-12-29 (chengyu Cultural Notes): keep the claims, stamp the pages, and list what needs a source, by language, in `chengyu/Sources Needed - Chengyu.md` (the user owns several books on chengyu). Apply to every chengyu pass from here.
