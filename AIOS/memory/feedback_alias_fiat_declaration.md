---
name: feedback-alias-fiat-declaration
description: "aliases are usually Wiktionary-verified variants, but the user can fiat-declare an alias against source evidence"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 9f610e42-fd08-4202-8f1a-9ccbf1fdd048
  modified: 2026-09-17T02:04:41.601Z
---

Dual-source Wiktionary verification is the *default* check for `aliases:` entries, but the user retains fiat authority to declare an alias even when Wiktionary doesn't support it as a historical variant.

**Why:** On 2026-09-16 I removed `飩` from `characters/沌.md`'s aliases after en.Wiktionary/zh.Wiktionary confirmed 飩 is an unrelated character (only used in 餛飩/wonton, with its own real variants 肫/饨) rather than a variant of 沌. The user pushed back ("sometimes there can be fiat declarations") and added 飩 back themselves.

**How to apply:** Keep doing the dual-source verification and flag/report what the sources say — that check is still valuable and catches real mistakes. But if the user has already made the call (added it back, or says "I want it this way"), don't re-remove it a second time or re-litigate; treat it as an intentional vault-policy decision, not an error to keep fixing. See [[feedback_alias_parent_form]] for the related "alias = parent form" rule.
