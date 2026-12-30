---
name: missing-char-check-characters-property
description: before creating a page for a "missing" character, check the word's `characters:` property and existing alias redirects; the filename often uses a rare form while the property already names the common stand-in
metadata:
  type: feedback
---

A character that shows up missing from a word/chengyu *filename* (嬌媚, 穹窿, 粗糙, 迦克敦, 酩酊) usually already has a stand-in in the word's `characters:` property (眉, 隆, 造, 珈, 丁). The fix is to rename the word to the stand-in form, keep the old spelling as a word alias, and record the rare character as an alias of the stand-in (代用字) with its Stroke N Aliases line — not to create a page.

**Why:** 2026-10-02 missing-character pass: 5 of 9 "missing" characters were alias cases; I proposed creating pages for 窿, 糙, 迦, 酊 before the user pointed to the property. Also check lookup redirects first (Hyōgai/Jinmeiyō already had 迦 --> 珈, 媚 --> 眉) and follow them; the user can also fiat the alias.

**How to apply:** only create a page (攫, 掩, 蛉, 詢 were real) when `characters:` itself names the character. When a word is renamed, its reading follows the stand-in character (糙→造 changed 粗糙 from ㄐㄛㄐㄛ to ㄐㄛㄑㄚㄨ and flipped kwin). `kwin` = (諺文 == korean field), so recheck it on every new character (蛉 령≠렁, 詢 순≠슌 are false). See [[feedback_alias_fiat_declaration]] and [[feedback_character_sets_the_reading]].
