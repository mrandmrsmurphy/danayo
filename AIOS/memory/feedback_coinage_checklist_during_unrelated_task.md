---
name: feedback-coinage-checklist-during-unrelated-task
description: "Coining a new word as a side effect of an unrelated task (e.g. fixing a broken grammar-doc link) still requires the full word-creation checklist, especially lexipedia placement before date-last-perfect"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 6cbba16a-c977-43bc-a118-bb10598151de
  modified: 2026-10-02T12:48:15.972Z
---

When a task that isn't explicitly "create a word" ends up requiring a brand-new word page anyway (e.g. fixing a red wikilink in a grammar document by coining the missing term), the full `AIOS/checklists/checklist_words.md` rubric still applies in full — it does not relax because the coinage is incidental to some other goal.

**Why**: caught 2026-10-02 coining 複合, 複合語, and 補助語 while fixing red links in `文法 - 01序文.md`. All three got `date-last-perfect` stamped without lexipedia placement, which the checklist explicitly calls out by name as a common mistake ("Stamping `date-last-perfect` without lexipedia placement"). The checklist itself wasn't missing anything — I just didn't re-consult it because my attention was on the grammar-doc task, not word creation as such.

**How to apply**: any time a new `words/*.md` file is being written — regardless of what triggered it (grammar-doc link repair, character-page legitimization, lexipedia-sweep gap-filling, etc.) — run the same checks as a dedicated word-creation task: required frontmatter complete, homophone callout if applicable, substantive Notes, and **lexipedia placement (both the `lexipedia:` frontmatter field and the `- See [Domain]` Notes bullet) before stamping `date-last-perfect`**. Treat "I'm coining a word" as the trigger for the checklist, not "I'm doing a word-creation task" as a named goal.
