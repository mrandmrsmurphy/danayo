---
name: feedback-lints-at-end-one-clear-next-step
description: "Don't narrate lint runs mid-task; run them silently at the end and end each turn with one clear question or \"done\""
metadata:
  node_type: memory
  type: feedback
  originSessionId: 399dff3c-4a0c-45d3-bca3-d2c3ae3652ab
  modified: 2026-11-03T01:51:38.715Z
---

Run lints quietly at the end of a work item, not as announced mid-task steps, and finish each turn with a single clear next step for the user (one question, or "done, which domain next?").

**Why:** user said (2026-11-02) "You keep running lints in the middle of doing things and I get lost of what I'm supposed to be doing next." Turns that stop at "lint running in background, I'll report" and then resume on a notification leave the user unsure whether they owe a reply.

**How to apply:** finish all the edits first, then run the lints (use a background run and wait for it) before sending the closing message. Do not send a message that only says a lint is running. Report the result once, in the same message that asks the user's question or says the task is done. If a decision is needed from the user, put it last and make it the only open question. Lints still must be run and failures reported; only the interleaving is the problem. See an earlier note if that file is ever written; related to [[feedback_loop_rules]] only in that both are about keeping each turn self-contained.
