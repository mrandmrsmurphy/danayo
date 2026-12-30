---
name: from-memory-notes-verify
description: Whenever a page is being updated or perfected and its Notes carry a "from memory" / "not re-checked" flag, search online, fix the claim to match the source, and delete the flag if verified
metadata:
  type: feedback
---

When updating or perfecting any page (word, character, chengyu, lexipedia), if its text contains a "from memory", "not re-checked" or "unverified" note, look the claim up online (Wiktionary first, then other sources). If the source confirms it, correct the text as needed and delete the note. If it cannot be confirmed, keep the note.

**Why:** User standing rule 2026-10-29. Such notes are placeholders for a check that was skipped, not permanent content. Examples: the Chinese state entries on `lexipedia/China.md`, the 山桃 botany, the unchecked Cantonese and Vietnamese readings.

**How to apply:** Make this part of every perfecting pass. Search `git grep -n "from memory\|not re-checked\|unchecked"` on the page and on the lexipedia entries it touches. Verify, then edit the claim and drop the flag in the same change. Related: [[feedback_vault_first_wiktionary_second]], [[feedback_fabricated_classical_citations]].
