---
name: reference-untracked-files-and-grade-rebuild
description: Newly created vault files are invisible to git grep/ls-files until the auto-commit; build_grade.py needs a temp-index trick to include them
metadata:
  type: reference
---

New files are untracked, so `git grep` and `git ls-files` miss them (a check for a word just created returns nothing). Use `ls` for those.

`AIOS/scripts/build_grade.py N` reads `git ls-files characters`, so new characters are skipped. Without touching the real index: `cp .git/index $S/idx; GIT_INDEX_FILE=$S/idx git add -N "characters/X.md"; GIT_INDEX_FILE=$S/idx python3 -I AIOS/scripts/build_grade.py 名`. It drops the page's `date-last-perfect` line, so re-add it. Char-creation index pages: Stroke N, SKIP-1-x-y and SKIP-1-x, Radical NNN, 聲/韻 CC pages, HSK No or Old HSK N, Hyōgai (list plus redirects), Grade page, syllable page, parent's Derived Characters.
