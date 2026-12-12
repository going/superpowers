---
name: requesting-deep-review
description: Use ONLY when the human explicitly requests a deep, thorough, senior-level, or six-lens code review — trigger phrases include "deep review", "review deeply", "thorough review", "senior review", "/deep-review". For ordinary after-task review, use requesting-code-review instead.
---

# Requesting Deep Review

Review correctness, readability & simplicity, architecture, security, performance,
and production readiness. Check repository standards and original requirements
independently. A change can follow every convention and still deliver the wrong behavior.

**Core principle:** Opt-in only. This skill is NOT auto-invoked by `subagent-driven-development` or `executing-plans`. It runs only when the human explicitly asks for a deep review.

## When to Request Deep Review

**Examples where a human might request a deep review:**
- About to merge a significant change — security-sensitive, architecture-altering, or data-handling code
- Following up on a close-call fast review and you want an independent, more rigorous lens
- Cross-cutting refactor touching many modules
- Changes that are hard to roll back (migrations, external-facing APIs, data format changes)

**Keep using `requesting-code-review` (the fast path) when:**
- Routine task completion during subagent-driven development
- Self-contained feature work with good test coverage
- Anything small enough that the overhead of a deep review isn't earned

## How to Request

**1. Freeze the scope and prepare a review brief:**

For a PR, set `TARGET_REF` and `HEAD_REF` to its actual target and source refs.
Resolve the source independently of the current checkout. Diff from their common
ancestor so newer target-only commits don't appear as deletions.

```bash
HEAD_SHA=$(git rev-parse --verify --end-of-options "${HEAD_REF}^{commit}") &&
TARGET_SHA=$(git rev-parse --verify --end-of-options "${TARGET_REF}^{commit}") &&
BASE_SHA=$(git merge-base "$TARGET_SHA" "$HEAD_SHA") &&
git merge-base --is-ancestor "$BASE_SHA" "$HEAD_SHA" &&
printf 'Base %s\nHead %s\n' "$BASE_SHA" "$HEAD_SHA" &&
git diff --stat "$BASE_SHA" "$HEAD_SHA"
```

For an explicit two-commit comparison, verify and use those exact endpoints. For
working-tree-only changes, anchor both SHAs at HEAD. Record the repository path and
the layers requested: `git diff --cached`, `git diff`, and/or files listed by
`git ls-files --others --exclude-standard`. Check the contents of in-scope untracked
files. Stop on unresolved refs or an empty scope after checking all requested layers.
Report the missing ref or empty comparison. Never substitute a guessed range.

Collect two sets of sources for the brief:

- **Spec.** Start with the human's request and approved decisions. Follow relevant
  issue or PR references in the description and commits, then look for matching
  design docs or plans. Verify that each source applies. Label assumptions,
  unavailable sources and conflicting versions explicitly.
- **Standards.** Check repository and path-specific guidance at the reviewed
  revision, including `AGENTS.md`, `CONTRIBUTING.md` and `CODING_STANDARDS.md`
  where present. Include applicable rules, exceptions and source locations.

Add relevant callers, consumers, invariants, runtime constraints, available
validation commands/results and any limits on running experiments.

**2. Dispatch the subagent:**

Give one reviewer a fresh context with the filled [senior-reviewer.md](senior-reviewer.md)
prompt. Use the harness's general-purpose agent type. One reviewer owns all six lenses.

**Placeholders to fill:**
- `{WHAT_WAS_IMPLEMENTED}` — what you just built
- `{PLAN_OR_REQUIREMENTS}` — original requirements and source; say if unavailable
- `{BASE_SHA}` — starting commit
- `{HEAD_SHA}` — ending commit (working-tree anchor if reviewing uncommitted changes)
- `{DESCRIPTION}` — brief summary
- `{REVIEW_CONTEXT}` — repository path, exact scope, standards and exceptions, contracts, assumptions, validation evidence and constraints from step 1. Include working-tree inspection commands when applicable.

**3. Check the returned evidence and coverage:**

Check standards and spec results separately, then reconcile them with Blockers.
For a behavioral blocker, verify a reachable trigger, impact and reproduction or
complete static trace. For a mandatory rule, verify the source, applicability and
violating change. Keep unsupported concerns in Open Questions.

Verify that checks cover the requested snapshot. A dirty checkout can contain a
fix or test absent from the commit. For a changed condition, look for a controlled
regression experiment in a disposable copy or a reason it couldn't run. If the
behavior demonstrably changes and the same tests still pass, they missed that
regression. Evaluate the original behavior separately.

The verdict is `APPROVE`, `REQUEST CHANGES`, or `INCOMPLETE`. `INCOMPLETE` means a
material evidence or coverage gap prevents a decision, not that a defect was found.
A confirmed blocker still warrants `REQUEST CHANGES` even when coverage is incomplete;
the report must disclose that gap. Resume blocked work when new evidence is available,
and revalidate findings if the target changes.

**4. Act on feedback:**

Start from the report's Blockers list and run each recheck after its fix. Handle everything else by the Severity Prefixes table below.

## Severity Prefixes

| Prefix | Meaning | Action |
|---|---|---|
| **Critical:** | Blocks merge — confirmed severe impact (e.g., security breach, data loss, broken core functionality) | Fix immediately |
| *(no prefix)* | Required | Fix before merge |
| **Optional:** / **Consider:** | Suggestion — not required | Judgment call |
| **Nit:** | Minor / style | Skip if you want |
| **FYI:** | Informational | Note for context; no action |

This is richer than `requesting-code-review`'s Critical / Important / Minor — the distinction is load-bearing so authors don't treat all comments as required.

**The reviewer's approval bar:** APPROVE when the reviewed scope improves overall code health, has no supported blockers, and has adequate coverage for its risks. A REQUEST CHANGES verdict means supported problems, not stylistic disagreement. Missing critical evidence yields INCOMPLETE, never an invented blocker or a claim that nothing is wrong. Line counts and named smells are inspection signals; only demonstrated impact or an explicit repo requirement makes them blocking.

## Contrast with `requesting-code-review`

| Aspect | `requesting-code-review` (fast) | `requesting-deep-review` (this) |
|---|---|---|
| Trigger | Major features, milestones or before merge | Explicit opt-in only |
| Subagent | `general-purpose` + `code-reviewer.md` template | `general-purpose` + `senior-reviewer.md` template |
| Framework | 5 implicit categories | 6 named lenses + Fowler design-smell baseline |
| Standards and spec | Folded into review | Separate rule citations and requirement-by-requirement results |
| Evidence and coverage | Informal | Verified snapshot, isolated regression check, explicit INCOMPLETE |
| Severity labels | Critical / Important / Minor | Critical / (no prefix) / Nit / Optional / FYI |
| Change sizing | Not flagged | Diff/file size inspection signals, judged against actual risk |
| Structural findings | Not flagged | Named smell plus a proposed remedy |
| Dependency review | Not flagged | Adds and upgrades — changelog, per-package split, lockfile diff |
| Change description | Not flagged | Explicit finding |
| Dead code | Not explicitly checked | Explicit "ask before remove" step |
| Typical use | Routine branch review | Pre-merge or high-stakes changes |

## Example

Illustrative review of an invoice endpoint:

```text
Human: Deep-review the invoice lookup change against the tenant-isolation requirement.

[Dispatch general-purpose subagent with the filled template]
  WHAT_WAS_IMPLEMENTED: Invoice lookup refactor
  PLAN_OR_REQUIREMENTS: Original requirement: reject a different tenant's invoice with 403
  BASE_SHA / HEAD_SHA: Resolved commits for the requested range
  DESCRIPTION: Replace tenant-scoped lookup with lookup by invoice ID
  REVIEW_CONTEXT: CONTRIBUTING.md §API requires an integration test for each endpoint.
    Inspect auth middleware, invoice lookup and the changed cross-tenant assertion.

[Subagent returns]
  Verdict: REQUEST CHANGES; coverage: complete for the supplied scope
  Blockers:
    B1 — src/invoice.ts:41 — any signed-in user can read another tenant's invoice —
      recheck: same-tenant request succeeds; cross-tenant request returns 403
  Security: Critical — src/invoice.ts:41 returns another tenant's invoice to any
    signed-in user who supplies its ID. Static trace: auth middleware → unscoped
    findById → res.json, with no tenant comparison. Restore the tenant check.
  Standards: Integration test present, satisfying CONTRIBUTING.md §API.
  Spec: R1 implemented but wrong (B1). The test now expects 200 instead of 403.
  Regression check: Skipped. The original snapshot already violates R1.
  Verification: static trace confirmed; regression test not run in this environment.

[Fix authorization and restore the original regression assertion; re-review the new version]
```

## Red Flags

**Never:**
- Run both reviewers on the same diff "just to be thorough" — pick one
- Use this for routine per-task review (the fast path exists for a reason)
- Ignore severity prefixes when acting on findings

**If the senior reviewer is wrong:**
- Push back with technical reasoning
- Show code/tests that prove it works
- Request clarification or re-review with more context

## How This Skill Is Wired

Two files work together — keep them in sync when the review brief, evidence/coverage contract, six-lens framework, design-smell baseline, Spec Conformance pass, severity prefixes, or output format changes:

- `skills/requesting-deep-review/SKILL.md` (this file) — when and how to dispatch.
- `skills/requesting-deep-review/senior-reviewer.md` — the dispatch template with `{PLACEHOLDERS}`; the orchestrating agent fills it in and passes it as the subagent's prompt.

This file briefs the caller; the template briefs the reviewer. Keep the caller's summary and severity table aligned with the detailed review criteria.

## Method Sources

- [Addy Osmani, Code Review and Quality](https://github.com/addyosmani/agent-skills/tree/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/code-review-and-quality) — check the reviewed revision and test whether a plausible regression escapes the suite.
- [Matt Pocock, Code Review](https://github.com/mattpocock/skills/tree/26fa27ad68141638ee4bc87a99b37dbca79a13da/skills/engineering/code-review) — pin the comparison, trace standards to their sources and evaluate the spec independently.
- [lean4-skills: evidence discipline](https://github.com/cameronfreer/lean4-skills/blob/83582df9d9172456993929f32ac4dd9d99c6211c/plugins/lean4/skills/lean4/references/disprove-engine.md) and [blocked-work handoff](https://github.com/cameronfreer/lean4-skills/blob/83582df9d9172456993929f32ac4dd9d99c6211c/plugins/lean4/skills/lean4/references/handoff-contract.md): distinguish validated claims from candidates, preserve the target, and resume on new evidence.
- [claude-lean-skill: review brief and boundary checks](https://github.com/civillizard/claude-lean-skill/blob/a29eb98f9ed65438e5223efe81c98314e88ddf1c/skills/lean/SKILL.md): supply contracts and source access, examine the spec itself, and bound unproductive review loops.

These are adapted review methods, not runtime dependencies. Ordinary tests and static traces do not provide Lean's formal proof guarantees; passing tests does not exempt code from review.
