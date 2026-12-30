---
name: feedback_notes_content
description: What to keep and drop in Notes prose, including no kwin commentary
type: feedback
---

## Notes prose rules

User rulings of 2026-10-21, given after a long perfecting loop had been stripping prose it judged to be "process commentary."

**Keep**
- **Stand-in / legitimizing note.** A word that is the `stand_in` of one of its constituent characters says so (see [[AIOS/memory/feedback_standin_note.md]]). This includes a single-character word that stands in for its own bound character. It is explanatory, not process commentary. Never delete it.
- **Dual-source confirmation.** A sentence that says a character's analysis or reading was confirmed in two sources (en.Wiktionary and zh.Wiktionary) is welcome on character pages. Keep it, and add it when it is true.

**Leave out**
- **`kwin` prose.** `kwin` is a bare boolean; verify the value but write no Notes sentence or paragraph explaining it.
- **"No homophones" remarks.** The absence of a homophone callout already says it. Do not add (or keep) a sentence saying a word has no homophones. A real homophone still gets the `>[!warning] Homophones` callout, and nothing more in prose.
- **Sweep / session history.** "This sweep," "already perfected," "awaiting its own turn," "now fully cross-linked," "added reciprocal callouts," "root-cause fix," "corrected," "formerly," "previously missing" and similar changelog or process sentences. State the fact, not how it was found or fixed.

**Links must resolve.** A broken link is never acceptable. From inside `characters/`, `words/`, `chengyu/` etc. every relative link to another top-level folder needs the `../` prefix (`../lookup/...`, `../syllables/...`, `../characters/...`, `../words/...`, `../lexipedia/...`). Check the target file exists before stamping.

**Why:** The loop deleted stand-in notes and dual-source confirmations that the vault wants, left broken links in pages it stamped, and kept adding "no homophones" lines.

**How to apply:** Before stamping a page, read its Notes for the three categories above, and run a link check on every `](...)` and `[[...]]` target in the page.

## Notes keep vs drop

User rulings 2026-10-21, after I had been deleting prose in the perfecting loop on my own judgment.

**Keep:** the word-page note that a word legitimizes (is the stand-in for) a character, including a single-character word for its own bound character; and "confirmed in en.Wiktionary and zh.Wiktionary" dual-source sentences on character pages ("confirming dual sources is nice").

**Drop:** `kwin` explanations (see [[feedback_notes_content]]), "no homophones" remarks ("not having a homophone note is plenty"), and "this sweep"/changelog/process sentences.

**Links:** a broken link is never fine. Notes links to other folders need the `../` prefix; check targets exist before stamping.

**Why:** In the last stretch of the loop I removed roughly 20 stand-in notes and roughly 8 dual-source clauses the vault actually wants (more may have gone in the earlier mass sweep), and ~140 stamped pages still had broken `lookup/…`, `syllables/…` links.

**How to apply:** When scrubbing Notes, only remove the three "drop" categories. Rules are written into AIOS/checklists/checklist_words.md and checklist_characters.md and AIOS/memory/feedback_notes_prose_rules.md. Related: [[feedback_replace_english_with_gloss]].

## No kwin commentary

`kwin` is just a boolean data point. Do not add commentary about it to a word page's Notes (no "kwin is false because 彼 is 브 against 피", no AND-rule explanations, no "kwin update" paragraphs).

**Why:** User said 2026-10-10, after ~25 loop firings of correlative/word pages each got a kwin-reasoning sentence, that "the words have led you down a rabbit trail." The value is derived from the characters; prose about it is noise.

**How to apply:** When perfecting a word, check the value is correct (AND of constituent characters, per [[feedback_kwin_final_l_equals_d]]) and fix the frontmatter if wrong, but write nothing about it in Notes. If an existing page already carries kwin commentary, leave it unless asked to strip it.
