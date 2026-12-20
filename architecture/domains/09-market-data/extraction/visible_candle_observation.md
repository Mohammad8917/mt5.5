<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0194
FILE_NAME: visible_candle_observation.md
FILE_PATH: architecture/domains/09-market-data/extraction/visible_candle_observation.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 09-market-data
SUBDOMAIN: extraction
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines extraction of OHLC and time values for candlesticks visibly rendered within the chart viewport.
SCOPE: Visible candle identification, OHLC/time extraction, candle ordering, partial/current-candle treatment, and source evidence linkage.
OUT_OF_SCOPE: Normalized candle model schema, candlestick pattern recognition, hidden historical data access, and market-structure analysis.
OWNER: 09-market-data
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 08-chart viewport/geometry and time/price axis contracts, 06-observation screenshot/OCR evidence, visible-source policy, and extraction provenance contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, terminal trading APIs, market-analysis algorithms, chart state mutation, and treating unobserved values as facts.
DEPENDENCY_DIRECTION: Extractor consumes visual/chart evidence and emits raw observed candle facts; normalized model and quality policies validate/represent those facts separately.
UPSTREAM_DEPENDENCIES: 06-observation captured frame/OCR contracts; 08-chart viewport/axis/geometry; visible viewport-only policy; evidence provenance.
DOWNSTREAM_CONSUMERS: Observed candle model, market observation batch, freshness/completeness/uncertainty validation, and 10-market-structure.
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
DATA_OWNERSHIP: 09-market-data owns visible OHLC/time extraction semantics and extracted values. 06-observation owns source frames/OCR evidence; 08-chart owns chart geometry.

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

# Visible Candle Observation Contract

## 1. Responsibility

This contract defines extraction of candle facts from chart pixels visibly present in one approved viewport. It owns visual extraction semantics, not the normalized candle schema or market-structure interpretation.

## 2. Required inputs

The extractor requires:
- a captured frame that passed 06-observation integrity admission and applicable freshness policy;
- a verified 08-chart chart snapshot, geometry, viewport generation, and visible coordinate bounds;
- visible price-axis and time-axis evidence or resolvable axis mappings;
- source-admissibility approval;
- an identified extraction method/version.

No input may be obtained from hidden history or an external market-data source.

## 3. Candle candidate output

For each visible candle candidate, the extractor records:
- candidate identity and observed horizontal/vertical pixel geometry;
- raw observed OHLC readings or their source pixel coordinates;
- time-axis anchor/label reference when visible;
- candle visibility state: FULL, LEFT_PARTIAL, RIGHT_PARTIAL, BOTH_EDGES_PARTIAL, or UNKNOWN;
- forming/closed state only when visible evidence establishes it; otherwise UNKNOWN;
- source frame, region, chart snapshot, viewport generation, and extraction provenance references;
- per-field extraction status and ambiguity reason.

Volume is not part of this candle contract. If a separate visible volume observation is later specified, it must retain its own evidence and semantics.

## 4. Observation rules

- A candle is included only if its body or wick is visibly present in the captured viewport.
- A candle clipped by a viewport edge MUST be marked partial; missing OHLC components are not reconstructed.
- The current/forming candle MUST NOT be treated as closed without explicit evidence.
- A candle whose wick/body cannot be distinguished from overlays or cursor artifacts is UNKNOWN or rejected.
- Extracted pixels are not numeric prices until calibrated against visible price-axis evidence.
- Candle ordering is derived from the chart's visible time direction and resolved time anchors, not from assumptions about screen orientation.
- Repeated captures of the same candle remain separate observations until deduplication/lineage policy explicitly correlates them.

## 5. Inputs and outputs

Inputs are captured visual evidence, chart geometry/viewport, visible axis observations, and source-admissibility verdict.

Output is an immutable set of raw visible candle candidates with geometry, field-level status, and provenance references. Normalized OHLC values are produced only by the observed-candle model after price/time resolution succeeds.

## 6. Failure behavior

If chart identity, viewport generation, source frame, axis mapping, or extraction provenance is missing, the extractor returns no verified candidates and an explicit failure/UNKNOWN outcome. It MUST NOT emit success-shaped empty data.

## 7. Dependency direction

06-observation frame + 08-chart geometry/viewport + visible axes + source policy → visible candle candidates → observed candle model

The extractor does not depend on normalized candle models, market-structure rules, or persistence backends.

## 8. Required verification

Test partial viewport edges, forming candle ambiguity, overlay/cursor interference, missing axis mapping, stale frame, source-provenance mismatch, and strict exclusion of hidden/external data.

