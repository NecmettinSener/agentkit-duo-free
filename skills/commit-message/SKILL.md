---
name: commit-message
description: Use when asked to commit, write a commit message, or describe staged changes. Reads the staged diff and writes a Conventional Commits message (type(scope) subject, why-focused body, footers for breaking changes and issues). Splits unrelated changes into separate commits instead of one vague message.
---

# Commit Message (Conventional Commits)

A commit message is for the engineer running `git blame` in a year. Subject says
what changed; body says why. The diff already shows how.

## Procedure

### 1. Read what is actually staged

```bash
git status --short
git diff --cached --stat
git diff --cached            # read it; for huge diffs read per file: git diff --cached -- <path>
git log --oneline -10        # match the repo's existing style and scopes
```

- Nothing staged → tell the user; do not `git add -A` unless asked.
- Unstaged changes exist → they are **not** part of this commit. Do not describe them.

### 2. Check it is one logical change

If the staged diff mixes concerns (feature + unrelated formatting + dependency
bump), propose a split:

```bash
git restore --staged <path>        # unstage a file
git add -p <path>                  # stage hunks interactively (user-driven)
```

One commit = one reason to revert.

### 3. Pick the type

| type | when |
|---|---|
| `feat` | new user-visible capability |
| `fix` | corrects wrong behavior |
| `perf` | faster/smaller, same behavior |
| `refactor` | internal restructure, no behavior change |
| `test` | tests only |
| `docs` | docs/comments only |
| `build` | build system, dependencies, packaging |
| `ci` | CI config |
| `chore` | tooling/housekeeping not covered above |
| `revert` | reverts a previous commit |

Scope = the area touched, as the repo already names it (`auth`, `api`, `cli`).
Omit if the change is cross-cutting. Check `git log` for established scopes.

### 4. Write it

```
<type>(<scope>)!: <imperative subject, ≤ 72 chars, no trailing period>

<body: why this change, what problem it solves, notable trade-offs.
Wrap at 72. Bullet points are fine. Skip if the subject is sufficient.>

BREAKING CHANGE: <what breaks and how to migrate>
Refs: #123
```

Subject rules:

- Imperative mood: "add", "fix", "remove" — not "added"/"adds".
- Specific: `fix(cart): prevent double discount when coupon and promo combine` — not `fix: bug fixes`.
- `!` after scope **and** a `BREAKING CHANGE:` footer when public API, CLI flags, config, schema or wire format change incompatibly.

Body rules:

- Explain motivation and context the diff cannot show (bug report, constraint, alternative rejected).
- Do not list files or restate the diff line by line.
- No marketing words, no "This commit...".

### 5. Commit only if requested

For a message-only request, return the draft without changing the index or creating a commit.

```bash
git commit -F - <<'EOF'
fix(cart): prevent double discount when coupon and promo combine

applyDiscounts() ran once per discount source, so a cart with both a
coupon and a promo code applied the percentage twice. Discounts are now
collected first and applied in one pass, highest priority wins.

Refs: #482
EOF
```

Use `-F -` with a quoted heredoc so `$`, backticks and quotes survive. On
PowerShell, write the message to a temp file and use `git commit -F msg.txt`.
Never pass `--no-verify` unless the user explicitly asks; if a hook fails, fix
the cause and report it.

## Examples

```
feat(cli): add --dry-run flag to sync command
perf(search): cache tokenizer per index instead of per query
refactor(billing): extract invoice rendering into InvoiceRenderer
build(deps): bump express from 4.19.2 to 4.21.1
docs(readme): document Windows install path
feat(api)!: return ISO-8601 timestamps in /v2/events

BREAKING CHANGE: `created` is now an ISO-8601 string instead of epoch ms.
Clients must parse with Date.parse().
```

## Failure modes

- Diff too large to read fully → summarize per directory with `--stat`, read the core files, and say the message is based on a partial read.
- Generated files (lockfiles, snapshots) dominate the diff → describe the source change, mention regeneration in the body.
- Repo does not use Conventional Commits (check `git log`) → follow the repo's style; consistency beats this standard.

## Done when

- The message describes only staged changes, has a correct type, an imperative subject ≤ 72 chars, a why-focused body when non-trivial, breaking changes flagged, and the commit (if requested) succeeded with hooks passing.
