<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0195
FILE_NAME: visible_price_axis_observation.md
FILE_PATH: architecture/domains/09-market-data/extraction/visible_price_axis_observation.md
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
PRIMARY_RESPONSIBILITY: Defines extraction of numeric price labels and scale cues visibly rendered on the chart price axis.
SCOPE: Price-axis label acquisition, association with observed pixel regions, label ordering, raw numeric/text values, and extraction evidence.
OUT_OF_SCOPE: Visible price-range modelling, price precision resolution, inferred market levels, and price-axis rendering.
OWNER: 09-market-data
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 08-chart price-axis/viewport geometry, 06-observation visual/OCR evidence, visible-source policy, and evidence provenance contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, broker symbol APIs, market-level inference, terminal mutation, and market analysis.
DEPENDENCY_DIRECTION: Extractor emits raw observed price-axis labels; precision resolution and observed-price models consume these results without changing the source text/evidence.
UPSTREAM_DEPENDENCIES: 06-observation captured frame/OCR; 08-chart price-axis and viewport geometry; visible viewport-only policy.
DOWNSTREAM_CONSUMERS: Price precision resolution, observed price-level model, completeness/uncertainty checks, and 10-market-structure.
PUBLIC_INTERFACES: VisiblePriceAxisExtractor.extract(frame_ref, chart_snapshot_ref, viewport_ref, axis_geometry_ref, source_admissibility_ref, deadline) → VisiblePriceAxisExtractionResult.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: 06 admitted captured frame; 08 chart snapshot/viewport and price-axis geometry; source-admissibility verdict; extraction method/version; bounded deadline.
OUTPUTS: Immutable raw price-axis label observations with exact recognized text, pixel position, axis/scale references, per-label recognition status, and provenance.
PRECONDITIONS: Frame integrity/freshness admission passed; chart/viewport generation verified; axis region is within captured bounds; source is admissible.
POSTCONDITIONS: Raw label text is preserved exactly; no normalized price or precision is claimed; every label links to exact frame region.
ERROR_CONTRACT: FRAME_NOT_ADMITTED; VIEWPORT_MISMATCH; AXIS_GEOMETRY_UNKNOWN; SOURCE_INADMISSIBLE; OCR_AMBIGUOUS; DEADLINE_EXPIRED; EXTRACTION_FAILED.
FAILURE_BEHAVIOR: Emit explicit partial/unknown result or failure; never guess digits or combine labels across chart generations.
VALIDATION_RULES: Check visible bounds, frame/viewport identity, axis/scale identity, exact raw text retention, region provenance, and extraction version.
DATA_OWNERSHIP: 09-market-data owns extraction of visible axis labels and their raw evidence. 08-chart owns axis geometry; precision resolution owns normalized numeric precision.

INVARIANTS: Only visible axis labels are emitted; raw text remains immutable; normalization belongs to precision resolver.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Concurrent extraction only against immutable frame and geometry references.
THREAD_SAFETY: Image/OCR resources are not shared mutably across extraction workers.
RESOURCE_MANAGEMENT: Frame buffers remain owned by 06-observation; extractor retains references only.
SECURITY_REQUIREMENTS: No external data/API source; reject unverified frame and viewport.
PRIVACY_REQUIREMENTS: Capture only approved axis region; do not retain unrelated desktop pixels.
LOGGING_POLICY: No raw screenshots/OCR text in routine logs; log opaque reference and reason code.
OBSERVABILITY: Expose label count, ambiguous count, extraction duration, and failure reason.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Synthetic axis-image tests and integration tests against chart viewport evidence.
UNIT_TESTS: Label region extraction, raw text preservation, geometry mapping.
INTEGRATION_TESTS: 06 frame admission and 08 chart axis geometry.
CONTRACT_TESTS: Price precision resolver consumes raw labels and references only.
REGRESSION_TESTS: No normalization in extractor; no OCR autocorrection of ambiguous digits.
NEGATIVE_TESTS: Off-screen label, stale frame, wrong chart generation, inadmissible source.
EDGE_CASE_TESTS: Overlapping labels, fractional labels, scale mode changes, clipped axis.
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

# Visible Price-Axis Observation Contract

## 1. Responsibility

This contract defines extraction of raw price-axis labels and their visible geometric locations. It does not normalize labels into prices or resolve symbol precision.

## 2. Required inputs

Inputs are a captured frame admitted by 06-observation, verified chart geometry/viewport from 08-chart, the visible price-axis coordinate range, source-admissibility verdict, and extraction method/version.

## 3. Observation record

Each raw axis-label observation MUST preserve:
- label observation identity;
- exact raw recognized text, without silent correction;
- pixel/coordinate location and declared coordinate space;
- axis identity/side and scale-mode reference;
- frame, region, chart snapshot, viewport generation, and provenance references;
- OCR/visual recognition status and ambiguity information;
- extraction method/version.

The raw text is immutable source evidence. Normalized decimal price is a separate 09-market-data output.

## 4. Rules and failure behavior

- Only labels visibly present in the captured viewport may be emitted.
- OCR ambiguity, clipped text, overlapping labels, locale ambiguity, or unrecognized glyphs MUST be preserved as ambiguity/UNKNOWN; no guessed digit replacement.
- Axis labels from different scale modes or chart generations MUST NOT be combined.
- Label ordering is based on observed axis position; numeric ordering is established only after successful parsing.
- A label without a traceable frame/region/provenance reference is inadmissible.

## 5. Inputs and outputs

Input is visible chart evidence plus chart geometry/axis context.

Output is an immutable ordered collection of raw price-axis label observations with evidence and field-level status.

## 6. Dependency direction

06-observation OCR/evidence + 08-chart price-axis geometry → raw visible price labels → price precision resolution / observed price model

This extractor does not depend on normalized price values or market-structure levels.

## 7. Required verification

Test raw-text preservation, OCR ambiguity, overlapping/clipped labels, coordinate-space consistency, viewport boundaries, stale geometry, and provenance mismatch.

