---
name: systematic-debugging
description: Use when something is broken - a failing test, crash, wrong output, flaky behavior, or a bug report - and the cause is not already obvious. Enforces reproduce, isolate, hypothesize, fix, regression-test, in that order. Do not use for a typo whose fix is visible in the error message.
---

# Systematic Debugging

The most expensive debugging mistake is changing code before you can reproduce
the failure. The second is fixing the symptom. This procedure prevents both.

## Rules

- **No fix without a reproduction.** If you cannot reproduce, your job is to get a reproduction, not to guess.
- **One hypothesis at a time.** Change one variable, observe, record.
- **Keep a log.** Append each step to `DEBUG-LOG.md` (or the chat) as `hypothesis → experiment → result`. It prevents loops and is the handoff if you run out of context.
- **Revert only your diagnostic edits.** Check the diff and undo your own hunks; do not stash or discard someone else's uncommitted changes.
- Three failed hypotheses in a row → stop, re-read the evidence, widen the search (step 2).

## 1. Reproduce

Write down:

- Exact command / request / input that triggers it.
- Expected vs actual, verbatim (full stack trace, not a paraphrase).
- Environment: commit (`git rev-parse HEAD`), runtime version, OS, relevant env vars, data.
- Frequency: always / sometimes (N of M runs).

Make it as small and fast as possible — ideally a single failing test:

```bash
pytest path/test_x.py::test_case -x -q          # python
npx vitest run path/x.test.ts -t "case"         # js/ts
go test ./pkg/... -run TestCase -count=1        # go
cargo test case_name -- --nocapture             # rust
```

Flaky? Loop it: `for i in $(seq 1 50); do <cmd> >/dev/null 2>&1 || echo "fail $i"; done`.

## 2. Isolate

Narrow where the fault is before asking why:

- **Read the trace bottom-up to the first frame in your code.** That line is a location, not necessarily the cause.
- **Bisect history** when it used to work:
  ```bash
  git bisect start && git bisect bad HEAD && git bisect good <known-good-sha>
  git bisect run <command-that-exits-nonzero-on-failure>
  git bisect reset
  ```
- **Bisect input**: halve the payload/data/config until the minimal failing case remains.
- **Bisect code path**: add a log/assert at the midpoint of the flow; which half holds the bad value?
- **Diff environments**: works on CI but not locally? Compare versions (`node -v`, `python -V`, lockfile), env vars, timezone, locale, file system case-sensitivity, line endings.

## 3. Hypothesize

State it in falsifiable form: *"`total` is negative because `discount` is applied
twice when `coupon` and `promo` are both set; if true, removing `promo` makes the
test pass."* Then run that experiment. Rank hypotheses by (likelihood × cheapness
to test).

Common root-cause classes to check deliberately:

| Class | Tell-tale |
|---|---|
| State / ordering | passes alone, fails in suite; flaky |
| Off-by-one / boundary | fails on empty, 1, max, last element |
| Type / encoding | `None`/`undefined`, string vs number, UTF-8, CRLF |
| Time | timezone, DST, clock, timeouts, `sleep`-based tests |
| Concurrency | flaky, load-dependent, shared mutable state |
| Config / env | works on one machine only |
| Dependency change | started after lockfile update — check changelog |
| Cache / stale build | "impossible" behavior; clean and rebuild |

## 4. Fix

- Fix the **cause** identified in step 3, at the layer where it originates.
- Smallest diff that makes the reproduction pass. No drive-by refactors.
- If the root cause is upstream (library, API), fix or work around at the boundary and leave a comment with the upstream issue link.

## 5. Regression test

- Turn the reproduction into a permanent test named after the behavior (`test_discount_not_applied_twice_with_coupon_and_promo`).
- Prove it: the test **fails on the old code** and **passes on the fix**. Keep the test present in both runs; use an isolated worktree if your checkout has unrelated edits.
- Run the surrounding suite to catch collateral damage.
- Search for siblings of the same bug: `git grep -n '<pattern that caused it>'`.

## Report

```
Bug: <one line>
Root cause: <one or two sentences, with path:line>
Fix: <what changed and why that layer>
Evidence: test <name> fails before / passes after; suite: N passed
Siblings checked: <grep used, result>
```

## Failure modes

- **Cannot reproduce**: gather more data (logs, exact input, versions) — add targeted logging and ship it if needed. Say so; do not guess-fix.
- **Heisenbug disappears under logging**: suspect timing/concurrency; use counters or post-mortem dumps instead of prints.
- **Fix works, nobody knows why**: you have not found the cause. Keep going or say so explicitly.
- **Error swallowed**: search for bare `except:`, `catch {}`, `_ = err` near the path.

## Done when

- The original reproduction passes, a regression test exists that failed before the fix, the related suite is green, and the report above is written with a stated root cause.
