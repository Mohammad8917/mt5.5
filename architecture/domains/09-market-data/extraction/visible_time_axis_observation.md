<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0196
FILE_NAME: visible_time_axis_observation.md
FILE_PATH: architecture/domains/09-market-data/extraction/visible_time_axis_observation.md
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
PRIMARY_RESPONSIBILITY: Defines extraction of time/date labels visibly rendered on the chart time axis.
SCOPE: Time-axis label acquisition, pixel-region association, chronological ordering, raw displayed text, and extraction evidence.
OUT_OF_SCOPE: Time-axis interval resolution, timezone/locale policy, market-session interpretation, and chart rendering.
OWNER: 09-market-data
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 08-chart time-axis/viewport geometry, 06-observation visual/OCR evidence, visible-source policy, and evidence provenance contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, system clock substitution, platform locale mutation, market-session inference, and chart state mutation.
DEPENDENCY_DIRECTION: Extractor emits raw visible time-axis labels; time-axis resolution interprets them using approved chart/time context without changing original evidence.
UPSTREAM_DEPENDENCIES: 06-observation captured frame/OCR; 08-chart time-axis and viewport geometry; visible viewport-only policy.
DOWNSTREAM_CONSUMERS: Time-axis resolution, observed candle/batch models, freshness/completeness validation, and 10-market-structure.
PUBLIC_INTERFACES: VisibleTimeAxisExtractor.extract(frame_ref, chart_snapshot_ref, viewport_ref, axis_geometry_ref, source_admissibility_ref, deadline) → VisibleTimeAxisExtractionResult.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: 06 admitted captured frame; 08 chart snapshot/viewport and time-axis geometry; source-admissibility verdict; extraction method/version; bounded deadline.
OUTPUTS: Immutable raw time-axis label observations with exact displayed text, pixel position/order, axis reference, per-label recognition status, and provenance.
PRECONDITIONS: Frame integrity/freshness admission passed; chart/viewport generation verified; time-axis region is within captured bounds; source is admissible.
POSTCONDITIONS: Raw displayed text remains unchanged; no timezone or timestamp is inferred; every label links to exact frame region and viewport.
ERROR_CONTRACT: FRAME_NOT_ADMITTED; VIEWPORT_MISMATCH; AXIS_GEOMETRY_UNKNOWN; SOURCE_INADMISSIBLE; OCR_AMBIGUOUS; DEADLINE_EXPIRED; EXTRACTION_FAILED.
FAILURE_BEHAVIOR: Emit explicit partial/unknown result or failure; never substitute machine/server time or complete unreadable labels.
VALIDATION_RULES: Check visible bounds, frame/viewport identity, axis identity, raw text retention, region provenance, and extraction version.
DATA_OWNERSHIP: 09-market-data owns raw visible time-axis extraction and label evidence. 08-chart owns axis geometry; time resolution owns interpretation/normalization.

INVARIANTS: Only visible labels are emitted; locale digits/separators are preserved; timezone interpretation belongs to resolver.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Concurrent extraction only against immutable frame and geometry references.
THREAD_SAFETY: Image/OCR resources are not shared mutably across extraction workers.
RESOURCE_MANAGEMENT: Frame buffers remain owned by 06-observation; extractor retains references only.
SECURITY_REQUIREMENTS: No external feed or hidden history; reject unverified frame and viewport.
PRIVACY_REQUIREMENTS: Capture only approved axis region; do not retain unrelated desktop pixels.
LOGGING_POLICY: No raw screenshot/OCR text in routine logs; log opaque reference and reason code.
OBSERVABILITY: Expose label count, ambiguous count, extraction duration, and failure reason.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Synthetic axis-image tests and integration tests against chart viewport evidence.
UNIT_TESTS: Label extraction, raw text preservation, coordinate mapping.
INTEGRATION_TESTS: 06 frame admission and 08 chart time-axis geometry.
CONTRACT_TESTS: Time-axis resolver consumes raw labels and evidence references only.
REGRESSION_TESTS: No timestamp normalization in extractor; no system-clock substitution.
NEGATIVE_TESTS: Off-screen label, stale frame, wrong chart generation, inadmissible source.
EDGE_CASE_TESTS: DST-related display labels, locale digits, date rollover, overlapping/clipped labels.
ACCEPTANCE_CRITERIA: Every emitted label has exact frame/region/viewport provenance and preserves ambiguity.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Raw label record and extraction outcomes are versioned.
BACKWARD_COMPATIBILITY: Changes to raw label schema require explicit version compatibility.
BREAKING_CHANGE_POLICY: Breaking extraction semantics require ADR and consumer tests.
DEPRECATION_POLICY: Deprecated raw-label fields require replacement mapping.
MIGRATION_REQUIREMENTS: Raw source evidence is immutable; re-extraction creates a new record linked to original frame.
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

# Visible Time-Axis Observation Contract

## 1. Responsibility

This contract defines extraction of raw time/date labels visibly rendered on the chart time axis. It does not assign a timezone or normalize labels into timestamps.

## 2. Required inputs

Inputs are a captured frame admitted by 06-observation, verified chart geometry/viewport from 08-chart, the visible time-axis coordinate range, source-admissibility verdict, and extraction method/version.

## 3. Observation record

Each raw time-axis label observation MUST preserve:
- label observation identity;
- exact raw displayed text, including visible date/time separators and digits;
- pixel/coordinate location and declared coordinate space;
- time-axis identity and visible ordering;
- frame, region, chart snapshot, viewport generation, and provenance references;
- OCR/visual recognition status and ambiguity information;
- extraction method/version.

Raw displayed text MUST remain unchanged. Parsed timestamp, timezone, and timeframe alignment belong to the separate time-axis resolution contract.

## 4. Rules and failure behavior

- Only labels visibly present in the captured viewport may be emitted.
- Locale-specific digits/separators are preserved exactly for later resolution.
- Clipped, overlapping, ambiguous, or partially occluded labels are not silently completed.
- The extractor MUST NOT substitute system time, broker time, or external data for an unreadable label.
- Labels from different chart snapshots or viewport generations MUST NOT be combined.

## 5. Inputs and outputs

Input is visible chart evidence and chart time-axis geometry.

Output is an immutable ordered collection of raw time-axis label observations with source evidence and field-level status.

## 6. Dependency direction

06-observation OCR/evidence + 08-chart time-axis geometry → raw visible time labels → time-axis resolution / observed candle model

This extractor does not depend on normalized timestamps, market sessions, or system clock policy.

## 7. Required verification

Test locale-preserving raw text, ambiguous date formats, clipped labels, coordinate-space consistency, viewport boundaries, stale geometry, and prohibition on system-time substitution.

