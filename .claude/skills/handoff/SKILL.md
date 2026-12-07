---
name: handoff
description: Save where the work stands into docs/handoff.md so a different agent, model or person can continue without this conversation. Use at the end of a session, before switching agents, or when asked to "hand off" or "wrap up".
---

# Handoff

The next reader has the repository and nothing else. Write for them.

1. Check the facts, do not recall them: `git status`, `git log --oneline -10`, the latest
   `docs/evidence.md` entries, open branches and worktrees.
2. Make sure everything worth keeping is in its proper place first: decisions in
   `docs/decisions/`, new terms or interfaces in `docs/context.md`, scope changes in
   `docs/intent.md`. The handoff **links** to these; it never copies them.
3. Overwrite `docs/handoff.md`:
   - date, branch, last commit that passed independent verification;
   - **State:** which `AC-n` are done (verified / self-checked only), in progress, not started;
   - **Next step:** the single most useful next action and the skill to use for it;
   - **Open questions:** what needs a human decision;
   - **Watch out:** traps, flaky things, anything that surprised you.
4. Leave uncommitted experiments out, or say exactly where they are. No secrets, no conversation
   transcripts.
5. Commit: `handoff: <one-line state>`.
