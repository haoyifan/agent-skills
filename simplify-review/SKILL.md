---
name: simplify-review
description: Review code the agent just wrote for aggressive simplification and straightforward design, including unnecessary abstractions, assumptions, tests, duplication, and temporary documentation. Use for a simplicity review of recent changes; apply refactoring when requested.
metadata:
  short-description: Aggressively simplify recent code and design
---

# Simplify Review

Review the implementation you just wrote as if you had to maintain it without
the conversation. Challenge your own design, not just individual lines.
Aggressively seek a smaller, more direct implementation of the actual requirements.
Effort already spent is no reason to retain code. A straightforward rewrite of
the affected implementation can be better than polishing an unnecessary design.

Optimize for fewer concepts, branches, states, dependencies, and places a reader
must visit. Fewer lines are useful only when they reduce that burden. Do not
replace clear code with clever expressions or scatter a coherent operation into
tiny helpers to satisfy arbitrary size limits.

Prefer removing an unnecessary abstraction or concept entirely over making it
more elegant. Every retained layer, type, mode, and configuration option should
earn its place through a current requirement or a concrete reduction in complexity.

## Establish the scope and contract

- Read applicable repository instructions and the user's original requirements.
  Inspect the working tree and identify the changes from the current task,
  including staged, unstaged, untracked, and already committed work as relevant.
  Do not assume the latest commit or the entire dirty tree is yours.
- Read the affected code, callers, tests, and nearby existing utilities. Follow
  the relevant data flow beyond the diff so apparent redundancy is verified.
  Keep unrelated cleanup outside the review.
- State the required behavior and real constraints briefly. Separate explicit
  requirements and established contracts from assumptions you introduced.
- Default to a review with concrete recommendations. If asked to simplify,
  refactor, or fix, implement supported changes within the authorized scope.
  Do not treat a review-only request as permission to edit.

## Review all six areas

### 1. Simplify the design aggressively

First describe the simplest end-to-end solution that would meet the requirements
if starting fresh. Compare it with the current implementation. Consider replacing
the design within scope, not merely trimming syntax around it.

- Collapse layers, forwarding wrappers, fragmented helpers, and intermediate
  representations that add no useful boundary. Prefer a direct function or
  ordinary data structure when a framework of classes adds no value.
- Keep related logic together. Make control flow, data ownership, and effects
  visible. Flatten nested branches with guard clauses where that improves reading;
  choose a plain loop over an elaborate transformation pipeline when clearer.
- Reduce stored state. Derive values from a single source of truth when practical;
  remove redundant flags, synchronized copies, and avoidable state combinations.
- Use established repository utilities and standard library capabilities before
  maintaining custom machinery. Count the complexity at call sites as well as
  inside the implementation; moving complexity is not removing it.

### 2. Remove overengineering

- Challenge speculative extension points, configurable policies with one real
  setting, single-purpose factories, unnecessary dependency injection, generic
  type machinery, and abstractions created only for hypothetical future consumers.
- Remove dead paths, unused parameters, obsolete scaffolding, and dependencies
  made unnecessary by the simpler design. Verify callers, exports, registration,
  and supported external consumers before declaring something unused.
- Question caches, concurrency, retries, fallback chains, compatibility shims,
  and custom infrastructure without a demonstrated requirement. Keep mechanisms
  justified by actual reliability, compatibility, or performance needs.
- Prefer deletion, inlining, or consolidation to adding another abstraction to
  manage the complexity of the previous one. A single caller is a reason to
  investigate an abstraction, not automatic proof that it is useless.

### 3. Challenge assumptions

For each assumption driving substantial complexity, identify its evidence and
what becomes simpler if it is removed or relaxed.

- Look for invented requirements: arbitrary extensibility, support for obsolete
  formats, accepting every input shape, configurable ordering, or scale beyond
  the actual use case. Separate these from documented compatibility guarantees.
- Also question restrictive assumptions that create special cases, such as a
  fixed number of items or an unnecessary ordering requirement.
- Normalize and validate at appropriate trust boundaries; avoid repeatedly
  defending internal code against states the boundary already excludes.
- Actively look for reasonable corner cases to leave unsupported when handling
  them materially complicates the design. Evaluate likelihood in the supported
  environment, consequence of failure, and cost of handling. Hypothetical inputs,
  unsupported legacy formats, or recoverable low-impact situations may not warrant
  dedicated machinery. Prefer an existing error path or explicit rejection over
  bespoke recovery when sufficient. Rare alone does not mean safe to ignore.
- For each proposed relaxation, state the case being excluded, why that tradeoff
  is reasonable, and which branches, states, or concepts disappear. Apply it when
  consistent with the authorized scope and actual requirements; surface genuine
  product-contract decisions separately. Do not preserve speculative handling
  simply because you already wrote it.
- Do not replace complexity with an unsupported assumption that inputs are safe,
  operations cannot fail, or consumers do not exist. Preserve security checks,
  data integrity, resource cleanup, concurrency correctness, and required behavior.
  If simplification requires changing a real contract, present that decision
  separately instead of silently calling it a refactor.

### 4. Make every test earn its maintenance cost

For each added or affected test, ask: **What plausible behavioral regression would
make this fail? What distinct protection would disappear if it were deleted?**

- Remove tests with no meaningful assertions, assertions that merely repeat the
  implementation, checks of mocked answers with no real behavior exercised, and
  checks of source text or private structure that do not represent a contract.
- Consolidate cases that exercise the same behavior without adding meaningful
  boundaries. Use parameterization only when it keeps scenarios and failures clear.
- Prefer observable outputs, state changes, errors, and externally meaningful
  effects. Interaction assertions are valuable when the interaction is itself a
  requirement, such as avoiding a duplicate charge or an unnecessary remote call.
- Replace brittle tests when they protect a real behavior. Do not delete useful
  regression, failure-path, boundary, or integration coverage merely because the
  implementation is short or another test touches the same lines.
- Simplify elaborate fixtures, excessive mocking, oversized snapshots, and test
  frameworks built for one case. Do not introduce production abstractions solely
  to preserve an unnecessarily complicated test arrangement.

Recommend deletion with a specific reason and identify surviving coverage when
claiming redundancy. Do not optimize test count or coverage percentage as goals.
Add tests only for a concrete uncovered risk introduced or exposed by the work.

### 5. Unify real duplication

- Find repeated business rules, validation, transformations, and parallel paths
  that must change together. Prefer one canonical implementation, reuse existing
  code where appropriate, and update affected callers consistently.
- Distinguish shared knowledge from coincidentally similar syntax. Do not force
  unrelated behaviors into a generic helper with flags and special cases.
- Reuse authoritative validation results already present in state or returned by
  an earlier operation instead of repeating the same check in downstream layers.
  Verify that the result covers the same invariant and inputs and remains valid
  after intervening changes. Retain revalidation across trust boundaries or when
  mutable state can invalidate it; do not add a new cache or tracking system just
  to avoid a cheap check.
- If an existing abstraction combines unrelated responsibilities, inline or split
  it first. A little local repetition can be simpler than the wrong shared model.

### 6. Remove transactional documentation

- Identify task plans, progress diaries, agent handoffs, scratch investigation
  reports, completion summaries, and test transcripts created only to narrate the
  current work. Keep these in the conversation unless explicitly requested or
  required by repository conventions.
- Preserve durable documentation: setup and usage instructions, API contracts,
  operational runbooks, migration guidance, and design decisions with lasting
  rationale. A document's role and consumers matter more than its filename.
- Remove comments that paraphrase obvious code or describe abandoned approaches.
  Retain explanations of non-obvious constraints and why a surprising choice is
  necessary. Update durable docs affected by the simpler design.
- Before deleting a document, check references and whether it contains unique
  lasting knowledge. Move that knowledge into the appropriate maintained document
  when necessary; do not discard it with the temporary narrative.

## Refactor and verify when authorized

Prioritize changes that eliminate whole concepts or execution paths. Make coherent
changes to implementation, callers, tests, and docs together. Prefer the smallest
straightforward design, even when reaching it requires a substantial rewrite of
the scoped code. Avoid broad stylistic churn or replacing one homegrown framework
with another.

Reuse available verification evidence from the current task before running checks.
Do not repeat a test, build, lint, or other verification merely because a new review
phase began. Establish what already ran, its result, and whether relevant code,
inputs, dependencies, or environment changed afterward. Rerun only invalidated or
missing checks, checks needed to investigate a failure, and checks explicitly
required by repository policy. Old results for changed code are not current proof.

Run the relevant checks still needed. When tests are removed,
verify that retained tests still exercise the promised behavior. For questionable
test value, trace a plausible failure through its assertions or, when useful, make
a temporary deliberate fault to confirm the test detects it; restore that fault.
Report checks that could not run and distinguish pre-existing failures.

Inspect the final diff for accidental behavior changes, leftover imports and
configuration, broken references, and replacement complexity. Stop when remaining
complexity has a concrete purpose; do not manufacture changes to fill the checklist.

## Report in the conversation

Lead with the largest simplification opportunities or completed refactors. For
each material finding, give the location, unnecessary complexity, concrete simpler
alternative, and evidence that required behavior survives. Separate contract
changes and uncertain assumptions from safe refactors.

Briefly account for all six review areas, including those with no actionable
findings. Explain test and documentation deletions specifically. If edits were
made, summarize verification, distinguishing reused results from newly run checks,
and remaining limitations. Do not create a checked-in
review report unless requested. An honest finding of no worthwhile simplification
is better than cosmetic churn.

## Rationale and further reading

These sources inform the review criteria; this skill is self-contained and does
not require browsing them on each invocation.

- [Martin Fowler: YAGNI](https://martinfowler.com/bliki/Yagni.html) — defer speculative capabilities while retaining the ability to change the design.
- [Google: What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html) — assess design, understandability, and test usefulness.
- [Google Testing Blog: Test Behavior, Not Implementation](https://testing.googleblog.com/2013/08/testing-on-toilet-test-behavior-not.html) — protect behavior through implementation changes.
- [Sandi Metz: The Wrong Abstraction](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction) — undo abstractions that accumulate conditional behavior for unrelated cases.
