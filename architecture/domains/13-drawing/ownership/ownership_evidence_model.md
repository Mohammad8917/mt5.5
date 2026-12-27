<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0317
FILE_NAME: ownership_evidence_model.md
FILE_PATH: architecture/domains/13-drawing/ownership/ownership_evidence_model.md
FILE_VERSION: 0.2.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: ownership
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the evidence model used to determine whether a chart object is owned and managed by the application.
SCOPE: Ownership evidence attributes, provenance, confidence/ambiguity, and classification outcomes.
OUT_OF_SCOPE: Drawing identity generation, safe removal authorization, and chart-native object creation.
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

## Normative ownership-evidence rules

1. Ownership MUST be established from explicit application provenance, not inferred from visual similarity, object type, color, label text, or approximate geometry alone.
2. A managed drawing identity MUST be unique within its declared chart scope and MUST be bound to the chart identity and the drawing's creation lineage.
3. Ownership evidence SHOULD include the managed identifier, chart identity, symbol/timeframe context where applicable, originating request or analysis identity, and a verified creation/read-back record.
4. A create request or success response alone is insufficient proof of ownership. The observed chart object MUST be read back and matched to the expected identity and declared object attributes before ownership is recorded as verified.
5. An object whose identity or provenance is missing, conflicting, stale, or ambiguous MUST be classified as unknown ownership. Unknown ownership MUST remain distinct from application-owned and user-owned classifications.
6. Registry records MUST be validated before they are trusted. Invalid, malformed, conflicting, or mismatched records MUST NOT be upgraded to verified ownership by best-effort inference.
7. Ownership evidence MUST be auditable and preserve the source of each claim. A change in chart identity, object identity, or provenance invalidates the affected ownership assertion until revalidated.
8. This model establishes ownership evidence only. Authorization to mutate or remove an object remains governed by the separately owned lifecycle and safety gates.

## Required outcomes

The model MUST distinguish verified application ownership, verified non-application ownership where evidence exists, and unknown/ambiguous ownership. It MUST expose the evidence and reason supporting the classification.

## Acceptance criteria

- A successful create response without matching read-back does not establish verified ownership.
- Similar appearance or matching labels alone cannot establish ownership.
- Chart-identity or object-identity mismatch invalidates the ownership assertion.
- Missing, malformed, or conflicting provenance produces unknown ownership.
- Every verified ownership result can be traced to its creation and verification evidence.

