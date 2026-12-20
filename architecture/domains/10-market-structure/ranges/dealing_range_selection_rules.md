<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0226
FILE_NAME: dealing_range_selection_rules.md
FILE_PATH: architecture/domains/10-market-structure/ranges/dealing_range_selection_rules.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: ranges
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines how a valid dealing range is selected from qualified visible swing boundaries for a specified analysis context.
SCOPE: Range anchor eligibility, high/low boundary selection, timeframe and analysis-cycle scope, range validity, and ambiguity handling.
OUT_OF_SCOPE: Swing detection, premium/discount calculation, liquidity assessment, and trading strategy selection.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Confirmed swing and major/minor classifications, analysis timeframe context, normalized price/precision contracts, and rulebook version only.
FORBIDDEN_DEPENDENCIES: External market feeds, arbitrary range anchors, order execution, position sizing, and chart drawing implementation.
DEPENDENCY_DIRECTION: Consumes qualified swing boundaries and selects one defensible range; derived premium/discount regions are calculated by a separate rule.
UPSTREAM_DEPENDENCIES: 09-market-data visible candle/price and precision; swing detection/confirmation/major-minor classification; timeframe role context; rulebook version.
DOWNSTREAM_CONSUMERS: Premium/discount calculation, visible liquidity references, 11-intelligence timeframe analysis, and drawing proposal consumers.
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
DATA_OWNERSHIP: 10-market-structure owns dealing-range selection criteria and selected range semantics. Swing facts and source prices remain owned by their producing contracts/domains.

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
