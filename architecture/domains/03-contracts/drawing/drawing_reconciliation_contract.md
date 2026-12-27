<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0043
FILE_NAME: drawing_reconciliation_contract.md
FILE_PATH: architecture/domains/03-contracts/drawing/drawing_reconciliation_contract.md
FILE_VERSION: 0.2.1
FILE_TYPE: Markdown
DOMAIN: 03-contracts
SUBDOMAIN: drawing
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the public request/result contract for comparing intended managed-drawing state with freshly observed chart-object state.
SCOPE: Public versioned request/result schema for invoking drawing-state reconciliation and transporting its findings.
OUT_OF_SCOPE: Comparison algorithm; ownership classification; chart snapshot acquisition; mutation proposal/execution; discrepancy policy.
OWNER: 03-contracts
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Stable identifiers, chart snapshot/evidence references, managed drawing identity/ownership contracts, and domain error taxonomy only.
FORBIDDEN_DEPENDENCIES: Direct chart mutation, user-object ownership inference, market interpretation, and 03-contracts ownership of 13-drawing reconciliation rules.
DEPENDENCY_DIRECTION: 13-drawing owns desired/observed comparison semantics and reconciliation decisions; 03-contracts defines the stable request/result boundary; application and interaction orchestrate execution.
UPSTREAM_DEPENDENCIES: 13-drawing managed drawing identity/ownership/reconciliation semantics; 08-chart chart snapshot; evidence references; stable identifiers.
DOWNSTREAM_CONSUMERS: 13-drawing reconciliation service, 16-application drawing workflows, 05-interaction post-action verification, 18-validation.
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
DATA_OWNERSHIP: 03-contracts owns the public reconciliation request/result schema only. 13-drawing owns comparison semantics and discrepancy decisions.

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

## Normative contract rules

1. This file is the sole owner of the public reconciliation request/result envelope, field names, field types, required/optional status, serialization, schema versioning, and compatibility rules.
2. The request MUST identify target chart scope, desired managed-state revision/reference, observed chart-state evidence reference, request/correlation identity, and requested reconciliation mode. It MUST NOT embed a second copy of full snapshots when stable references suffice.
3. Each object-level item MUST carry the canonical managed-drawing identifier and any required revision reference. The contract MUST preserve identity and provenance; it MUST NOT derive identifiers from geometry or labels.
4. Results MUST transport domain-produced discrepancy findings without redefining how they are calculated. The finding vocabulary and decision rules belong to the 13-drawing reconciliation domain.
5. The envelope MUST distinguish completed reconciliation from incomplete, rejected, and unprocessable requests. These process states MUST NOT be confused with object discrepancy categories.
6. Idempotency MUST be represented by a stable request/correlation key with explicit replay scope. This contract defines transport semantics; the reconciliation domain defines deterministic comparison.
7. Invalid schema version, missing identity, incompatible chart scope, malformed evidence reference, and unsupported enum values MUST be rejected explicitly. Silent coercion is forbidden.
8. The contract MUST be immutable after publication. Breaking changes require a new version and migration policy.
9. This contract MUST NOT authorize chart mutation or infer object ownership.

## Acceptance criteria

- Contract tests validate required fields, types, enum domains, schema version, and rejection behavior.
- Every finding correlates to its request and exact chart scope.
- Object discrepancy categories pass through without local reinterpretation.
- Serialization preserves identifiers, evidence references, unknown states, and version information.
- No contract operation directly performs chart mutation.
