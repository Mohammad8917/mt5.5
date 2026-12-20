<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0311
FILE_NAME: drawing_refresh_cycle.md
FILE_PATH: architecture/domains/13-drawing/lifecycle/drawing_refresh_cycle.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: lifecycle
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: REFRESH_GATE_AND_RECONCILIATION_CONSUMPTION_RULES_SPECIFIED_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the lifecycle sequence and non-mutating decision gates for refreshing/re-evaluating an existing managed drawing from current chart and market evidence.
SCOPE: Refresh triggers, Monitoring-result intake, input snapshot and revision binding, Reconciliation-result handling, revalidation handoff, update/no-change/replacement decision, stop/recovery outcomes, and cycle completion.
OUT_OF_SCOPE: Monitoring policy and outcome production, Reconciliation schema/algorithm/outcome production, drawing update/replacement proposal schema, and low-level chart object mutation.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 13-drawing monitoring/validity/ownership/identity/anchors/style/reconciliation/revision/update-versus-replacement policies, 08-chart chart state, 09-market-data observations, and 10-market-structure source results only.
FORBIDDEN_DEPENDENCIES: Market-analysis algorithms, order execution, direct terminal input implementation, persistence backend internals, and redefinition of source-owned Monitoring/Reconciliation outcomes.
DEPENDENCY_DIRECTION: Consumes separately produced Monitoring and Reconciliation results and orchestrates the non-mutating refresh decision sequence; it emits a cycle outcome or delegates proposal creation to its separately owned contract.
UPSTREAM_DEPENDENCIES: 13-drawing monitoring, ownership, validity, identity, anchors/style, reconciliation, revision lineage, and update-versus-replacement policy; 08-chart state; 09 observations; 10 source results.
DOWNSTREAM_CONSUMERS: 13-drawing update/replacement/removal proposal contracts; 05-interaction only for separately authorized execution; 15-persistence; 18-validation.
PUBLIC_INTERFACES: TBD
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Conceptual inputs are specified in Sections 2–4: refresh trigger; exact managed Drawing ID and accepted revision; chart identity, terminal generation and reference snapshot; separately produced Monitoring result and its aggregate outcome; separately produced Reconciliation result and its source-defined outcome; ownership/validity evidence; accepted desired semantic state; source freshness and provenance. Field-level typed schema remains TBD and must be owned by the relevant contracts.
OUTPUTS: Refresh-cycle outcome with status, reason code, exact drawing/revision/chart/snapshot binding, consumed source-result references, and any separately owned proposal reference. Statuses and stop/recovery outcomes are specified in Sections 5–7; field-level typed schema remains TBD.
PRECONDITIONS: Exact managed drawing identity, expected revision, chart context and source-result bindings must be established before a change proposal can be considered; all source results must be admissible and current under their owning contracts.
POSTCONDITIONS: The cycle emits one explicit outcome. It performs no chart mutation. No change proposal is emitted from a blocked, unresolved, stale, mismatched, duplicate, ambiguous, or unknown state. A proposed change remains subject to its own contract and independent authorization.
ERROR_CONTRACT: TBD — typed error classes and stable error codes remain to be defined by the relevant contracts.
FAILURE_BEHAVIOR: Missing/mismatched Monitoring or Reconciliation inputs, non-current evidence, unknown ownership, revision conflict, or unresolved source state stops the affected path as specified in Sections 5–7; no unsafe proposal is emitted.
VALIDATION_RULES: Consume source-owned outcomes without redefining them; validate exact Drawing ID/revision/chart-generation/snapshot binding; apply the Monitoring and seven-outcome Reconciliation gates in Sections 3–5; reject stale or inadmissible evidence; preserve the no-mutation boundary.
DATA_OWNERSHIP: 13-drawing owns the refresh-cycle decision, ordered workflow state, stop/recovery classification, reason record, and consumed-result references. Monitoring findings/outcomes, Reconciliation outcomes, validity/ownership state, chart and market evidence, revision lineage, update-versus-replacement criteria, and proposal records remain owned by their respective source contracts.

INVARIANTS:
- Refresh evaluation is non-mutating.
- Source-owned Monitoring and Reconciliation outcomes are consumed, never redefined or produced here.
- All decisions are bound to one exact managed Drawing ID, expected revision, chart identity, terminal generation, and reference snapshot.
- A stop condition cannot be bypassed by visual similarity, inferred success, or a later step in the same cycle.
- No change proposal is emitted while ownership, revision, source freshness, chart context, or prior action state is unresolved.
- Monitoring COMPLETE and Reconciliation MATCHED are evaluation outcomes, never execution authorization.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Cycle inputs and consumed source-result references are immutable for the evaluation; output records are immutable.
CONCURRENCY_SAFETY: One refresh cycle per managed drawing/revision is active at a time; competing revision changes invalidate the cycle.
THREAD_SAFETY: Define if applicable.
RESOURCE_MANAGEMENT: Define if applicable.
SECURITY_REQUIREMENTS: TBD
PRIVACY_REQUIREMENTS: TBD
LOGGING_POLICY: TBD
OBSERVABILITY: TBD
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: The behavioral cases in Section 9 are mandatory before implementation; test implementation and execution evidence remain pending.
UNIT_TESTS: Monitoring aggregate gate; seven Reconciliation outcome decisions; binding/freshness/ownership/revision checks; stop-state and exit-condition classification.
INTEGRATION_TESTS: Consume separately produced Monitoring and Reconciliation results without invoking or reproducing either producer; verify proposal delegation only after all gates pass.
CONTRACT_TESTS: Source outcome compatibility, exact identity/revision/chart/snapshot binding, and no ownership/schema duplication.
REGRESSION_TESTS: Existing no-change, update/replacement delegation, stale proposal conflict, partial prior action, chart-generation change, and no-mutation behavior.
NEGATIVE_TESTS: All stop outcomes; absent/mismatched results; stale evidence; revision conflict; unknown ownership; duplicate/ambiguous state; any attempted proposal from a blocked state.
EDGE_CASE_TESTS: Monitoring FINDINGS_PRESENT with unrelated versus drawing-relevant findings; simultaneous FAIL/UNKNOWN evidence; changed chart context during cycle; repeated trigger for same revision; revalidation that remains inconclusive.
ACCEPTANCE_CRITERIA: All three Monitoring outcomes and all seven Reconciliation outcomes have explicit, safe cycle behavior; every stop has a status, reason, and exit condition; proposals are impossible from unresolved or unsafe states; source ownership and non-mutation boundaries are preserved.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: TBD
BACKWARD_COMPATIBILITY: TBD
BREAKING_CHANGE_POLICY: TBD
DEPRECATION_POLICY: TBD
MIGRATION_REQUIREMENTS: TBD
LIFECYCLE_STATUS: SPECIFICATION_PENDING

REQUIREMENT_IDS: TBD
CONTRACT_IDS: TBD
ADR_IDS: TBD
TEST_IDS: REFRESH-MONITORING-GATE-001..003; REFRESH-RECON-STATUS-001..007; REFRESH-STOP-EXIT-001; REFRESH-BINDING-002; REFRESH-REVISION-003; REFRESH-OWNERSHIP-004; REFRESH-FRESHNESS-005; REFRESH-NO-UNSAFE-PROPOSAL-003; REFRESH-NO-MUTATION-006; REFRESH-PRIOR-ACTION-007; REFRESH-BOUNDARY-008; REFRESH-IDEMPOTENCY-009; REFRESH-FINDING-DISPOSITION-010..011; REFRESH-RECOVERY-DEPENDENCY-012; REFRESH-DUPLICATE-DEPENDENCY-013
RISK_IDS: TBD
RELATED_FILES: monitoring/drawing_monitoring_policy.md; reconciliation/drawing_state_reconciliation.md; verification/drawing_postcondition_evidence.md; lifecycle/drawing_replacement_vs_update_policy.md
REFERENCES: TBD
ARCHITECTURE_APPROVAL: PENDING
CODE_REVIEW_STATUS: PENDING
LAST_REVIEWED: NOT_YET_REVIEWED
REVIEWER: PENDING
-->

# Drawing Refresh Cycle Contract

## 1. Responsibility

This contract defines the ordered, non-mutating decision workflow for refreshing or re-evaluating an existing managed drawing from current chart and market evidence. It consumes separately produced Monitoring and Reconciliation results. It does not implement their policies or algorithms, create proposal records owned by other contracts, dispatch terminal input, or mutate chart objects.

## 2. Refresh triggers and evaluation binding

A refresh cycle may be initiated by:
- a Monitoring result that requires follow-up;
- a new accepted market-structure result;
- a source invalidation or revalidation event;
- a chart identity/context change;
- an explicit operator-requested review.

A trigger is only a request to evaluate; it is not evidence that a drawing is invalid or that a change is required.

At cycle start, bind the evaluation to the exact managed Drawing ID, expected accepted revision, Chart Identity, Terminal Generation, and reference Chart Snapshot. The separately produced Monitoring and Reconciliation results consumed by this cycle must refer to that same subject and context under their source contracts. A missing, stale, malformed, inadmissible, or mismatched binding stops the affected path; the cycle MUST NOT infer or repair a binding.

## 3. Monitoring-result gate

Monitoring owns its profile, checks, findings, and aggregate outcome. Refresh consumes the aggregate outcome and relevant finding references; it does not rerun Monitoring or reinterpret its per-check semantics.

| Monitoring aggregate outcome | Refresh-cycle behavior |
|---|---|
| COMPLETE | The Monitoring evaluation is complete for its declared applicable checks. Refresh may continue to the remaining identity, ownership, evidence, and Reconciliation gates. COMPLETE is not permission to change a drawing. |
| FINDINGS_PRESENT | Findings MUST be considered individually. Refresh may continue only when the complete finding set for this exact evaluation is available and every finding is either resolved, explicitly accepted as non-blocking, or explicitly proven out of scope for this exact drawing by its source owner under Section 3.1. Any missing, unresolved, stale, untrusted, or unsupported disposition stops with BLOCKED / MONITORING_FINDINGS_UNRESOLVED. A still-FINDINGS_PRESENT aggregate is not by itself a block if, and only if, every finding has a current admissible source-owner disposition meeting Section 3.1; it is never sufficient evidence by itself to continue. |
| INDETERMINATE | Stop with UNKNOWN / MONITORING_INDETERMINATE. Do not enter a change-proposal path. Exit only after the cause is resolved and a new, admissible Monitoring result for the current evaluation binding is supplied. |

### 3.1 Finding disposition acceptance boundary

This section defines only the evidence Refresh requires before it may treat a Monitoring finding as no longer blocking this cycle. It does not define Finding identity, Finding schema, severity, lifecycle, or disposition policy; those remain owned by the Monitoring/source policy that produced the finding.

For every finding in a FINDINGS_PRESENT result, Refresh MUST receive an explicit, immutable disposition record from the finding's source-owning policy. The record MUST be bound to the exact finding reference and evaluation subject, and MUST identify at least: the Finding ID/reference; source policy/contract and version; the exact Drawing ID and revision to which the disposition applies; Chart Identity, Terminal Generation, and reference Snapshot where chart-context-dependent; disposition authority and the source-policy basis for that authority; disposition value; reason; supporting evidence references; and freshness/integrity status. These are acceptance requirements, not a new typed schema.

Only the following source-owner dispositions may remove that finding from the blocking set for this cycle:
- `RESOLVED`: the source owner records that the finding condition is cleared, with current evidence demonstrating the resolution.
- `ACCEPTED_NON_BLOCKING`: the source owner explicitly accepts the residual finding as non-blocking for the stated drawing/use scope, records the rationale and residual constraints, and specifies any expiry/review condition. This does not mean the underlying condition was repaired.
- `NOT_APPLICABLE_TO_THIS_DRAWING`: the source owner explicitly records that the finding's defined subject scope excludes this exact Drawing ID/revision and supplies the scope/evidence basis. Absence of the Drawing ID from a partial result, visual dissimilarity, or Refresh inference is not proof of non-applicability.

The disposition MUST be issued by the policy owner or an authority explicitly delegated by that source policy. Refresh MUST NOT create, approve, alter, infer, or extend a disposition. A disposition is inadmissible if its authority/basis is not identifiable, its subject/context binding differs, its evidence is stale or integrity-invalid, its scope is broader than the recorded authority, or its expiry/review condition has elapsed. `OPEN`, `UNRESOLVED`, `REJECTED`, `REVOKED`, `UNKNOWN`, absent, conflicting, or otherwise unrecognized dispositions remain blocking.

Before continuing while the aggregate remains FINDINGS_PRESENT, Refresh MUST verify that the Monitoring result enumerates the complete finding set for this exact evaluation binding and that every enumerated finding has one current admissible disposition from the list above. Any unenumerated, omitted, duplicate-conflicting, or newly raised finding blocks continuation. The disposition references MUST be represented in the fresh Monitoring result or otherwise be unambiguously bound to it under the source contract. If the source contract cannot provide this evidence, stop with BLOCKED / MONITORING_FINDINGS_UNRESOLVED. A fresh aggregate alone cannot prove that a finding was resolved, accepted, or unrelated.

A missing Monitoring result, unknown aggregate value, or invalid binding is treated as INDETERMINATE for this cycle. A result for another Drawing ID/revision, Chart Identity, Terminal Generation, or reference Snapshot is rejected.

## 4. Ordered refresh cycle

The cycle MUST follow this order; a later step cannot override a stop condition from an earlier step:

1. **Accept trigger and bind context.** Record the trigger and bind exact Drawing ID, expected revision, Chart Identity, Terminal Generation, and reference Chart Snapshot.
2. **Consume Monitoring result.** Apply Section 3. If the result is absent, invalid, or INDETERMINATE, stop. If FINDINGS_PRESENT, resolve relevant findings under their owning policies before continuing.
3. **Verify identity and ownership.** Resolve the exact managed drawing and verify current system-managed ownership and accepted revision. USER_OWNED_VERIFIED, UNKNOWN, CONFLICTED, missing, or non-unique ownership evidence blocks a change path. Never infer ownership from title or visual similarity.
4. **Consume Reconciliation result.** Require a separately produced result bound to the exact drawing, revision, chart identity, terminal generation, and reference snapshot. Apply Section 5 without redefining source outcomes. Missing or inadmissible result stops as UNKNOWN.
5. **Resolve freshness and validity.** Evaluate source-reference status, evidence freshness/integrity, expiry, visibility, and chart-context continuity using their owning contracts. If revalidation is required, hand off to the separate revalidation policy. No proposal is permitted while revalidation is pending or inconclusive.
6. **Establish desired semantic state.** Use only accepted, qualified source results and current evidence. If the desired state cannot be established unambiguously, stop as UNKNOWN.
7. **Compare and decide.** If the accepted drawing already satisfies the desired semantic state, return NO_CHANGE. If a change is genuinely required, delegate the UPDATE-versus-REPLACE decision to its owning policy.
8. **Delegate proposal creation.** Only after all gates pass may the relevant separately owned proposal contract create an immutable proposal bound to the exact expected revision and evidence. Refresh records the proposal reference; it does not own or redefine the proposal schema.
9. **Handoff and verify.** Any execution is outside this contract and requires independent ownership, safety, and authorization gates. A new revision is not accepted until fresh Postcondition Evidence and subsequent Reconciliation satisfy their respective contracts.

## 5. Reconciliation outcome consumption

Reconciliation owns the seven outcome meanings and their production. Refresh MUST consume those outcomes as defined by the source contract and apply only the following cycle behavior:

| Reconciliation outcome | Required Refresh behavior | Proposal rule |
|---|---|---|
| MATCHED | Continue to freshness/validity and desired-state evaluation. MATCHED establishes only the source-defined reconciliation result for this binding. | No proposal solely because MATCHED was returned. A proposal may be considered only if a separate accepted desired-state comparison establishes a genuine change and all remaining gates pass. |
| MISSING | Stop the normal UPDATE/REPLACE path. The repository contains generic recovery artifacts, but none owns recovery from a Reconciliation MISSING drawing state: `05-interaction/drawing/drawing_post_action_recovery_flow.md` (FILE_ID `MT55-MD-0109`, owner `05-interaction`) is limited to recovery after failed/uncertain drawing input and excludes drawing-reconciliation truth; `16-application/workflows/recovery_workflow.md` (FILE_ID `MT55-MD-0404`, owner `16-application`) coordinates application restoration from verified persisted inputs and delegates state restoration to source domains; and `05-interaction/recovery/interaction_failure_recovery.md` (FILE_ID `MT55-MD-0120`, owner `05-interaction`) covers generic interaction-input failure. None defines the required drawing-state Recovery decision. The applicable Recovery contract and accountable owner therefore remain NOT_DEFINED. Return BLOCKED / RECOVERY_DEPENDENCY_NOT_DEFINED; do not misroute this case to a generic recovery workflow. A future handoff is permitted only after an authoritative drawing-state Recovery contract and owner are explicitly identified and its interface is independently verified. | No automatic UPDATE, REPLACE, REMOVAL, or recreation proposal. No inference that absence authorizes recreation. The cycle remains blocked until the Recovery dependency is defined by its owner, the dependency is made available, and fresh evidence plus a new admissible Reconciliation result establish a safe state. |
| DRIFTED | Treat the source-reported discrepancy as requiring evaluation. Continue only if exact identity, system ownership, expected revision, chart binding, and evidence are all verified. Delegate the choice between UPDATE and REPLACE to the owning update-versus-replacement policy. | No direct Refresh decision to repair. A proposal may be considered only after the owning policy returns a valid decision and every independent gate passes. |
| DUPLICATE | Stop the change-decision path. `duplicates/drawing_duplicate_detection.md` (FILE_ID `MT55-MD-0304`) owns duplicate detection findings/evidence only; it explicitly does not merge identities or authorize cleanup, and it does not define duplicate resolution. No separate Duplicate Resolution contract/owner is identified in the current `13-drawing` inventory. Return BLOCKED / DUPLICATE_RESOLUTION_DEPENDENCY_NOT_DEFINED; do not treat the detector as the resolver. | No UPDATE, REPLACE, REMOVAL, merge, or other change proposal while duplication remains unresolved. Preserve all candidate objects. Exit only after a separately owned resolution contract and accountable owner are defined, the duplicate condition is resolved under that contract, and a fresh admissible Reconciliation result is supplied. |
| AMBIGUOUS | Stop and return UNKNOWN / RECONCILIATION_AMBIGUOUS. Require revalidation or manual review under the owning policy. | No change proposal. Exit only when identity/state ambiguity is resolved and a new admissible Reconciliation result is supplied. |
| STALE | Stop and return REVALIDATION_REQUIRED / RECONCILIATION_STALE. Refresh or reacquire evidence only through the owning evidence/revalidation workflow. | No change proposal until fresh evidence is obtained and a new Reconciliation result for the current binding is admissible. |
| UNKNOWN | Stop and return UNKNOWN / RECONCILIATION_UNKNOWN. Preserve the current drawing and require the owning source to resolve the unknown condition; manual review is required when the source cannot resolve it. | No change proposal. Exit only when the unknown condition is resolved and a new admissible Reconciliation result is supplied. |

A Reconciliation result whose Drawing ID, revision, Chart Identity, Terminal Generation, or reference Snapshot differs from this cycle is rejected and treated as UNKNOWN for the cycle. Refresh does not change the source result to another outcome, infer a match, or substitute a different snapshot.

## 6. Revalidation and stop-state contract

Every stop is explicit and non-mutating. The cycle outcome records the status, reason code, exact subject/revision/chart/snapshot binding, consumed source-result references, and the condition required to resume.

| Stop condition | Cycle status | Reason code | Exit condition |
|---|---|---|---|
| Monitoring result absent, invalid, or indeterminate | UNKNOWN | MONITORING_INDETERMINATE | A fresh, admissible Monitoring result for the exact current binding is supplied. |
| Relevant Monitoring findings unresolved | BLOCKED | MONITORING_FINDINGS_UNRESOLVED | The owning policy resolves/dispositions the relevant findings and a fresh Monitoring result is supplied. |
| Ownership unknown, conflicted, user-owned, or non-unique | BLOCKED | OWNERSHIP_NOT_VERIFIED | The ownership authority establishes unique, verified system ownership; cycle restarts with fresh binding. |
| Expected revision differs from current accepted revision | BLOCKED | REVISION_CONFLICT | Revision lineage is resolved by its owner; restart against the newly accepted revision. |
| Reconciliation MISSING with no defined Recovery contract/owner | BLOCKED | RECOVERY_DEPENDENCY_NOT_DEFINED | An authoritative Recovery contract and accountable owner specifically for Reconciliation MISSING drawing-state recovery are defined, its usable handoff is independently verified, and that owner resolves the actual state and supplies fresh evidence plus a new admissible Reconciliation result. Generic interaction-failure or application-restore workflows do not satisfy this exit condition. |
| Reconciliation DUPLICATE with no defined resolution contract/owner | BLOCKED | DUPLICATE_RESOLUTION_DEPENDENCY_NOT_DEFINED | A separately owned Duplicate Resolution contract and accountable owner are defined; then that owner resolves the condition and supplies fresh Reconciliation evidence. |
| Reconciliation AMBIGUOUS | UNKNOWN | RECONCILIATION_AMBIGUOUS | Ambiguity is resolved by revalidation/manual review and fresh Reconciliation evidence. |
| Reconciliation STALE or other required evidence stale | REVALIDATION_REQUIRED | EVIDENCE_STALE | Owning evidence workflow supplies fresh, integrity-valid evidence and new source results. |
| Reconciliation UNKNOWN or inadmissible source result | UNKNOWN | RECONCILIATION_UNKNOWN | Owning source resolves the unknown/admissibility issue and supplies a new valid result. |
| Chart identity or terminal generation changes during cycle | REVALIDATION_REQUIRED | CHART_CONTEXT_CHANGED | Abandon the old cycle and restart with a newly captured chart context and newly bound source results. |
| Prior action may have partially completed or its result is uncertain | BLOCKED | PRIOR_ACTION_UNRESOLVED | Reconcile actual state and obtain postcondition evidence under the owning contracts before restarting. |
| Desired semantic state cannot be established | UNKNOWN | DESIRED_STATE_UNRESOLVED | Qualified source evidence establishes one unambiguous desired state. |

A stopped cycle is not resumed by reusing stale inputs. Its exit condition requires a new evaluation or restart with current source evidence and the exact accepted revision/context. Revalidation is a handoff, not an algorithm implemented by this file. No stop status authorizes cleanup, recreation, update, replacement, or removal.

## 7. Concurrency, idempotency, and proposal safety

Only one active refresh cycle per managed Drawing ID and expected revision is permitted. Every cycle and downstream proposal binds the expected current revision and chart context. If the accepted revision, Chart Identity, Terminal Generation, or reference Snapshot changes before proposal creation/handoff, the cycle becomes BLOCKED or REVALIDATION_REQUIRED as applicable and must restart.

A competing update/replacement invalidates a stale proposal through the owning proposal/revision contract's compare-and-swap mechanism; last-write-wins is forbidden. Repeated triggers for the same unchanged binding must not create duplicate proposals. An unresolved prior action requires reconciliation before any retry.

The following conditions prohibit proposal creation:
- Monitoring result is missing, invalid, or INDETERMINATE;
- relevant Monitoring findings remain unresolved;
- Reconciliation is MISSING, DUPLICATE, AMBIGUOUS, STALE, or UNKNOWN;
- the required Recovery or Duplicate Resolution contract/owner is not defined or its handoff cannot be verified;
- Drawing identity or ownership is unknown, conflicted, user-owned, or non-unique;
- expected revision or chart context does not match;
- required evidence is stale, incomplete, or integrity-invalid;
- desired semantic state is unqualified or ambiguous;
- prior action may have partially completed and has not been reconciled.

Monitoring COMPLETE and Reconciliation MATCHED are not authorization. Proposal creation is not execution. Execution requires independently owned safety and authorization gates.

## 8. Outputs and dependency direction

The refresh cycle emits exactly one cycle outcome:
- NO_CHANGE — current accepted drawing already satisfies the qualified desired semantic state;
- UPDATE_PROPOSAL_REFERENCE — a separately owned update proposal was successfully created after all gates passed;
- REPLACEMENT_PROPOSAL_REFERENCE — a separately owned replacement proposal was successfully created after all gates passed;
- RECOVERY_REVIEW_REQUIRED — normal change path stopped because Reconciliation reported MISSING and an identified, available Recovery contract/owner accepts the handoff. If that dependency is undefined or unavailable, emit BLOCKED with `RECOVERY_DEPENDENCY_NOT_DEFINED` instead;
- REVALIDATION_REQUIRED — current evidence or chart context must be revalidated;
- BLOCKED — an explicit blocking condition prevents continuation, including an undefined Recovery or Duplicate Resolution dependency;
- UNKNOWN — available evidence cannot establish a safe decision.

Every outcome includes a reason code, exact Drawing ID/revision/chart/snapshot binding, consumed Monitoring/Reconciliation references where applicable, and a next-owner/exit condition. Proposal outcomes contain references only; proposal payloads remain owned by their proposal contracts. No output is a command to mutate the chart.

Dependency direction:

Monitoring result + chart/market evidence + managed state + Reconciliation result
→ Refresh gates and ordered decision
→ NO_CHANGE / stop outcome / separately owned proposal reference
→ independently authorized interaction and postcondition/reconciliation workflows

Refresh consumes Monitoring and Reconciliation; it does not invoke their producers. It does not depend on interaction implementation.

## 9. Required verification

The following are mandatory test definitions, not claims that tests have been implemented or executed:

- `REFRESH-MONITORING-GATE-001`: COMPLETE permits only continuation to remaining gates and never grants mutation authorization.
- `REFRESH-MONITORING-GATE-002`: FINDINGS_PRESENT with relevant unresolved findings stops as BLOCKED; continuation requires source-owner disposition and a fresh Monitoring result.
- `REFRESH-MONITORING-GATE-003`: INDETERMINATE or absent/invalid Monitoring result stops as UNKNOWN; no proposal is emitted.
- `REFRESH-RECON-STATUS-001`: MATCHED permits evaluation to continue but creates no proposal without an independently established desired-state change.
- `REFRESH-RECON-STATUS-002`: MISSING stops the normal update/replacement path as RECOVERY_REVIEW_REQUIRED; no automatic create/update/replace/remove proposal.
- `REFRESH-RECON-STATUS-003`: DRIFTED requires verified ownership, exact revision/context, and delegation to the update-versus-replacement policy before any proposal.
- `REFRESH-RECON-STATUS-004`: DUPLICATE stops as BLOCKED; no proposal until source-owned duplicate resolution and fresh Reconciliation.
- `REFRESH-RECON-STATUS-005`: AMBIGUOUS stops as UNKNOWN and requires revalidation/manual review; no proposal.
- `REFRESH-RECON-STATUS-006`: STALE stops as REVALIDATION_REQUIRED; stale evidence cannot reach proposal creation.
- `REFRESH-RECON-STATUS-007`: UNKNOWN stops as UNKNOWN; no success inference or proposal.
- `REFRESH-STOP-EXIT-001`: Every stop status records its reason and exact exit condition; stale inputs cannot resume a stopped cycle.
- `REFRESH-BINDING-002`: Wrong Drawing ID, revision, Chart Identity, Terminal Generation, or reference Snapshot is rejected.
- `REFRESH-REVISION-003`: Revision conflict invalidates the cycle and requires restart against the accepted revision.
- `REFRESH-OWNERSHIP-004`: UNKNOWN, CONFLICTED, USER_OWNED_VERIFIED, or non-unique ownership blocks all change proposals.
- `REFRESH-FRESHNESS-005`: Stale, incomplete, or integrity-invalid evidence requires revalidation and cannot produce a proposal.
- `REFRESH-NO-UNSAFE-PROPOSAL-003`: No proposal is created for any blocked/unknown/stop condition, including MISSING, DUPLICATE, AMBIGUOUS, STALE, or unresolved Monitoring findings.
- `REFRESH-NO-MUTATION-006`: Refresh evaluation, all stop paths, and proposal-reference emission perform no chart mutation or terminal input.
- `REFRESH-PRIOR-ACTION-007`: Partial/uncertain prior action requires fresh postcondition evidence and Reconciliation before retry.
- `REFRESH-BOUNDARY-008`: Refresh consumes source-owned Monitoring, Reconciliation, validity, ownership, and update-versus-replacement decisions without reproducing their schemas or algorithms.
- `REFRESH-IDEMPOTENCY-009`: Repeated triggers for an unchanged Drawing ID/revision/context do not create duplicate proposals.
- `REFRESH-FINDING-DISPOSITION-010`: FINDINGS_PRESENT may continue only when the complete finding set is enumerated and every finding has a current, admissible source-owner disposition (`RESOLVED`, `ACCEPTED_NON_BLOCKING`, or `NOT_APPLICABLE_TO_THIS_DRAWING`) bound to the exact evaluation subject/context.
- `REFRESH-FINDING-DISPOSITION-011`: Missing, unresolved, conflicting, expired, stale, unauthorized, or unbound Finding dispositions block Refresh; Refresh cannot create or infer dispositions.
- `REFRESH-RECOVERY-DEPENDENCY-012`: MISSING with no identified Recovery contract/owner returns BLOCKED / RECOVERY_DEPENDENCY_NOT_DEFINED and emits no recovery or change proposal.
- `REFRESH-DUPLICATE-DEPENDENCY-013`: DUPLICATE with only the detection contract present returns BLOCKED / DUPLICATE_RESOLUTION_DEPENDENCY_NOT_DEFINED; detection evidence is never treated as resolution authority.

These tests cover the Refresh consumer/orchestration contract only. Monitoring outcome production remains owned by `drawing_monitoring_policy.md`; Reconciliation schema, algorithm, and outcome production remain owned by `drawing_state_reconciliation.md`; Postcondition Evidence remains owned by `verification/drawing_postcondition_evidence.md`; update-versus-replacement criteria remain owned by `drawing_replacement_vs_update_policy.md`.
