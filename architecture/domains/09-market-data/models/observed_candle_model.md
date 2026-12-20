<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0198
FILE_NAME: observed_candle_model.md
FILE_PATH: architecture/domains/09-market-data/models/observed_candle_model.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 09-market-data
SUBDOMAIN: models
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the normalized data model for one candle observed from visible chart evidence.
SCOPE: Observed OHLC values, resolved time anchor, source viewport/region, precision reference, evidence linkage, and observation-level uncertainty.
OUT_OF_SCOPE: Candlestick pattern recognition, candle aggregation from hidden data, candle extraction mechanics, and chart rendering.
OWNER: 09-market-data
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Visible candle extraction result, time-axis resolution, price precision resolution, chart identity/viewport, and evidence-reference contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, market interpretation, trading APIs, chart state mutation, and persistence backend details.
DEPENDENCY_DIRECTION: Model represents extracted candle facts without interpretation; batch/quality models consume it and market-structure rules interpret it.
UPSTREAM_DEPENDENCIES: Visible candle observation; time-axis resolution; price precision resolution; chart identity/viewport and evidence references.
DOWNSTREAM_CONSUMERS: Market observation batch, completeness/freshness/uncertainty policies, 10-market-structure and 11-intelligence consumers.
PUBLIC_INTERFACES: ObservedCandle.validate(candidate, precision_ref, time_ref, provenance_ref) → CandleValidationResult; ObservedCandle.create(validated_candidate) → ObservedCandleRecord.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Visible candle candidate; OHLC decimal strings with per-field observation status; chart/symbol/timeframe/viewport references; price-precision reference; time-axis resolution reference; frame/region/provenance references; forming/closed status.
OUTPUTS: Immutable normalized observed-candle record with canonical decimal strings, resolved or explicitly unknown time anchor, per-field status, source evidence, and schema version.
PRECONDITIONS: Candidate originates from an admissible visible viewport; precision/time references correspond to same chart snapshot and viewport generation; source provenance is present.
POSTCONDITIONS: No missing or ambiguous field is fabricated; fully resolved status is assigned only when every required field and invariant is verified.
ERROR_CONTRACT: INVALID_OHLC_ORDER; MIXED_PRECISION_CONTEXT; TIME_UNRESOLVED; VIEWPORT_GENERATION_MISMATCH; PROVENANCE_MISSING; INVALID_DECIMAL; FIELD_UNOBSERVED.
FAILURE_BEHAVIOR: Preserve raw candidate and explicit invalid/unknown status; do not round, interpolate, or repair values into a valid candle.
VALIDATION_RULES: Canonical locale-independent decimal syntax; high≥open/close; low≤open/close; high≥low; consistent precision/time/chart context; partial/forming states preserved.
DATA_OWNERSHIP: 09-market-data owns normalized observed-candle schema and field semantics. Extraction owns raw acquisition; source frame evidence belongs to 06-observation.

INVARIANTS: OHLC decimal values never use binary float; all fields share one precision context; only visible evidence supports asserted values.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Creation is deterministic from immutable candidate and resolution references.
THREAD_SAFETY: Records are immutable and safe for concurrent reads.
RESOURCE_MANAGEMENT: Record stores evidence references, not image buffers; 06-observation owns frame resources.
SECURITY_REQUIREMENTS: No external feed or hidden history values; provenance and viewport references remain attached.
PRIVACY_REQUIREMENTS: No account credentials or unrelated window metadata in candle records.
LOGGING_POLICY: Do not log full candle payloads by default; use record identity and validation reason codes.
OBSERVABILITY: Expose per-field resolution state and invalidity reason without converting UNKNOWN to valid.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Property-based OHLC invariant tests and cross-contract provenance/precision/time validation.
UNIT_TESTS: Decimal parsing, OHLC inequalities, forming/partial state, per-field status.
INTEGRATION_TESTS: Price/time resolution alignment with chart snapshot and viewport.
CONTRACT_TESTS: Batch and market-structure consumers receive immutable normalized record semantics.
REGRESSION_TESTS: No binary-float conversion, implicit rounding, hidden data substitution, or time fabrication.
NEGATIVE_TESTS: Malformed decimal, inconsistent OHLC, mixed precision, missing evidence, stale viewport, unresolved time.
EDGE_CASE_TESTS: Zero-valued price where valid, very large decimal, equal OHLC, clipped candle, forming candle.
ACCEPTANCE_CRITERIA: Fully resolved records satisfy every invariant and retain exact evidence provenance; otherwise status remains partial/unknown/rejected.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Field meanings and decimal/time representations are schema-versioned.
BACKWARD_COMPATIBILITY: Any change to OHLC encoding or status semantics requires a schema migration decision.
BREAKING_CHANGE_POLICY: Breaking field changes require ADR, lineage-preserving migration, and downstream contract tests.
DEPRECATION_POLICY: Deprecated fields require explicit replacement and removal version.
MIGRATION_REQUIREMENTS: Never rewrite historical raw observations; migrated records retain source evidence and original record lineage.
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

# Observed Candle Model Contract

## 1. Responsibility

This model defines one normalized candle record whose values were derived exclusively from visible chart evidence. It does not own extraction, market-pattern interpretation, or storage.

## 2. Required fields

Each record MUST contain:
- candle observation identity and schema version;
- chart snapshot, chart identity, symbol, timeframe, and viewport-generation references;
- candle visibility state and forming/closed/unknown state;
- OHLC values as canonical decimal strings, never binary floating-point values;
- resolved candle time anchor and resolution status;
- price-precision reference and time-resolution reference;
- source frame/region and observation-provenance references;
- field-level observation status and uncertainty reference where applicable.

A decimal string MUST use a locale-independent canonical representation, with no grouping separators and no implicit rounding. The raw OCR/pixel evidence remains separately preserved.

## 3. Value and time invariants

For a fully resolved candle:
- high is greater than or equal to open and close;
- low is less than or equal to open and close;
- high is greater than or equal to low;
- all four prices use the same resolved symbol/axis precision context;
- the time anchor is an unambiguous chart-time instant with explicit timezone-resolution provenance.

A candle with any missing or ambiguous OHLC component MUST NOT be marked fully resolved. A partial viewport candle remains partial even if its visible fields are readable. The current candle remains FORMING or UNKNOWN unless closure is positively established.

## 4. Inputs and outputs

Inputs are one visible candle candidate, approved price-precision resolution, approved time-axis resolution, and source provenance.

Output is one immutable normalized observed-candle record with per-field status.

## 5. Failure behavior

Invalid OHLC ordering, mixed precision, unresolved time, stale viewport generation, or provenance mismatch prevents a fully resolved record. The model MUST preserve the raw candidate and explicit reason rather than repair or round values into apparent validity.

## 6. Dependency direction

visible candle candidate + price/time resolution + provenance → observed candle model → observation batch / independent quality evaluators / market-structure

The model does not depend on batch, quality verdicts, market-structure, or persistence implementation.

## 7. Required verification

Test OHLC inequalities, decimal canonicalization, missing/ambiguous fields, forming/partial candles, mixed precision, unresolved timezone, provenance mismatch, and immutable source evidence.

