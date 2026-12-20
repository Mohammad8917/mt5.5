<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0201
FILE_NAME: time_axis_resolution.md
FILE_PATH: architecture/domains/09-market-data/precision/time_axis_resolution.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 09-market-data
SUBDOMAIN: precision
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines interpretation and normalization of visible chart time-axis labels into ordered time anchors and intervals.
SCOPE: Time label parsing, chart timeframe interval, locale/timezone ambiguity, chronology checks, daylight-saving ambiguity, and unresolved timestamp outcomes.
OUT_OF_SCOPE: Raw time-axis OCR extraction, platform-wide locale/timezone policy, market-session interpretation, and application scheduling.
OWNER: 09-market-data
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Visible time-axis labels, chart timeframe/time-axis contracts, approved terminal server/account time context, platform locale/time primitives, and evidence provenance only.
FORBIDDEN_DEPENDENCIES: External market data feeds, substituting the machine clock for chart time, guessing timezone without evidence, mutating system locale, and market-session inference.
DEPENDENCY_DIRECTION: Consumes raw visible labels and approved time context to produce normalized time anchors; platform owns environment context and terminal owns broker/chart time facts.
UPSTREAM_DEPENDENCIES: Visible time-axis observation; 08-chart timeframe/axis contracts; 07-terminal server/account time context; 04-platform locale/time primitives.
DOWNSTREAM_CONSUMERS: Observed candle and market-observation batch models, market-data freshness, and 10-market-structure timeframe analysis.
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
DATA_OWNERSHIP: 09-market-data owns chart-label-to-time-anchor resolution. 06-observation owns raw label evidence; 07-terminal owns server/account time facts; 04-platform owns locale/time primitives.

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

# Time-Axis Resolution Contract

## 1. Responsibility

This contract interprets raw visible chart time-axis labels into normalized time anchors and timeframe intervals. It owns chart-label-to-time resolution, not raw OCR text or market-session classification.

## 2. Required inputs

Inputs are:
- raw visible time-axis label observations with source evidence;
- chart identity, timeframe, time-axis geometry, and viewport generation;
- explicitly observed chart/server timezone context where available;
- approved locale/encoding primitives from 04-platform;
- time-resolution policy version.

The machine's current local time MUST NOT be used to infer the timezone or repair a missing chart timestamp. A server timezone or account/chart time convention may be used only when its source is explicitly established.

## 3. Resolution outcomes

Return exactly one:
- RESOLVED: labels map unambiguously to ordered timezone-aware instants and timeframe boundaries.
- AMBIGUOUS: more than one valid interpretation remains.
- INVALID: the raw label is malformed or chronology is impossible under the declared chart context.
- UNKNOWN: timezone/locale/context is missing or evidence is insufficient.

A resolved output includes canonical UTC instants, the original raw labels, timezone/context reference, timeframe reference, and resolution method/version. Original raw labels remain unchanged.

## 4. Chronology and timeframe rules

- Resolved anchors MUST be ordered consistently with the chart's time direction.
- Duplicate or non-monotonic anchors require an explicit explanation; they MUST NOT be silently sorted into apparent validity.
- Timeframe interval alignment is validated against the declared chart timeframe, not guessed from visual spacing alone.
- Daylight-saving repeated or skipped local times remain AMBIGUOUS unless source context resolves them.
- A current candle's open-time anchor is distinct from its capture timestamp.
- Market-session boundaries and trading calendars are outside this resolver.

## 5. Inputs and outputs

Input is raw visible time-axis evidence, chart timeframe, and approved timezone/locale context.

Output is an immutable time-resolution result with normalized anchors, provenance, status, and reason codes.

## 6. Failure behavior

Missing timezone context, ambiguous locale digits, DST ambiguity, inconsistent chronology, or unsupported format MUST NOT be repaired using system time or external market data. The result remains AMBIGUOUS/UNKNOWN/INVALID.

## 7. Dependency direction

raw visible time labels + chart timeframe/axis + explicit terminal/chart time context + locale primitives → time-axis resolution → observed candle model / completeness evaluator

This resolver does not depend on normalized candle models or freshness verdicts.

## 8. Required verification

Test locale variants, ambiguous date order, DST transitions, timezone absence, non-monotonic labels, timeframe alignment, and separation of candle time from capture time.

