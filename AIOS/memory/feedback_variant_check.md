---
name: feedback_variant_check
description: Before calling a character missing or writing a word, check aliases and variant spellings
type: feedback
---

## Variant character check

Before concluding a candidate word is blocked because one of its constituent characters "doesn't exist in the vault," check whether an existing character file already covers it as a variant glyph, listed in that file's `aliases:` field — not just an exact filename match.

**Why:** During the Geography.md sweep, 北冰洋/南冰洋 (Arctic/Southern Ocean) were skipped as blocked on a "missing" character 冰. In fact `characters/氷.md` already exists and lists `冰` as an alias (氷 is simply the Japanese shinjitai glyph for the same character as traditional 冰). The user caught this directly: "Isn't it just 氷 in Dan'a'yo?" The words were real and well-attested all along (Mandarin 北冰洋/南冰洋, Japanese 北氷洋/南氷洋, Korean 북빙양/남빙양, Vietnamese Bắc Băng Dương/Nam Băng Dương) — created as `北氷洋`/`南氷洋` using the vault's actual shinjitai filename.

**How to apply:** When a word-creation candidate seems blocked by a "missing" character, grep `characters/*.md` for that character appearing in any `aliases:` list before concluding it needs full character creation. This is especially likely for 氷/冰, 国/國, and other shinjitai/traditional pairs where the vault's base script (Japanese shinjitai) uses the simplified glyph as the primary file and files the traditional form as an alias.

## Variant word check

Before writing a new word file, check `words/` for the same compound spelled with a variant (shinjitai/traditional/simplified) form of either constituent character — not just whether the character itself exists. E.g. 每週 vs 毎週 (每 is an alias of 毎): I built and wrote a full 每週.md, only to find `words/毎週.md` already existed with nearly identical content, requiring a delete-and-merge cleanup.

**Why:** [[feedback_variant_check]] already covers checking a character's own `aliases:` list before concluding a *character* is missing — but that check doesn't automatically catch the word level, since a word can be searched/linked under either spelling. Same root cause, different layer.

**How to apply:** Before creating word X-Y, glob/grep `words/` for the compound spelled with any alias of X or Y (check each constituent character's `aliases:` field first). If a variant-spelled word file already exists, don't create a duplicate — instead add the searched-for spelling to that file's `aliases:` field and resolve the broken link to point at the canonical (alias-free) spelling.
