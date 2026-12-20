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
PUBLIC_INTERFACES: VisibleSourceAdmissibility.evaluate(candidate_ref, frame_ref, chart_snapshot_ref, viewport_ref, provenance_ref, policy_version) → SourceAdmissibilityResult.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Candidate visible observation; 06 frame/evidence reference; 08 chart snapshot/viewport generation; exact visible region; extraction provenance; policy version.
OUTPUTS: Immutable ADMISSIBLE, INADMISSIBLE, or UNKNOWN verdict with source references, policy version, and reason codes.
PRECONDITIONS: Frame and viewport references are valid and correlate to one capture; provenance identifies extraction method and source region.
POSTCONDITIONS: Only ADMISSIBLE observations may enter a verified batch; UNKNOWN and INADMISSIBLE remain excluded.
ERROR_CONTRACT: FRAME_REFERENCE_MISSING; VIEWPORT_REFERENCE_MISSING; REGION_OUTSIDE_VIEWPORT; SOURCE_PROHIBITED; PROVENANCE_UNVERIFIED; CONTEXT_MISMATCH.
FAILURE_BEHAVIOR: Missing or uncertain source lineage yields UNKNOWN; known external/hidden/off-screen source yields INADMISSIBLE; neither may be promoted.
VALIDATION_RULES: Check exact frame, chart snapshot, viewport generation, source region containment, extraction lineage, and prohibited-source list.
DATA_OWNERSHIP: 09-market-data owns the visible-source restriction and observation admissibility policy. 06-observation owns captured frames; 08-chart owns viewport geometry; no hidden/external source is permitted.

INVARIANTS: Every asserted market value has visible-source evidence; no external feed, hidden history, broker API, interpolation, or extrapolation.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Verdict evaluation is deterministic from immutable references and policy version.
THREAD_SAFETY: Policy evaluation is read-only and safe for concurrent use.
RESOURCE_MANAGEMENT: Policy stores only references/verdicts; source frame storage remains owned by 06-observation/15-persistence.
SECURITY_REQUIREMENTS: Source-admissibility is a mandatory gate; no consumer can override INADMISSIBLE or UNKNOWN.
PRIVACY_REQUIREMENTS: Do not expand captured scope or retain unrelated desktop pixels in admissibility metadata.
LOGGING_POLICY: Log verdict, policy version, and reason code; no raw screenshot data.
OBSERVABILITY: Count ADMISSIBLE/INADMISSIBLE/UNKNOWN outcomes and reason categories.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Contract tests prove that every market-data ingestion path enforces this policy.
UNIT_TESTS: Region containment, provenance validation, verdict classification.
INTEGRATION_TESTS: Frame/viewport correlation and batch admission.
CONTRACT_TESTS: All extractors and batch composition reject UNKNOWN/INADMISSIBLE sources.
REGRESSION_TESTS: No hidden-history or external-feed path can bypass policy.
NEGATIVE_TESTS: Off-screen region, stale viewport, missing frame, unverified provenance, external feed origin.
EDGE_CASE_TESTS: Partially clipped region, multi-monitor coordinate transform, viewport resize between capture and extraction.
ACCEPTANCE_CRITERIA: No observation is admitted without exact visible frame/region/viewport provenance.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Verdict vocabulary and required evidence references are versioned.
BACKWARD_COMPATIBILITY: Policy changes are versioned; stricter source restrictions are not silently downgraded.
BREAKING_CHANGE_POLICY: Any change allowing new source classes requires ADR and independent safety review.
DEPRECATION_POLICY: Deprecated source classes are removed only with explicit migration and review.
MIGRATION_REQUIREMENTS: Historical verdicts retain their original policy version; re-evaluation creates a new verdict.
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

