<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0199
FILE_NAME: observed_price_level_model.md
FILE_PATH: architecture/domains/09-market-data/models/observed_price_level_model.md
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
PRIMARY_RESPONSIBILITY: Defines the normalized data model for one numeric price level directly observed from visible chart evidence.
SCOPE: Observed numeric price, raw label reference, axis/viewport location, resolved precision, source evidence, and uncertainty attributes.
OUT_OF_SCOPE: Support/resistance interpretation, inferred price levels, price-axis extraction mechanics, and precision resolution algorithms.
OWNER: 09-market-data
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Visible price-axis extraction, price precision resolution, chart viewport/axis identity, and evidence-reference contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, market interpretation, trading APIs, chart state mutation, and direct persistence backend access.
DEPENDENCY_DIRECTION: Model stores an observed price fact; market-structure derives semantic levels separately and must preserve provenance back to this observation.
UPSTREAM_DEPENDENCIES: Visible price-axis observation; price precision resolution; 08-chart axis/viewport geometry; evidence provenance.
DOWNSTREAM_CONSUMERS: Market observation batch, market-data quality policies, and 10-market-structure level detection.
PUBLIC_INTERFACES: ObservedPriceLevel.validate(raw_axis_observation_ref, precision_ref, chart_context_ref, provenance_ref) → ObservedPriceValidationResult; ObservedPriceLevel.create(validated_candidate) → ObservedPriceRecord.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Immutable raw visible price-axis observation or explicit visible geometric source; resolved price-precision reference; chart/symbol/viewport-generation context; frame/region/provenance references; uncertainty reference.
OUTPUTS: Immutable observed-price record with exact canonical decimal string when resolved, precision reference, raw evidence lineage, coordinate/axis context, field status, and schema version.
PRECONDITIONS: Raw observation is ADMISSIBLE and belongs to the same chart snapshot/viewport; precision resolution is RESOLVED; provenance and uncertainty references are valid.
POSTCONDITIONS: Normalized decimal is reproducible from raw visible evidence and precision result; no rounding or semantic market interpretation is introduced.
ERROR_CONTRACT: RAW_LABEL_MISSING; PRECISION_UNRESOLVED; AXIS_LABEL_CONFLICT; VIEWPORT_GENERATION_MISMATCH; PROVENANCE_INVALID; DECIMAL_NORMALIZATION_FAILED.
FAILURE_BEHAVIOR: Return UNKNOWN/INVALID with reason and preserve raw observation; never infer a numeric price from symbol name or external data.
VALIDATION_RULES: Validate canonical decimal syntax, precision reference, chart/symbol/scale/viewport identity, raw source lineage, and field uncertainty status.
DATA_OWNERSHIP: 09-market-data owns normalized observed-price-level schema and meaning. Axis extraction owns raw labels; precision resolution owns normalization rules; market-structure owns inferred levels.

INVARIANTS: Exact decimal representation; no inferred support/resistance meaning; no values merged across chart generations or scale contexts.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Creation is deterministic from immutable raw observation and precision/context references.
THREAD_SAFETY: Records are immutable and safe for concurrent reads.
RESOURCE_MANAGEMENT: Store references only; frame/image resources remain owned by 06-observation.
SECURITY_REQUIREMENTS: Reject external/broker feed values and unverified source references.
PRIVACY_REQUIREMENTS: No credentials, account identifiers, or unrelated desktop metadata in the record.
LOGGING_POLICY: Do not log raw screenshot or full OCR payload; log record identity and validation reason.
OBSERVABILITY: Expose resolved/unknown/invalid record counts and reason categories.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Exact-decimal property tests and cross-contract provenance/precision validation.
UNIT_TESTS: Decimal normalization, precision binding, axis context, field status.
INTEGRATION_TESTS: Visible axis extraction and precision resolution integration.
CONTRACT_TESTS: Batch and market-structure consumers receive immutable observed-price references.
REGRESSION_TESTS: No float conversion, rounding, external price injection, or semantic inference.
NEGATIVE_TESTS: Unresolved precision, conflicting label, stale viewport, missing provenance, invalid decimal.
EDGE_CASE_TESTS: Trailing zeros, large/small decimals, scale-mode changes, ambiguous OCR.
ACCEPTANCE_CRITERIA: A verified numeric price is emitted only when exact visible evidence and resolved precision establish one reproducible decimal value.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Price representation and resolution-status semantics are schema-versioned.
BACKWARD_COMPATIBILITY: Changes to decimal encoding or precision binding require schema compatibility review.
BREAKING_CHANGE_POLICY: Breaking model semantics require ADR, lineage-preserving migration, and downstream contract tests.
DEPRECATION_POLICY: Deprecated fields require replacement mapping and removal version.
MIGRATION_REQUIREMENTS: Historical raw observations remain immutable; new normalization creates a new record/version linked to the same source evidence.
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

# Observed Price-Level Model Contract

## 1. Responsibility

This model defines one normalized numeric price value directly supported by visible chart evidence. It does not infer support/resistance, liquidity, or any other market meaning.

## 2. Required fields

Each record MUST contain:
- observed-price identity and schema version;
- exact chart snapshot, chart identity, symbol, and viewport-generation references;
- canonical decimal price string;
- price-precision resolution reference;
- raw axis-label observation reference or explicit visible geometric source reference;
- axis side/scale-mode and coordinate reference;
- source frame/region and observation-provenance references;
- field-level status and uncertainty reference where applicable.

## 3. Invariants

- The normalized value must be reproducible from the referenced visible raw evidence and precision resolution.
- Decimal representation is locale-independent, exact, and never silently rounded.
- A value without resolved precision remains UNKNOWN and is not emitted as a verified numeric price.
- The model represents an observed value, not an inferred level or a tradable quote.
- Values from different chart snapshots, symbols, scale modes, or viewport generations MUST NOT be merged.

## 4. Inputs and outputs

Inputs are a raw visible price-axis observation, approved precision resolution, chart/viewport context, and source provenance.

Output is one immutable observed-price record with source references and resolution status.

## 5. Failure behavior

Unresolved precision, conflicting axis labels, stale geometry, ambiguous OCR, or provenance mismatch prevents a verified numeric price. No symbol-name heuristic or external feed may fill the gap.

## 6. Dependency direction

raw visible price-axis observation + precision resolution + chart geometry + provenance → observed price-level model → observation batch / quality evaluators / market-structure

This model does not depend on market-structure semantics or persistence implementation.

## 7. Required verification

Test exact decimal preservation, unresolved precision, conflicting labels, stale geometry, source provenance, and rejection of inferred market levels.

