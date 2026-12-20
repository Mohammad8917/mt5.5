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
PUBLIC_INTERFACES: VisibleCandleExtractor.extract(frame_ref, chart_snapshot_ref, viewport_ref, axis_evidence_refs, source_admissibility_ref, deadline) → VisibleCandleExtractionResult.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Integrity-admitted/freshness-qualified 06 frame reference; verified 08 chart snapshot and viewport generation; visible time/price axis evidence; source-admissibility verdict; extraction method/version; bounded deadline.
OUTPUTS: Immutable visible candle candidates with pixel geometry, raw observed readings/coordinates, partial/forming status, per-field extraction status, and frame/region/provenance references.
PRECONDITIONS: Frame integrity and required freshness checks passed; chart snapshot and viewport generation are verified; all candidate pixels lie within captured visible bounds; source is admissible.
POSTCONDITIONS: Every emitted candidate is traceable to exact frame region and viewport generation; clipped/ambiguous values remain partial/unknown; no normalized price is claimed without axis calibration.
ERROR_CONTRACT: FRAME_NOT_ADMITTED; FRAME_STALE; CHART_CONTEXT_MISMATCH; VIEWPORT_UNKNOWN; AXIS_UNRESOLVED; SOURCE_INADMISSIBLE; EXTRACTION_FAILED; DEADLINE_EXPIRED.
FAILURE_BEHAVIOR: Return explicit failure/partial result with provenance; never query hidden history, external feeds, or synthesize missing OHLC.
VALIDATION_RULES: Enforce visible pixel bounds, source frame identity, viewport generation, extraction version, field-level status, and no inferred closure/time/price.
DATA_OWNERSHIP: 09-market-data owns visible OHLC/time extraction semantics and extracted values. 06-observation owns source frames/OCR evidence; 08-chart owns chart geometry.

INVARIANTS: Only captured visible pixels contribute; partial candles stay partial; current candle closure is unknown absent positive evidence; volume is out of scope.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Extraction tasks may run concurrently only when frame and viewport references are immutable; result ordering is deterministic.
THREAD_SAFETY: Native/image resources are not shared mutably between concurrent extraction tasks.
RESOURCE_MANAGEMENT: Frame/image buffers are borrowed by reference and released according to 06-observation ownership; extraction does not persist screenshots.
SECURITY_REQUIREMENTS: Reject unverified frame/viewport references and prohibit external market-data access.
PRIVACY_REQUIREMENTS: Crop/region references must not expose unrelated desktop content beyond the approved capture scope.
LOGGING_POLICY: Do not log screenshot pixels or OCR payloads; log extraction identity and failure codes.
OBSERVABILITY: Expose candidate count, partial/unknown count, extraction duration, and failure reason.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Synthetic chart-image tests plus integration tests using captured evidence and viewport boundaries.
UNIT_TESTS: Candidate geometry, clipping, field status, visible-boundary enforcement.
INTEGRATION_TESTS: 06 frame admission and 08 chart viewport/axis resolution integration.
CONTRACT_TESTS: Observed-candle model accepts extractor candidates only with precision/time/provenance references.
REGRESSION_TESTS: No external market data, no off-screen reconstruction, no hidden history access.
NEGATIVE_TESTS: Unadmitted frame, stale frame, mismatched viewport, unresolved axis, off-screen pixels.
EDGE_CASE_TESTS: Viewport-edge candle, overlay occlusion, cursor overlap, forming candle, incomplete axis labels.
ACCEPTANCE_CRITERIA: Every candidate has exact source/region provenance and explicit field status; no unsupported numeric fact is emitted.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Extraction candidate shape and status vocabulary are versioned.
BACKWARD_COMPATIBILITY: Changes to candidate semantics require explicit version and consumer migration.
BREAKING_CHANGE_POLICY: Breaking candidate changes require ADR and model/extractor contract tests.
DEPRECATION_POLICY: Deprecated extraction fields require replacement mapping and removal version.
MIGRATION_REQUIREMENTS: Historical extraction evidence remains immutable; re-extraction creates a new observation linked to original source.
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

