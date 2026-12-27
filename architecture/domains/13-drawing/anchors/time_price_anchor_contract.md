<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0303
FILE_NAME: time_price_anchor_contract.md
FILE_PATH: architecture/domains/13-drawing/anchors/time_price_anchor_contract.md
FILE_VERSION: 0.3.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: anchors
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the anchor contract that binds a managed drawing object's geometry to chart time/price coordinates.
SCOPE: Canonical semantic representation and validation constraints for ordered drawing anchors bound to chart time/price coordinates.
OUT_OF_SCOPE: Chart pixel-to-time/price transformation; chart geometry acquisition; drawing-shape construction algorithms; platform pointer interaction; ownership and lifecycle authorization.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved chart identity/coordinate, drawing identity, ownership, reconciliation, and evidence contracts only.
FORBIDDEN_DEPENDENCIES: Market-structure detection, order execution, platform input injection internals, and persistence backend implementation.
DEPENDENCY_DIRECTION: Drawing models consume chart coordinates and market-structure references and publish managed drawing metadata through public contracts.
UPSTREAM_DEPENDENCIES: Approved chart coordinate, drawing identity, ownership, and evidence contracts.
DOWNSTREAM_CONSUMERS: Drawing lifecycle, reconciliation, visibility, and presentation consumers.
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
DATA_OWNERSHIP: 13-drawing anchors owns anchor identity/order/cardinality and time/price bindings. 08-chart owns geometry and coordinate transforms.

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

## Normative time/price anchor rules

1. This document exclusively owns semantic structure of drawing anchors: anchor identity, order, required cardinality by drawing type, time/price coordinate values, and source chart/viewport generation references.
2. Each anchor MUST bind to exact chart identity and compatible geometry/coordinate generation. An anchor from another chart, viewport generation, symbol, or timeframe context MUST NOT be silently reused.
3. Time values MUST declare temporal basis and precision; price values MUST declare symbol/price-scale context and precision source. Ambiguous units or implicit timezone/scale conversion are forbidden.
4. This contract MUST own a versioned anchor-cardinality/order matrix for every enabled drawing type. A drawing type MUST NOT be enabled until its required anchor count, ordering, and coordinate semantics are explicitly defined here. A missing matrix entry MUST produce unsupported/indeterminate, never a guessed anchor layout. Missing, duplicated, reordered, or unsupported anchors MUST produce explicit invalid/indeterminate outcomes.
5. This contract MUST preserve the distinction between market-time/bar-slot anchors and elapsed-time anchors where the chart coordinate model supports both; conversion semantics belong to the chart coordinate contract.
6. Pixel-to-time/price mapping, calibration, plot-bound clipping, and pixel tolerance belong to chart-coordinate/geometry. This contract consumes the resulting coordinate binding and MUST NOT implement its own transform.
7. Anchor validity MUST distinguish valid, out-of-visible-range, stale-generation, unresolved-time, invalid-price, and insufficient-evidence states as applicable.
8. Drawing-specific postcondition verification consumes these anchors and their generation references; it MUST NOT redefine anchor semantics.

## Acceptance criteria

- Every supported drawing type has an explicit anchor count/order contract.
- Time and price values carry unambiguous basis/precision context.
- Cross-chart or stale-generation anchors are rejected or marked indeterminate.
- Elapsed-time and bar-slot semantics are not conflated.
- No pixel transform or platform input logic is implemented here.
