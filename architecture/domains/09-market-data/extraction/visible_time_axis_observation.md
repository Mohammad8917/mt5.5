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
DATA_OWNERSHIP: 09-market-data owns raw visible time-axis extraction and label evidence. 08-chart owns axis geometry; time resolution owns interpretation/normalization.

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

