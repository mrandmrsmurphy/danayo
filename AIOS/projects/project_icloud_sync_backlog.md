---
name: project-icloud-sync-backlog
description: "This vault lives in iCloud Drive with a chronic large sync backlog — avoid plain filesystem scans, use git --cached instead"
metadata:
  node_type: memory
  type: project
  originSessionId: 5232f7ce-c7f1-4ce2-99da-cdb55b452ccd
  modified: 2026-09-26T16:42:47.811Z
---

Discovered 2026-09-23 during power-outage recovery on an earlier note. This vault (`the vault root`) sits inside an iCloud Drive-synced folder. `brctl status` showed a persistent large backlog of `needs-sync-up` items at the time, some pending 1000+ hours — that specific number is a point-in-time reading, not re-verified since (running `brctl status` itself wasn't attempted again during the 2026-09-26 memory-hygiene pass, to avoid risking a hang in a context without a command timeout available). The general pattern — this vault is iCloud-synced and plain filesystem scans can be slow/hang — has held up repeatedly across multiple sessions since, so the actionable advice below remains sound regardless of the current exact backlog size.

**Why:** iCloud lazily materializes files on access. A plain filesystem walk (`find`, `grep -r`, `rg` without `--cached`) over `characters/`, `words/`, etc. can hang for minutes fetching placeholders one at a time, especially right after the machine restarts and sync is still catching up.

**How to apply:**
1. For any vault-wide scan (grep for a field value, list files matching a pattern), prefer `git ls-files` and `git grep --cached` — both read from committed git objects, not the iCloud-backed working tree, and return in ~1-2s even across the whole vault.
2. `git grep --cached` only sees committed content — an uncommitted in-progress edit won't show up. Fall back to a working-tree `git grep` (no `--cached`) only for the specific file(s) already known to be in progress, not for a broad scan.
3. Right after a crash/restart, `Read` on a file iCloud is still syncing can return stale/incomplete content that changes moments later. If a file's content looks inconsistent with `git diff`/`cat`, re-cat it before trusting the mismatch as a real bug.
4. Filenames with non-ASCII (CJK) characters get octal-escaped in default `git` output; use `git -c core.quotePath=false <cmd>` to get raw UTF-8 filenames back.
5. **This vault's directory names are also case-duplicated on disk** (e.g. `characters`/`Characters`, `lookup`/`Lookup`) on a case-insensitive filesystem. A `git status <path>` or `git show HEAD:<path>` using the wrong case can silently no-op instead of erroring, which is the dangerous direction for anything destructive. Always resolve the exact git-tracked case via `git ls-files` first before trusting a "clean" `git status` result on a path with mixed-case directory names. (This caused one real accident during the 2026-09-16 Swadesh audit — a script rewrite dropped newlines on a wrongly-cased path — fully recovered via `git checkout HEAD -- "<correctly-cased-path>"`, verified byte-for-byte, no data lost.)
