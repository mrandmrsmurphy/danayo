---
name: log-rollover-300kb
description: Standing rule: roll Log/log.md over to an archive file at about 300 KB, cutting at date headings
metadata:
  type: feedback
---

Keep each change-log file to about 300 KB. When `Log/log.md` nears that, move the oldest whole date sections into `Log/log YYYY-MM-DD to YYYY-MM-DD.md` and keep the newest dates in `log.md`.

**Why:** the user ruled this 2026-11-13 when the log had reached 463 KB, and had it rolled over immediately (archive `log 2026-11-05 to 2026-11-09.md`, 276 KB).

**How to apply:** check `ls -l Log` before writing log entries; cut only at `## date` headings; the rule is also written in the vault's `AIOS/log-convention.md`. Related: [[feedback_change_log]].

**Lapse 2026-12-24:** during the long back-to-back loop I never checked and the log reached 596 KB (user: "Why isn't the log rolled OVER?!"). In any long loop, check `ls -l Log` at the start and again every ~10 pages. A single day's section is never split, so a very long day can stay above 300 KB until the next date begins; say so rather than cutting mid-day.

**Day split (user 2026-12-24):** a single day may be split at entry boundaries when it alone exceeds ~300 KB ("the log needs to be readable"). Done: parts 1–2 archived, log.md keeps newest ~100 KB. Re-split when log.md passes ~300 KB again.
