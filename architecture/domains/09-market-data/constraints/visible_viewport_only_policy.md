<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0193
FILE_NAME: visible_viewport_only_policy.md
FILE_PATH: architecture/domains/09-market-data/constraints/visible_viewport_only_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 09-market-data
SUBDOMAIN: constraints
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the mandatory source boundary that market-data observations must be derived exclusively from information visibly available within the observed chart viewport.
SCOPE: Permitted visible evidence boundary, prohibition on hidden history/market feeds, viewport-bounded extraction, and required provenance for each observation.
OUT_OF_SCOPE: Chart viewport geometry and navigation, capture/OCR implementation, data extraction algorithms, and market interpretation.
OWNER: 09-market-data
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 08-chart viewport/visible-range contracts, 06-observation visual evidence/capture contracts, and approved observation provenance contracts only.
FORBIDDEN_DEPENDENCIES: External market-data feeds, terminal trading APIs, hidden chart history, broker data APIs, and chart state mutation from the market-data layer.
DEPENDENCY_DIRECTION: This policy constrains all 09-market-data extractors and models; viewport/capture domains provide evidence, while downstream consumers may not substitute non-visible data.
UPSTREAM_DEPENDENCIES: 08-chart visible viewport/range contracts; 06-observation capture and visual evidence contracts; 03-contracts evidence provenance.
DOWNSTREAM_CONSUMERS: All 09-market-data extraction/model/quality rules; 10-market-structure and 11-intelligence consumers through approved observations.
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
DATA_OWNERSHIP: 09-market-data owns the visible-source restriction and observation admissibility policy. 06-observation owns captured frames; 08-chart owns viewport geometry; no hidden/external source is permitted.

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

# Visible Viewport-Only Market Data Policy

## 1. Responsibility

This policy defines the admissible source boundary for every market observation produced by 09-market-data. Every asserted market value must be supported by information visibly rendered within the captured chart viewport.

## 2. Admissible source

A market observation may be admitted only when it is traceable to:
- one exact captured frame/evidence reference owned by 06-observation;
- one verified chart snapshot and viewport generation owned by 08-chart;
- one visible pixel/region or explicitly visible chart label;
- one identified extraction method/version;
- one observation-provenance record.

A chart viewport may contain only a partial candle or a subset of the time range. The policy does not permit the extractor to fill the missing portion from another source.

## 3. Prohibited sources and operations

The following MUST NOT contribute market values to a 09-market-data observation:
- external market-data feeds, web services, broker APIs, or vendor price endpoints;
- MT5 terminal trading/data APIs or hidden terminal history not visibly rendered;
- historical candles outside the captured viewport;
- values inferred from a symbol name, typical tick size, expected session, or remembered prior chart state;
- interpolation, extrapolation, smoothing, or reconstruction of missing OHLC values presented as observed facts.

The application may use the broker connection to operate MT5, but this policy does not permit an independent data channel to supply market values.

## 4. Admissibility outcomes

Every candidate observation receives exactly one source-admissibility outcome:
- ADMISSIBLE: visible source, chart/viewport generation, region, and extraction provenance are all positively established.
- INADMISSIBLE: the value is known to originate from a prohibited or out-of-viewport source.
- UNKNOWN: source, viewport, generation, or provenance cannot be established.

Only ADMISSIBLE observations may enter a verified market-observation batch. UNKNOWN is never treated as ADMISSIBLE.

## 5. Inputs and outputs

Inputs are chart snapshot/viewport references, captured-frame/evidence references, extraction provenance, and a candidate visible observation.

Output is an immutable admissibility verdict with source references, policy version, and reason codes.

## 6. Failure behavior

Missing evidence, stale viewport generation, uncorrelated frame, off-screen source region, or absent extraction provenance produces UNKNOWN or INADMISSIBLE as appropriate. The evaluator MUST NOT synthesize source references.

## 7. Dependency direction

08-chart verified viewport + 06-observation captured evidence → 09-market-data source admissibility → extraction/model/batch → 10-market-structure

This policy does not own viewport geometry, frame storage, or market interpretation.

## 8. Required verification

Test visible and off-screen values, stale viewport generations, missing provenance, prohibited external-source injection, partial candles, and explicit UNKNOWN outcomes.

