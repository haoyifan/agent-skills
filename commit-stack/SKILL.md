---
name: commit-stack
description: Use when implementing a change that should be delivered as a reviewable stack of small, incremental Git commits with one coherent purpose per commit and a clean linear history.
metadata:
  short-description: Build small, atomic, non-overlapping commit stacks
---

# Commit Stack

Shape implementation work as a sequence of small, reviewable commits. The
stack should tell a coherent story: each commit is useful in context, later
commits build on earlier ones, and no later commit silently rewrites or
reverses part of an earlier commit.

Use this skill when the user asks for small commits, an incremental PR, a
reviewable commit series, a clean history, or equivalent delivery discipline.
It applies to implementation, refactoring, tests, documentation, migrations,
and preparatory changes. It does not require every commit to be independently
shippable if the repository or task makes that impractical, but each commit
must be internally coherent and leave the tree in a deliberate state.

## Invariants

- One commit has one primary purpose. Do not combine orthogonal behavior,
  cleanup, formatting, dependency churn, and documentation merely because
  they touch the same files.
- The dependency direction is forward: foundations first, consumers later.
  A later commit may use or extend an earlier one, but should not overwrite,
  undo, or reimplement it.
- A commit may intentionally be small: a type or interface, a stub, a pure
  move/rename, documentation, a regression test, or a mechanical migration
  can each be its own commit.
- Prefer fewer than 200 changed lines per commit when reasonable. This is a
  reviewability heuristic, not a hard limit. Keep a larger commit when
  splitting would make it misleading, unsafe, mechanically impossible, or
  would separate a tightly coupled/generated change. Record the reason in
  the work log or final report.
- Keep the stack linear. Do not create merge commits in the task's commit
  series. Do not use a later commit to clean up a mistake that could have been
  corrected before the earlier commit; amend or rebuild before publishing when
  history is still private.
- Preserve unrelated user changes. Start by inspecting the worktree and
  distinguish existing changes from work created for this task.

## Workflow

### 1. Inspect and plan before editing

Read the repository's contribution and test instructions. Inspect:

```sh
git status --short
git log --oneline --decorate -n 10
```

Identify the base commit, existing uncommitted work, relevant tests, and any
local commit conventions. If the worktree is dirty, do not reset or discard
anything. Either work around unrelated changes or explain the boundary before
committing.

Write a commit ledger before implementation. For each proposed commit, state:

1. its single purpose;
2. the files or logical area it owns;
3. its prerequisite commits;
4. how it will be verified; and
5. an approximate diff size.

Split by conceptual dependency, not by arbitrary line count. A useful shape
is often: preparatory move/rename → contract/type or stub → focused behavior →
tests → call-site migration → cleanup/docs, but choose the order that keeps
every commit coherent.

### 2. Implement one ledger item at a time

Before each commit:

- Check that the diff contains only that ledger item's purpose.
- Keep pure moves, renames, and formatting separate from behavior changes.
- Add a test in the same commit as behavior when that test is necessary to
  understand the behavior; make a standalone test commit when adding the test
  first is useful for documenting a failing expectation or enabling a later
  implementation.
- Avoid speculative abstractions and unrelated opportunistic cleanup.

After each commit, inspect the staged diff and commit it with a precise,
imperative message. Then verify the commit in isolation as far as the project
allows: run the narrowest relevant test or static check, and run broader checks
at milestones or at the end. A deliberately non-buildable intermediate commit
must be rare and explicitly justified; if unavoidable, keep the break short,
localized, and resolved by the immediately following dependent commit.

### 3. Validate stack quality continuously

After every commit, check:

```sh
git diff --check HEAD^ HEAD
git show --stat --oneline --summary HEAD
git status --short
```

Periodically inspect the whole series against the base:

```sh
git log --oneline --reverse BASE..HEAD
git diff --stat BASE..HEAD
git diff BASE..HEAD
```

Use the actual base commit, not a guessed branch name. Confirm that:

- commits appear in dependency order;
- each commit has one dominant purpose;
- no later commit reverts, duplicates, or silently replaces an earlier
  change;
- each file's evolution is understandable from the series;
- generated or unavoidable large changes are isolated and explained;
- the final tree passes the repository's relevant tests, formatter, linter,
  type checker, and build checks.

Look specifically for anti-patterns such as “add X” followed by “fix X” where
X could have been correct in the first commit, a broad formatting commit that
obscures behavior, a test added long after the behavior it specifies, or a
cleanup commit that changes semantics under a cleanup label.

### 4. Repair before handoff

If the stack is still private and a commit is wrong, amend it or rebuild the
affected portion so the final series is clean. Do not leave a trail of
reversal or correction commits solely to demonstrate that mistakes happened.
If the stack has already been shared, preserve published history unless the
user explicitly authorizes a history rewrite; use a forward fix and explain
the tradeoff.

Do not squash the stack at the end: the small commits are the requested
deliverable. Do not create a merge commit just to combine branches. If the
repository requires a merge commit for integration, keep that integration
operation outside the authored implementation stack where possible.

## Final report

Report the resulting commit range and a compact ledger:

| Commit | Purpose | Approx. change | Verification |
|---|---|---:|---|
| `abc1234` | ... | ... lines | ... |

Also state the base, the checks run, any commit above the heuristic size and
why, and any limitation such as an unavoidable intermediate non-buildable
state or a pre-existing dirty worktree. Do not claim the stack is clean until
the final history and aggregate diff have been inspected.
