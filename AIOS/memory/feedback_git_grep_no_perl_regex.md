---
name: feedback-git-grep-no-perl-regex
description: "git grep's default regex engine (basic POSIX) does not support \\s/\\d/etc. Perl escapes — silently returns no match instead of erroring, causing false negatives"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 6cbba16a-c977-43bc-a118-bb10598151de
  modified: 2026-09-26T16:44:01.000Z
---

Discovered 2026-09-26 mid-way through the danayo vault's wiki cleanup sweep (that project is now closed and its memory file deleted, but this technical gotcha is generically reusable): `git grep -n "^\s*-\s*X\s*$"` — the pattern used all session to check whether some character `X` is already documented as another character's alias — silently returns **no match** even when the line demonstrably exists, because `git grep` defaults to basic POSIX regex (`-G`), which doesn't support Perl-style `\s`. It doesn't error; it just fails to match, which is the dangerous direction for a "does this already exist" check.

**Why this mattered**: across this session's wiki-cleanup work, this exact pattern was used repeatedly to check "is this glyph already claimed as an alias by some real vault character, before I forbid/create it." Every one of those checks silently reported "no alias found" regardless of the true answer. Re-running the corrected version against everything already forbidden that session (`git grep -P` or `git grep -E` with `[[:space:]]`) turned up **9 characters wrongly added to the forbidden list** that were already legitimate aliases elsewhere (𠂉→人, 喰→餐, 夬→決, 揃→前, 畠→田, 鯎→成, 鯏→利, 鯑→希, 𩸽→花) — including one (夬) that also had 3 real dependent characters (缺/袂/訣) whose citations had to be re-pointed a second time, from the (wrongly-created, now-removed) forbidden-list anchor to 決's real page.

**How to apply**: never write `\s`, `\d`, `\w`, etc. in a `git grep` pattern without `-P` (Perl-compatible) or rewriting it in POSIX form (`[[:space:]]`, `[0-9]`, `[[:alnum:]]`). Before trusting *any* "no match" result from a `git grep` regex search — especially one gating a destructive or hard-to-reverse decision (forbidding a character, claiming no alias exists) — sanity-check the pattern against a known-positive case first, the same discipline already applied to curl/API calls this session. A silent false negative is worse than a crash, because nothing signals that the check didn't do what it looked like it did.

**Also worth noting**: a second, unrelated bug in the same family surfaced the same day — `grep -A3`/`-A5` truncating a multi-item YAML list before reaching the target value (missed 傭 in `用.md`'s 7-item alias list). Same root cause (assuming a fixed-size preview is "enough"), different mechanism. When checking a YAML list field for a specific value, grep the value directly or read the full block — don't rely on a fixed context-line count.
