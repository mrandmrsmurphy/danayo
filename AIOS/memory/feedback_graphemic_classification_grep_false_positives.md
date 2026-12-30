---
name: feedback_graphemic_classification_grep_false_positives
description: "A loose grep for graphemic_classification citing character X (e.g. \"graphemic_classification: .*指\") can massively over-match — use an exact-anchor pattern instead"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 9f610e42-fd08-4202-8f1a-9ccbf1fdd048
  modified: 2026-09-26T16:11:45.543Z
---

When checking which characters cite a given character X as their phonetic component (for a `## Derived Characters` completeness check), a substring grep like `graphemic_classification: .*X` can badly over-match in two ways:

1. **Type-label collision**: if X's own glyph appears inside one of the three type-label strings (象形/指事/会意), e.g. checking for 指 also matches every character whose `graphemic_classification: 指事` (the *ideographic-indicator* type label, unrelated to the character 指 itself). Found on Swadesh #79: 49 false positives this way.
2. **Radical-number collision**: a broader component-mention sweep (grepping for `Radical NNN` alongside `[[X]]`/`X (char)`) will also match every OTHER character that shares X's own `radical:` field value — e.g. checking for 甲 (radical: 田) via "Radical 102" also pulled in every child of 田 itself (男/界/画/etc.), none of which actually cite 甲.

**Why**: caught during the Swadesh audit project (an earlier note) turn #79 (指甲) — the naive grep pattern would have produced a wildly wrong Derived Characters list if not manually spot-checked.

**How to apply**:
- For the exact `graphemic_classification` field check, always anchor the pattern: `grep -rlE '^graphemic_classification: "?X"?$'` (or `"?X"?\s*$`), never a bare substring match.
- For the broader semantic-component sweep (finding 会意/形声 characters that mention X in their own graphemic bullet prose, not just the frontmatter field), always read the actual bullet text of each hit before adding it — don't trust the grep hit alone. A mention of "Radical NNN" in the bullet may be citing X's *sibling* radical-page, not X itself.
- This applies to any future character-page Derived Characters audit, not just the Swadesh project.
- Related but distinct pitfall found later (2026-09-26): if running this check via `git grep` specifically rather than plain `grep`, `\s` silently fails to match at all (basic-POSIX default engine) rather than over-matching — the opposite failure direction. See [[feedback_git_grep_no_perl_regex]].
