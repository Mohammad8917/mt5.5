<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0320
FILE_NAME: drawing_state_reconciliation.md
FILE_PATH: architecture/domains/13-drawing/reconciliation/drawing_state_reconciliation.md
FILE_VERSION: 0.2.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: reconciliation
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines reconciliation between intended managed drawing state and currently observed chart drawing state.
SCOPE: Desired/observed comparison, discrepancy classification, idempotent convergence outcomes, and reconciliation evidence.
OUT_OF_SCOPE: Drawing reconciliation contract schema, individual drawing creation/update/removal proposals, and chart object mutation.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved chart geometry, drawing identity/ownership, revision, validity, style, visibility, and interaction contracts only.
FORBIDDEN_DEPENDENCIES: Market-analysis algorithms, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Drawing models and policies consume chart/market evidence and publish managed drawing state to interaction/presentation consumers.
UPSTREAM_DEPENDENCIES: Approved chart, drawing identity, ownership, style, validity, and interaction contracts.
DOWNSTREAM_CONSUMERS: Drawing lifecycle, reconciliation, presentation, persistence, and validation consumers.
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
DATA_OWNERSHIP: 13-drawing owns managed drawing state/readability policy; chart geometry and market facts remain separately owned.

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

## Normative reconciliation rules

1. Reconciliation MUST compare the intended managed drawing state with the currently observed chart state using stable drawing identity, chart identity, and the approved revision/signature semantics.
2. The comparison MUST distinguish at least: unchanged, missing, changed, stale, conflicting, and unknown/unverifiable state. An absent object MUST NOT be confused with an object whose observation failed.
3. Reconciliation MUST be idempotent: repeating the same reconciliation against the same desired and observed states MUST NOT create additional differences or duplicate managed objects.
4. A matching identity with differing approved attributes MUST be reported as a discrepancy; it MUST NOT be silently accepted as unchanged.
5. A registry entry that has no corresponding live object MUST be represented as missing/stale bookkeeping evidence. Reconciliation MUST NOT fabricate a live object or claim that the drawing still exists.
6. An observed object without verified application ownership MUST remain outside the set of application-managed objects. Similarity of geometry, labels, or style is not sufficient to claim ownership.
7. Desired-state changes MUST be correlated to an explicit revision or signature so that stale proposals can be distinguished from current intent.
8. Reconciliation MUST report partial or indeterminate observations explicitly. It MUST NOT claim convergence when the chart state, ownership, or required attributes could not be verified.
9. This document defines comparison and discrepancy outcomes only. Creation, update, replacement, and removal actions remain proposals governed by their respective lifecycle and safety contracts.

## Required outputs

A reconciliation result MUST identify chart scope, desired revision/signature, observed state reference, per-object identity, discrepancy classification, ownership confidence/status, and whether the comparison is complete, partial, or indeterminate.

## Acceptance criteria

- Repeating reconciliation over unchanged state produces an unchanged result.
- A missing live object is reported as missing rather than silently recreated or marked present.
- An unknown or user-owned object is never adopted as managed solely by visual similarity.
- A mismatch in identity or approved attributes is reported as a discrepancy.
- Incomplete observation cannot be reported as successful convergence.
- Tests cover unchanged, missing, changed, stale, duplicate, unknown-ownership, and partial-observation cases.

