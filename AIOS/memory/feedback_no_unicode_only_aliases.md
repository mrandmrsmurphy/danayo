---
name: no-unicode-only-aliases
description: Rare Unicode-only aliases with no Wiktionary definition are not kept as aliases; phonetic-only and rank-driving aliases stay
metadata:
  type: feedback
---

When building a `## Aliases` section, drop any alias that is a rare Unicode-only form with no Wiktionary definition (and ⺈/龺/IDS strings). Remove it from `aliases:` too, instead of writing a section for it. Keep radical or variant search handles (麥, 亻, 儿, 厶, 勹), phonetic-only derivatives, and aliases that set `mc_id`.

**Why:** the user approved a prune on 2026-11-09 (93 aliases removed): "Group 1: remove all. Group 2: follow your description. Groups 3 and 4: leave as is." The loop had been adding dozens of these (天 alone had eleven).

**How to apply:** in the alias loop, skip these when specifying aliases and delete them from frontmatter. A prune script that also cleans leaves/stems lives in the session scratchpad only; rewrite it if needed. [[feedback_alias_default_weigh_sound]] [[feedback_aliases_purpose_search_not_completeness]] [[feedback_alias_tool_appends_skip]]
