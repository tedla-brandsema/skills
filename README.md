# Governor v3

Governor is a prompt-driven Agent Skill for governed engineering delivery, independent candidate review, and assignment drafting.

- [Skill instructions](governor/SKILL.md)
- [Canonical Project Governor Prompt v3](governor/docs/project-governor-prompt-v3.md)
- [Assignment templates](governor/references/assignment-templates.md) for reviewer and prompt-writer handoffs
- [Changelog](CHANGELOG.md)

Invoke `$governor` in Codex or `/governor` in Claude Code with the repository, requested outcome, scope and exclusions, delivery boundary, and exact Git authority. The prompt's **Immediate task and authority** section is a template; its placeholders grant no permissions. Missing Git authority means no branch creation or switching, commits, pushes, or main integration.

For a reviewer or prompt-writer handoff, ask Governor to review a named candidate, draft the next assignment, or do both. A review is read-only. The owner supplies any ratification and authority needed for the next assignment.

The skill uses the agent's available tools and the target repository's own checks. [Executable acceptance checks](governor/docs/project-governor-prompt-v3.md#executable-acceptance-checks) define what blocks acceptance; mechanical enforcement comes from the repository's existing tooling, not from the skill itself. No separate Governor executable or qualification framework is required.

## Local installations

The verified WSL installations are symlinks to this checkout's `governor/` directory:

- Codex: `/home/developer/.agents/skills/governor`
- Claude Code: `/home/developer/.claude/skills/governor`

Keep one Governor installation in each tool's discovery paths. Reuse these links when the checkout stays at `/home/developer/projects/misc/skills`; do not add competing copies. Start a fresh conversation after replacement to avoid carrying the previous instructions in session context.

## Archived implementation

Governor v3 started a new history on `main`. The retired coded implementation and its accepted history remain on `archive/governor-coded-2026-11-11` at `dfb4afe0b4b82e9c9148783e81bcb99058caa56d`. Nothing from its runtime infrastructure is required by Governor v3.
