---
name: memory-index
description: Standing memories about 武明帥 and how to collaborate on this vault.
type: reference
---

# Memory Index

Standing memories about 武明帥 and how to collaborate with him on this vault: who he is, his preferences, corrections he's given, and pointers to external systems. Read this at the start of every session.

**For who 武明帥 is and how he likes to work, start with [[AIOS/me.md|me.md]]** (the canonical profile, at the AIOS root — read it at the start of every session alongside this index).

For step-by-step workflow guides, see `AIOS/skill-index.md`. For ongoing project status, see `AIOS/projects.md`.

## Feedback
- [Change log](log-convention.md) — log every content change in `Log/log.md` in the same session, newest first, naming pages and authority (user: … / [AI]); history never goes on a content page (user 2026-11-06)
- [CLAUDE.md stays thin](memory/feedback_claude_md_stays_thin.md) — CLAUDE.md is a redirect-only index; new reference content goes into `AIOS/` (vault-structure.md, README.md, or a new file), no[...]
- [Character Notes format](memory/feedback_character_notes_format.md) — syllable link only on bullet 3, `(char)` suffix rules, blank `mc_id` when not in CC corpus
- [Character inclusion philosophy](memory/feedback_character_inclusion_philosophy.md) — when to alias a marginal character onto its phonetic parent vs. give it its own entry vs. mark it `名専[...]
- [English field format](memory/feedback_english_field_format.md) — `english` must be a YAML list, never semicolon-separated (breaks Bases queries)
- [Date era format](memory/feedback_date_era.md) — always BC/AD, never BCE/CE
- [Notes style: encyclopedic](memory/feedback_notes_style.md) — word Notes should be multi-paragraph: etymology, history, cross-linguistic comparison, semantic drift
- [Obsidian CLI usage](memory/feedback_obsidian_cli.md) — use `obsidian properties`/`property:read` for lookups; grep only for 注音 searches and file discovery
- [Stand-in note on word pages](memory/feedback_standin_note.md) — explicitly flag when a word legitimizes a bound character
- [Stroke/Radical link zero-padding](memory/feedback_stroke_link_format.md) — `Stroke 02` (2-digit), `Radical 085` (3-digit), never unpadded
- [Syllable completion on word creation](memory/feedback_syllable_completion.md) — unblocking a syllable means finishing its page in the same pass (ruby + date-last-perfect)
- [Session pacing](memory/feedback_session_pacing.md) — pause autonomous batch work at natural set boundaries (e.g. a completed syllable), not just at the end of the whole backlog
- [Word pronunciation derivation](memory/feedback_word_pronunciation_derivation.md) — 羅馬字/諺文/注音 = direct concatenation of `characters/` bound-form values; no sound-shift rules exis[...]
- [Idiom-component attestation](memory/feedback_idiom_component_attestation.md) — before calling a 2-char candidate "unattested," check if it's the head of a longer idiom, and check Japanese dic[...]
- [Conlang-original coinages](memory/feedback_conlang_original_coinages.md) — "unattested in real-world CJKV" isn't automatic grounds to skip; some terms are intentional Dan'a'yo-original coinag[...]
- [Variant character check](memory/feedback_variant_character_check.md) — before calling a character "missing," grep existing characters' `aliases:` for shinjitai/traditional variants (e.g. 氷/[...]
- [No redundant combined entries](memory/feedback_no_redundant_combined_entries.md) — before creating an N-character word, check if it's just two already-real shorter words composed transparentl[...]
- [Japan-rooted concept pedigree](memory/feedback_japan_rooted_concept_pedigree.md) — a Japan-rooted concept can still pass "more than Japanese pedigree" if another CJKV language reads the same [...]
- [Graphemic substitution words](memory/feedback_graphemic_substitution_words.md) — 代用字 words (e.g. 且爵 for 咀嚼): foreign-language fields carry the real target word's readings, 羅馬字[...]
- [Variant word check](memory/feedback_variant_word_check.md) — before creating a word, grep `words/` for the same compound spelled with a character alias (shinjitai/traditional) — don't dupli[...]
- [Translation kanbun origin](memory/feedback_translation_kanbun_origin.md) — old `translation/` pages were transcribed from a kanbun-style calligraphy piece; reversed word order and stray ㄹ's[...]
- [Homophone warning callout](memory/feedback_homophone_warning.md) — words with Dan'a'yo homophones need a `>[!warning] Homophones` callout after meta-bind-embed, before Notes
- [Character backlinks required](memory/feedback_character_backlinks.md) — when perfecting a word, update every constituent character's `## Words` section immediately; this is criterion 9 and ca[...]
- [Notes prose rules](memory/feedback_notes_prose_rules.md) — keep stand-in and dual-source notes; drop kwin, no-homophone and sweep/changelog commentary; every link must resolve (`../` prefix)
- [Lexipedia semantic differentiation](memory/feedback_lexipedia_semantic_differentiation.md) — lexipedia placement is now a required (2026-09-18+, prospective-only) checklist criterion; D-specific sense[...]
- [Cranberry/transitivity](memory/feedback_cranberry_transitivity.md) — #cranberry marks a shared stand_in only when both characters mean literally the same thing; can also license overriding MC[...]
- [Element-abbreviation characters](memory/feedback_element_abbreviation_characters.md) — a character's "abbreviation for [element]" note (e.g. 多→gadolinium) is a permanent character-level f[...]
- [Word bug taxonomy](memory/feedback_word_bug_taxonomy.md) — internal-reading bugs (羅馬字/諺文/注音 concatenation drift) vs. cross-linguistic-field bugs (native gloss/unrelated word sub[...]
- [Affix naming & productivity tiers](memory/feedback_affix_naming_and_productivity.md) — `－X.md` (U+FF0D) word file = fully productive affix; semi-productive = character-page note only; every fullwidth-hyphen word gets an ASCII `-` alias; pos 派生辞 decided; 物/事 pages, 接頭辞, semi-notes, case-stacking ban done

## Reference
- [UL family structure](memory/reference_ul_family_structure.md) — Dan'a'yo is the flagship of the Universal Languages project; sibling vaults (UL, middle-semitic) and inter-vault rules: `AIOS/facts.yaml` reportage + dated request notes in the target's `AIOS/`

## Notes brought in from outside memory (2026-12-30)

- [loop rules](memory/feedback_loop_rules.md) — how to run a /loop sweep
- [memory lives in aios](memory/feedback_memory_lives_in_aios.md) — all memory lives in AIOS/, none outside
- [broken links list](memory/feedback_broken_links_list.md) — `broken links output.md` is regenerated, unstable, low priority
- [affix policy pointer](memory/feedback_affix_policy_pointer.md) — Productive/semi-productive affix policy and `－X.md` (fullwidth hyphen U+FF0D) word-file convention live in the vault's AIOS memory, not here
- [alias default weigh sound](memory/feedback_alias_default_weigh_sound.md) — Broken-link triage: default to aliasing, minimize new character pages, and choose the alias parent on sound as well as meaning
- [alias fiat declaration](memory/feedback_alias_fiat_declaration.md) — aliases are usually Wiktionary-verified variants, but the user can fiat-declare an alias against source evidence
- [alias fiat extension](memory/feedback_alias_fiat_extension.md) — user may extend shinjitai/simplification patterns by fiat, e.g. 旦 declared the new form of 詹 and added as its alias
- [alias parent form](memory/feedback_alias_parent_form.md) — When a character is recorded as an alias of another, the parent is the real entry — never create a separate page, cite the alias, or spell a word's own title with it
- [alias tool appends skip](memory/feedback_alias_tool_appends_skip.md) — alias_tool.py apply appends the SKIP code, stroke count, radical and rank sentence itself; alias spec "text" must hold only the description
- [aliases purpose search not completeness](memory/feedback_aliases_purpose_search_not_completeness.md) — Aliases exist to catch characters people actually type; Wiktionary "alternative forms" that are ancient Unicode-completeness entries are not wanted
- [bopomofo not romanization](memory/feedback_bopomofo_not_romanization.md) — This vault's canonical phonetic representation is 注音 (bopomofo), not 羅馬字 (romanization) — don't frame pronunciation checks/fixes around romanization as the primary reference
- [bopomofo syllable boundary dot](memory/feedback_bopomofo_syllable_boundary_dot.md) — The \"·\" separator in multi-syllable 注音 (Bopomofo) strings marks a genuine syllable-boundary fork — full vault-wide audit COMPLETE 2026-09-28 (words + chengyu, 0 remaining issues except confirmed long-vowel exceptions, currently 3 known: 区域/懐疑/懐孕); read for methodology if this ever needs re-running
- [cantonese field spaced](memory/feedback_cantonese_field_spaced.md) — word-page `cantonese` field is written with a space between syllables (cung1 fan6), never run together; normalised vault-wide 2026-12-26
- [cc finals grouping](memory/feedback_cc_finals_grouping.md) — On lookup/CC/finals/韻 X.md pages, group and label characters by the final only — never fold initial-driven spelling into the final bucket or its label
- [cc initials check all daughters](memory/feedback_cc_initials_check_all_daughters.md) — When explaining a CC initial page's minority/exception outcomes, check Korean (and Cantonese/Vietnamese) readings, not just Mandarin, before calling something a poll-only exception
- [change log](memory/feedback_change_log.md) — Every content change in the vault is logged in Log/log.md in the same session, newest first; history never goes on a content page
- [character sets the reading](memory/feedback_character_sets_the_reading.md) — A character's own file is the authority for its 羅馬字/諺文/注音; when a word or chengyu disagrees with its characters, fix the word/chengyu — never the character, even if sibling characters in the same rhyme class suggest the character is the outlier
- [check frontmatter after bulk edits](memory/feedback_check_frontmatter_after_bulk_edits.md) — A bulk edit on 2026-10-20 silently dropped `aliases:` lines from 800+ word pages; after any bulk frontmatter edit, parse the YAML and compare keys
- [chengyu sources needed list](memory/feedback_chengyu_sources_needed_list.md) — Unsourced chengyu claims stay on the page, page gets stamped, and the claim goes on a by-language to-do page
- [cite sources with links](memory/feedback_cite_sources_with_links.md) — Every quotation or fact checked online gets a link to the exact page opened, written into the page itself, so later passes do not re-litigate it
- [coinage checklist during unrelated task](memory/feedback_coinage_checklist_during_unrelated_task.md) — Coining a new word as a side effect of an unrelated task (e.g. fixing a broken grammar-doc link) still requires the full word-creation checklist, especially lexipedia placement before date-last-perfect
- [composed readings keep and note](memory/feedback_composed_readings_keep_and_note.md) — Unattested composed readings (no opened source attests them) stay unchanged, get a plain note in Notes, and are not raised one by one in the report
- [coopt religious terms](memory/feedback_coopt_religious_terms.md) — Bible translation pillar - Dan'a'yo's Christian vocabulary freely adopts other religions' terms (Buddhist, Shinto) when the vibe fits
- [cross linguistic field convention](memory/feedback_cross_linguistic_field_convention.md) — Word-page japanese/korean frontmatter fields hold the Sino-Xenic bound-form reading, not the real native word — don't flag the mismatch as a bug
- [daiyouji vs shakudaiji](memory/feedback_daiyouji_vs_shakudaiji.md) — 代用字 (substitute character, from Japanese) is the right name for writing a common character in place of a rare one (就 in 海就 for 海鷲); 借代字 is a different, cranberry-like concept (bound characters like 鳳凰) — the vault wrongly used 借代字 for both until 2026-10-02
- [derived characters semantic ok](memory/feedback_derived_characters_semantic_ok.md) — \"## Derived Characters\" on a character page includes semantic-only (会意) component relationships, not just phonetic (形声) ones — do not exclude a graphemic_classification hit just because it isn't phonetically related
- [fabricated classical citations](memory/feedback_fabricated_classical_citations.md) — pre-perfection-era chengyu sometimes contain invented or misattributed classical quotations — verify every named citation, don't just trust the attribution
- [forbidden character list](memory/feedback_forbidden_character_list.md) — When a phonetic/semantic component has no character page, check grammar/文法 - 98違法字.md before assuming it just hasn't been created yet
- [forbidden list no character pages](memory/feedback_forbidden_list_no_character_pages.md) — A character with a characters/ page must not be on the 文法 - 98違法字 forbidden list; delete its entry
- [forbidden never alias](memory/feedback_forbidden_never_alias.md) — A character listed in 文法 - 98違法字 is never an alias on a character or word page (user 2026-12-27)
- [formal numerals and freed syllables](memory/feedback_formal_numerals_and_freed_syllables.md) — Anti-forgery (大寫) numerals must share the ordinary numeral's reading; how the `hapax` tag works and how a freed syllable slot gets reassigned
- [from memory notes verify](memory/feedback_from_memory_notes_verify.md) — Whenever a page is being updated or perfected and its Notes carry a "from memory" / "not re-checked" flag, search online, fix the claim to match the source, and delete the flag if verified
- [git grep no perl regex](memory/feedback_git_grep_no_perl_regex.md) — git grep's default regex engine (basic POSIX) does not support \\s/\\d/etc. Perl escapes — silently returns no match instead of erroring, causing false negatives
- [graphemic classification grep false positives](memory/feedback_graphemic_classification_grep_false_positives.md) — A loose grep for graphemic_classification citing character X (e.g. \"graphemic_classification: .*指\") can massively over-match — use an exact-anchor pattern instead
- [ho vs go naming](memory/feedback_ho_vs_go_naming.md) — Naming rule for terms: -法 names the rule/mechanism/method, -語 names the actual form or expression it produces
- [hsk no list meaning](memory/feedback_hsk_no_list_meaning.md) — Lookup/HSK/HSK No.md lists characters confirmed to have NO genuine HSK level, not ones that do — read the filename as \"HSK: No\"
- [keep bible notes in rewrites](memory/feedback_keep_bible_notes_in_rewrites.md) — batch rewrites of word Notes must carry over Bible/Hebrew/Greek translation notes; check each page's old body before replacing it
- [keep shared simplified shinjitai](memory/feedback_keep_shared_simplified_shinjitai.md) — When the simplified-Chinese form and the regular shinjitai coincide (e.g. 尽), keep that form as the headword; do not apply the Extended Shinjitai Rule to swap in a rarer variant (侭)
- [korean reading north](memory/feedback_korean_reading_north.md) — Dan'a'yo always uses North Korean (문화어) hanja pronunciation for the korean field, never South Korean 두음법칙-shifted forms — a permanent, vault-wide rule
- [kwin final l equals d](memory/feedback_kwin_final_l_equals_d.md) — For kwin purposes, a Korean final ㄹ counts as equivalent to a final ㄷ (e.g. 諺文 삳 matches korean 살) and 읫 counts as 의 (user 2026-10-29), so don't flag such mismatches as kwin errors
- [lexipedia gap assessment calibration](memory/feedback_lexipedia_gap_assessment_calibration.md) — don't over-hedge a lexipedia word placement as 'not a perfect match' when it substantially answers the concept — user correction on 確信/confident
- [lexipedia report then wait](memory/feedback_lexipedia_report_then_wait.md) — For any lexipedia domain, give the evaluation report first and wait for an explicit \"go\" before changing anything; user must be at the helm
- [lints at end one clear next step](memory/feedback_lints_at_end_one_clear_next_step.md) — Don't narrate lint runs mid-task; run them silently at the end and end each turn with one clear question or \"done\"
- [log rollover 300kb](memory/feedback_log_rollover_300kb.md) — Standing rule: roll Log/log.md over to an archive file at about 300 KB, cutting at date headings
- [loop builds alias section](memory/feedback_loop_builds_alias_section.md) — the character perfecting loop must build the ## Aliases section (plus Stroke/SKIP/Radical redirects) for every character with aliases; never stamp without it
- [memory no history no stale pointers](memory/feedback_memory_no_history_no_stale_pointers.md) — memory files should not preserve historical narrative, and must never hardcode a specific instance of rapidly-changing state (like 'the current oldest file')
- [missing char check characters property](memory/feedback_missing_char_check_characters_property.md) — before creating a page for a "missing" character, check the word's `characters:` property and existing alias redirects; the filename often uses a rare form while the property already names the common stand-in
- [namesenji usable in compounds](memory/feedback_namesenji_usable_in_compounds.md) — A character with stand_in 名専字 is barred only from standalone use; it can appear inside ordinary compound words (72+ existing words do)
- [never link forbidden characters](memory/feedback_never_link_forbidden_characters.md) — Forbidden characters (違法字) are never linked, anywhere; character pages say "forbidden" in plain text without linking the list
- [no aios links on content pages](memory/feedback_no_aios_links_on_content_pages.md) — Content pages never link to AIOS or to assistant memory notes, and never name a memory file in prose
- [no kwin commentary](memory/feedback_no_kwin_commentary.md) — kwin is a bare boolean on word pages; never write Notes prose explaining or justifying a word's kwin value
- [no red links obscure components](memory/feedback_no_red_links_obscure_components.md) — Etymology notes write an obscure, non-existent component character as plain text, never a red [[link]]
- [no unicode only aliases](memory/feedback_no_unicode_only_aliases.md) — Rare Unicode-only aliases with no Wiktionary definition are not kept as aliases; phonetic-only and rank-driving aliases stay
- [notes keep vs drop](memory/feedback_notes_keep_vs_drop.md) — What to keep and drop in Notes prose — keep stand-in/legitimizing notes and dual-source confirmations; drop kwin, no-homophone and sweep/changelog commentary; links must never be broken
- [one at a time character format](memory/feedback_one_at_a_time_character_format.md) — When reviewing flagged characters (stand_in, readings, etc.), present ONE character per turn in the order the linter lists them, as: character / written value / my evaluation / proposed alternative — never a bundled table or multi-select
- [one sound per character](memory/feedback_one_sound_per_character.md) — cardinal rule - every character has exactly one sound; a word or chengyu may never read a character differently from its character page
- [rare char daiyouji over new pages](memory/feedback_rare_char_daiyouji_over_new_pages.md) — For a wanted word whose real characters are rare and absent from the vault, the user prefers a 代用字 compound (strip the 虫/鼠 radical or pick a homophone) over creating character pages; new pages only when a character is worth it (蟻, 獺)
- [read source definitions](memory/feedback_read_source_definitions.md) — Never filter wcheck.py output when perfecting words; read the S (source definition), N and MISS lines before writing
- [reduplication is ideophonic](memory/feedback_reduplication_is_ideophonic.md) — Reduplication in Dan'a'yo is a grammatical/ideophonic derivation (diminutive, intensifier, iterative), not literal semantic doubling — don't flag a reduplicated word's real-idiom cross-linguistic fields as a bug
- [replace english with gloss](memory/feedback_replace_english_with_gloss.md) — In grammar chapters being moved into Dan'a'yo, where an English phrase is followed by a Dan'a'yo gloss in parentheses, delete the English words and the parentheses and keep the gloss — the stated goal is for the whole chapter to be Dan'a'yo one day
- [secondary citations ok](memory/feedback_secondary_citations_ok.md) — Chengyu Source check may stand on secondary pages when no primary text is reachable online, as long as the page says so
- [sourcing open the page](memory/feedback_sourcing_open_the_page.md) — sourcing rule for the loop (user 2026-12-24) — external claims need opened pages; Dan'a'yo senses may cite internal vault documents (lexipedia, character pages)
- [split before coining](memory/feedback_split_before_coining.md) — When the Dan'a'yo text needs a term that decomposes into existing words, write it as two words instead of coining a compound — e.g. 無声音 → 無声 + 子音; only coin when no stem+head split exists
- [syllable placement override](memory/feedback_syllable_placement_override.md) — User will deliberately override strict Middle Chinese phonological derivation to keep a scaffolded syllable page non-empty, rather than let it go unattested
- [templatic opposite allowed](memory/feedback_templatic_opposite_allowed.md) — A word that is the clear template-opposite of an attested word (内側 beside 外側) may be coined by reasoning even if it is single-language on Wiktionary
- [todo list includes lexipedia yaml](memory/feedback_todo_list_includes_lexipedia_yaml.md) — User explicitly asked to always mention the pending lexipedia YAML property project when compiling a to-do list for them
- [tree naming x mu](memory/feedback_tree_naming_x_mu.md) — Trees are named X木 (not X樹, not bare characters); 兪木 = elm, 楢木 = oak
- [trust the aliases](memory/feedback_trust_the_aliases.md) — When in doubt about an alias on a character page, trust it — don't flag look-alike or \"different character\" aliases as oddities or ask to remove them
- [vault autocommits](memory/feedback_vault_autocommits.md) — The vault commits itself automatically at intervals ("vault backup" commits); never ask the user whether to commit
- [vault first wiktionary second](memory/feedback_vault_first_wiktionary_second.md) — Judge a word's meaning from the vault's own pages first and Wiktionary second; 爾 means \"yes\" in Dan'a'yo (like V vâng/ừ, J はい/ええ/うん, K 네/예/응)
- [vietnamese field verification](memory/feedback_vietnamese_field_verification.md) — Never trust a prior session's \"this vietnamese reading looks like contamination\" flag without re-verifying against hvdic.thivien.net — this vault's vietnamese fields legitimately mix Sino-Vietnamese and chữ Nôm readings
- [word alias no real word](memory/feedback_word_alias_no_real_word.md) — A word file's `aliases` field must never list another word that itself has its own independent words/*.md file — aliases are for orthographic variants (simplified/traditional/old glyph forms) with no file of their own, not for synonyms. Backlog CLOSED 2026-09-28, 0 violations remain.
- [word creation alias check](memory/feedback_word_creation_alias_check.md) — Before flagging a stand_in compound as a missing word, check the constituent characters' own aliases fields and search words/ under every variant form
- [word vs character](memory/feedback_word_vs_character.md) — When user says \"perfect X\" or \"do X\" with a bare character name, they mean the WORD file, not the character file.
- [yaml boolean gotcha](memory/feedback_yaml_boolean_gotcha.md) — Unquoted \"no\"/\"yes\" (and other YAML 1.1 boolean words) in frontmatter list fields silently become the boolean false/true, not the literal string — always quote them
- [yaml one sense note others in body](memory/feedback_yaml_one_sense_note_others_in_body.md) — Word YAML reading fields hold the reading for the Dan'a'yo sense only; other languages' second readings for other senses go in the body, not the YAML
- [yi tone sandhi frontmatter](memory/feedback_yi_tone_sandhi_frontmatter.md) — chengyu mandarin frontmatter uses 一's uninflected citation tone (yī), not the spoken tone-sandhi form; body Pronunciations section carries the sandhi-correct reading
- [cc open character oddities](projects/project_cc_open_character_oddities.md) — Character-file oddities found during the CC initials/finals pass and left unedited for the user to decide
- [character aliases section](projects/project_character_aliases_section.md) — New ## Aliases section on character pages (template 伝, 2026-11-04), rolled out gradually; mc_id = lowest rank among character and aliases
- [country lexipedia pages](projects/project_country_lexipedia_pages.md) — Moving lexipedia/China, Japan, Korea, Vietnam toward date-last-perfect under the country-pages exception; per-page status and the prefecture word batch
- [cranberry transitivity](projects/project_cranberry_transitivity.md) — #cranberry tags a shared stand_in only when transitivity holds (A=B=AB); homebase page is lookup/List of 連綿詞
- [icloud sync backlog](projects/project_icloud_sync_backlog.md) — This vault lives in iCloud Drive with a chronic large sync backlog — avoid plain filesystem scans, use git --cached instead
- [jinmeiyo alias alternatives](projects/project_jinmeiyo_alias_alternatives.md) — Jinmeiyō Not Done cleared 2026-11-04; alternative alias parents and later-coinage ideas the user said to remember
- [lexipedia yaml property](projects/project_lexipedia_yaml_property.md) — Structured `lexipedia:` YAML frontmatter property backfilled onto every word that already had a '- See [Domain]' Notes bullet; checklist_words.md updated; remaining scope tracked here
- [untracked files and grade rebuild](memory/reference_untracked_files_and_grade_rebuild.md) — Newly created vault files are invisible to git grep/ls-files until the auto-commit; build_grade.py needs a temp-index trick to include them
