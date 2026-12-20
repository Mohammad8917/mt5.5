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

ALLOWED_DEPENDENCIES: Normalized observation/batch models, 06-observation capture/frame-freshness contracts, 04-platform monotonic clock/deadline contract, approved timeframe identity, and purpose-specific freshness profile only.
FORBIDDEN_DEPENDENCIES: External market data feeds, changing source timestamps, treating missing timestamps as fresh, market interpretation, and trading APIs.
DEPENDENCY_DIRECTION: Consumes observation and capture timestamps to classify market-data freshness; 06-observation owns frame freshness and 10-market-structure owns its stricter structural evidence acceptance policy.
UPSTREAM_DEPENDENCIES: Observation batch/candle models; 06-observation capture timestamp/frame-freshness; 04-platform monotonic elapsed-time primitive; approved timeframe and freshness profile.
DOWNSTREAM_CONSUMERS: All market-structure rules, 11-intelligence analysis, application readiness, and validation.
PUBLIC_INTERFACES: MarketObservationFreshness.evaluate(batch_ref, capture_time_ref, frame_freshness_ref, monotonic_age_ref, purpose_profile_ref, policy_version) → FreshnessVerdict.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Immutable batch reference; trusted capture timestamp/provenance; 06 frame-freshness verdict; same-runtime monotonic elapsed-age result; approved purpose-specific freshness profile and policy version.
OUTPUTS: Immutable FRESH, STALE, or UNKNOWN verdict with measured age when valid, purpose/profile reference, policy version, and reason codes.
PRECONDITIONS: Capture timestamp is traceable; frame-freshness result refers to the same capture; monotonic age was measured in one valid clock domain; purpose threshold is approved/versioned.
POSTCONDITIONS: Verdict is immutable and bound to the exact batch/capture/purpose; re-evaluation creates a new verdict; candle open time is never used as capture age.
ERROR_CONTRACT: CAPTURE_TIME_UNTRUSTED; FRAME_FRESHNESS_UNKNOWN; CLOCK_DOMAIN_INVALID; MONOTONIC_AGE_UNAVAILABLE; PURPOSE_PROFILE_UNKNOWN; POLICY_VERSION_UNSUPPORTED.
FAILURE_BEHAVIOR: Return UNKNOWN on missing/untrusted time, cross-domain age, or missing policy; never substitute wall-clock or market candle time.
VALIDATION_RULES: Validate capture/frame identity, clock-domain provenance, non-negative age, purpose profile, policy version, and threshold approval.
DATA_OWNERSHIP: 09-market-data owns freshness semantics for normalized market observations. 06-observation owns frame capture freshness; 10-market-structure owns structure-specific freshness acceptance.

INVARIANTS: UNKNOWN is never FRESH; freshness is distinct from completeness/uncertainty; persisted monotonic readings are not compared across runtime restarts.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Evaluation is deterministic from immutable inputs and versioned purpose policy.
THREAD_SAFETY: Read-only evaluator is safe for concurrent calls.
RESOURCE_MANAGEMENT: No frame buffers are retained; only immutable references and verdict metadata are used.
SECURITY_REQUIREMENTS: No external market data or unauthenticated timestamp source may establish freshness.
PRIVACY_REQUIREMENTS: Verdicts contain no account secrets or unnecessary terminal/window metadata.
LOGGING_POLICY: Log batch identity, age classification, profile version, and reason code; no raw screenshot or sensitive values.
OBSERVABILITY: Expose FRESH/STALE/UNKNOWN counts and age distribution only where age is valid.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Deterministic clock tests and cross-contract tests for capture identity, purpose profile, and UNKNOWN handling.
UNIT_TESTS: Threshold boundaries, unknown inputs, invalid age, purpose-profile validation.
INTEGRATION_TESTS: 06 frame freshness and 04 monotonic clock integration.
CONTRACT_TESTS: 10-market-structure and 11-intelligence consume verdicts without mutating batches.
REGRESSION_TESTS: No wall-clock substitution; no candle-open-time age; no persisted monotonic comparison across restarts.
NEGATIVE_TESTS: Missing timestamp, cross-clock-domain age, unapproved threshold, frame mismatch.
EDGE_CASE_TESTS: Exact threshold boundary, zero age, runtime restart, delayed processing.
ACCEPTANCE_CRITERIA: Only trusted same-runtime capture age evaluated against approved purpose policy can produce FRESH or STALE; all uncertainty produces UNKNOWN.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Freshness status vocabulary and purpose-profile binding are versioned.
BACKWARD_COMPATIBILITY: Threshold and status semantics changes require policy version and consumer review.
BREAKING_CHANGE_POLICY: Breaking freshness semantics require ADR and downstream contract tests.
DEPRECATION_POLICY: Deprecated purpose profiles require replacement and retirement date.
MIGRATION_REQUIREMENTS: Historical verdicts retain their original policy/profile and clock-domain provenance.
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

