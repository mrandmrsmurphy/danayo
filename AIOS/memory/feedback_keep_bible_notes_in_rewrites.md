---
name: keep-bible-notes-in-rewrites
description: batch rewrites of word Notes must carry over Bible/Hebrew/Greek translation notes; check each page's old body before replacing it
metadata:
  type: feedback
---

Bible translation notes on word pages are valuable and must survive a rewrite, linked to Sefaria verse pages that were actually checked. See [[feedback_coopt_religious_terms]].

**Why:** the user's Bible translation work depends on them; batch 7.232 (2026-12-28) silently dropped the Hebrew notes on 過失 and 有罪 because the batch helper replaces the whole Notes section.

**How to apply:** before writing a batch, search every page in it for Hebrew letters, Greek, "Bible", "Biblical" and carry the note into the new text; after writing, compare the same terms against git HEAD. Use Python for Hebrew ranges, since `git grep '[א-ת]'` matches CJK bytes and gives false counts.
