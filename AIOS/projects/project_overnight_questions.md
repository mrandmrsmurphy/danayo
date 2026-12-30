---
name: project-overnight-questions
description: Questions saved by the unattended loop for the user to answer later
type: project
---

# Overnight questions

The unattended loop does not stop to ask. It records each question here (batch, page, what was found, the choice to be made) and goes on. A page with an open question is left unstamped.

## Open

- **hvdic refused access at about 01:01 on 2026-12-27** ("truy cập của bạn đã bị từ chối"). No more requests are being sent to it; the site gives thivien.contact@gmail.com for questions. Pages stamped after that check Vietnamese against Wiktionary only and do not cite hvdic. The 490 stamped before it had all loaded their hvdic page.

## 2026-12-28: tier 7 batches 7.045–7.115 need re-checking

My batch command filtered `wcheck.py` output to the headword and English lines, hiding the Wiktionary definitions (`S` lines) and old notes. Pages in batches 7.045–7.115 (about 1,400) were rewritten and stamped without my reading those definitions. Some sense and usage sentences may rest on old notes or recollection, and readings that `wcheck.py` reported as not found on Wiktionary (`MISS`) were often stated as fact. New batches are paused; re-checking starts at 7.045. Re-check completed 2026-12-28.

- 過量: the word page has Cantonese gwo3 loeng4; Wiktionary 過量 gives gwo3 loeng6. Change the word field, or keep it to match the 量 character page?
- 硬口蓋: the word and 蓋 character pages have Cantonese koi3; Wiktionary 硬口蓋 gives goi3. Keep, or change the word?
- 沈黙: the word and 沈 character pages have Cantonese sam2; Wiktionary 沉默 gives cam4 mak6 (sam2 is the surname reading). Change the word field, or the character page too?
- 軟口蓋: same 蓋 conflict as 硬口蓋 (page koi3, Wiktionary goi3).
- Japanese field with native readings: 69 one-character word pages hold the same kun reading as the character page's japanese_native (for example 膿 う, 遅 おく, 猫, 箸, 蟹), though the rule is the Sino-Japanese reading. Change them to on'yomi (膿 のう, 遅 ち), or keep native readings for words that stand alone?
- Same question for Korean: some word fields hold native words, for example 下顎 턱 (Sino-Korean 하악) and 三猿 세 원숭이.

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

## 2026-12-29

- **109 blank `mc_id` pages:** none of these characters or their aliases is on `lookup/CC/CC 0000-3000` (top 4000). Some pages carry long-tail ranks above 4000 from a fuller source ranking. Where is that list? Or should these stay blank, or be set to 0 ("not present in the ranking")?
- **太平 (and 下龍):** `english` and the Vietnam lexipedia line call 太平 "a province and city of northern Vietnam", but Wikipedia says the province was merged into Hưng Yên on 12 June 2025 (effective 1 July) and calls the city a former city. Change to "former province and city"?
- **Vietnamese element names:** `羅倫金` holds Lawrenci, `美洲金` Americi, `西博金` Seaborgi; Wiktionary's translation tables give lorenxi, Amerixi/Ameriđi, sibogi. Keep the international spellings?
- **光州 and 得楽:** `words/光州` still glosses "Gwangju Metropolitan City" (merged away 1 July 2026), and 得楽's `english`/Vietnam line says "a province of the Central Highlands" (also predating a merger). Mark both as former?
