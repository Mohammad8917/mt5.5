<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0332
FILE_NAME: drawing_postcondition_evidence.md
FILE_PATH: architecture/domains/13-drawing/verification/drawing_postcondition_evidence.md
FILE_VERSION: 0.3.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: verification
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines evidence required to verify that a drawing create/update/remove operation achieved its declared postconditions.
SCOPE: Drawing-specific postcondition predicates and object-level evidence checks for create, update, and remove operations.
OUT_OF_SCOPE: Common interaction postcondition schema and success/failure/unknown verdict semantics; post-action capture sequencing/acquisition; chart snapshot freshness and aggregate chart-state verification; drawing reconciliation algorithm.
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
DATA_OWNERSHIP: 13-drawing owns drawing-specific postcondition predicates and object-level evidence checks. 05-interaction owns common verdict semantics and capture workflow; 08-chart owns chart-state/geometry validity.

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

## Normative drawing postcondition rules

1. This document owns drawing-specific postcondition predicates only. The common postcondition declaration and verified/failed/unknown verdict semantics are exclusively owned by `05-interaction/verification/interaction_postcondition_contract.md`; post-action capture sequencing and evidence correlation are owned by `post_action_capture_verification.md`.
2. Verification MUST consume a fresh, admissible chart observation and a chart-state verdict from the chart domain. It MUST NOT implement a second capture workflow or independently override a failed/unknown chart-state verdict.
3. Every drawing postcondition MUST bind the expected managed drawing identifier to the exact chart identity and operation/request identity. A same-looking object on another chart or with another identifier does not satisfy the postcondition.
4. For creation, the observed object MUST match the expected drawing type, identity, anchor count, time/price anchor values within the approved chart-geometry and precision tolerances, and all requested drawing-specific attributes.
5. For update, the observed managed object MUST match the requested revision and the requested anchor/geometry/style/visibility fields that are part of that update. If the platform replaces the native object identity, the lifecycle contract MUST define the replacement behavior and preserve managed identity lineage.
6. For removal, the object MUST be absent from a complete observation of the correct chart scope. An inaccessible chart, incomplete enumeration, stale snapshot, or failed read-back is not proof of absence.
7. Geometry and anchor tolerances MUST be obtained from the canonical chart-geometry and price/time precision contracts. This document MUST NOT introduce independent pixel, price, or time tolerances.
8. The drawing-specific predicate result MUST map to the common interaction verdict without redefining its vocabulary: all required predicates satisfied may support verified success; a proven predicate violation supports verified failure; insufficient or unreliable evidence remains unknown/indeterminate.
9. Partial verification MUST identify each drawing attribute/predicate checked and each unresolved predicate. It MUST NOT be promoted to complete success.
10. Verification evidence MUST preserve references to the operation/request, chart identity, managed drawing identity, expected revision, observed object attributes/revision, observation time, and applicable contract versions.

## Required outputs

The drawing verifier MUST provide predicate-level findings for identity, chart scope, operation-specific anchors/geometry, requested style/visibility attributes, revision/lineage, and evidence completeness. The common interaction contract owns the external verdict envelope and status vocabulary.

## Acceptance criteria

- An action response without admissible post-action read-back cannot pass the drawing-specific predicates.
- Creation is accepted only when the intended managed object is observed in the correct chart with matching identity and required attributes.
- Anchor comparisons use canonical chart-geometry and time/price precision tolerances.
- Removal is accepted only when a complete observation confirms absence in the correct chart scope.
- Unavailable, stale, or partial read-back cannot satisfy all required predicates.
- Partial predicate results cannot be reported as complete success.
- The common interaction verdict vocabulary and post-action capture workflow are not duplicated here.
- Tests cover create/update/remove, wrong-chart observations, wrong object identity, anchor mismatch, style mismatch, stale snapshots, timeout, and partial results.
