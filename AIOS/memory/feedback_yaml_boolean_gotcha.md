---
name: feedback_yaml_boolean_gotcha
description: "Unquoted \"no\"/\"yes\" (and other YAML 1.1 boolean words) in frontmatter list fields silently become the boolean false/true, not the literal string — always quote them"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 9f610e42-fd08-4202-8f1a-9ccbf1fdd048
  modified: 2026-09-26T16:13:12.576Z
---

YAML 1.1 (the parser this vault's tooling uses) treats bare `no`, `yes`, `y`, `n`, `on`, `off`, `true`, `false` as booleans, not strings — even inside a list item. A frontmatter field like:

```yaml
english:
  - no
```

silently parses as `english: [False]`, not `english: ["no"]`. This is invisible on a normal Read/cat of the file — it only surfaces when something actually parses the YAML (confirmed via `python3 -c "import yaml; print(yaml.safe_load(...))"` during the 2026-09-16 Swadesh sweep, on `characters/否 (char).md`'s `english: - no` field).

**Found and fixed 5 instances vault-wide** (via `grep -rlE "^\s*-\s*(no|yes|No|Yes|NO|YES)\s*$" characters/ words/ chengyu/`): `characters/否 (char).md` and `words/否.md` (`english: no`), `characters/爾 (char).md` and `words/爾.md` (`english: yes`), `characters/奴.md` (`vietnamese: no`, one of several tone-variant candidates for the syllable "no"). All fixed by quoting: `- "no"` / `- "yes"`. Re-verified 2026-09-26: all 5 still correctly quoted, no regressions, and a fresh vault-wide re-check found zero new instances.

**How to apply**: whenever adding or auditing any frontmatter list field (english, vietnamese, japanese_native, etc.) where a value could literally be the word "no" or "yes" (or less likely "on"/"off"/"true"/"false"), quote it. When auditing an existing page, re-run the check periodically — this bug is invisible to a normal file read and only surfaces via actual YAML parsing, so it can hide indefinitely otherwise. **Don't use the plain `grep -rlE` form above on this vault** — it walks the working tree directly, which can hang for minutes on this iCloud-synced vault (see [[project_icloud_sync_backlog]]). Use the git-index version instead, which also needs `-P` since this vault's `git grep` defaults to a POSIX basic-regex engine that silently fails to match `\s` at all (see [[feedback_git_grep_no_perl_regex]]): `git grep --cached -lP "^\s*-\s*(no|yes|No|Yes|NO|YES)\s*$" -- 'characters/*.md' 'Characters/*.md' 'words/*.md' 'Words/*.md' 'chengyu/*.md' 'Chengyu/*.md'` — confirmed fast (<1s) and correct as of 2026-09-26.
