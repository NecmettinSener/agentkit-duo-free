---
name: codebase-onboarding
description: Use when dropped into an unfamiliar repository, or before making a first change in code you have not read. Produces a one-page map of the codebase (stack, entry points, build/test commands, data flow, risky areas) in under 15 minutes, written to ONBOARDING.md. Do not use for a single-file question.
---

# Codebase Onboarding

Goal: a correct mental model of the repository quickly, written down so the next
session (yours or another agent's) does not repeat the work. Read before you
write. Prefer evidence (files, commands, output) over guesses.

## Rules

- Do not modify source files during onboarding. The only file you write is `ONBOARDING.md` (or the path the user names).
- Every claim in the map cites a path. "Auth lives in `src/auth/`" — not "there is probably an auth module".
- Time-box: ~15 minutes / ~40 tool calls. Breadth first, depth only on the path the user cares about.
- If `ONBOARDING.md`, `ARCHITECTURE.md`, `CONTRIBUTING.md` or `AGENTS.md` already exists, read it first and verify it instead of rewriting from scratch.

## Procedure

### 1. Shape (2 min)

```bash
git rev-parse --show-toplevel && git log --oneline -15 && git status --short | head
git ls-files | wc -l
git ls-files | sed 's|/[^/]*$||' | sort | uniq -c | sort -rn | head -25   # densest dirs
git ls-files | sed -n 's/.*\.\([A-Za-z0-9]*\)$/\1/p' | sort | uniq -c | sort -rn | head  # languages
```

If not a git repo, use `find . -type f -not -path '*/node_modules/*' -not -path '*/.git/*'`.

### 2. Manifests and tooling (3 min)

Read whichever exist — they tell you the stack, scripts and entry points:

| File | Tells you |
|---|---|
| `package.json`, `pnpm-workspace.yaml`, `turbo.json` | scripts, workspaces, node version |
| `pyproject.toml`, `setup.cfg`, `requirements*.txt`, `uv.lock` | python deps, entry points, test config |
| `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle*`, `*.csproj` | module layout, build |
| `Makefile`, `justfile`, `Taskfile.yml`, `scripts/` | the real commands humans run |
| `Dockerfile`, `docker-compose*.yml`, `.github/workflows/*` | how it runs in CI/prod — CI is the source of truth for "how to test" |
| `.env.example`, `config/` | required configuration and external services |

### 3. Entry points (3 min)

Find where execution starts:

```bash
git grep -nE 'if __name__ == .__main__.|func main\(|fn main\(|createServer|app\.listen|express\(\)|FastAPI\(|Flask\(|@SpringBootApplication|"bin":|"main":' -- ':!*test*' | head -30
git grep -nE '@(app|router)\.(get|post|put|delete)|router\.(get|post)|@(Get|Post)Mapping|HandleFunc' | head -30   # HTTP routes
```

### 4. Prove the build (3 min)

Run the cheapest real command from CI or the Makefile — install, then the test
suite or a subset. Record the exact command and the result (pass/fail count,
duration). If it fails, record the error verbatim; do not fix it now.

### 5. Trace one request/flow end to end (3 min)

Pick the flow the user cares about (or the most central route/command). Follow
it from entry point → handler → domain logic → persistence/external call. Note
each hop as `path:line`.

### 6. Risk scan (1 min)

```bash
git log --since=6.months --name-only --format= | sort | uniq -c | sort -rn | head -15   # churn hotspots
git grep -nE 'TODO|FIXME|HACK|XXX' | wc -l
git ls-files | grep -iE 'test|spec' | wc -l
```

High churn + low tests = fragile. Note it.

## Output: `ONBOARDING.md`

```markdown
# Onboarding: <repo> (<date>, commit <sha>)
## One-line purpose
## Stack            — languages, frameworks, versions (with source file)
## Commands         — install / build / test / run / lint, each verified ✅ or ❌ + error
## Layout           — top 8–12 dirs, one line each
## Entry points     — path:line
## Flow: <name>     — hop-by-hop with path:line
## Config & external services
## Conventions      — naming, error handling, test style observed
## Risks            — hotspots, missing tests, surprising code
## Open questions   — what you could not determine
```

Keep it under ~120 lines. A map, not a novel.

## Failure modes

- **Monorepo**: map the workspace list first, then onboard only the package the task touches.
- **Command blocked or not permitted**: record `not run` and the reason. Reserve ❌ for an observed failure. If no build or test could run, hand off the map as partial.
- **Huge repo (>20k files)**: restrict steps 1 and 6 to the relevant subtree.
- **Generated/vendored code** inflating counts: exclude `vendor/`, `dist/`, `build/`, `node_modules/`, `*.min.js`.
- **Docs contradict code**: trust code, list the contradiction under Risks.

## Done when

- `ONBOARDING.md` exists with every section filled or explicitly marked unknown.
- At least one build/test command was actually executed and its result recorded.
- One flow is traced with real `path:line` references.
- You can answer "where would I change X?" for the user's stated task with a path.
