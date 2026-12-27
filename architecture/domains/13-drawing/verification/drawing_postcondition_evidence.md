<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0332
FILE_NAME: drawing_postcondition_evidence.md
FILE_PATH: architecture/domains/13-drawing/verification/drawing_postcondition_evidence.md
FILE_VERSION: 0.2.0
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
SCOPE: Expected-versus-observed object evidence, identity binding, geometry/style verification, and verified/failed/unknown outcome.
OUT_OF_SCOPE: Interaction sequencing, screen capture adapter, and drawing state reconciliation algorithm.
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
DATA_OWNERSHIP: 13-drawing owns managed drawing validity and visibility semantics; chart state and source evidence remain separately owned.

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

## Normative postcondition-verification rules

1. The outcome of a chart mutation MUST be established from post-operation observation/read-back, not solely from the input action, return value, or absence of an immediate error.
2. Verification MUST bind the observed object to the intended chart identity and managed drawing identity. A same-looking object on another chart or with another identifier does not satisfy the postcondition.
3. For creation, the observed object MUST match the expected object identity, type, anchor count, time/price anchor values within the approved precision/tolerance contract, and required properties.
4. For update, verification MUST establish that the intended managed object reflects the requested revision and geometry/style attributes. If the platform replaces object identity during an update, that behavior MUST be explicit in the relevant lifecycle contract and lineage MUST be preserved.
5. For removal, absence MUST be verified in the correct chart scope. A failed or unavailable read-back is not proof of removal.
6. Verification MUST check all postconditions declared by the operation, including geometry and required style/visibility attributes where those attributes are part of the request. Tolerances MUST come from approved chart-geometry and precision contracts, not ad hoc comparisons.
7. The result MUST distinguish verified success, verified failure, and unknown/indeterminate. A timeout, inaccessible chart, stale snapshot, or incomplete read-back MUST produce unknown/indeterminate unless independent evidence proves the outcome.
8. A partial result MUST identify which objects or attributes were verified and which remain unresolved. It MUST NOT be reported as complete success.
9. Verification evidence MUST preserve the operation/request identity, chart identity, managed object identity, expected revision, observed revision/attributes, observation time, and rule/contract versions.

## Acceptance criteria

- An action response without read-back cannot pass verification.
- Creation is verified only when the intended object is observed in the correct chart with matching identity and required attributes.
- Anchor comparisons use the approved time/price precision and geometry contracts.
- Removal is verified only by an observation confirming absence in the correct chart scope.
- Unavailable or stale read-back yields unknown/indeterminate, not success.
- Partial verification cannot be reported as full success.
- Tests cover create/update/remove, wrong-chart observations, wrong object identity, anchor mismatch, style mismatch, stale snapshots, timeout, and partial results.

