# agentkit-duo-free

Three Agent Skills that work in both **Claude Code** and **OpenAI Codex**.
Same `SKILL.md` files, no tool-specific syntax — drop them into either tool's
skills folder and the agent picks them up when the task matches.

| Skill | Use it when | You get |
|---|---|---|
| [`codebase-onboarding`](skills/codebase-onboarding/SKILL.md) | You open an unfamiliar repo | A verified one-page `ONBOARDING.md`: real build/test commands, entry points, one traced flow, risk hotspots |
| [`systematic-debugging`](skills/systematic-debugging/SKILL.md) | Something is broken and the cause isn't obvious | Reproduce → isolate → hypothesize → fix → regression test, with a hypothesis log |
| [`commit-message`](skills/commit-message/SKILL.md) | You're committing | A Conventional Commit written from the staged diff; mixed changes get split |

Each skill is a checklist with concrete commands, known failure modes, and an
explicit **Done when** the agent has to meet before it reports success.

## Install

Skills are just folders. Pick the scope you want:

| | Claude Code | OpenAI Codex |
|---|---|---|
| All your projects | `~/.claude/skills/` | `~/.agents/skills/` |
| One repo | `<repo>/.claude/skills/` | `<repo>/.agents/skills/` |

**macOS / Linux / WSL / Git Bash** — user level, both tools:

```bash
git clone <this-repo-url> agentkit-duo-free
mkdir -p ~/.claude/skills ~/.agents/skills
cp -R agentkit-duo-free/skills/* ~/.claude/skills/
cp -R agentkit-duo-free/skills/* ~/.agents/skills/
```

**Windows PowerShell:**

```powershell
git clone <this-repo-url> agentkit-duo-free
foreach ($d in "$HOME\.claude\skills", "$HOME\.agents\skills") {
  New-Item -ItemType Directory -Force $d | Out-Null
  Copy-Item -Recurse -Force agentkit-duo-free\skills\* $d
}
```

For a single repo, replace `~` / `$HOME` with the repo path and commit the
folders so your team gets them too.

## Check it worked

```bash
claude -p "List the skills available to you by name only"
codex exec "List the skills available to you by name only"
```

Or run `/skills` inside either tool. Then just describe the task — *"onboard me
to this repo"*, *"this test fails only on CI, debug it"*, *"commit the staged
changes"* — or name the skill (`/commit-message` in Claude Code,
`$commit-message` in Codex).

## The full kit

These three are part of **AgentKit Duo**, which adds nine more
(`tdd-loop`, `pr-review`, `refactor-plan`, `security-scan`, `test-gap-finder`,
`dependency-upgrade`, `docs-sync`, `release-notes`, and `agent-handoff` for
passing work between Claude Code and Codex through a `HANDOFF.md`), a shared
`AGENTS.md` both tools read, one-command installers, and a PDF quickstart:
[AgentKit Duo](https://nsener.gumroad.com/l/agentkit-duo).

## License

MIT — see [LICENSE](LICENSE). Issues and pull requests welcome.

Claude and Claude Code are trademarks of Anthropic; OpenAI and Codex are
trademarks of OpenAI. This project is independent and not affiliated with either.
