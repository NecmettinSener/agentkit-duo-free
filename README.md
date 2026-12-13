# agentkit-duo-free

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) · [Changelog](CHANGELOG.md)

**Three Agent Skills that load in both Claude Code and OpenAI Codex, from the same `SKILL.md` files.**
Copy one folder per tool, or install it as a Claude Code plugin. No MCP server, nothing hosted.

| Skill | Use it when | What the agent has to deliver before it says "done" |
|---|---|---|
| [`codebase-onboarding`](skills/codebase-onboarding/SKILL.md) | You open an unfamiliar repo | A one-page `ONBOARDING.md` with build/test commands it actually ran, entry points, one traced request flow, and risk hotspots |
| [`systematic-debugging`](skills/systematic-debugging/SKILL.md) | Something is broken and the cause isn't obvious | Reproduce → isolate → hypothesize → fix → regression test, plus a hypothesis log |
| [`commit-message`](skills/commit-message/SKILL.md) | You're committing | A Conventional Commit written from the staged diff. Mixed changes are split into separate commits |

## Install

```bash
git clone https://github.com/NecmettinSener/agentkit-duo-free
cd your-project
mkdir -p .claude/skills .agents/skills
cp -R ../agentkit-duo-free/skills/* .claude/skills/    # Claude Code
cp -R ../agentkit-duo-free/skills/* .agents/skills/    # Codex
```

Windows PowerShell:

```powershell
git clone https://github.com/NecmettinSener/agentkit-duo-free
foreach ($d in ".claude\skills", ".agents\skills") {
  New-Item -ItemType Directory -Force $d | Out-Null
  Copy-Item -Recurse -Force ..\agentkit-duo-free\skills\* $d
}
```

To make them available in all your projects, copy into `~/.claude/skills/` and `~/.agents/skills/` instead.

| | Claude Code | OpenAI Codex |
|---|---|---|
| One repo (commit it, and your team gets the skills too) | `<repo>/.claude/skills/` | `<repo>/.agents/skills/` |
| All your projects | `~/.claude/skills/` | `~/.agents/skills/` |

## What it looks like

Output from a real run in a fresh repo after the `cp` above (Windows 11, Git Bash, Claude Code 2.1.332, 8 Dec 2026). Claude Code's built-in skills are trimmed from the list:

```text
$ claude --version
2.1.332 (Claude Code)
$ claude -p "List the skills available to you by name only"
- codebase-onboarding
- commit-message
- systematic-debugging
  … (plus Claude Code's built-in skills)
real    0m6.654s
```

The same folders are also listed by `codex exec "List the skills available to you by name only"`. We checked this with codex-cli 0.174.0-alpha.17 as part of the full-kit install test on 8 Dec 2026.

To use a skill, describe the task:

```text
Onboard me to this repo.
This test fails only on CI. Debug it.
Commit the staged changes.
```

You can also name the skill directly: `/commit-message` in Claude Code, `$commit-message` in Codex, or `/skills` in either tool.

### Or install as a Claude Code plugin

```text
/plugin marketplace add NecmettinSener/agentkit-duo-free
/plugin install agentkit-duo-free@agentkit-duo
```

Plugin skills are namespaced, e.g. `/agentkit-duo-free:commit-message`.


## Using both tools on one repo?

If you switch between Claude Code and Codex, these patterns help:

- Keep frontmatter to `name` + `description`. Claude-only fields don't carry over to Codex.
- Put the shared rules in `AGENTS.md`, which Codex reads natively, and make `CLAUDE.md` a single line: `@AGENTS.md`.
- Codex stops reading project instruction files after 32 KiB by default (`project_doc_max_bytes`), so keep the shared file lean.

## When the free three aren't enough

If you want the rest of the workflow without writing it yourself, **[AgentKit Duo](https://nsener.gumroad.com/l/agentkit-duo)** ($9, 14-day refund) adds:

- 9 more skills in the same format: `pr-review`, `tdd-loop`, `refactor-plan`, `security-scan`, `test-gap-finder`, `dependency-upgrade`, `docs-sync`, `release-notes`, and
- **`agent-handoff`**: writes a `HANDOFF.md` (goal, verified/unverified state, real command output as evidence, dead ends, one next step) so you can stop in Claude Code and continue in Codex, or the other way round, without re-explaining the task
- an `AGENTS.md` template that both tools read, and the `@AGENTS.md` `CLAUDE.md`
- `install.sh` / `install.ps1` (user or project scope, `--dry-run`, `--uninstall`, idempotent), plus a 3-page PDF quickstart

The three skills here stay free and MIT-licensed either way.

## Feedback

Something behaves differently in Claude Code and Codex, or a skill misses a case? [Open a feedback issue](https://github.com/NecmettinSener/agentkit-duo-free/issues/new?template=feedback.md) with the tool, its version and a minimal example. Pull requests: see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE). Issues and PRs are welcome, especially reports of a skill behaving differently in Claude Code than in Codex.

Claude and Claude Code are trademarks of Anthropic; OpenAI and Codex are trademarks of OpenAI. This project is independent and not affiliated with either.

<!--
Yazan-Araç: Hermes Agent (alt ajan) · Sağlayıcı: Anthropic · Model: claude-opus-5-5 · Yazım-Zamanı: 2026-12-08T16:45:00+03:00 · Tür: AI taslağı · Durum: teyitsiz
-->
