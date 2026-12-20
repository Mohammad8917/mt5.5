<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0164
FILE_NAME: price_axis_mode_policy.md
FILE_PATH: architecture/domains/08-chart/axes/price_axis_mode_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 08-chart
SUBDOMAIN: axes
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the supported price-axis scale modes and the semantic conditions under which each mode is valid.
SCOPE: Price-axis mode vocabulary, linear/logarithmic mode semantics, eligibility constraints, and observed mode state.
OUT_OF_SCOPE: Changing numeric scale bounds, price precision extraction, visible price range calculation, and UI input sequence.
OWNER: 08-chart
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Chart state and axis contracts, price scale model, visible price range, and approved platform chart-display capability metadata only.
FORBIDDEN_DEPENDENCIES: Market interpretation, market-data normalization, broker symbol API access, and direct chart input dispatch.
DEPENDENCY_DIRECTION: Axis-mode policy defines chart display semantics consumed by scale/coordinate models; price observation and analysis remain separate.
UPSTREAM_DEPENDENCIES: Chart state and axis geometry; price scale model; platform-supported display capability metadata.
DOWNSTREAM_CONSUMERS: Price scale adjustment, time-price coordinate mapping, market-data price-axis observation, and chart verification.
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
DATA_OWNERSHIP: 08-chart owns price-axis mode semantics and validity. 09-market-data owns extracted price values/precision; interaction owns mode changes.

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
