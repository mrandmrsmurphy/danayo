---
name: feedback_vietnamese_field_verification
description: "Never trust a prior session's \"this vietnamese reading looks like contamination\" flag without re-verifying against hvdic.thivien.net — this vault's vietnamese fields legitimately mix Sino-Vietnamese and chữ Nôm readings"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 9f610e42-fd08-4202-8f1a-9ccbf1fdd048
  modified: 2026-09-15T23:44:19.261Z
---

Character-page `vietnamese` fields in this vault legitimately mix **Sino-Vietnamese readings** and **chữ Nôm variant readings** for the same character — an unfamiliar-looking candidate (e.g. `mùa`, `chuộng`, `chanh`, `tạnh`) is not automatically corpus contamination just because it doesn't match the expected Hán Việt reading.

**Why**: during the 2026-09-15 word-sweep data-quality pass, 6 characters (務/浄/予/争/重/角) were flagged by an earlier session as having "wrong vietnamese" — readings that looked like they belonged to unrelated characters. Independently re-verifying each one against hvdic.thivien.net (both the `/whv/<char>` Sino-Vietnamese pages and the `/nom/<syllable>` reverse-lookup pages, which show every Han character documented under a given Nôm reading) found that **3 of 6 were false alarms**: 浄's tĩnh/tạnh/tịnh, 争's chanh/danh/tranh, and 重's full 9-reading set are all independently attested chữ Nôm readings, not bugs. Only 3 of 6 held up as real errors: 務's `múa`, 予's `dừ`, and 角's `giạc` genuinely are not attested for those characters at all (confirmed absent from the relevant `/nom/` reverse-lookup pages).

**How to apply**: before removing or "correcting" a character's `vietnamese` field entry based on a memory note or an old session's suspicion, look it up directly — fetch `https://hvdic.thivien.net/whv/<char-percent-encoded>` for the character's own attested readings, and if a specific syllable is in question, fetch `https://hvdic.thivien.net/nom/<syllable-percent-encoded>` to see which characters it reverse-maps to. Only remove a reading if the character genuinely doesn't appear in either lookup. This applies to any future vietnamese-field audit, not just the specific six characters checked here.
