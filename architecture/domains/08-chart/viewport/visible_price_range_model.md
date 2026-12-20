<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0191
FILE_NAME: visible_price_range_model.md
FILE_PATH: architecture/domains/08-chart/viewport/visible_price_range_model.md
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
PRIMARY_RESPONSIBILITY: Defines the visible price-axis coordinate bounds and geometric mapping inputs for one chart viewport, without interpreting numeric market prices.
SCOPE: Visible price-axis pixel/coordinate extent, axis side and scale-mode references, chart geometry generation, viewport-generation linkage, and geometric validity/uncertainty.
OUT_OF_SCOPE: Numeric price-label extraction/normalization, symbol precision, inferred market levels, and price-scale adjustment policy.
OWNER: 08-chart
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Chart geometry, price-axis/scale state, navigation state, and viewport generation only.
FORBIDDEN_DEPENDENCIES: Market support/resistance interpretation, external market feeds, direct terminal input, and persistence implementation.
DEPENDENCY_DIRECTION: This model supplies geometric bounds to viewport-state composition and 09-market-data visual extraction; it does not depend on normalized market values.
UPSTREAM_DEPENDENCIES: Chart geometry and price-axis/scale state; navigation state; viewport generation.
DOWNSTREAM_CONSUMERS: Viewport state/snapshot; 09-market-data visible price-axis and candle extraction; coordinate mapping; chart fit policy.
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
DATA_OWNERSHIP: 08-chart owns visible price-axis coordinate bounds and geometry linkage. 09-market-data owns extraction and numeric interpretation of visible price labels; 10-market-structure owns inferred levels.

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

# Visible Price-Axis Coordinate Range Contract

## 1. Responsibility

This model defines the geometric extent of the visible price axis for one chart viewport. It does not own numeric market-price values or their precision.

## 2. Required fields

A valid range record MUST reference:
- chart identity and chart geometry generation;
- viewport generation;
- price-axis identity and side;
- declared coordinate space and lower/upper visible coordinate bounds;
- price-scale mode/reference;
- source observation/evidence reference;
- range validity and completeness state;
- schema version.

Coordinate bounds MUST use the same declared coordinate space and generation. A range from an obsolete geometry or viewport generation is stale.

## 3. Separation from market values

This model MUST NOT normalize axis labels, infer numeric price bounds, or resolve symbol precision. 09-market-data extracts visible price-axis labels and maps observations to numeric values using approved chart geometry and evidence. 10-market-structure interprets those values.

## 4. Inputs and outputs

Inputs are chart geometry, price-axis/scale state, navigation state, and viewport-generation evidence.

Output is an immutable visible price-axis coordinate-range reference.

## 5. Failure behavior

Unknown axis side, incompatible coordinate space, stale geometry, missing viewport generation, or incomplete bounds produces UNKNOWN/INVALID; consumers must not infer price values from pixel bounds alone.

## 6. Dependency direction

`chart geometry + axis/scale + navigation + viewport generation → visible price-axis coordinate range → viewport state / 09-market-data`

The range model does not depend on viewport state or 09-market-data, preventing a dependency cycle.

## 7. Required verification

Test coordinate-space consistency, stale generation rejection, incomplete bounds, axis-side identity, and the absence of numeric-price ownership.

