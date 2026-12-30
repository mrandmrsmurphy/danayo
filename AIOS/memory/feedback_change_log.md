---
name: feedback_change_log
description: Log every change in Log/log.md in the same session; roll over near 300 KB
type: feedback
---

## Change log

The vault has a change log, `Log/log.md`, set up 2026-11-06. Convention: `AIOS/log-convention.md` (pointer in `AGENTS.md`).

**Why:** the user keeps this log in all his other repos and noted the vault had gone too long without one; he audits sessions from the log, not from diffs.

**How to apply:** write the entry in the same session as the change, not reconstructed at the end. Newest date first, newest entry first within the day. One bullet per logical change: bold summary naming pages and authority, `(武明帥: …)` for his decisions and `[AI]` for proposals, backtick vault paths, substance (words coined, readings, rule applied), verification (surveys, lints), and what was deliberately not done. Fix verified errors silently on the page and log them; flag contested ones for him. See [[feedback_lints_at_end_one_clear_next_step]].

**Never both (user 2026-11-07):** an entry that names 武明帥 as the authority carries no `[AI]` tag; `[AI]` is only for entries where the agent proposed the content with no 武明帥 decision. I had been writing "Authority: 武明帥." and fixed 36 entries.
- Name in the log: refer to the user as 武明帥, never by legal name (user 2026-11-07); the README copyright keeps the legal name

## Log rollover 300kb

Keep each change-log file to about 300 KB. When `Log/log.md` nears that, move the oldest whole date sections into `Log/log YYYY-MM-DD to YYYY-MM-DD.md` and keep the newest dates in `log.md`.

**Why:** the user ruled this 2026-11-13 when the log had reached 463 KB, and had it rolled over immediately (archive `log 2026-11-05 to 2026-11-09.md`, 276 KB).

**How to apply:** check `ls -l Log` before writing log entries; cut only at `## date` headings; the rule is also written in the vault's `AIOS/log-convention.md`. Related: [[feedback_change_log]].

**Lapse 2026-12-24:** during the long back-to-back loop I never checked and the log reached 596 KB (user: "Why isn't the log rolled OVER?!"). In any long loop, check `ls -l Log` at the start and again every ~10 pages. A single day's section is never split, so a very long day can stay above 300 KB until the next date begins; say so rather than cutting mid-day.

**Day split (user 2026-12-24):** a single day may be split at entry boundaries when it alone exceeds ~300 KB ("the log needs to be readable"). Done: parts 1–2 archived, log.md keeps newest ~100 KB. Re-split when log.md passes ~300 KB again.
