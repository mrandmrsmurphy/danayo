---
name: feedback-loop-rules
description: How to run a /loop sweep over vault pages (merged from nine earlier notes, 2026-12-30)
type: feedback
---

State: the user stopped the last loop on 2026-12-30. What remains is individual pages that need careful attention. Start a loop only when asked.

- **"Resume the loop"** means self-perpetuating: do the work, then schedule the next wakeup. Never end a loop turn by asking whether to continue. "Do another one" means a single item. Stop only when told, finishing the current group first.
- **Size and pace** are the user's to set. The latest setting (2026-12-29) was a relaxed pace, about half an hour between research batches of a dozen words. "Keep going" or "continuously" means chain without waiting.
- **Which pages:** take the batch the user named. For "oldest first", recompute each time and extract the date before sorting, or `(char)` paths sort wrongly: `git grep -P '^date-last-perfect: *[0-9]' -- characters words chengyu syllables lookup lexipedia | awk -F':date-last-perfect: *' '{print $2"\t"$1}' | sort | head`. The Jōyō and Korean list pages under `lookup/Japanese/` and `lookup/Korean/` count (check membership against the official tables, links, and the character pages' level fields); Jinmeiyō and Hyōgai are partial lists with no stamp.
- **Rigor:** every outside claim on a stamped page links to a page actually opened, or is removed; nothing from recollection. Fetch in parallel, but read and edit every page yourself; no sub-agent drafting.
- **Questions:** do not stop for each one. Save them in [[project_overnight_questions]], leave that page unstamped, and ask at a plateau (end of a tier or pass) or at ten or more. Composed readings are not questions.
- **Each batch:** run the matching lint at the end, log it in `Log/log.md`, report briefly.
