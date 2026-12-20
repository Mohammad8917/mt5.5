<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0168
FILE_NAME: chart_snapshot_contract.md
FILE_PATH: architecture/domains/08-chart/contracts/chart_snapshot_contract.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 08-chart
SUBDOMAIN: contracts
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the chart-domain snapshot aggregate that combines mutually consistent chart identity, state, geometry, settings, and viewport references for one observation point.
SCOPE: Snapshot identity, constituent chart-owned submodel references, generation consistency, freshness, and publication readiness.
OUT_OF_SCOPE: Cross-domain terminal snapshot envelope, screenshot/evidence artifact storage, and ownership of constituent chart submodels.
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
DATA_OWNERSHIP: 08-chart owns chart snapshot composition and consistency semantics. 03-contracts owns cross-domain envelope shape; 07-terminal owns terminal-wide snapshot aggregation; source submodels remain chart-owned.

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

# Chart Snapshot Contract


## 1. Responsibility

This contract defines the immutable point-in-time chart snapshot aggregate used by cross-domain consumers. It owns snapshot composition and consistency references, not chart submodel fields or the terminal-wide snapshot envelope.

## 2. Required snapshot fields

Each chart snapshot MUST contain:
- snapshot identity and schema version;
- chart identity and terminal-generation references;
- aggregate chart-state reference and revision;
- geometry, axis, display-settings, navigation, and viewport generation references;
- chart-state verification result reference;
- observation/evidence provenance references;
- capture/observation timestamp and freshness state;
- snapshot completeness state.

Every constituent reference must refer to the same chart identity and compatible generation. The snapshot references submodels; it must not copy their fields into a new authority.

## 3. Publication conditions

A snapshot may be published as `VERIFIED_COMPLETE` only when:
- chart identity is resolved;
- aggregate chart state is COMPLETE;
- required submodels are present and generation-consistent;
- chart-state verification is positive;
- required evidence is available and accepted as fresh under its source policy.

Otherwise the snapshot must be published as `PARTIAL`, `UNVERIFIED`, or `INCONSISTENT` with explicit reasons. Consumers requiring verified chart context must reject non-verified snapshots.

## 4. Inputs and outputs

Inputs are chart identity, aggregate chart state, constituent submodel references, chart-state verification, and evidence/freshness references.

Output is an immutable chart snapshot reference with explicit completeness and verification state.

## 5. Failure behavior

Missing identity, generation mismatch, inconsistent submodels, failed verification, or required evidence unavailable prevents VERIFIED_COMPLETE. Snapshot creation failure must not emit a success-shaped empty snapshot.

## 6. Dependency direction

`chart identity + aggregate chart state + submodels + verification/evidence → chart snapshot → 03-contracts / 07-terminal / 09-market-data / 12-analysis-tools consumers`

The chart snapshot contract does not depend on downstream market-data extraction, drawing anchors, or analysis-tool selection.

## 7. Required verification

Test exact identity/generation binding, verified-complete prerequisites, partial/unknown/inconsistent publication, stale evidence rejection, immutability, and absence of duplicated submodel ownership.
