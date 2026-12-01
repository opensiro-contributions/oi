# oi — optional independent outcome audit (Opensiro roadmap)
**PLAN_ONLY · proposal-stage GO · research NEEDS_EVIDENCE · DRAFT — NOT PUBLISHED**
**One-sentence proposal:** Selective, independently configured read-only outcome auditor with claim-bound direct artifact evidence, typed receipt and return to root control.
**Canonical decision receipt:** [roadmap.md](roadmap.md).
**Technical companion:** [constructor-sufficiency.md](constructor-sufficiency.md).
**Working fork:** opensiro-contributions/oi. **Case:** .opensiro/issues/independent-outcome-audit-20261201/ on opensiro/meta.

## 1. Why Opensiro and central accepted VSM assessment
OpenSiro tests whether VSM-informed organizational constructors make harness engineering more systematic. Research hypothesis, not measured savings or required adoption.

**ACCEPTED HISTORICAL INDEX — not current-HEAD grades or proposed after-states**

S1=A · S2=A · S3=A(P) · S3*=— · S4=— · S5=—

[Accepted assessment](https://github.com/opensiro/vsm-harness-index/blob/964a49b562d3a075e129d9f5853b5dd2e4eb01b8/assessments/oi/oi.md); blob 1fd031639495f3d20e6a10093e49c8ac51761a12, review ref 8dd4c80ab72cb823a6ee20a2d3e446b970303ba8, reviewed 2026-11-30, Profile 0.2.4 / Methodology 0.3.8.
**Repository-wide audit:** 65a48ff95a304338aceb948a1c328c4aecc2a8dd, 2026-12-01; root and direct children; all first-party clients share Kernel. Source tree, architecture, tool loop, scope/coordination, policies, plugins, replay/updater, distribution/tests and Issues/PRs screened. Excludes vendor code, provider and maintainer governance. 82 files changed since historical pin; no new Index grades.

| Function / plain-language role | Historical Index state | Current source-backed owner/closure | Candidate / rank |
| --- | --- | --- | --- |
| **S1 · Operations** | A | [Turn and Kernel](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/docs/architecture.md) model/tool feedback | NO_TARGET: already A |
| **S2 · Coordination** | A | [Root selects partitions/worktrees](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/docs/subagents.md) | NO_TARGET: already A |
| **S3 · Current management** | A(P) | [Child steering/cancel](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/subagent.zig#L826-L905) | NO_TARGET: already A(P); report race prerequisite |
| **S3* · Independent review** | — | [Pre-tool reviewer](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/reviewer.zig#L1-L15) and generic child/stop hooks do not bind alternative outcome audit | P0 |
| **S4 · Future adaptation** | — | [Updater](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/cli/update.zig#L238-L258) selects latest release; [replay](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/replay.zig#L162-L227) compares supplied variants | DEFER: larger prospective loop |
| **S5 · Identity/policy** | — | [Trusted config](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/config.zig#L388-L402) and approvals govern actions | NO_TARGET: no legitimate runtime identity decision evidenced |

**Interpretation:** A = autonomous owner; C = function-specific first-party construction for developer-composed autonomous ownership; P = parent-governed S3/S4/S5; A(P)/C(P) = additional parent mode; — = no material path; ? = unresolved. These are ownership categories, not quality ranks.
**Priority rationale:** S3* can reuse fresh child scope, event store and stop feedback; S4 needs prospective option selection/return, S5 lacks legitimate identity owner.
**Deliberate exclusions / methodology challenge:** Intent to omit S4/S5 UNKNOWN; do not turn permissions into identity governance.
**Contributor / maintainer interests (OPTIONAL):** NOT_STATED for audit; #7 reports delivery loss.

## 2. Selected construction hypothesis and operator outcome
**Target transition:** S3*=— -> S3*=C
**Function-specific disturbance:** HYPOTHETICAL: root claims result complete but ordinary child/root reports omit contradictory workspace evidence.
**Proposed C capability (P0):** Selective, independently configured read-only outcome auditor with claim-bound direct artifact evidence, typed receipt and return to root control.
**Best native operator alternative:** Configure stop hook to run a test, ask explore child, or manually inspect diff; ordinary worker-directed QA is not independent audit.
**Expected user benefit:** HYPOTHETICAL: an independent auditor challenges a selected false claim and returns evidence before verified completion.
**Architectural sufficiency argument:** Trusted opt-in developer selection + scoped fresh auditor with independent artifact access + typed evidence-bound event + actual root corrective feedback. Root retains S3; no mandatory default audit.

## 3. Existing native work versus missing construction
**Track A — native coverage:** [#7](https://github.com/egoist/oi/issues/7) OPEN: late background report loss, not reproduced. [PR #3](https://github.com/egoist/oi/pull/3) merged pre-call reviewer, not audit. Six merged PRs/no open at screening. [Stop hooks](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/Turn.zig#L621-L655) continue root; [plugins](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/docs/plugins.md) spawn fresh child.
**Track B — independent on-top C construction:** Reuse native scopes and feedback; add trusted selective outcome-audit constructor at completion candidate, direct read-only artifact snapshot, strict receipt tied to claim, discrepancy/unknown into root context. No generic supervisor.
| Requirement | Native coverage | Missing |
| --- | --- | --- |
| Independent claim selection and evidence | Fresh read-only child | Trusted selection/claim snapshot contract |
| Judgment and return | Child report and stop continuation | Typed independent audit event, evidence and control feedback |
| Settlement | #7 reports race | Settle pending reports and distinguish unverified status |
**Distinctness and falsifier:** Current equivalent first-party audit already exists; or auditor relies only on self-report, cannot observe independently, or never feeds root control.

## 4. Priorities and minimum sufficient result
- **P0:** Selective, independently configured read-only outcome auditor with claim-bound direct artifact evidence, typed receipt and return to root control.
- **P1:** Settle late background reports; verify snapshot, scope ceilings, schema and budget/cancel behavior; native regression tests.
- **P2:** NONE.
**Proposed C-sufficiency verdict:** PROPOSED_C_SUFFICIENT, hypothesis only.

## 5. Proposed acceptance and stop gates
**Future positive test:** Scripted root claims success; fresh auditor observes contrary artifact, binds receipt and causes new root step.
**Future negative test:** Unselected audit preserves default; scope denied, stale snapshot, malformed receipt, timeout/cancel/budget cannot silently report verified.
**Proposed falsifier:** Current equivalent first-party audit already exists; or auditor relies only on self-report, cannot observe independently, or never feeds root control.
**Validation state:** NOT_RUN.

## 6. Independent paths
**Original-native contribution:** Optional dedicated outcome-audit profile/config at existing root completion. #7 is a distinct repair; do not duplicate.
**Profile / Skills:** No change proposed; existing S3* independent-access criterion controls.
**Domain fork:** MIT fork research only under separate implementation authority.

## 7. Cost hypothesis
Compare native custom hooks and proposed constructor on same tasks: integration, review/test and maintenance. NOT_MEASURED.

## 8. Decision / handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Decision reason / next permitted step:** Source seams support a complete proposed constructor, not a shipped witness. Persist and verify case, then separate publication gate.
**Agent/developer handoff:** [constructor-sufficiency.md](constructor-sufficiency.md) and [roadmap.md](roadmap.md).
**Rights and publication:** MIT; no root contributor/CLA/DCO/AI policy or template found; external non-core PR route unverified. Fork admin/push verified, Issues disabled. DRAFT — NOT PUBLISHED; no public original issue/comment/PR or code change.
**AI disclosure:** Prepared with AI assistance; tests and independent human review not presumed.
