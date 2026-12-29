---
name: project-overnight-questions
description: Questions saved by the unattended loop for the user to answer later
type: project
---

# Overnight questions

The unattended loop does not stop to ask. It records each question here (batch, page, what was found, the choice to be made) and goes on. A page with an open question is left unstamped.

## Open

- **`chengyu/修飾先行`:** says Mandarin commonly postposes relative clauses; believed wrong, not yet checked against a source.
- **`chengyu/文音共決` vs `chengyu/声形和決`:** the first makes ruby mandatory without exception, the second lets it be dropped under constraint. Which is the rule?
- **Batch 1.001, `characters/麗`:** the page classes it 会意; https://en.wiktionary.org/wiki/麗 calls it a pictogram (a deer with antlers). Also `RI` / `うら` were not found in that page's Japanese readings (らい, れい only). Change the classification and readings, or keep? Page left unstamped (its alias 丽 stroke count was fixed).
- **Batch 1.001, `characters/下 (char)`:** `vietnamese` lists `xuống`, which neither Wiktionary nor hvdic gives as a reading of 下 (they give há, hạ). It is the native word for "down". Remove, or keep as a kun-like gloss?
- **Batch 1.001, `characters/世`:** classed 象形; https://en.wiktionary.org/wiki/世 calls it a variant of 枼 (the old form of 葉) with the tree removed, and gives the three-tens reading as the Shuowen's. Reclassify? `japanese_native` とし is a name reading (the kun is よ). Its alias 丗 is 4 strokes by Unihan, 5 on the page: which count?
- **Batch 1.002, `characters/労`:** the page says 会意 (abbreviated 熒 + 力, the traditional Shuowen analysis); https://en.wiktionary.org/wiki/勞 gives it as phono-semantic, with a different phonetic. Change `graphemic_classification`, or keep? Unstamped.
- **Batch 1.002, `characters/鑽`:** `korean_native` 끌 found in no source opened (Wiktionary gives 찬 only). Supply a source or a replacement? Unstamped.
- **Batch 1.002, `characters/叢`:** alias stroke counts for 菆 (12) and 藂 (17) disagree with Unihan's 14 and 20, which count 艸 as six; 菆 counted the Japanese way would be 11. Also `japanese` SU is not in Wiktionary's readings (ず, そう, ぞう) and `korean_native` 떨기 is unconfirmed. Unstamped.
- **Batch 1.002, `characters/亜`:** `japanese` ATSU and OU are commented out on Wiktionary's 亜 page. Remove? Unstamped.
- **Batch 1.002, `characters/専`:** `japanese_native` ほしいまま not among Wiktionary's readings (もっぱら). Remove? Unstamped.
- **Batch 1.003, `characters/両 (char)`:** `japanese_native` てる is not among Wiktionary's readings for 両; `cantonese` loeng2 versus compounds' loeng5 is still the old open sense split. Unstamped.
- **Batch 2.001, `words/十分` and `words/套`:** each names a lexipedia domain (Time; Containers) whose page does not link the word. Add the links on those pages, or drop the placement? Unstamped. 套 also has long claims not yet source-checked.
- **Batch 2.001, `words/柊木`:** its Treeworld source sits behind a bot check I did not pass, and "flowers from October to December" was not confirmed (English Wikipedia says autumn). Unstamped.
- **Tier 4, chengyu Cultural Notes (affects most chengyu):** the quotations on 21 of 22 tier-4 pages were re-matched to their linked sources (重文軽武's 二刻拍案驚奇 reading site no longer opens). But their Cultural Notes make uncited claims about how Chinese, Japanese, Korean and Vietnamese use the idiom, and `checklist_chengyu.md` asks for a note per language. Cut what cannot be sourced (leaving some languages unaddressed), or keep it pending a source? None stamped. The same applies to the 12 coinages stamped earlier in the evening, whose general background remarks were not checked.
- **hvdic refused access at about 01:01 on 2026-12-27** ("truy cập của bạn đã bị từ chối"). No more requests are being sent to it; the site gives thivien.contact@gmail.com for questions. Pages stamped after that check Vietnamese against Wiktionary only and do not cite hvdic. The 490 stamped before it had all loaded their hvdic page.
- **`陳` classification:** `graphemic_classification` says 会意, but Wiktionary analyses it as 阜 + phonetic 東 (形声). The note now says so; change the field?
- **Vocabulary for "exponentiation":** a note on `乗` listed 累乘 / 冪乗 / 指数乗 as candidates, none created. Which, if any? (The note was removed from the page.)
- **藉 is listed as an alias on two pages**, `借 (char)` and `謝`. Should it stay on both, or only one? (借 would be the natural home: Wiktionary gives 借 as the simplified form of 藉 "rely on".)
- **憤 phonetic:** `graphemic_classification` says 奔, but the Wiktionary entry analyzes 憤 as 心 + 賁. The note now reports 賁; the field is unchanged. Should it become 賁?
- **串 pronunciation flag:** a note said "Pronunciation is altered", with no record of what was altered. The sentence was removed from the page. Is there an alteration you want documented?
- **㤅 is listed as an alias on both `愛` and `忌`:** Wiktionary gives it as the original form of 愛, and also as a form of 忌 (modal particle). Which page should keep it? I recommend 愛.
- **`characters/雷`:** classed 会意, but https://en.wiktionary.org/wiki/雷 gives the original 靁 as phono-semantic (雨 + phonetic 畾), and the note now says 会意. Change `graphemic_classification` to 畾? I recommend yes. Unstamped.
- **`words/檸檬`:** `vietnamese` is `chanh`, which Wiktionary glosses "lime"; the lemon is chanh vàng or chanh tây (https://vi.wikipedia.org/wiki/Chanh_vàng). Change the field to `chanh vàng`? I recommend yes. Unstamped.
- **`words/荷蘭`:** `korean` is 네덜란드, which Wiktionary marks as South Korean, while the field normally holds North Korean readings (화란 is the hanja-based name Wiktionary also lists). Keep 네덜란드? Unstamped.
- **`words/歯齦`:** its Korean field is 치간, built from `characters/齦`'s 간 (the "to gnaw" reading). The real Korean word for gum is 치은 (齒齦), and Wiktionary gives 齦 은 for "gum" and 간 for "to bite" ([Wiktionary 齦](https://en.wiktionary.org/wiki/%E9%BD%A6), [Korean Wikipedia 잇몸](https://ko.wikipedia.org/wiki/%EC%9E%87%EB%AA%B8)). Change the character page to 은 (and check its 諺文 칸 / 注音), or keep 간? Recommend 은. Unstamped this round.
- `沙悟浄`: vietnamese field is "Sa Ngộ Tĩnh", while Wikipedia Sha Wujing gives "Sa Ngộ Tịnh". Follow the 浄 character page, or change both to Tịnh? (Recommend: tịnh, if the character page allows.)
- `邪心`: english lists "selfish motive" (the Korean 사심 sense); no opened source on the page supports it. Keep the gloss or drop it? (Recommend: drop.)
- `遷移`: english lists "transition"; the opened sources give only "move, relocate". Keep or drop "transition"? (Recommend: keep if it is the intended Dan'a'yo sense.)
- **Characters still held (reading, 81):** `娃` `笭` `脆` `蹠` `霫` `柿` `妊 (char)` `潗` `虻` `竿` `䏜` `皀` `檬` `汎 (char)` `妥` `劭` `翏` `䒦` `例` `朮` `特` `尼` `嫡 (char)` `院` `印` `品 (char)` `䍃` `金 (char)` `浣` `嵐` `凍` `賄` `錆` `檸` `楊` `軋` `蹲 (char)` `紗` `賃 (char)` `諾 (char)` `嘱` `姫 (char)` `胆` `茎 (char)` `戻` `穂 (char)` `貝` `灯 (char)` `桌 (char)` `橙` `虚 (char)` `𦚖 (char)` `駄 (char)` `瀕` `曽 (char)` `第 (char)` `仮` `番 (char)` `杴` `鹸 (char)` `純` `駅 (char)` `廠` `缶` `喀` `諌` `瀧` `凄` `犠` `屿` `薬 (char)` `汚 (char)` `蛇 (char)` `辺` `𡈼` `𡿺` `鶏 (char)` `尽` `芸` `員` `豊`
- **Characters still held (Korean gloss, 2):** `妠` `唵 (char)`
- **Characters still held (component, 18):** `尖` `企` `阜` `垂` `或 (char)` `行 (char)` `朶` `須` `岳` `眉 (char)` `頁 (char)` `温` `畳 (char)` `覚` `南` `拿` `予` `用`
- `索引`: korean is 삭인, composed from 索 삭, but the real Korean word is 색인 ([Wiktionary 색인](https://en.wiktionary.org/wiki/%EC%83%89%EC%9D%B8)). Keep 삭인 and mention 색인, or give 索 the reading 색 for this word? Unstamped.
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
- 遺 (word): pos is 性詞 but the meaning (lose, leave behind) is a verb; change to 事詞?
- 貝 (character): korean is 배, but the usual Sino-Korean of 貝 is 패 (조개 패, checked at https://en.wiktionary.org/wiki/貝), which would also make 貝類 패류, not 배류; change?
- 誇 (word): pos is 性詞 but the meaning (boast, exaggerate) is a verb; change to 事詞?
- 玻璃版 and 玻璃: korean 유리판 / 유리 writes the reading of 琉璃; under 'compose, do not borrow' they would be 파리판 / 파리. Change?
- 大象: japanese is ゾウ (the reading of 象 alone); compose as たいぞう (or だいぞう)?
- 今日安: its mandarin, cantonese, japanese, korean and vietnamese fields hold each language's 'hello' (nǐhǎo is 你好, another spelling); keep these greetings, or compose from 今日安 (jīnrì'ān ...)? Page left unstamped. The same choice covers 今夜安 (good night) and 今晩安 (good evening), also left unstamped.
- 烏龍麺: japanese うどん and korean 우동 are the reading of 饂飩, another spelling; keep them as loan names, or compose from the characters (うりゅうめん, 오룡면)? Page left unstamped.
- 釈珈文尼: mandarin, cantonese, korean (석가모니) and vietnamese read 釈迦牟尼, while this spelling composes as Shìjiāwénní, 석가문니 (Wiktionary lists 釋迦文尼 as an alternative form). Keep the usual name, or compose? Page left unstamped.
- 杜選: the fields read 杜撰 (dùzhuàn, dou6 zaan6, ずさん, 두찬, đỗ soạn), but the page says 撰 is read with 選's sound. Compose (dùxuǎn, dou6 syun2, とせん, 두선, đỗ tuyển) or keep? Page left unstamped.
