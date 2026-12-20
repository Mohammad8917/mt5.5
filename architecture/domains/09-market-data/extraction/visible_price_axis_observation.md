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
DATA_OWNERSHIP: 09-market-data owns extraction of visible axis labels and their raw evidence. 08-chart owns axis geometry; precision resolution owns normalized numeric precision.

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

