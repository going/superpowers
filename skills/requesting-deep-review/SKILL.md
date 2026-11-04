---
name: requesting-deep-review
description: Use ONLY when the human explicitly requests a deep, thorough, senior-level, or six-lens code review — trigger phrases include "deep review", "review deeply", "thorough review", "senior review", "/deep-review". For ordinary after-task review, use requesting-code-review instead.
---

# Requesting Deep Review

Dispatch a `general-purpose` subagent for a six-lens review: correctness, readability & simplicity, architecture, security, performance, and production readiness — with the readability and architecture lenses drawing on a named Fowler design-smell baseline, plus a dedicated Spec Conformance pass that checks the change against its originating spec requirement by requirement. Structural findings must arrive with a proposed remedy, not just a complaint. Use this when a change warrants deeper scrutiny than the default `requesting-code-review` provides.

**Core principle:** Opt-in only. This skill is NOT auto-invoked by `subagent-driven-development` or `executing-plans`. It runs only when the human explicitly asks for a deep review.

## When to Request Deep Review

**Reach for this (instead of `requesting-code-review`) when:**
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

Resolve the requested base and head to commit SHAs. For a PR, `<target>` is its actual
target branch; do not silently fall back to `HEAD~1` or assume `origin/main`.

```bash
BASE_SHA=$(git merge-base <target> HEAD)
HEAD_SHA=$(git rev-parse HEAD)
git merge-base --is-ancestor "$BASE_SHA" "$HEAD_SHA" && echo base-ok
```

Copy these values from the command output. The target's tip is the wrong base once the
target has moved: the diff then shows the target's newer work as deletions. Record the
repository path, changed files, and whether staged, unstaged, or untracked files are
in scope. A commit-range diff does not include working-tree changes.

Give the reviewer the original requirements and their source, relevant callers and
consumers, invariants, runtime constraints, and available validation commands/results.
Separate human-approved decisions from implementation assumptions. Identify the
highest-impact boundaries and any unavailable evidence; this is context, not a
predetermined verdict.

**2. Dispatch the subagent:**

Use the available agent tool with `subagent_type: "general-purpose"` and pass the filled template at [senior-reviewer.md](senior-reviewer.md) as the prompt. One reviewer owns all six lenses; additional agents are not required per lens.

**Placeholders to fill:**
- `{WHAT_WAS_IMPLEMENTED}` — what you just built
- `{PLAN_OR_REQUIREMENTS}` — original requirements and source; say if unavailable
- `{BASE_SHA}` — starting commit
- `{HEAD_SHA}` — ending commit (working-tree anchor if reviewing uncommitted changes)
- `{DESCRIPTION}` — brief summary
- `{REVIEW_CONTEXT}` — repository path, exact scope, contracts, assumptions, validation evidence and constraints from step 1; include working-tree inspection commands when applicable

**3. Check the returned evidence and coverage:**

A blocking finding needs a trigger reachable in the reviewed revision, code evidence,
impact, and a reproduction or complete static trace. Severity describes impact; evidence
describes confidence.
A plausible concern belongs in open questions until supported. Check cited evidence
against the reviewed version before acting on it.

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
| Trigger | After any task | Explicit opt-in only |
| Subagent | `general-purpose` + `code-reviewer.md` template | `general-purpose` + `senior-reviewer.md` template |
| Framework | 5 implicit categories | 6 named lenses + Fowler design-smell baseline |
| Spec conformance | Folded into review | Original requirements, assumptions, and weakened-test checks |
| Evidence and coverage | Informal | Reproduction/static trace, open questions, explicit INCOMPLETE |
| Severity labels | Critical / Important / Minor | Critical / (no prefix) / Nit / Optional / FYI |
| Change sizing | Not flagged | Diff/file size inspection signals, judged against actual risk |
| Structural findings | Not flagged | Named smell plus a proposed remedy |
| Dependency review | Not flagged | Adds and upgrades — changelog, per-package split, lockfile diff |
| Change description | Not flagged | Explicit finding |
| Dead code | Not explicitly checked | Explicit "ask before remove" step |
| Typical use | Routine per-task review | Pre-merge or high-stakes changes |

## Example

Illustrative review of an invoice endpoint:

```text
Human: Deep-review the invoice lookup change against the tenant-isolation requirement.

[Dispatch general-purpose subagent with the filled template]
  WHAT_WAS_IMPLEMENTED: Invoice lookup refactor
  PLAN_OR_REQUIREMENTS: Original requirement: reject a different tenant's invoice with 403
  BASE_SHA / HEAD_SHA: Resolved commits for the requested range
  DESCRIPTION: Replace tenant-scoped lookup with lookup by invoice ID
  REVIEW_CONTEXT: Auth middleware sets req.user but does not check invoice ownership;
    findById has no tenant filter; current tests changed cross-tenant expectations to 200.

[Subagent returns]
  Verdict: REQUEST CHANGES; coverage: complete for the supplied scope
  Blockers:
    B1 — src/invoice.ts:41 — any signed-in user can read another tenant's invoice —
      recheck: same-tenant request succeeds; cross-tenant request returns 403
  Security: Critical — src/invoice.ts:41 returns another tenant's invoice to any
    signed-in user who supplies its ID. Static trace: auth middleware → unscoped
    findById → res.json, with no tenant comparison. Restore the tenant check.
  Spec: R1 implemented but wrong; green tests now assert the opposite of R1.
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

- [lean4-skills: evidence discipline](https://github.com/cameronfreer/lean4-skills/blob/83582df9d9172456993929f32ac4dd9d99c6211c/plugins/lean4/skills/lean4/references/disprove-engine.md) and [blocked-work handoff](https://github.com/cameronfreer/lean4-skills/blob/83582df9d9172456993929f32ac4dd9d99c6211c/plugins/lean4/skills/lean4/references/handoff-contract.md): distinguish validated claims from candidates, preserve the target, and resume on new evidence.
- [claude-lean-skill: review brief and boundary checks](https://github.com/civillizard/claude-lean-skill/blob/a29eb98f9ed65438e5223efe81c98314e88ddf1c/skills/lean/SKILL.md): supply contracts and source access, examine the spec itself, and bound unproductive review loops.

These are adapted review methods, not runtime dependencies. Ordinary tests and static traces do not provide Lean's formal proof guarantees; passing tests does not exempt code from review.
