<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0168
FILE_NAME: chart_snapshot_contract.md
FILE_PATH: architecture/domains/08-chart/contracts/chart_snapshot_contract.md
FILE_VERSION: 0.2.1
FILE_TYPE: Markdown
DOMAIN: 08-chart
SUBDOMAIN: contracts
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the chart-domain snapshot aggregate that combines mutually consistent chart identity, state, geometry, settings, and viewport references for one observation point.
SCOPE: Public chart-snapshot aggregate schema, constituent references, observation identity, and freshness/provenance metadata required to publish one chart snapshot.
OUT_OF_SCOPE: Constituent submodel detection; cross-model consistency evaluation; geometry/viewport generation lifecycle; raw capture acquisition; domain-specific consumer predicates.
OWNER: 08-chart
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Chart identity, chart state, geometry, settings, viewport, generation, and chart verification contracts only.
FORBIDDEN_DEPENDENCIES: Terminal-wide snapshot semantics, market-data extraction, drawing state, direct persistence, and platform capture implementation.
DEPENDENCY_DIRECTION: The chart snapshot aggregates only chart-owned state and is embedded by broader terminal/observation contracts; it does not absorb ownership of external records.
UPSTREAM_DEPENDENCIES: Chart identity and evidence; chart state; geometry; display settings; viewport generation/state; chart-state verification.
DOWNSTREAM_CONSUMERS: 03-contracts cross-domain chart snapshot references; 07-terminal snapshot composition; 09-market-data observation and 13-drawing anchor consumers.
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
DATA_OWNERSHIP: 08-chart snapshot contract owns aggregate snapshot shape and publication metadata only. chart_state_verification owns consistency/admissibility verdicts; constituent models own their schemas; 06-observation owns raw evidence.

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

## Normative chart-snapshot contract rules

1. This document exclusively owns the chart-snapshot aggregate schema: snapshot identity, chart scope, observation/evidence references, constituent submodel references, generation tokens, timestamps, and publication metadata.
2. The snapshot MUST reference one exact chart identity and one observation point. Every constituent reference MUST retain its source model identity and version.
3. Geometry, viewport, timeframe, symbol, scale, and chart-state references MUST carry their canonical generation identifiers where applicable. This contract transports those identifiers but MUST NOT define their generation lifecycle.
4. Cross-model consistency and admissibility MUST be evaluated by chart_state_verification.md. The snapshot contract MUST NOT implement a second consistency algorithm or issue a competing verification verdict.
5. Raw evidence freshness, integrity, and provenance are produced by 06-observation. This contract MUST retain those references and MUST NOT recalculate evidence freshness.
6. Publication metadata MUST distinguish assembled, verified/admissible, rejected, and incomplete snapshots by referencing the canonical chart-state verification result. An assembled snapshot is not automatically verified.
7. Missing constituent references, mixed chart identities, or incompatible schema versions MUST be represented explicitly; silent field substitution or dropping is forbidden.
8. The snapshot MUST be immutable once published. A changed constituent or observation point creates a new snapshot identity.
9. This contract MUST NOT perform chart capture, geometry detection, coordinate transformation, or drawing-specific validation.

## Acceptance criteria

- Snapshot schema contains exact chart identity, observation identity, constituent references, and generation metadata.
- Constituent schemas remain owned by their source contracts.
- Snapshot publication consumes the chart-state verification result rather than duplicating consistency logic.
- Raw evidence freshness/integrity is referenced from observation and not recalculated.
- Incomplete or unverified snapshots cannot be represented as verified.
- A changed observation creates a new immutable snapshot.
