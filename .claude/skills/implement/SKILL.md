---
name: implement
description: Implement one acceptance criterion as a thin vertical slice, test-first against the spec, and commit it with a self-check. Use when an AC-n in docs/intent.md is ready to build, or when splitting work for parallel agents.
---

# Implement

## Choose the slice

- Take one `AC-n` from `docs/intent.md` (or the one you were given). One slice = a narrow path
  through every layer that a user can see working. If it does not fit in one session, split the
  criterion with the human first.
- If the slice touches an interface another slice uses, the contract must already be in
  `docs/context.md` → Interfaces. If it is not, stop and agree it first.
- Parallel work: one git worktree and branch per slice (for example Air's "New Local Worktree"
  run mode, or `git worktree add`). Never two agents in one checkout.

## Build

1. Write a test that states the criterion's observable behaviour and fails for the right reason.
2. Write the least code that makes it pass. Follow `docs/decisions/` and the project conventions
   in `AGENTS.md`. Check every library or API you call against the installed source or official docs.
3. Run the verify command. Fix until it passes; never weaken or delete a test to get green.
4. If you had to make a design choice that someone could reasonably have made differently,
   record it as a decision (status `proposed`) and say so in your summary.

## Finish

- Commit: `AC-n: <what the user can now do>`.
- Add a **self-check** entry to `docs/evidence.md` with the command, its result and the commit.
- Ask for Verify. You do not verify your own work.
