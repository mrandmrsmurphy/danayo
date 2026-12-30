---
name: forbidden-never-alias
description: A character listed in 文法 - 98違法字 is never an alias on a character or word page (user 2026-12-27)
metadata:
  type: feedback
---

A forbidden character never appears in `aliases:`, gets no `## Aliases` subsection and no `X --> main` redirect; it is listed only under `### Forbidden` on the lookup pages.

**Why:** ten had slipped in as aliases, and the user asked for them removed with a note so it doesn't recur (2026-12-27).

**How to apply:** check the `####` entries in grammar/文法 - 98違法字.md before adding any alias; `lint_characters.py` C5 enforces it. Related: [[feedback_alias_default_weigh_sound]].
