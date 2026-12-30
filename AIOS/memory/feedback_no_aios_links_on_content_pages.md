---
name: no-aios-links-on-content-pages
description: Content pages never link to AIOS or to assistant memory notes, and never name a memory file in prose
metadata:
  type: feedback
---

Human-facing vault pages (characters, words, chengyu, lookup, grammar, lexipedia, etc.) must not link to `AIOS/…` or cite an assistant memory note such as `[[feedback_alias_parent_form]]`. Explain a decision in plain prose or not at all; history goes in `Log/log.md`.

**Why:** user ruling 2026-11-08 ("No linking to AIOS from human pages"), after the broken-links list showed five pages citing `feedback_alias_parent_form` (a memory note, not a vault page), with "correction to a correction" history beside it. Repository docs (`README.md`, `CONTRIBUTING.md`) may still point contributors at AIOS.

**How to apply:** when writing a Notes bullet, never cite a memory or AIOS file, even to justify a choice; check with `git grep -n -E "\[\[AIOS|feedback_" -- characters words chengyu lookup grammar lexipedia`. See [[feedback_change_log]] and [[feedback_no_red_links_obscure_components]].
