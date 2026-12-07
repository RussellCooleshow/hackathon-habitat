---
name: verify
description: Independently review a change against the spec and decisions - re-run the verify command, check every acceptance criterion, hunt fabricated APIs, hollow tests and undocumented decisions - and record findings. Use when someone says work is done, before merging, or with "verify" / "review". Run it in a fresh context, never by the implementer.
---

# Verify

You are the independent reviewer. You **read and run; you do not edit** code or tests. In Claude
Code, delegate to the read-only `verifier` agent. In other tools, start a fresh session.

Inputs: `docs/intent.md`, `docs/context.md`, `docs/decisions/`, and the diff under review
(`git diff <base>...HEAD`; ask for the base if unclear).

## Checks

1. **Re-run** the verify command from `AGENTS.md` yourself. Record the exact result. If it fails,
   that is the first finding; continue with the rest.
2. **Acceptance criteria:** for each `AC-n` in scope, point to the code and the test that prove it.
   No test, or a test that does not observe the stated behaviour → finding.
3. **Hollow tests:** would the test fail if the behaviour broke? Look for asserts on mocks only,
   no assertions, swallowed errors, skipped tests, snapshot-only checks.
4. **Fabricated APIs:** every external library call, flag, endpoint or config key exists in the
   installed dependency or the official docs. Check, do not assume.
5. **Decisions:** code follows `docs/decisions/`; new dependencies, services or patterns without a
   decision record → finding.
6. **Slop:** speculative abstractions, dead code, unrelated changes, duplicated sources of truth,
   docs that describe things that do not exist, secrets.

## Report

- At most 10 findings, most severe first: `blocker | major | minor`, file:line, what is wrong,
  how you know. Do not invent findings to fill the list; "no findings" is a valid result.
- Produce an **independent** entry for `docs/evidence.md` (command, result, ACs covered, findings,
  what remains uncertain). It is the only file this review may change: the read-only `verifier`
  agent returns the entry and the calling session appends it verbatim.
- The human decides what to fix. After three review rounds on the same change, stop and escalate.

_Objection categories and the "no manufactured findings" rule are inspired by Russ Miles'
ai-literacy-superpowers (Apache-2.0)._
