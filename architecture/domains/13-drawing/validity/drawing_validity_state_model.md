<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0331
FILE_NAME: drawing_validity_state_model.md
FILE_PATH: architecture/domains/13-drawing/validity/drawing_validity_state_model.md
FILE_VERSION: 0.2.1
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: validity
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the canonical validity state vocabulary and transitions for a managed drawing.
SCOPE: Canonical vocabulary, transition graph, and invariants for the validity state of a managed drawing after source policies produce validity events.
OUT_OF_SCOPE: Detecting expiry/invalidation triggers; defining staleness thresholds; monitoring cadence; revalidation evidence procedure; cleanup or removal execution.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved drawing identity, validity, timeframe grouping/visibility, chart state, interaction postcondition, and evidence contracts only.
FORBIDDEN_DEPENDENCIES: Market-analysis detection implementation, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Drawing validity/verification/visibility models are consumed by drawing lifecycle, reconciliation, and presentation consumers.
UPSTREAM_DEPENDENCIES: Approved drawing identity, chart state, timeframe, and evidence contracts.
DOWNSTREAM_CONSUMERS: Drawing monitoring, lifecycle, reconciliation, and chart presentation consumers.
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
DATA_OWNERSHIP: 13-drawing validity state model owns validity vocabulary and transitions only. Expiry/invalidation policies emit triggers; revalidation policy supplies verdicts; cleanup owns cleanup eligibility.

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

## Normative drawing-validity state rules

1. This document exclusively owns validity-state vocabulary, transition graph, and invariants for a managed drawing. It does not own detection of events that cause transitions.
2. The state model MUST distinguish at minimum valid, stale, invalidated, pending_revalidation, indeterminate, and retired where lifecycle semantics require them. Retired MUST NOT be treated as equivalent to deleted.
3. Expiry/staleness policy and structural/chart-reference invalidation policy emit typed events; this state model consumes those events and applies canonical transition rules.
4. Revalidation policy supplies a revalidation verdict and evidence references. This state model applies the permitted transition but MUST NOT independently gather evidence or redefine revalidation criteria.
5. Invalid, stale, or indeterminate states MUST NOT be silently upgraded to valid. A valid transition requires the prescribed source event and evidence references.
6. Every transition MUST record prior state, next state, triggering event identity, source policy/version, effective time, and evidence references.
7. State transitions MUST be deterministic and idempotent for the same event identity. Conflicting or out-of-order events MUST be surfaced rather than silently overwritten.
8. Cleanup eligibility and removal authorization are not validity states and remain owned by cleanup and safe-removal policies.

## Acceptance criteria

- Trigger policies emit events while this model alone owns state vocabulary/transitions.
- Stale, invalidated, indeterminate, and retired are not conflated.
- Revalidation requires its canonical verdict and evidence.
- Duplicate event replay does not duplicate or reverse transitions.
- Validity state alone never authorizes removal.
