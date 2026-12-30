---
name: one-at-a-time-character-format
description: "When reviewing flagged characters (stand_in, readings, etc.), present ONE character per turn in the order the linter lists them, as: character / written value / my evaluation / proposed alternative — never a bundled table or multi-select"
metadata:
  node_type: memory
  type: feedback
  originSessionId: d2803a26-174c-45cf-b905-368bfd667c41
  modified: 2026-10-29T20:24:04.699Z
---

When a linter or audit flags several characters for a judgment call (e.g. `stand_in` naming a word that doesn't exist), show the user one character at a time, in the order the linter reports them, with exactly four things: the character, the value as written, my evaluation of it, and the alternative I propose. Ask for that one decision, then move to the next.

**Why:** User correction 2026-10-29. I bundled six `stand_in` cases into one table with a two-question multi-select and the user rejected it: "You gave me those out of a reasonable order. I would like to see these one character choice at a time. Give me character, the written stand_in and your evaluation of it, and the alternative you propose."

**How to apply:** Applies to any per-character judgment list (stand_in, romanization differences, mc_id mismatches). Keep each message short; do not pre-group by theme or pre-decide the others. Related: [[feedback_loop_rules]].
