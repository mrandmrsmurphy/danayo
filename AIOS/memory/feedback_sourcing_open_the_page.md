---
name: sourcing-open-the-page
description: "sourcing rule for the loop (user 2026-12-24) — external claims need opened pages; Dan'a'yo senses may cite internal vault documents (lexipedia, character pages)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 829c8d03-4a03-4b7d-9563-78d7ab95e1e1
  modified: 2026-12-24T12:42:26.293Z
---

User said "Sourcing is important" during the 2026-12-24 word-perfecting loop, after ~60 pages that cited URLs "read from search results, not opened". Then clarified: **words can have an internal document as their source, especially where Dan'a'yo differs from CJKV.** The Lexipedia project is about carving Dan'a'yo's own meaning for a word, sitting in a constellation of terms.

**Why:** a search summary is not a source for a claim about Chinese, Japanese, Korean or Vietnamese usage. But a Dan'a'yo sense, gloss or lexipedia placement is a design decision, and the vault document that records it (lexipedia page, character page, the word's own Notes) is its authority.

**How to apply:**
- External claims (etymology, history, usage in another language): open the main source (Wiktionary entry plus one more) with the web-fetch agent, quote what it returned, link only pages actually opened ([[feedback_cite_sources_with_links]]).
- Dan'a'yo-specific senses: cite the internal page (e.g. "see lexipedia/Light.md"); never ask for or strip a Dan'a'yo gloss because CJKV sources differ, and don't flag a lexipedia placement as odd because the CJKV sense is elsewhere. The lexipedia rule still applies to changing a placement: report, wait for go ([[feedback_lexipedia_report_then_wait]]).
- Say which kind of source each claim rests on.
- Language-specific fallback (user 2026-12-24, "from now on"): if a Korean, Vietnamese, Cantonese or Japanese reading would end up "unconfirmed" after Wiktionary plus one more source, try one source specific to that language before stamping: Korean -> the National Institute of Korean Language Standard Korean Language Dictionary or a Korean hanja dictionary; Vietnamese -> hvdic.thivien.net ([[feedback_vietnamese_field_verification]]); Cantonese -> a Jyutping dictionary (words.hk, CantoDict); Japanese -> Jiten Online or Kotobank. Only then write "unconfirmed". No backfill of earlier pages was requested.
- Open the traditional form too (user 2026-12-24, on 晒): when the headword is a simplified or shinjitai form, Wiktionary's page for it is usually a stub that redirects ("see 曬"); also open the traditional-form entry (and any alias that has its own entry) for the readings and senses. Confirmed useful: 晒 gave only Japanese senses, 曬 gave Mandarin, Cantonese, Korean, Vietnamese.
