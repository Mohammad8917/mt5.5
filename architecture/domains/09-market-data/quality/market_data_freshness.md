<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0202
FILE_NAME: market_data_freshness.md
FILE_PATH: architecture/domains/09-market-data/quality/market_data_freshness.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 09-market-data
SUBDOMAIN: quality
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines freshness criteria for normalized market observations and observation batches before downstream analysis.
SCOPE: Capture-to-consumption age, source observation time, timeframe-relative staleness, stale-data states, and freshness verdict semantics.
OUT_OF_SCOPE: Raw frame freshness/deduplication, completeness measurement, uncertainty scoring, and market-structure evidence freshness policy.
OWNER: 09-market-data
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Normalized observation/batch models, capture timestamps from 06-observation, resolved chart time anchors, and approved timeframe contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, changing source timestamps, treating missing timestamps as fresh, market interpretation, and trading APIs.
DEPENDENCY_DIRECTION: Consumes observation and capture timestamps to classify market-data freshness; 06-observation owns frame freshness and 10-market-structure owns its stricter structural evidence acceptance policy.
UPSTREAM_DEPENDENCIES: Observation batch/candle models; 06-observation capture timestamp/freshness contracts; time-axis resolution; timeframe identity.
DOWNSTREAM_CONSUMERS: All market-structure rules, 11-intelligence analysis, application readiness, and validation.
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
DATA_OWNERSHIP: 09-market-data owns freshness semantics for normalized market observations. 06-observation owns frame capture freshness; 10-market-structure owns structure-specific freshness acceptance.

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

# Market Observation Freshness Contract

## 1. Responsibility

This contract determines whether a normalized market observation batch is recent enough for a declared downstream use. It owns market-observation freshness verdicts, not frame integrity, completeness, or analytical confidence.

## 2. Required inputs

Inputs are:
- immutable market-observation batch reference;
- source capture timestamp and its trust/provenance status;
- 06-observation frame-freshness verdict;
- elapsed capture age measured through the 04-platform monotonic clock contract within the same runtime/clock domain;
- purpose-specific freshness profile and policy version.

Candle open time is market/chart time and MUST NOT be substituted for capture age. A persisted monotonic reading MUST NOT be compared across process restarts or clock domains.

## 3. Freshness outcomes

Return exactly one:
- FRESH: capture age is trusted and within the approved threshold for the declared purpose.
- STALE: capture age is trusted and exceeds the approved threshold.
- UNKNOWN: capture timestamp, clock relation, frame-freshness verdict, purpose profile, or age cannot be established.

Thresholds are purpose-specific policy data and require approval/versioning. This contract does not invent a universal numeric threshold.

## 4. Invariants

- UNKNOWN is never treated as FRESH.
- A fresh frame does not automatically prove complete or certain market values.
- A stale frame cannot satisfy a consumer requiring fresh market observation.
- Market-data freshness is separate from the age of the last candle's open time.
- Historical freshness verdicts are immutable; re-evaluation creates a new verdict.

## 5. Inputs and outputs

Input is a batch reference, trusted capture-age evidence, frame-freshness result, and approved purpose profile.

Output is an immutable freshness verdict with measured age when valid, policy version, evaluation context, and reason codes.

## 6. Failure behavior

Missing capture timestamp, cross-domain monotonic comparison, unknown policy, or frame-freshness UNKNOWN yields UNKNOWN. A stale result must not be overridden by newer wall-clock metadata without a new capture.

## 7. Dependency direction

market observation batch + 06 frame freshness + 04 monotonic elapsed age + purpose profile → market freshness verdict → 10-market-structure / 11-intelligence / application quality gates

The batch does not depend on its freshness verdict.

## 8. Required verification

Test fresh/stale thresholds, unknown capture time, clock-domain mismatch, process restart, frame freshness UNKNOWN, and distinction between candle time and capture age.

