# hackathon-habitat

A starting point for hackathon and early-stage projects built with AI coding agents.
It gives your repository a memory: **intent, context, decisions and evidence** live in
plain files in git, so any agent — or any teammate — can pick up the work without the
conversation that produced it.

> Agents are interchangeable. Engineering knowledge belongs to the team.

There is no application code here and no paid service is needed to start. Bring your own
idea, any stack, and any agent.

## Quick start (JetBrains Air in your IDE)

1. **Create your repo:** click **Use this template** on GitHub (or fork), then clone it.
2. **Open it** in a JetBrains IDE with the Air plugin (bundled from 2026.3; Marketplace
   plugin for 2026.2) and open the Air tool window.
3. **Pick an agent** — Claude Agent, Codex, Junie, Copilot, Gemini or any ACP agent — and sign
   in with whatever you already have (JetBrains AI, the agent's own login, or an API key).
4. **Start a task** and say:
   > Read AGENTS.md. Kickoff: I want to build _your idea in one sentence_.

   The agent grills you one question at a time and writes `docs/intent.md`. Then continue
   with *Bootstrap*, *Implement*, *Verify* and *Handoff*.

Other tools work the same way: Claude Code reads `CLAUDE.md` (which imports `AGENTS.md`) and
loads the skills natively; Codex and others read `AGENTS.md` and follow its links.

## What is inside

```
AGENTS.md                  rules for every agent; the single source of truth
CLAUDE.md                  imports AGENTS.md for Claude Code
docs/intent.md             what we build, for whom, acceptance criteria, out of scope
docs/context.md            terms, architecture, interfaces, constraints, external systems
docs/decisions/            one file per decision (TEMPLATE.md)
docs/evidence.md           what was actually checked, how, on which commit
docs/handoff.md            where work stands now
.claude/skills/            kickoff · bootstrap · implement · verify · handoff
.claude/agents/verifier.md read-only reviewer for Claude Code
```

The workflow, in one line: **Kickoff** (grill the idea into a spec) → **Bootstrap** (stack,
one verify command, CI) → **Implement** (one acceptance criterion per slice) → **Verify**
(someone else re-runs and challenges it) → **Handoff** (write down where things stand).

## Multiple agents

- Give each agent one role from `AGENTS.md`: spec partner, implementer or verifier.
- Parallel implementers get separate git worktrees (Air: *New Local Worktree* run mode) and agree
  on interfaces in `docs/context.md` first.
- The verifier never reviews its own work and does not edit code.
- Switch agents freely: the next one starts from `docs/handoff.md`, not from chat history.

## Limitations

- Only Claude Code loads `.claude/skills/` natively. Other agents read the skill files because
  `AGENTS.md` tells them to; check that yours does.
- The template contains no executable checks, because it does not know your stack. Bootstrap
  creates them. Until then, "verified" means nothing.
- Git worktrees isolate files, not machines. Agents still run with your user's permissions.
- The verifier agent needs Bash to re-run tests, so its read-only boundary is an instruction,
  not a sandbox. Use a worktree or a container if that matters.

## Contributing

Improvements to the habitat itself (skills, rules, templates) are welcome as pull requests.
Keep it small: every file must have a reader and a purpose.

## Credits

Ideas adapted, in our own words, from Russ Miles' *The Sovereign Engineer* and
[ai-literacy-superpowers](https://github.com/Habitat-Thinking/ai-literacy-superpowers)
(habitat engineering, read-only reviewers; Apache-2.0) and Matt Pocock's
[skills](https://github.com/mattpocock/skills) (grilling, vertical slices, handoff; MIT).

## License

MIT — see [LICENSE](LICENSE).
