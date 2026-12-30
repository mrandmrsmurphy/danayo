---
name: feedback-yi-tone-sandhi-frontmatter
description: "chengyu mandarin frontmatter uses 一's uninflected citation tone (yī), not the spoken tone-sandhi form; body Pronunciations section carries the sandhi-correct reading"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 9f610e42-fd08-4202-8f1a-9ccbf1fdd048
  modified: 2026-09-17T04:46:11.530Z
---

For chengyu beginning with 一 (yī, "one"), the frontmatter `mandarin` field uses the uninflected citation tone (yī) glued together with no spaces (e.g. `yīwǎngdǎjìn`), even though real spoken Mandarin applies tone sandhi (一 → yì before non-4th-tone syllables, → yí before 4th-tone syllables). The body's `## Pronunciations` section is where the phonologically correct sandhi tone belongs (e.g. `yì wǎng dǎ jìn`).

**Why:** Confirmed by two independent examples — the checklist_chengyu.md template itself (`mandarin: yīfānfēngshùn`, uninflected) and the already-perfected `chengyu/一石二鳥.md` (frontmatter `yīshí'èrniǎo`, body `yì shí èr niǎo`). Discovered while perfecting `chengyu/一網打尽.md` (frontmatter `yīwǎngdǎjìn`, body correctly had `yì wǎng dǎ jìn`) — initially looked like a bug/inconsistency but is actually the established convention.

**How to apply:** Don't "fix" a 一-initial chengyu's frontmatter mandarin field to match the body's sandhi tone, and don't flag the difference between frontmatter and body tone marks on 一 as an inconsistency — it's intentional. Leave frontmatter unspaced/citation-tone for 一-compounds; verify/correct the body Pronunciations section's tone-sandhi form separately. See an earlier note.
