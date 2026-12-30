---
name: loop-builds-alias-section
description: the character perfecting loop must build the ## Aliases section (plus Stroke/SKIP/Radical redirects) for every character with aliases; never stamp without it
metadata:
  type: feedback
---

A character with `aliases:` is not perfected until its `## Aliases` section exists, with the alias redirects on the Stroke, SKIP and Radical pages. The loop's purpose is to improve the automated process and documentation, not just to confirm fields.

**Why:** user, 2026-11-07, after I perfected 65 characters while writing "no `## Aliases` section yet (to-do)" on each: "we need to go back over all of the last 47 characters and redo them. This is what the slow, overnight perfecting loop is supposed to be doing: adding the alias section and conforming every character page to the standard."

**How to apply:** in each loop round, if the page has aliases, build the section before stamping. Method is in `checklist_characters.md`; the working script is `apply_alias.py` with `forms.py` in the session scratchpad, and could be promoted to AIOS/scripts. The loop also fixes mc_id (lowest rank among character and aliases). See [[feedback_loop_rules]] and [[feedback_loop_rules]].

**Wiktionary first, both pages (user 2026-11-07):** look up the character and the alias on Wiktionary, reading each page for the other (zh-forms alt, zh-see, Han simp, phonetic series, etymology); many aliases have no findable link, and then say so plainly. Rare Extension B glyphs get a bare mention only: aliases exist so a CJKV speaker can find what they were going to type. The user has tried this documentation before and been overwhelmed; the slow rollout is deliberate, and my first round was approved ("You did exactly right").
