---
name: project_lexipedia_yaml_property
description: "Structured `lexipedia:` YAML frontmatter property backfilled onto every word that already had a '- See [Domain]' Notes bullet; checklist_words.md updated; remaining scope tracked here"
metadata:
  node_type: memory
  type: project
  originSessionId: 6cbba16a-c977-43bc-a118-bb10598151de
  modified: 2026-10-01T03:35:28.832Z
---

**Done 2026-09-30**: added a `lexipedia:` frontmatter field (list form, one entry per domain) to all 2,949 `words/*.md` files that already had a `- See [Domain](../lexipedia/Domain.md)` Notes bullet — mechanically derived from the existing bullet text, so no judgment calls were needed. Verified via full-corpus YAML parse (0 errors) and a spot check (e.g. `words/一般.md` now has `lexipedia: [Existence, Mind, Valuation]` matching its three Notes bullets).

Design decisions (confirmed by user):
- **List, not scalar** — matches the vault convention for other multi-value fields and supports the cross-listed words.
- **Keep the Notes bullet** — the YAML field supplements it for Bases queryability; both must be kept in sync going forward.

`AIOS/checklists/checklist_words.md` updated in both places: the frontmatter template (optional-fields block) and the "Lexipedia placement" section, so future word-perfecting naturally sets both the bullet and the field together.

**Remaining, not done**: words with no `lexipedia:` key (compute fresh: `git grep --cached -L -P '^lexipedia:' -- 'words/*.md'`; 1,980 of 6,270 on 2026-10-06, down from ~3,189 earlier) — per `checklist_words.md`'s existing "prospective only" scope note, this is *not* a mandated retroactive audit; backfill placement opportunistically when one of these words is touched for some other reason. One file, `words/麒麟.md`, has a `- See also [[麒麟羚羊]]` bullet that looks similar but is an unrelated cross-reference, not a domain placement — don't mistake it for one if re-deriving this list later.

**Work-queue files at the vault root (user-confirmed 2026-10-02)**: `nl.txt`, `ns.txt`, `cf.txt`, `candidates_full.txt` are lists of `words/` paths from the 2026-10-01 evening session fixing words that lack a `lexipedia:` key (the Oct-1 backfill continued past the 09-30 mechanical pass). They are stale snapshots of that queue, not junk — **leave them in place, don't delete or move them**. To get the live queue, regenerate it (words with no `lexipedia:` frontmatter key) rather than trusting a file; on 2026-10-02 that was 2,099 words.
