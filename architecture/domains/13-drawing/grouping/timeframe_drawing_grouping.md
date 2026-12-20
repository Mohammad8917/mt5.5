<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0305
FILE_NAME: timeframe_drawing_grouping.md
FILE_PATH: architecture/domains/13-drawing/grouping/timeframe_drawing_grouping.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: grouping
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines how managed drawing objects are grouped and associated with their originating timeframe.
SCOPE: Timeframe group identity, group membership, association provenance, and grouping consistency.
OUT_OF_SCOPE: Timeframe color mapping, visibility policy, and drawing geometry/validity.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 07-terminal verified terminal/chart context, 08-chart chart identity, 09-market-data timeframe identity, and 13-drawing managed drawing identity only.
FORBIDDEN_DEPENDENCIES: Market-structure detection, order execution, platform input injection internals, and persistence backend implementation.
DEPENDENCY_DIRECTION: Associates each managed drawing with its immutable originating timeframe and chart context; visibility/color policies consume the grouping.
UPSTREAM_DEPENDENCIES: 07-terminal verified terminal/chart context; 08-chart chart identity; 09-market-data timeframe identity; 13-drawing managed drawing ID.
DOWNSTREAM_CONSUMERS: Timeframe color mapping/persistence; timeframe visibility; drawing lifecycle/reconciliation; 18-validation.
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
DATA_OWNERSHIP: 13-drawing owns only the immutable association between a managed drawing revision and its originating timeframe group, including grouping identity and provenance references. Managed drawing identity and revision lineage are owned by their respective contracts; chart identity/generation and source timeframe facts remain owned by 08-chart and 09-market-data.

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

# Timeframe Drawing Grouping Contract

## 1. Responsibility

This contract binds a managed drawing to the timeframe and chart context from which its semantic anchors/source evidence originated. It does not assign color or determine visibility.

## 2. Required fields

Each group association records managed drawing ID/revision, originating timeframe identity, chart identity, symbol, terminal/chart generation, source analysis/observation reference, grouping policy version, and provenance.

The source timeframe is immutable for a drawing revision. Changing the active chart timeframe does not change the drawing's originating timeframe.

## 3. Grouping rules

- Group identity is based on canonical timeframe identity, not display text or color.
- Two drawings from different source timeframes MUST NOT be merged into one timeframe group.
- Unknown or unsupported timeframe identity produces UNKNOWN grouping.
- Replacement drawings receive a new group association only when their new source context is explicitly established.
- The active chart timeframe is a separate input to visibility policy and does not overwrite source timeframe.

## 4. Output

Output is an immutable drawing-to-timeframe-group association and group reference.

## 5. Failure behavior

Missing source timeframe, chart identity mismatch, or unverified terminal generation prevents a verified group association. No inference from current chart selection or color is permitted.

## 6. Dependency direction

managed drawing identity + verified chart context + source timeframe → timeframe group → color mapping / visibility / persistence consumers

The grouping contract does not depend on reconciliation or interaction execution.

## 7. Required verification

Test stable source timeframe after chart navigation, separate groups across timeframes, unknown timeframe, replacement lineage, and color/visibility independence.

