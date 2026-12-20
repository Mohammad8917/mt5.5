<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0310
FILE_NAME: drawing_monitoring_policy.md
FILE_PATH: architecture/domains/13-drawing/lifecycle/drawing_monitoring_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: lifecycle
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: RECONCILIATION_CONSUMPTION_RULES_SPECIFIED_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the policy for periodically monitoring managed drawings for validity, visibility, freshness, and consistency.
SCOPE: Monitoring scope, observation triggers/cadence constraints, required checks, and monitoring outcome classification.
OUT_OF_SCOPE: Refresh execution workflow, drawing validity state schema, and chart capture implementation.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 13-drawing identity/ownership/validity/visibility/reconciliation/duplicate-detection/chart-clutter budget, 06-observation evidence, 08-chart chart state, 09-market-data freshness, 10-market-structure qualified results/source-reference status, and 04-platform monotonic scheduling primitives only.
FORBIDDEN_DEPENDENCIES: Market-analysis algorithms, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Defines when managed drawings are observed/reviewed and which non-mutating checks are run; lifecycle proposals are downstream.
UPSTREAM_DEPENDENCIES: 13-drawing managed identity, ownership, validity, visibility, reconciliation, duplicate-detection, and chart-clutter budget; 06-observation evidence; 08-chart state; 09-market-data freshness; 10-market-structure qualified results/source-reference status; 04-platform monotonic clock.
DOWNSTREAM_CONSUMERS: 13-drawing refresh/validity/cleanup policies; 15-persistence; 17-presentation; 18-validation.
PUBLIC_INTERFACES: TBD
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Conceptual monitoring inputs are specified in Sections 2–3, including the monitoring profile, exact drawing ID/revision, chart context, and separately produced Reconciliation result where applicable. Field-level typed schema remains TBD and must be owned/standardized by the relevant contracts.
OUTPUTS: Immutable monitoring result, per-check outcomes, applicable Reconciliation result reference and binding verdict, profile/version binding, and non-authorizing next-workflow recommendation as specified in Sections 3–4. Field-level typed schema remains TBD.
PRECONDITIONS: TBD
POSTCONDITIONS: TBD
ERROR_CONTRACT: TBD
FAILURE_BEHAVIOR: Missing required Reconciliation result, identity/revision mismatch, chart-context mismatch, stale/unknown freshness, or invalid evidence yields UNKNOWN/STALE for the affected check; never PASS or authorization.
VALIDATION_RULES: Validate profile applicability, exact Drawing ID/revision binding, Chart Identity, Terminal Generation, exact reference Snapshot, and freshness/integrity before mapping Reconciliation status; see Sections 3–5.
DATA_OWNERSHIP: 13-drawing owns only the immutable monitoring-evaluation result, per-check outcome classification, monitoring-profile/version binding, and non-authorizing next-workflow recommendation. Managed identity, ownership, validity, visibility, reconciliation, duplicate findings, chart/market observations, and scheduling primitives remain owned by their respective source contracts/domains; monitoring does not own lifecycle execution or authorization.

INVARIANTS: TBD
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Define if applicable.
THREAD_SAFETY: Define if applicable.
RESOURCE_MANAGEMENT: Define if applicable.
SECURITY_REQUIREMENTS: TBD
PRIVACY_REQUIREMENTS: TBD
LOGGING_POLICY: TBD
OBSERVABILITY: TBD
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: The behavioral cases in Section 7 are mandatory before implementation; test implementation and execution evidence remain pending.
UNIT_TESTS: Applicability classification; exact ID/revision/context binding; seven-status mapping; aggregate outcome precedence; missing/stale/invalid input handling.
INTEGRATION_TESTS: Consume separately produced Reconciliation results against a single Monitoring evaluation snapshot without invoking Reconciliation.
CONTRACT_TESTS: Reconciliation result binding fields and all seven declared outcomes; no schema ownership duplication.
REGRESSION_TESTS: TBD
NEGATIVE_TESTS: Missing required result, wrong Drawing ID, wrong revision, wrong Chart Identity, wrong Terminal Generation, different Snapshot, stale result, unknown freshness, and invalid evidence.
EDGE_CASE_TESTS: Not-applicable profile with no result; required profile with no result; multiple drawings evaluated independently; mixed PASS/FAIL/UNKNOWN check aggregation.
ACCEPTANCE_CRITERIA: All seven Reconciliation outcomes map exactly as specified in Section 3; required results are bound to the exact drawing/revision/chart context; absent, stale, mismatched, or invalid results never pass; NOT_APPLICABLE is explicit and distinct from missing; monitoring never executes or authorizes chart mutation.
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
TEST_IDS: TBD
RISK_IDS: TBD
RELATED_FILES: TBD
REFERENCES: TBD
ARCHITECTURE_APPROVAL: PENDING
CODE_REVIEW_STATUS: PENDING
LAST_REVIEWED: NOT_YET_REVIEWED
REVIEWER: PENDING
-->

# Drawing Monitoring Policy

## 1. Responsibility

This policy defines the scope and triggers for monitoring managed drawings for validity, visibility, freshness, ownership, and state consistency. It does not refresh, update, or remove drawings.

## 2. Monitoring triggers

A monitoring evaluation may be triggered by:
- a new verified chart snapshot or terminal/chart generation;
- active chart timeframe/symbol change;
- a new relevant market-structure result;
- source invalidation/supersession event;
- a versioned periodic schedule bounded by 04-platform monotonic time;
- an explicit operator-requested review.

The schedule/cadence is policy data and must be explicit. No arbitrary polling interval is invented.

## 3. Required checks

Each monitoring run records applicable outcomes for:
- ownership evidence and target-generation match;
- validity/staleness/expiry;
- timeframe grouping and visibility;
- Reconciliation consumption under the binding, applicability, and status-mapping rules below;
- duplicate/overlap findings;
- source freshness and provenance;
- clutter/readability budget.

### 3.1 Reconciliation applicability and binding

The versioned monitoring profile MUST classify Reconciliation applicability for each managed drawing/use case as exactly one of:
- REQUIRED: a separately produced Reconciliation result is mandatory for this evaluation;
- NOT_APPLICABLE: the profile explicitly states why Reconciliation is not required for this drawing/use case.

NOT_APPLICABLE is an explicit profile decision, not a substitute for an absent result. If applicability is REQUIRED, absence of the result is UNKNOWN and cannot be treated as a successful check. If the profile is missing, unversioned, or cannot determine applicability, the applicability check is UNKNOWN.

For REQUIRED evaluations, Monitoring MUST validate the received Reconciliation result against the exact subject being evaluated before using its status:
- managed Drawing ID and revision MUST exactly match the evaluation subject;
- Chart Identity and Terminal Generation MUST exactly match the evaluation context;
- the result's reference Chart Snapshot MUST be the same snapshot used by this Monitoring evaluation;
- result freshness and evidence-integrity status MUST be explicitly admissible under the source contract.

A result for another drawing/revision, another chart identity/generation, a different snapshot, or with stale/unknown freshness or integrity is rejected for this evaluation. It yields UNKNOWN (or STALE where the source result explicitly declares STALE); it MUST NOT be re-associated, inferred, or accepted by visual similarity. Monitoring validates the binding metadata only; it does not define the Reconciliation schema, matching algorithm, or result production.

### 3.2 Reconciliation status-to-check mapping

After applicability and binding validation pass, map the seven source outcomes as follows:

| Reconciliation outcome | Monitoring Reconciliation check | Effect on aggregate Monitoring outcome |
|---|---|---|
| MATCHED | PASS | No adverse effect; this confirms only the reconciliation check. |
| MISSING | FAIL | Findings present; the overall evaluation cannot be COMPLETE. |
| DRIFTED | FAIL | Findings present; the overall evaluation cannot be COMPLETE. |
| DUPLICATE | FAIL | Findings present; the overall evaluation cannot be COMPLETE. |
| AMBIGUOUS | UNKNOWN | Evaluation is INDETERMINATE unless a FAIL finding already exists. |
| STALE | UNKNOWN | Evaluation is INDETERMINATE unless a FAIL finding already exists. |
| UNKNOWN | UNKNOWN | Evaluation is INDETERMINATE unless a FAIL finding already exists. |

The aggregate outcome is derived only from applicable checks: any FAIL yields FINDINGS_PRESENT; otherwise any UNKNOWN yields INDETERMINATE; otherwise, when every required/applicable check is PASS, the evaluation is COMPLETE. NOT_APPLICABLE checks are excluded from the aggregate and remain explicitly recorded as NOT_APPLICABLE. An evaluation with no applicable checks is INDETERMINATE, not COMPLETE.

### 3.3 Required checks and applicability

The monitoring profile MUST also declare applicability for each other check. An inapplicable check is recorded as NOT_APPLICABLE with its profile-defined reason; it MUST NOT be represented by an absent result. Required checks with missing inputs yield UNKNOWN.

## 4. Output

Output is an immutable monitoring result containing the evaluated Drawing ID/revision, Chart Identity, Terminal Generation, reference Chart Snapshot, monitoring profile/version, per-check outcomes, aggregate outcome, source evidence references, and—when Reconciliation is REQUIRED—the consumed Reconciliation result reference plus the binding-validation verdict. A NOT_APPLICABLE decision and its reason are recorded explicitly.

The result may include a non-authorizing next-workflow recommendation (no-op, revalidate, update proposal, removal proposal, or manual review). Reconciliation is an upstream check; Monitoring only consumes and evaluates its separately produced result. Monitoring MUST NOT request, trigger, reproduce, or alter Reconciliation.

A recommendation is not authorization or execution. Even MATCHED, COMPLETE, or any other Monitoring outcome is not permission to delete, modify, refresh, replace, or otherwise mutate a Drawing. Any subsequent lifecycle proposal and execution remain subject to their independently owned policies, ownership checks, safety gates, and authorization.

## 5. Failure behavior

Stale/incomplete capture, unknown ownership, missing policy, or unavailable chart state yields UNKNOWN for the affected check. For Reconciliation specifically:
- absent result when applicability is REQUIRED → UNKNOWN;
- result Drawing ID or revision mismatch → reject result; UNKNOWN;
- Chart Identity or Terminal Generation mismatch → reject result; UNKNOWN;
- reference Snapshot mismatch → reject result; STALE/UNKNOWN, never PASS;
- source status STALE or freshness/integrity stale, missing, or unknown → UNKNOWN;
- malformed, untrusted, or otherwise inadmissible result → reject result; UNKNOWN;
- explicit NOT_APPLICABLE profile decision → NOT_APPLICABLE, with reason, and no missing-result failure.

The monitor MUST NOT convert UNKNOWN, STALE, FAIL, missing, mismatched, or inadmissible evidence into PASS or valid drawing state. It MUST NOT trigger cleanup or any chart mutation. Monitoring remains an evaluator and recommendation producer only.

## 6. Dependency direction

chart/market evidence + managed drawing state + reconciliation result + monitoring profile → monitoring result → refresh/revalidation/cleanup workflows

Monitoring does not depend on interaction execution.

## 7. Required verification

The following tests are mandatory; these are required test definitions, not claims that tests have already been implemented or executed:
- `MON-RECON-APPLICABILITY-001`: REQUIRED, NOT_APPLICABLE with reason, missing profile, and unversioned profile are distinguished.
- `MON-RECON-BINDING-002`: exact Drawing ID/revision acceptance and rejection of another Drawing ID or revision.
- `MON-RECON-CHART-CONTEXT-003`: exact Chart Identity, Terminal Generation, and reference Snapshot acceptance; each mismatch is rejected.
- `MON-RECON-STATUS-MAP-004`: exercise MATCHED, MISSING, DRIFTED, DUPLICATE, AMBIGUOUS, STALE, and UNKNOWN and assert the exact per-check and aggregate outcomes in Section 3.2.
- `MON-RECON-MISSING-005`: absent result for REQUIRED is UNKNOWN and never PASS; NOT_APPLICABLE remains distinct.
- `MON-RECON-FRESHNESS-006`: stale, unknown, missing freshness, or failed integrity is rejected and cannot pass.
- `MON-RECON-AGGREGATE-007`: FAIL takes precedence over UNKNOWN; UNKNOWN prevents COMPLETE; all applicable PASS is required for COMPLETE; zero applicable checks is INDETERMINATE.
- `MON-RECON-NO-AUTH-008`: MATCHED and COMPLETE do not authorize refresh, update, replacement, removal, cleanup, or chart mutation.
- `MON-RECON-BOUNDARY-009`: Monitoring consumes a supplied result and never calls, requests, or implements Reconciliation.
- Existing trigger, bounded-cadence, stale-evidence, unknown-ownership, missing-policy, and no-mutation tests remain required.

These tests verify Monitoring's consumer contract only. Reconciliation schema, algorithm, and result-production tests remain owned by `drawing_state_reconciliation.md`.

