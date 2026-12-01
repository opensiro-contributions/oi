# Proposal: optional independent outcome audit for oi — Opensiro VSM architecture review

## Proposal in the project's own terms

We propose an optional outcome-audit hook that lets developers commission a fresh read-only child to inspect selected completion claims against workspace artifacts and return evidence to the root session before it finishes.

**What exists today:** oi has [subagents](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/docs/subagents.md), read-only scopes and [stop hooks](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/Turn.zig#L621-L655).
**What may be missing:** A developer-composable audit contract binding a claim, independent artifact observation and structured result to a subsequent root decision.
**Closest existing project-native solution:** A configured stop hook and fresh subagent can supply much of the machinery. We would prefer extending these seams rather than introducing a separate review engine.
**Existing discussion:** [Issue #7](https://github.com/egoist/oi/issues/7) (open) concerns late background reports; [PR #3](https://github.com/egoist/oi/pull/3) (merged) reviews risky calls before execution. Neither was found to provide this specific outcome-audit contract. Bounded live history search found no matching proposal.

Maintainers determine whether this belongs in oi.

## How we reached this proposal — Opensiro VSM assessment

The Viable System Model (VSM) assessment describes organizational functions and decision ownership, not product quality, safety or maturity.

**Historical assessment:** [accepted Index assessment](https://github.com/opensiro/vsm-harness-index/blob/964a49b562d3a075e129d9f5853b5dd2e4eb01b8/assessments/oi/oi.md), Index commit 964a49b562d3a075e129d9f5853b5dd2e4eb01b8, assessment blob 1fd031639495f3d20e6a10093e49c8ac51761a12, reviewed 2026-11-30; original review_REF 8dd4c80ab72cb823a6ee20a2d3e446b970303ba8; Profile 0.2.4, Skills Methodology 0.3.8.
**Boundary:** One root coding session and its direct children in the shared Kernel across CLI, ACP, HTTP and C ABI; excludes vendor libraries, model providers and maintainer governance.
**Current original HEAD:** [65a48ff95a304338aceb948a1c328c4aecc2a8dd](https://github.com/egoist/oi/commit/65a48ff95a304338aceb948a1c328c4aecc2a8dd), observed 2026-12-01. The vector below is historical; source changed since assessment.

| Key | Organizational function | Historical state | Evidence or limitation |
| --- | --- | --- | --- |
| **S1 · Operations** | Performing work | A | Model-driven tool execution in Turn |
| **S2 · Coordination** | Preventing interference | A | Parent partitions tasks and worktrees |
| **S3 · Current management** | Managing current operations | A(P) | Root can steer/cancel children; operator can stop |
| **S3* · Independent audit** | Complementary access to operational reality | — | Pre-call reviewer and generic child/stop hooks do not establish claim-bound audit closure |
| **S4 · Future adaptation** | External change and adaptation options | — | Release updater and replay do not establish prospective adaptation loop |
| **S5 · Identity and policy** | Ultimate policy and authority | — | Permission configuration does not establish identity governance |

**How to read the states (Opensiro Skills notation, not VSM theory):**

- `A` — autonomous agent closes the relevant function.
- `C` — first-party function-specific construction path requires developer composition.
- `P` — parent-governed closure for S3, S4 or S5.
- `A(P)` / `C(P)` — independently evidenced parent mode alongside A or C.
- `—` — no material first-party path evidenced within the assessed boundary.
- `?` — insufficient evidence for either positive mapping or bounded absence.

These are ownership modes, not ranks or requirements.

## Why this particular construction?

**Whole-repository prioritization:** S1–S3 have accepted positive mappings. S3* can reuse child isolation and stop feedback; S4 would require a distinct prospective decision loop and S5 a legitimate identity owner. Maintainer preference: NOT_STATED.
**Construction hypothesis:** S3*=— -> S3*=C. Proposed future constructor only, not a new accepted assessment.
**Native building blocks:** [Turn stop hooks](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/Turn.zig#L621-L655), [child lifecycle](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/subagent.zig#L905-L972), [plugins](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/docs/plugins.md).
**Minimal proposed addition:** Trusted opt-in audit selector/profile; independent read-only child inspecting artifacts directly; typed corroborate/discrepancy/unknown receipt bound to claim and snapshot; return evidence to root control without transferring remediation authority.
**Scope exclusions:** No mandatory QA, new policy owner, general security guarantee or automatic S4/S5 construction. Ordinary #7 report delivery remains a separate repair.

## Proposed approach and validation

1. Reuse scoped child execution and stop feedback at the completion seam; settle pending reports and capture claim/snapshot identity.
2. Let a trusted developer-selected auditor independently inspect artifacts and produce a structured observation. Root decides whether to continue, correct, or report uncertainty; the worker cannot control the audit verdict.
3. Test false/true claims, direct artifact access, subsequent root step, opt-out, stale snapshots, invalid receipts, denied permissions, late reports, cancellation and limits using native mock-provider tests. NOT_RUN.

**Hypothesized benefit:** A root can detect and reconsider a selected false completion claim using an alternative observation rather than the worker's report alone.
**How to falsify:** An equivalent native constructor already exists; the auditor lacks independent observation or authority; the result never returns to control; or the added complexity is unjustified.
**Cost status:** NOT_MEASURED. Cost reduction remains a hypothesis.

## Feedback requested

Would an optional outcome-audit contract fit oi? Is an existing hook or plugin pattern already sufficient? Would a smaller change at the stop/child lifecycle seam be preferable, or should this remain an external experiment? Corrections to the mapping are welcome.

## Three independent ways to participate

- Improve this harness through a focused native change if maintainers want it.
- Challenge or improve the public Profile/Skills mapping and assumptions.
- Explore the hypothesis in a permitted experimental fork without requiring upstream adoption.

## Research attribution and AI disclosure

[Opensiro Upstream](https://github.com/opensiro/upstream) · [VSM Profile](https://github.com/opensiro/vsm-harness-profile/blob/main/PROFILE.md) · [VSM Skills](https://github.com/opensiro/vsm-harness-skills) · [VSM Index](https://github.com/opensiro/vsm-harness-index)

**AI involvement:** AI-assisted research and proposal. No independent human validation, maintainer endorsement, implemented constructor, accepted new grade or measured improvement is implied.
