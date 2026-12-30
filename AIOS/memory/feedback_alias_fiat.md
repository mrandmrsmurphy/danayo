---
name: feedback_alias_fiat
description: The user may declare an alias by fiat, including by extending a simplification pattern
type: feedback
---

## Alias fiat declaration

Dual-source Wiktionary verification is the *default* check for `aliases:` entries, but the user retains fiat authority to declare an alias even when Wiktionary doesn't support it as a historical variant.

**Why:** On 2026-09-16 I removed `飩` from `characters/沌.md`'s aliases after en.Wiktionary/zh.Wiktionary confirmed 飩 is an unrelated character (only used in 餛飩/wonton, with its own real variants 肫/饨) rather than a variant of 沌. The user pushed back ("sometimes there can be fiat declarations") and added 飩 back themselves.

**How to apply:** Keep doing the dual-source verification and flag/report what the sources say — that check is still valuable and catches real mistakes. But if the user has already made the call (added it back, or says "I want it this way"), don't re-remove it a second time or re-litigate; treat it as an intentional vault-policy decision, not an error to keep fixing. See [[feedback_alias_parent_form]] for the related "alias = parent form" rule.

## Alias fiat extension

When a graphic simplification pattern (shinjitai, PRC simplified) replaces a component, the user may extend it by fiat: 2026-11-07, "旦 is the new form of 詹", so 詹 became an alias of 旦 and needs no page of its own (膽 → 胆 shows the pattern).

**Why:** keeps the vault from creating pages for obscure traditional phonetics, and matches how 胆 is analysed on Wiktionary (肉 + 旦).

**How to apply:** when a phonetic has no page and a simplified/shinjitai form stands in for it in a character's own analysis, propose aliasing it onto the stand-in; state the fiat plainly in the `## Aliases` subsection ("by Murphy's declaration, date") rather than citing Wiktionary. See [[feedback_alias_fiat]] and [[feedback_loop_builds_alias_section]].
