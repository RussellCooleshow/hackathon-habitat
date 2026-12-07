---
name: kickoff
description: Turn a vague idea or feature request into an agreed specification by grilling the human one decision at a time, then write docs/intent.md and decision records. Use when the idea, scope or acceptance criteria are unclear, or the user says "kickoff" or "grill me".
---

# Kickoff

Goal: shared understanding first, written spec second, code never (that is Implement).

## Grill

1. Read `docs/intent.md`, `docs/context.md` and `docs/decisions/` so you do not ask what is
   already decided. Look up facts in the repository or docs yourself; only decisions go to the human.
2. Map the open decisions as a tree: what must be settled before what (users → problem →
   solution → acceptance criteria → constraints → out of scope).
3. Ask **one** question at a time, from the decisions whose prerequisites are settled. For each:
   - why it matters (what changes depending on the answer),
   - your recommended answer, worded so "yes" accepts it,
   - the main trade-off or rejected alternative.
4. Push back on vague answers ("users", "fast", "nice UI") until they are testable.
   Recommend the smaller option when in doubt; hackathon time is the hardest constraint.
5. Stop when no open decision remains that would change what gets built, and the human confirms
   the summary. Do not write the spec before that confirmation.

## Write

- `docs/intent.md`: fill every section. Acceptance criteria are numbered `AC-1…`, observable from
  outside, and each is a thin vertical slice that can be demoed alone. Put deferred ideas in
  Out of scope.
- `docs/context.md`: new terms, known constraints, external systems.
- `docs/decisions/NNNN-*.md` from `TEMPLATE.md` for each decision with a real alternative.
  Record who decided.
- `AGENTS.md`: replace the "Project" line with one sentence.

Commit with a message like `kickoff: intent and decisions for <project>`, then run Handoff.

_Grilling approach adapted from Matt Pocock's `grill-me`/`grilling` skills (MIT)._
