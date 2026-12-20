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
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the lifecycle sequence for refreshing/re-evaluating an existing managed drawing from current chart and market evidence.
SCOPE: Refresh triggers, input snapshot binding, revalidation handoff, update/no-change/replacement decision, and cycle completion.
OUT_OF_SCOPE: Monitoring policy, drawing update proposal schema, and low-level chart object mutation.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 13-drawing monitoring/validity/ownership/identity/anchors/style/reconciliation/revision policies, 08-chart chart state, 09-market-data observations, and 10-market-structure source results only.
FORBIDDEN_DEPENDENCIES: Market-analysis algorithms, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Orchestrates the non-mutating decision sequence for re-evaluating an existing managed drawing and emits a proposal or no-change result.
UPSTREAM_DEPENDENCIES: 13-drawing monitoring, ownership, validity, identity, anchors/style, reconciliation, revision lineage; 08-chart state; 09 observations; 10 source results.
DOWNSTREAM_CONSUMERS: 13-drawing update/replacement/removal proposals; 05-interaction only for authorized execution; 15-persistence; 18-validation.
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
DATA_OWNERSHIP: 13-drawing owns the refresh-cycle decision and its ordered workflow outcome (NO_CHANGE, proposal reference, BLOCKED, or UNKNOWN); monitoring findings, validity/ownership state, chart and market evidence, and proposal records remain owned by their respective source contracts.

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

# Drawing Refresh Cycle Contract

## 1. Responsibility

This contract defines the ordered decision workflow for refreshing/re-evaluating an existing managed drawing from current chart and market evidence. It does not execute chart mutations.

## 2. Refresh triggers

A refresh may start from a monitoring finding, new accepted market-structure result, source invalidation/revalidation event, chart identity/context change, or explicit operator request. A trigger does not imply that an update is required.

## 3. Ordered cycle

1. Capture and verify the current chart/terminal generation and viewport.
2. Resolve the exact managed drawing identity and ownership evidence.
3. Reconcile current visible object state with the last accepted revision.
4. Evaluate validity, freshness, expiry, source-reference status, and visibility.
5. If STALE/UNKNOWN, run the separate revalidation policy; do not mutate while unresolved.
6. Compare the current drawing with the newly approved desired semantic state.
7. Return NO_CHANGE when the accepted state remains correct.
8. Otherwise apply update-versus-replacement policy and create an immutable proposal.
9. Hand the proposal to 05-interaction only after the required ownership/safety/authorization gates.
10. Require fresh postcondition evidence and reconciliation before accepting a new revision.

## 4. Concurrency and idempotency

One refresh cycle per managed drawing/revision is active at a time. Every proposal binds the expected current revision. A competing update/replacement makes stale proposals fail compare-and-swap; last-write-wins is forbidden.

## 5. Outputs

Output is NO_CHANGE, UPDATE_PROPOSAL, REPLACEMENT_PROPOSAL, REMOVAL_PROPOSAL, BLOCKED, or UNKNOWN, with exact source/revision/evidence references and reason codes.

## 6. Failure behavior

Unknown ownership, stale evidence, chart-generation mismatch, unresolved source state, or uncertain prior action blocks mutation and requires reconciliation/manual review.

## 7. Dependency direction

monitoring + chart/market evidence + managed state → refresh decision → immutable proposal → 05-interaction → postcondition/reconciliation

The refresh cycle does not depend on interaction implementation.

## 8. Required verification

Test no-change, update, replacement, stale proposal conflict, unknown ownership, partial prior action, chart-generation change, and no mutation from refresh evaluation.

