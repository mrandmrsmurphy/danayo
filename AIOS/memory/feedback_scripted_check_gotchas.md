---
name: feedback_scripted_check_gotchas
description: Traps in scripted checks: git grep has no \s by default, substring over-matches, YAML damage that passes lint
type: feedback
---

## Git grep no perl regex

Discovered 2026-09-26 mid-way through the danayo vault's wiki cleanup sweep (that project is now closed and its memory file deleted, but this technical gotcha is generically reusable): `git grep -n "^\s*-\s*X\s*$"` — the pattern used all session to check whether some character `X` is already documented as another character's alias — silently returns **no match** even when the line demonstrably exists, because `git grep` defaults to basic POSIX regex (`-G`), which doesn't support Perl-style `\s`. It doesn't error; it just fails to match, which is the dangerous direction for a "does this already exist" check.

**Why this mattered**: across this session's wiki-cleanup work, this exact pattern was used repeatedly to check "is this glyph already claimed as an alias by some real vault character, before I forbid/create it." Every one of those checks silently reported "no alias found" regardless of the true answer. Re-running the corrected version against everything already forbidden that session (`git grep -P` or `git grep -E` with `[[:space:]]`) turned up **9 characters wrongly added to the forbidden list** that were already legitimate aliases elsewhere (𠂉→人, 喰→餐, 夬→決, 揃→前, 畠→田, 鯎→成, 鯏→利, 鯑→希, 𩸽→花) — including one (夬) that also had 3 real dependent characters (缺/袂/訣) whose citations had to be re-pointed a second time, from the (wrongly-created, now-removed) forbidden-list anchor to 決's real page.

**How to apply**: never write `\s`, `\d`, `\w`, etc. in a `git grep` pattern without `-P` (Perl-compatible) or rewriting it in POSIX form (`[[:space:]]`, `[0-9]`, `[[:alnum:]]`). Before trusting *any* "no match" result from a `git grep` regex search — especially one gating a destructive or hard-to-reverse decision (forbidding a character, claiming no alias exists) — sanity-check the pattern against a known-positive case first, the same discipline already applied to curl/API calls this session. A silent false negative is worse than a crash, because nothing signals that the check didn't do what it looked like it did.

**Also worth noting**: a second, unrelated bug in the same family surfaced the same day — `grep -A3`/`-A5` truncating a multi-item YAML list before reaching the target value (missed 傭 in `用.md`'s 7-item alias list). Same root cause (assuming a fixed-size preview is "enough"), different mechanism. When checking a YAML list field for a specific value, grep the value directly or read the full block — don't rely on a fixed context-line count.

## Graphemic classification grep false positives

When checking which characters cite a given character X as their phonetic component (for a `## Derived Characters` completeness check), a substring grep like `graphemic_classification: .*X` can badly over-match in two ways:

1. **Type-label collision**: if X's own glyph appears inside one of the three type-label strings (象形/指事/会意), e.g. checking for 指 also matches every character whose `graphemic_classification: 指事` (the *ideographic-indicator* type label, unrelated to the character 指 itself). Found on Swadesh #79: 49 false positives this way.
2. **Radical-number collision**: a broader component-mention sweep (grepping for `Radical NNN` alongside `[[X]]`/`X (char)`) will also match every OTHER character that shares X's own `radical:` field value — e.g. checking for 甲 (radical: 田) via "Radical 102" also pulled in every child of 田 itself (男/界/画/etc.), none of which actually cite 甲.

**Why**: caught during the Swadesh audit project (an earlier note) turn #79 (指甲) — the naive grep pattern would have produced a wildly wrong Derived Characters list if not manually spot-checked.

**How to apply**:
- For the exact `graphemic_classification` field check, always anchor the pattern: `grep -rlE '^graphemic_classification: "?X"?$'` (or `"?X"?\s*$`), never a bare substring match.
- For the broader semantic-component sweep (finding 会意/形声 characters that mention X in their own graphemic bullet prose, not just the frontmatter field), always read the actual bullet text of each hit before adding it — don't trust the grep hit alone. A mention of "Radical NNN" in the bullet may be citing X's *sibling* radical-page, not X itself.
- This applies to any future character-page Derived Characters audit, not just the Swadesh project.
- Related but distinct pitfall found later (2026-09-26): if running this check via `git grep` specifically rather than plain `grep`, `\s` silently fails to match at all (basic-POSIX default engine) rather than over-matching — the opposite failure direction. See [[feedback_scripted_check_gotchas]].

## Check frontmatter after bulk edits

Commit e732b0968 (2026-10-20) removed the `aliases:` line from 800+ word pages, so the list items folded into the field above as one string. Lints stayed green; found and restored 2026-12-27.

**Why:** YAML still parses, so nothing fails loudly.

**How to apply:** after any scripted frontmatter edit, load each file's YAML before and after and compare the key set and value types.
