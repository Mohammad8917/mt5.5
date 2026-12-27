<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0188
FILE_NAME: chart_state_verification.md
FILE_PATH: architecture/domains/08-chart/verification/chart_state_verification.md
FILE_VERSION: 0.2.0
FILE_TYPE: Markdown
DOMAIN: 08-chart
SUBDOMAIN: verification
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines verification rules for determining whether the current observed chart state is sufficiently complete, fresh, and internally consistent for downstream use.
SCOPE: Aggregate verification decision for whether a composed chart-state observation is internally consistent and admissible for downstream consumers.
OUT_OF_SCOPE: Chart state schema ownership; raw capture acquisition/provenance; individual geometry generation; market-data freshness; drawing ownership and drawing-specific postconditions.
OWNER: 08-chart
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Chart identity/state/geometry/viewport contracts, geometry/viewport generation, chart snapshot contract, and 06-observation evidence references only.
FORBIDDEN_DEPENDENCIES: Repairing chart state by guessing, modifying source observations, overriding unknown states, market interpretation, and direct input dispatch.
DEPENDENCY_DIRECTION: Verification evaluates the aggregate chart state and emits a verdict; it does not repair or mutate the constituent models.
UPSTREAM_DEPENDENCIES: Chart state and snapshot; geometry/viewport generation; 06-observation evidence provenance.
DOWNSTREAM_CONSUMERS: Chart snapshot publication, 09-market-data extraction preconditions, 13-drawing anchor validation, and 16-application readiness.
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
DATA_OWNERSHIP: 08-chart owns aggregate chart-state admissibility verdicts. Source contracts own constituent schemas; 06-observation owns raw evidence integrity/freshness.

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

## Normative chart-state verification rules

1. This document exclusively owns aggregate chart-state completeness, internal consistency, cross-model generation matching, and resulting chart-state admissibility verdict.
2. It MUST consume chart identity, viewport, geometry, timeframe, symbol, and evidence references from canonical source contracts; it MUST NOT redefine their schemas or detection algorithms.
3. It MUST verify required submodel presence, exact chart/viewport identity agreement, compatible generation tokens, and consistency of shared fields before declaring a chart state admissible.
4. Evidence integrity and raw capture freshness belong to observation. This verifier MUST consume their verdicts and MUST NOT recalculate or override them.
5. Geometry validity and uncertainty semantics belong to the chart geometry contract. This verifier MUST preserve unavailable/uncertain geometry and MUST NOT infer missing bounds.
6. The result MUST distinguish verified/admissible, failed/inconsistent, and unknown/insufficient evidence, with predicate-level reasons. Partial state MUST NOT be marked fully verified.
7. The verifier MUST be read-only. It MUST NOT repair, guess-normalize, mutate, or silently discard contradictory source fields.
8. Downstream consumers enforce their own domain preconditions. This document MUST NOT decide whether a particular drawing or market interpretation is valid.

## Acceptance criteria

- Missing submodels, mismatched chart identity, and incompatible generations are detected.
- Observation freshness/integrity verdicts are consumed without duplication or override.
- Uncertain or absent geometry remains explicit.
- Partial or contradictory state cannot be declared fully admissible.
- Verification is deterministic for the same immutable input references and rule version.
- No chart, drawing, or market source state is modified.
