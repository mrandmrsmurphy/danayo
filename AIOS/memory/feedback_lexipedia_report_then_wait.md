---
name: feedback-lexipedia-report-then-wait
description: "For any lexipedia domain, give the evaluation report first and wait for an explicit \"go\" before changing anything; user must be at the helm"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 399dff3c-4a0c-45d3-bca3-d2c3ae3652ab
  modified: 2026-11-04T00:05:07.122Z
---

When the user names a lexipedia domain, produce the evaluation (good / needs work / words to coin) and stop. Make no vault changes until the user says "go". Never run straight from a domain name into coinage and page rebuilds.

**Why:** On 2026-11-03 the user said "Next [[Events]]" and I coined ten words and rebuilt the page with no report. The user asked "What happen to my report?" and said "don't do that again. I need to be at the helm." Earlier Directions and Efforts followed report, then "go", correctly.

**How to apply:** read-only probing (page, vault files, Wiktionary) is fine to build the report; edits, coinage, cross-listing, lints that stamp, and memory-independent file writes are not. End the report with the decisions the user must make and ask before acting. If the user wants an interview, use AskUserQuestion. See [[feedback_lints_at_end_one_clear_next_step]].
