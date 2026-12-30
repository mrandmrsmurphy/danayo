---
name: feedback_alias_which_to_keep
description: Aliases are search handles; leave out rare Unicode-only forms and Wiktionary alt-form lists
type: feedback
---

## No unicode only aliases

When building a `## Aliases` section, drop any alias that is a rare Unicode-only form with no Wiktionary definition (and ⺈/龺/IDS strings). Remove it from `aliases:` too, instead of writing a section for it. Keep radical or variant search handles (麥, 亻, 儿, 厶, 勹), phonetic-only derivatives, and aliases that set `mc_id`.

**Why:** the user approved a prune on 2026-11-09 (93 aliases removed): "Group 1: remove all. Group 2: follow your description. Groups 3 and 4: leave as is." The loop had been adding dozens of these (天 alone had eleven).

**How to apply:** in the alias loop, skip these when specifying aliases and delete them from frontmatter. A prune script that also cleans leaves/stems lives in the session scratchpad only; rewrite it if needed. [[feedback_alias_default_weigh_sound]] [[feedback_alias_which_to_keep]] [[feedback_alias_tool_appends_skip]]

## Aliases purpose search not completeness

The purpose of an alias is to channel someone who types a character that is not part of the language to the helpful page. It is not to account for every character ever used. Wiktionary's `alt=` / "alternative forms" lists are rarely useful: most are ancient or very rare forms Unicode added for thoroughness, which are almost never used or searched (user, 2026-11-05).

**Why:** the vault does not need to cover the ~50,000 historical characters; aliases serve real typing and search.
**How to apply:** while perfecting a character, do not add or even mention Wiktionary alt-forms (噣 for 啄, 𠔌 for 谷, and so on) unless the form is a genuinely common traditional, simplified, shinjitai or well-known variant. Do not list "alternative forms not added" in loop reports any more. Add an alias only if people plausibly type it. Existing rare aliases the user already accepted stay. Related: [[feedback_trust_the_aliases]], [[project_character_aliases_section]].
