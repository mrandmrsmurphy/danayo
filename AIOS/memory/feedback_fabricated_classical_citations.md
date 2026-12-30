---
name: feedback-fabricated-classical-citations
description: "pre-perfection-era chengyu sometimes contain invented or misattributed classical quotations — verify every named citation, don't just trust the attribution"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 9f610e42-fd08-4202-8f1a-9ccbf1fdd048
  modified: 2026-09-26T16:45:45.238Z
---

11 pre-perfection-era chengyu (2026-02–03 cohorts) were found 2026-09-17 to contain classical quotations that were either fully invented or misattributed to the wrong source, presented with enough surrounding genuine content to look credible (e.g. a real line from a real poem, with an invented line blended in right next to it; a specific chapter-and-verse citation for a phrase that doesn't actually appear there). All 11 found were fixed the same day and re-verified 2026-09-26 as still correct, not reverted — this is a closed fix, not an open to-do.

**Why:** these aren't just formatting bugs — they're substantive accuracy defects that would mislead a reader into thinking a specific historical figure said something they didn't.

**How to apply going forward:** when perfecting any chengyu (or any page citing a classical quotation with a named source), don't just reformat the citation — verify it. Use web search against zh.Wikisource, ctext.org (note: ctext blocks scraping, use Wikisource or another source instead), or similar to confirm both (a) the quoted text actually appears in the named source, and (b) the source is what's claimed. If a quote can't be verified, either drop it or reframe the origin/claim to match only what can be honestly supported (e.g. downgrade a specific-text `origin` field to a period designation if the supporting citation collapses).

**Update 2026-10-04:** this is now a hard criterion in `AIOS/checklists/checklist_chengyu.md` (item 5 of the `date-last-perfect` criteria): every named citation must be verified against a primary text before a chengyu is stamped. A first check that day found 舎本逐末 had a correct quote under the wrong chapter label (趙策四, should be 齊策四). Verifying only citations is not grounds to restamp; leave `date-last-perfect` alone unless the whole page is perfected.

**Update 2026-10-06 — full citation sweep done:** every chengyu leaf was re-verified against primary text (2026-10-06, ~90 pages), so all 236 now carry a stamp of 2026-10-04 or later. Roughly half had a bad citation (invented quote, wrong work/chapter, a real quote whose four characters weren't in the cited text, or an unverifiable claim stated as fact). Method that worked: zh.Wikisource pages fetched with python urllib (the ctext/Wikisource full-text search is variant-character sensitive, so fetch the chapter page and match substrings), CBETA `cbdata.dila.edu.tw/stable/juans?edition=CBETA&work=T####&juan=N` for Buddhist texts, getbible API (`cut` = 和合本) for Bible, ctext for chapter pages. Where nothing could be verified the page now says so rather than guessing, and `origin` was changed to what was verified (or 未詳). Recurring failure patterns to look for in future chengyu: a famous story attached to an idiom whose four characters aren't in that passage; a quote with a plausible wrong chapter label; invented "Song-dynasty Chan record" lines; invented occurrence counts.
