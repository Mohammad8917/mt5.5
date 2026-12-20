<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0192
FILE_NAME: visible_time_range_model.md
FILE_PATH: architecture/domains/08-chart/viewport/visible_time_range_model.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 08-chart
SUBDOMAIN: viewport
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the visible time-axis coordinate bounds and geometric mapping inputs for one chart viewport, without interpreting timestamps.
SCOPE: Visible time-axis pixel/coordinate extent, time-axis identity, chart geometry generation, viewport-generation linkage, and geometric validity/uncertainty.
OUT_OF_SCOPE: Raw time-label extraction/normalization, timezone resolution, market-session interpretation, and navigation input sequencing.
OWNER: 08-chart
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Chart geometry, time-axis/scale state, navigation state, and viewport generation only.
FORBIDDEN_DEPENDENCIES: Market-session inference, external market feeds, system clock substitution, platform input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: This model supplies geometric bounds to viewport-state composition and 09-market-data visual extraction; it does not depend on normalized timestamps.
UPSTREAM_DEPENDENCIES: Chart geometry and time-axis/scale state; navigation state; viewport generation.
DOWNSTREAM_CONSUMERS: Viewport state/snapshot; 09-market-data visible time-axis and candle extraction; coordinate mapping.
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
DATA_OWNERSHIP: 08-chart owns visible time-axis coordinate bounds and geometry linkage. 09-market-data owns extraction and normalization of chart timestamps; 04-platform owns locale/time primitives.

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

# Visible Time-Axis Coordinate Range Contract

## 1. Responsibility

This model defines the geometric extent of the visible time axis for one chart viewport. It does not own normalized timestamps, timezone interpretation, or market-session semantics.

## 2. Required fields

A valid range record MUST reference:
- chart identity and chart geometry generation;
- viewport generation;
- time-axis identity;
- declared coordinate space and lower/upper visible coordinate bounds;
- source observation/evidence reference;
- range validity and completeness state;
- schema version.

Coordinate bounds MUST use one declared coordinate space and one geometry/viewport generation. A range from an obsolete generation is stale.

## 3. Separation from market time

This model MUST NOT parse displayed labels, assign timezone, or produce UTC candle timestamps. 09-market-data resolves visible time-axis labels using approved chart/time context. Market-session interpretation remains outside this model.

## 4. Inputs and outputs

Inputs are chart geometry, time-axis/scale state, navigation state, and viewport-generation evidence.

Output is an immutable visible time-axis coordinate-range reference.

## 5. Failure behavior

Unknown coordinate space, stale geometry, missing viewport generation, ambiguous axis identity, or incomplete bounds produces UNKNOWN/INVALID; consumers must not infer timestamps from pixel bounds alone.

## 6. Dependency direction

`chart geometry + time-axis/scale + navigation + viewport generation → visible time-axis coordinate range → viewport state / 09-market-data`

The range model does not depend on viewport state or 09-market-data, preventing a dependency cycle.

## 7. Required verification

Test coordinate-space consistency, stale generation rejection, incomplete bounds, axis identity, and the absence of timestamp/timezone ownership.

