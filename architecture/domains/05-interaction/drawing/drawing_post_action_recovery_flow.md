<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0109
FILE_NAME: drawing_post_action_recovery_flow.md
FILE_PATH: architecture/domains/05-interaction/drawing/drawing_post_action_recovery_flow.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 05-interaction
SUBDOMAIN: drawing
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the interaction recovery sequence when a drawing input operation leaves the chart in an unexpected or uncertain state.
SCOPE: Detection handoff for a failed drawing postcondition, stop/cancel behavior, bounded safe retry eligibility, re-observation request, and escalation outcome.
OUT_OF_SCOPE: Drawing reconciliation truth, object ownership, geometry/style rules, and chart-object cleanup policy.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 13-drawing ownership/reconciliation/postcondition contracts, 08-chart chart state/geometry, 06-observation fresh capture, 05-interaction timing/cancellation/postcondition contracts, and 14-safety fail-closed rules only.
FORBIDDEN_DEPENDENCIES: Blind repeated clicks, deleting objects to force consistency, modifying user-owned/unknown objects, and direct drawing-state mutation.
DEPENDENCY_DIRECTION: Interaction stops and requests fresh verification/reconciliation; 13-drawing determines object state and safe remediation while terminal/platform execute only approved input.
UPSTREAM_DEPENDENCIES: 13-drawing ownership/reconciliation/postcondition evidence; 08-chart chart state/geometry; 06-observation capture/integrity; 05 timing/cancellation and common postcondition; 14-safety fail-closed policy.
DOWNSTREAM_CONSUMERS: Application drawing workflow and 13-drawing reconciliation/cleanup proposals.
PUBLIC_INTERFACES: TBD
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: TBD — typed contract required where applicable.
OUTPUTS: TBD — typed contract required where applicable.
PRECONDITIONS: TBD
POSTCONDITIONS: TBD
ERROR_CONTRACT: TBD
FAILURE_BEHAVIOR: TBD
VALIDATION_RULES: TBD
DATA_OWNERSHIP: 05-interaction owns recovery sequencing after failed drawing input. 13-drawing owns object ownership and reconciliation; 14-safety owns protection invariants.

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

TEST_REQUIREMENTS: TBD — must be defined before implementation.
UNIT_TESTS: TBD
INTEGRATION_TESTS: TBD
CONTRACT_TESTS: TBD
REGRESSION_TESTS: TBD
NEGATIVE_TESTS: TBD
EDGE_CASE_TESTS: TBD
ACCEPTANCE_CRITERIA: TBD — objectively verifiable.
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

# Drawing Post-Action Recovery Flow

## 1. Responsibility

This flow coordinates safe recovery when a drawing input sequence leaves the chart in a failed, partial, or uncertain state. It stops input and requests fresh evidence; it does not decide object ownership or perform repair.

## 2. Immediate stop invariant

On PARTIAL, UNKNOWN, focus loss, timeout, cancellation, or failed postcondition:
- stop all remaining input events;
- do not replay the sequence;
- retain exact action/proposal/target/revision and last known event index;
- invalidate any stale focus/authorization continuation;
- request a fresh 06-observation capture and 08-chart state verification.

## 3. Reconciliation sequence

1. Capture the current relevant chart scope with integrity/freshness evidence.
2. Revalidate terminal/chart generation and target window.
3. Invoke 13-drawing ownership evidence and reconciliation for the exact managed drawing.
4. Classify the observed state as unchanged, fully applied, partially applied, duplicate, missing, drifted, ambiguous, or unknown.
5. If the state is positively reconciled, return a recovery outcome to 16-application/13-drawing.
6. If state is ambiguous or ownership is unknown, stop and require manual review; no mutation is permitted.
7. A new action may be considered only after a new proposal/authorization and only when reconciliation proves the prior action did not already take effect.

## 4. Operation-specific safeguards

- CREATE: do not create again if a matching managed object may already exist; require unique ownership correlation.
- UPDATE: do not replay fields until the current revision and applied subset are reconciled.
- REMOVE: do not repeat deletion unless fresh complete evidence proves the exact managed object remains and the removal proposal/gate are revalidated.

## 5. Outcomes

Return RECONCILED_NO_CHANGE, RECONCILED_APPLIED, PARTIAL_STATE, MANUAL_REVIEW_REQUIRED, or UNKNOWN with evidence/provenance references. These outcomes do not themselves authorize another action.

## 6. Failure behavior

Capture failure, stale chart generation, incomplete viewport, ownership ambiguity, or reconciliation conflict returns UNKNOWN/MANUAL_REVIEW_REQUIRED. No blind retry or fallback target is permitted.

## 7. Dependency direction

failed input result + 06 fresh capture + 08 chart state → 13 ownership/reconciliation → recovery outcome → 16 application / new proposal workflow

This flow does not depend on chart mutation or drawing ownership policy implementation.

## 8. Required verification

Test partial create/update/remove, object already applied, object unchanged, duplicate/ambiguous state, focus loss, capture failure, and no blind retry.

