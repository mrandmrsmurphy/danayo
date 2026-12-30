---
name: project-character-aliases-section
description: New ## Aliases section on character pages (template 伝, 2026-11-04), rolled out gradually; mc_id = lowest rank among character and aliases
metadata:
  type: project
---

Every character page with `aliases:` gets an `## Aliases` section between `## Notes` and `## Words`, one `### X` subsection per alias (form type, SKIP, stroke count, radical only if different, CC rank / mc_id source). Each alias is also an unlinked `X --> main` redirect under `### Aliases` on its Stroke page, SKIP leaf, and the main radical's page. `mc_id` = lowest CC rank among the character and all its aliases. Notes keep only the current shape; variant history moves to the section. Template: `characters/伝.md`. Rules live in `AIOS/checklists/checklist_characters.md`; `lint_characters.py` check C4 enforces it on pages that have the section.

**Why:** user ruling 2026-11-04 (significant change; "should be rolled out very slowly and gradually").
**How to apply:** do not mass-convert. Add the section only to pages being perfected or when the user names them. The lint counts the rest as a to-do (1,865 pages when introduced; 97 have an mc_id above an alias's rank). Related: [[feedback_trust_the_aliases]], [[feedback_alias_parent_form]].

