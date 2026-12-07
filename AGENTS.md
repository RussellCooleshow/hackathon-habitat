# AGENTS.md

Instructions for every coding agent working in this repository (Claude, Codex, Junie,
Copilot, Gemini, custom ACP agents). Humans read it too. This file is the single source
of rules; other files link here instead of repeating it.

**Project:** _not defined yet — run Kickoff._ <!-- one sentence, written by Kickoff -->
**Verify command:** _not set yet — run Bootstrap._ <!-- e.g. `make check`, written by Bootstrap -->

## Start of every session

1. Read `docs/handoff.md`, then `docs/intent.md`. Skim the titles in `docs/decisions/`.
2. Check the state yourself: `git status`, `git log --oneline -10`, and run the verify command.
   The handoff may be out of date; the repository is the truth.
3. Pick the skill that fits the task (below) and read its `SKILL.md` before acting.

## Where knowledge lives

| Kind | File | Holds |
|---|---|---|
| Intent | `docs/intent.md` | problem, users, numbered acceptance criteria (`AC-n`), out of scope |
| Context | `docs/context.md` | domain terms, architecture, constraints, external systems |
| Decisions | `docs/decisions/NNNN-title.md` | one decision per file, from `docs/decisions/TEMPLATE.md` |
| Evidence | `docs/evidence.md` | what was verified, how, on which commit; what is still uncertain |
| Handoff | `docs/handoff.md` | where work stands right now and what to do next |

Git history is part of the record: commit messages name the `AC-n` they implement.

## Skills

| When | Skill |
|---|---|
| The idea or task is vague | [Kickoff](.claude/skills/kickoff/SKILL.md) — grill it into `docs/intent.md` |
| There is a spec but no runnable project | [Bootstrap](.claude/skills/bootstrap/SKILL.md) — stack, verify command, CI |
| An acceptance criterion is ready to build | [Implement](.claude/skills/implement/SKILL.md) — one vertical slice |
| Someone claims work is done | [Verify](.claude/skills/verify/SKILL.md) — independent, read-only review |
| A session ends or work changes hands | [Handoff](.claude/skills/handoff/SKILL.md) — update `docs/handoff.md` |

Claude Code loads these as native skills; other agents open the linked file.

## Roles

One agent may play several roles, but never implementer and verifier for the same change.

| Role | Skill | Writes | Must not |
|---|---|---|---|
| Spec partner | Kickoff | `docs/intent.md`, `docs/context.md`, decisions | write product code |
| Implementer | Implement | code, tests, evidence (self-check) | change accepted decisions silently |
| Verifier | Verify | `docs/evidence.md` only | edit code or tests |

Parallel implementers each get their own git worktree and branch, and agree on interfaces
in `docs/context.md` before they start.

## Rules

- Decisions are the human's; finding facts is the agent's. Ask one question at a time, with a recommendation.
- Respect `docs/decisions/`. To go against one, stop and propose a new decision that supersedes it.
- No invented APIs: check every library call against the installed source or official docs.
- No new dependency, service or abstraction without a decision record saying why.
- Tests must fail if the behaviour they name breaks. No tests that only exercise mocks.
- Never claim something ran or passed without its output. "Done" means the verify command passed.
- No secrets in the repository, in prompts or in logs. Use environment variables or the OS keychain.
- Change only what the task needs. No drive-by refactoring.
- Every file you add needs a reader: a person, an agent or a tool that consumes it.

## Project conventions

_Added as the project grows: stack-specific style, gotchas, test strategy._
