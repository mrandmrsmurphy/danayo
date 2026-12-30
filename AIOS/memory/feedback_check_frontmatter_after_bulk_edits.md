---
name: check-frontmatter-after-bulk-edits
description: A bulk edit on 2026-10-20 silently dropped `aliases:` lines from 800+ word pages; after any bulk frontmatter edit, parse the YAML and compare keys
metadata:
  type: feedback
---

Commit e732b0968 (2026-10-20) removed the `aliases:` line from 800+ word pages, so the list items folded into the field above as one string. Lints stayed green; found and restored 2026-12-27.

**Why:** YAML still parses, so nothing fails loudly.

**How to apply:** after any scripted frontmatter edit, load each file's YAML before and after and compare the key set and value types.
