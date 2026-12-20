<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0303
FILE_NAME: time_price_anchor_contract.md
FILE_PATH: architecture/domains/13-drawing/anchors/time_price_anchor_contract.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: anchors
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the anchor contract that binds a managed drawing object's geometry to chart time/price coordinates.
SCOPE: Anchor identity, time/price values, chart/viewport generation references, and anchor validity semantics.
OUT_OF_SCOPE: Chart coordinate transformation ownership, drawing geometry calculation, and platform mouse interaction.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 08-chart chart identity/coordinate mapping, 09-market-data normalized time/price observations, 10-market-structure reference IDs, and 13-drawing managed identity only.
FORBIDDEN_DEPENDENCIES: Market-structure detection, order execution, platform input injection internals, and persistence backend implementation.
DEPENDENCY_DIRECTION: Defines semantic time/price anchors consumed by drawing proposals; pixel mapping is performed later by 08-chart at interaction time.
UPSTREAM_DEPENDENCIES: 08-chart time-price coordinate mapping; 09-market-data resolved time/observed price; 10-market-structure qualified reference IDs; 13-drawing managed identity.
DOWNSTREAM_CONSUMERS: Drawing creation/update proposals, validity/revalidation, reconciliation, and 05-interaction coordinate dispatch.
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
DATA_OWNERSHIP: 13-drawing owns only the semantic time/price anchor representation, anchor-role binding, and anchor validity/provenance references required by drawing contracts. Managed drawing identity and revision lineage are owned by their respective contracts; chart coordinate transforms/geometry by 08-chart; observed prices and market-structure source facts by 09-market-data and 10-market-structure.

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

# Time/Price Anchor Contract

## 1. Responsibility

This contract defines semantic time/price anchors for a managed drawing. It does not own screen pixels, chart coordinate transforms, or market-structure detection.

## 2. Anchor representation

Each anchor MUST bind:
- anchor identity and role within the drawing type;
- exact chart identity and terminal/chart generation;
- symbol and timeframe context;
- resolved chart-time instant with explicit timezone-resolution provenance;
- exact canonical decimal price value with precision reference;
- source observation or qualified market-structure reference;
- anchor validity and provenance state.

Time values and prices remain semantic values. Pixel coordinates are transient interaction inputs and MUST NOT replace semantic anchors in the managed drawing record.

## 3. Mapping boundary

08-chart owns transformation between semantic time/price and current screen coordinates. Mapping requires the exact chart snapshot, geometry generation, viewport generation, and coordinate-space declaration. A stale mapping cannot be used for input dispatch.

## 4. Drawing-type cardinality

Each drawing type declares its required anchor roles and cardinality in its approved drawing-type catalog. This contract does not infer a drawing's required anchors from its rendered appearance. Missing, duplicate, or incompatible anchors make the proposal invalid/ambiguous.

## 5. Failure behavior

Unresolved time, price precision, symbol/timeframe mismatch, stale chart generation, or missing provenance prevents a valid anchor. The system MUST NOT estimate anchors from pixels alone or round values silently.

## 6. Dependency direction

09 observed time/price + 10 qualified structure reference + 08 chart identity/mapping + 13 managed ID → semantic anchors → drawing proposals → 08 current pixel mapping at interaction time

This contract does not depend on interaction execution.

## 7. Required verification

Test exact decimal preservation, timezone resolution, chart-generation mismatch, missing anchors, drawing-type cardinality, stale pixel mapping, and semantic/pixel separation.

