---
name: feedback-memory-no-history-no-stale-pointers
description: "memory files should not preserve historical narrative, and must never hardcode a specific instance of rapidly-changing state (like 'the current oldest file')"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 6cbba16a-c977-43bc-a118-bb10598151de
  modified: 2026-09-26T16:25:58.111Z
---

Two related rules from a 2026-09-26 memory-hygiene pass:

1. **Don't keep historical records.** This vault/session doesn't want a diary of what happened — once a project is done, delete the memory file (after folding any genuinely reusable methodology into a `feedback_*` file or a short note elsewhere) rather than keeping a trimmed-down "here's what we found" summary. A completed project's blow-by-blow log has no future reader.

2. **Never hardcode a specific instance of state that changes on its own as a pointer to "the current answer."** Example: an earlier note used to say "the vault-wide oldest file is `syllables/ㄈㄧ.md`" — true the moment it was written, false the next time that file got perfected. The fix isn't to keep updating the pointer; it's to store the *query* that finds the answer fresh (e.g. the `git grep --cached -n "^date-last-perfect:"` command) and never write down its current output as if it were durable fact. Applies to anything that moves independent of this session noticing: oldest/newest file, current total counts, "what's currently unfinished" lists for an active backlog, etc.

**Why:** the user directly flagged this ("Why does project_chengyu_perfection.md need to point to an exact file as the oldest? That will constantly change") after repeated memory-hygiene passes kept finding stale specific-file/count claims.

**How to apply:** when writing or updating a project memory, ask "will this exact sentence still be true next week without me touching it?" If the answer depends on ongoing work elsewhere (a backlog shrinking, a count growing, a file getting touched), don't write the current value — write how to look it up. When a project finishes, prefer deleting its memory file over keeping a completed-summary version, unless it contains a genuinely reusable technique with no expiration date (in which case that technique belongs in a `feedback_*` file, not a `project_*` file).
