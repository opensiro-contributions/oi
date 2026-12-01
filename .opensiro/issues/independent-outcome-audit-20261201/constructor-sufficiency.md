# oi — source-native C-construction technical contract
Canonical storage: opensiro-contributions/oi@opensiro/meta:.opensiro/issues/independent-outcome-audit-20261201/.
[issue.md](issue.md) · [roadmap.md](roadmap.md). PLAN_ONLY. **DRAFT — NOT PUBLISHED**.

## 1. Function-specific construction boundary and methodology checks
**Source and mode boundary:** 65a48ff95a304338aceb948a1c328c4aecc2a8dd. Root Turn and direct children across native CLI, ACP, HTTP, C ABI; excludes vendor/maintainer/provider governance. Historical vector in receipt.
**Target transition:** S3*=— -> S3*=C
**Six-function dependencies (S1/S2/S3/S3*/S4/S5):** S1 produces claim; S2 bounds child worktrees; S3 root chooses remediation; S3* audit independently challenges selected claim; S4/S5 unchanged. Parent rights ceiling holds.
**Function witness:** When routine reporting insufficient, trusted selective trigger appoints independent fresh read-only auditor with direct access to bound workspace artifacts. Auditor owns corroborate/discrepancy/unknown judgment; root owns response.
**Counterfactual owner test:** Without configured auditor, generic stop event and child report still work, but no independently selected claim-specific alternative judgment returns.
**Possible methodological negative control:** Pre-call reviewer and worker-directed QA are not S3*; deliberate omission UNKNOWN.
**Contributor / maintainer priorities:** NOT_STATED; #7 is report delivery.

## 2. Source-pinned baseline and parallel native Track A / on-top Track B
**Original native workflow:** [Turn.stopHooks](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/Turn.zig#L621-L655) sends last_message and session_id; continue appends context and nextStep. [Turn.finish](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/Turn.zig#L812-L833) emits terminal event, releases scope. [Delivery](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/subagent.zig#L925-L972) returns early if parent scope active.
**Closest existing solution:** User stop-hook, fresh explore child, manual diff or replay. Generic plugin spawn accepts running session ID. No packaged claim-specific audit.
**Relevant original Issues/PRs:** [#7](https://github.com/egoist/oi/issues/7) open, source-supported report race NOT_RUN. [#3](https://github.com/egoist/oi/pull/3) maintainer-authored/AI-disclosed; head 392f9b19bee22bc65ba9f60a863a497c758baea4, merged 4dbc602a51f81c52288358e3dec5f9f2b7eca09c pre-tool reviewer. Six merged PRs, no open at screening.
| C link | Track A | Track B | Falsifier |
| --- | --- | --- | --- |
| Select claim independently | Hooks and generic profiles | Trusted selective auditor config and native root seam | Worker controls selection/verdict |
| Alternative evidence | Fresh read-only child and scope | Claim/snapshot ID, direct artifact access, strict receipt | Only self-report |
| Feedback | Stop hook continue and child report | Persist audit event, root corrective context, explicit unverified result | No effect on root |
**On-top distinctness:** Ordinary #7 report repair is independent; pre-call reviewer lacks tool output. Generic hook can check, but no first-party audit contract. Dedicated optional constructor avoids new orchestration framework.
**Source ambiguity / rights blockers:** MIT; no root CONTRIBUTING/CLA/DCO/AI policy/template found; non-core PR path unverified. Native tests NOT_RUN. Initial publication history HISTORY_UNVERIFIED.

## 3. Minimal complete S3* first-party C construction
**Required property:** Developer composes independent autonomous audit owner, alternative evidence challenges selected ordinary claim and informs control; not mandatory QA.
| Native component | Existing source | Proposed edit | Authority / effect |
| --- | --- | --- | --- |
| Trusted selection | [config](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/config.zig#L388-L402), [end_turn](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/Turn.zig#L531-L534) | Opt-in selective auditor profile/selector, claim ID, eligibility and root-only trigger after ordinary completion candidate, settle pending reports | Developer composes; runtime enforces budgets; no audit recursion |
| Independent evidence and receipt | [child completion](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/subagent.zig#L477-L527), [Scope](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/Scope.zig#L264-L306), [plugins](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/docs/plugins.md) | Fresh foreground child direct read-only snapshot/artifact access, no unnecessary network/spawn. Validate typed corroborate/discrepancy/unknown and evidence refs beyond looksLikeJson; bind to claim and snapshot | Auditor judges, no writes/privilege expansion |
| Return | [stopHooks](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/Turn.zig#L621-L655), [finish](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/src/Turn.zig#L812-L833) | Append independent audit event, deliver evidence/unknown to root; distinguish ordinary complete from verified; explicit budget/cancel outcomes | Root can correct, decline or explain; audit doesn't allocate resources |
**Architectural C-sufficiency argument:** Together the native trigger, trusted developer composition, independent direct observation, evidence-bound judgment and control return fulfill the proposed audit chain. Current generic mechanisms reuse most transport but not function-specific contract. Current equivalent first-party audit already exists; or auditor relies only on self-report, cannot observe independently, or never feeds root control.
**Explicit non-goals:** No audit of every turn, new S4/S5 owner, elevated rights, or universal proof.
**Implementation dependency graph:** P1 settle pending reports and verify scope/receipt; P0 selection + direct independent evidence + typed receipt + control feedback; then native tests.

## 4. Priorities, optional alternative and stopping rules
**P0 and P1:** Selective, independently configured read-only outcome auditor with claim-bound direct artifact evidence, typed receipt and return to root control. Settle late background reports, snapshot, scope, schema and budget/cancel.
**P2:** NONE.
**Alternative path:** Use ordinary stop-hook test or #7 repair for their own scope; no independent audit claim.
**Stop:** Current equivalent first-party audit already exists; or auditor relies only on self-report, cannot observe independently, or never feeds root control. Stop if rights denied; missing measured savings alone not NO_GO.

## 5. Future source-native acceptance — derive tests, do not copy a matrix
**Native test commands and entry points:** [docs/development.md](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/docs/development.md) lists zig build test and zig build e2e; [tests/e2e.sh](https://github.com/egoist/oi/blob/65a48ff95a304338aceb948a1c328c4aecc2a8dd/tests/e2e.sh#L1190-L1206) stop hooks, child and plugin tests L699-L741 and L1365-L1379. Zig not on VM PATH. NOT_RUN.
**Positive functional closure:** Scripted root falsely claims success; auditor reads contrary artifact, records claim-bound discrepancy and root receives corrective context.
**Independent alternative (where applicable):** Same task with corroborating artifact yields corroborate; another trusted policy changes lawful selection. Transport does not decide verdict.
**Negative authority and compatibility (where applicable):** No selection preserves native behavior; unauthorized write, stale snapshot, malformed schema, late child completion, budget/cancel must not produce falsely verified status.
**Matched native alternative:** Same false claim with ordinary child report and generic stop hook; compare evidence and subsequent root behavior.
| Proposed case | Setup | Expected effect | Falsifier |
| --- | --- | --- | --- |
| Contradiction | Mock provider/false claim | Independent read + discrepancy event + later root step | Only self-report/no feedback |
| Corroboration/opt-out | Correct artifact and disabled config | Distinct receipt / native behavior | Hardcoded audit |
| Settlement/authority | Stale snapshot, delayed child, denied scope | Explicit unknown/denial | False verified state |
Results NONE / NOT_RUN.

## 6. Proposal verdict, falsification, evidence ownership and handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Primary falsifier:** Current equivalent first-party audit already exists; or auditor relies only on self-report, cannot observe independently, or never feeds root control.
**Validation state:** NOT_RUN
**Ownership of truth:** Original owns source facts; Index historical grade; [roadmap.md](roadmap.md) proposal; future independent native test and assessment own actual outcome.
**Cost status:** NOT_MEASURED
**Next permitted action:** Internal plan persistence, history/native payload gate; no code or public post without separate approval.
**Human backlink:** [issue.md](issue.md); **case receipt:** [roadmap.md](roadmap.md).
**AI disclosure:** AI-assisted, no native test or human approval claimed.
