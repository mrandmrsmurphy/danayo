---
name: feedback_character_sets_the_reading
description: A character's own file is the authority for its 羅馬字/諺文/注音; when a word or chengyu disagrees with its characters, fix the word/chengyu — never the character, even if sibling characters in the same rhyme class suggest the character is the outlier
metadata:
  type: feedback
---

**The character sets the reading/sound — that's a rule (user, 2026-10-02).** Word and chengyu `羅馬字`/`諺文`/`注音` are the direct concatenation of each constituent character's stored values. If they disagree, the *word/chengyu* is wrong.

**Why:** I found 朝鮮 and 朝鮮正音 reading 鮮 as ㄙ⼶ㄋ while `characters/鮮.md` stores ㄙ⼶ㄇ, noticed that every sibling character in 鮮's Middle Chinese rhyme class (仙, 線, 腺…) is ㄋ, and wrongly concluded the character file was the typo. User corrected: the character is the authority. Fixed 2026-10-02 by conforming 朝鮮, 朝鮮正音, 旗幟鮮明 and every ruby quoting them (15 files).

**How to apply:** never propose editing a character's reading to match its siblings or its word compounds. A character reading is changed only via the character-reading reconstruction process (see an earlier note) at the user's direction. When auditing, compare each word/chengyu to the concatenation of its characters and conform the word. Also see [[feedback_bopomofo_syllable_boundary_dot]].

**`hapax` tag (user insider info, 2026-10-02):** a character page tagged `hapax` was deliberately re-read onto a free syllable (鮮 is one: ㄙ⼶ㄇ instead of its rhyme-class ㄙ⼶ㄋ). So a reading that looks like an outlier among rhyme-class siblings on a `hapax` page is intentional — never "correct" it. 96 characters carry the tag (2026-10-02); words/chengyu built on them can be stale after the re-reading. Query, don't trust a recorded list: `git grep -l -P '^\s*-\s*hapax\s*$' -- characters`.

