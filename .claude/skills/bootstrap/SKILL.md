---
name: bootstrap
description: Set up the smallest reproducible project for an agreed spec - stack, one verify command, CI that runs it - and record the choices. Use after Kickoff when there is a spec but no runnable project, or when the verify command or CI is missing.
---

# Bootstrap

Goal: anyone (human or agent) can clone the repo, run one command, and know whether it works.

1. Read `docs/intent.md` and `docs/context.md`. If there are no acceptance criteria, run Kickoff first.
2. Propose the smallest stack that meets the acceptance criteria and the team's skills. Ask the
   human to confirm; record it as a decision (`docs/decisions/NNNN-stack.md`) with rejected
   alternatives. Prefer the standard library and the platform's default tooling.
3. Create the skeleton: one runnable entry point, one smoke test that proves it starts and
   answers (acceptance criteria get their tests in Implement), and a README section "Run it".
4. Create **one verify command** (for example `make check`, `npm run check`, `./gradlew check`) that
   runs formatting check, static checks and all tests, and exits non-zero on any failure.
5. Add CI that runs exactly the verify command on every push and pull request
   (`.github/workflows/check.yml` for GitHub).
6. Write the command into `AGENTS.md` ("Verify command: …"). Add stack conventions under
   "Project conventions". Describe components and external systems in `docs/context.md`,
   including how secrets are provided.
7. Run the verify command and record the real output in `docs/evidence.md` as a self-check.

Rules: pin dependency versions; no dependency without a reason in a decision record; no
placeholder checks that always pass.

Commit (`bootstrap: <stack>, verify command, CI`), then run Handoff.
