---
name: feedback_cross_linguistic_field_convention
description: "Word-page japanese/korean frontmatter fields hold the Sino-Xenic bound-form reading, not the real native word — don't flag the mismatch as a bug"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 805594a0-6976-43f1-9d42-ede6eea69688
  modified: 2026-09-13T12:59:03.586Z
---

On `words/*.md` pages, the `japanese` and `korean` frontmatter fields hold the character's own **Sino-Xenic bound-form reading** (on'yomi / Sino-Korean), the same reading used for the character-level `japanese`/`korean` fields and for `kwin` comparison — consistent with how `mandarin`/`cantonese`/`vietnamese` are always the character's own reading. This is true even when the real, actually-spoken word for that concept in Japanese or Korean is a totally unrelated native word. Example: `words/我.md` ("I") has `japanese: が` (on'yomi) and `korean: 아` (Sino-Korean), even though real Japanese says われ/わたし and real Korean says 나/저 for "I" — confirmed as deliberate, not a bug, by checking the very next Swadesh word (`words/君.md`, "you") which shows the identical pattern (`japanese: くん`, `korean: 군`, vs. real あなた/너).

**Why:** Dan'a'yo's whole phonological system is built on a coherent Sino-Xenic layer across all five daughters (Middle-Chinese-derived), and `kwin` specifically measures whether Dan'a'yo's own derived pronunciation happens to coincide with that Sino-Xenic layer in Korean — not with the vernacular word. The real native equivalents (われ, 나, あなた, 너, etc.) are meant to be documented in the word's `## Notes` prose as cross-linguistic commentary, not put in the frontmatter fields.

**How to apply:** Before "fixing" a word-page `japanese`/`korean` field that looks unrelated to the real spoken word for that concept, check (a) whether it matches the constituent character's own on'yomi/Sino-Korean reading (if so, it's correct as-is), and (b) whether the Notes prose already documents the real native equivalent separately (if so, that's the intended design, not a gap). Only flag it as a genuine bug if it matches *neither* the character's own Sino-Xenic reading *nor* any real attested word — see [[AIOS/memory/feedback_word_bug_taxonomy.md]] in the vault itself for confirmed real instances of that class of bug.
