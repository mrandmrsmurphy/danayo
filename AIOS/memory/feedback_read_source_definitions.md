---
name: read-source-definitions
description: Never filter wcheck.py output when perfecting words; read the S (source definition), N and MISS lines before writing
metadata:
  type: feedback
---

When batch-perfecting word pages, read the full source-fetch output (from whatever batch script is in use): `S` (Wiktionary definitions), `N` (old notes) and `MISS` (reading not found in the source).

**Why:** on 2026-12-28 I found that my `grep -E '^(=====|E )'` filter had hidden the definitions for batches 7.045–7.115; those pages were stamped without the sources being read, which the user had explicitly ruled out ("we need to get away from your from-memory and no-source").

**How to apply:** no grep filter on that output (split the batch across calls if long). Every sense claim must match an `S` line or an opened page; a `MISS` reading gets "composed from the readings" or is verified, never stated as attested.
