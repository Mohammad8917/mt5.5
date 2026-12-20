<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0237
FILE_NAME: fair_value_gap_candidate_rules.md
FILE_PATH: architecture/domains/10-market-structure/zones/fair_value_gap_candidate_rules.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: zones
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines criteria for identifying candidate fair-value-gap zones from consecutive visible candle ranges.
SCOPE: Gap geometry, qualifying candle sequence, directional classification, zone boundaries, mitigation/invalidation evidence, and candidate/ambiguous state.
OUT_OF_SCOPE: Order-block identification, hidden order-flow inference, supply/demand zone generalization, and trade entry/exit decisions.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data normalized candle/price observations, confirmed swing/structure context, structure invalidation, and rulebook version only.
FORBIDDEN_DEPENDENCIES: External market feeds, hidden order-book or institutional-flow claims, order execution, position sizing, and chart UI implementation.
DEPENDENCY_DIRECTION: Consumes visible candle sequences and structural context to emit FVG candidates; later interpretation and drawing lifecycle are separate responsibilities.
UPSTREAM_DEPENDENCIES: 09-market-data OHLC/timeframe/precision; confirmed swing and structural break outputs; structure invalidation; rulebook version.
DOWNSTREAM_CONSUMERS: Structure conflict handling, 11-intelligence confluence/confidence and Level Four reporting, 13-drawing proposal consumers.
PUBLIC_INTERFACES: FairValueGapCandidateDetector.evaluate(ordered_candles, structure_context_ref, freshness_ref, completeness_ref, uncertainty_refs, rulebook_ref) → FVGDetectionResult.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Ordered immutable visible closed-candle references from one symbol/timeframe/chart generation; candle finality; freshness/completeness/uncertainty verdicts; optional confirmed structural context; active rulebook version and explicit FVG parameters.
OUTPUTS: Immutable FVG candidate records with direction, lower/upper boundaries, three-candle member references, gap-size representation, timeframe/context, evidence lineage, rulebook identity/version, and candidate status.
PRECONDITIONS: Candles are chronologically resolved, closed, precision-consistent, complete for the required local sequence, fresh, and source-admissible; all belong to one symbol/timeframe/chart context.
POSTCONDITIONS: Every candidate is reproducible from its three source candles and declared rulebook parameters; no candidate is represented as proof of hidden orders or guaranteed future reaction.
ERROR_CONTRACT: CANDLE_SEQUENCE_INVALID; TIME_ORDER_UNKNOWN; PRECISION_UNRESOLVED; SOURCE_STALE; SOURCE_INCOMPLETE; RULEBOOK_UNKNOWN; PARAMETER_INVALID; CONTEXT_MISMATCH.
FAILURE_BEHAVIOR: Return unavailable/unknown with reasons when evidence or parameters are insufficient; never infer missing candles or apply undocumented gap thresholds.
VALIDATION_RULES: For bullish three-candle candidate, third-candle low must exceed first-candle high; for bearish candidate, third-candle high must be below first-candle low; all boundary/size/qualification thresholds are explicit rulebook parameters.
DATA_OWNERSHIP: 10-market-structure owns FVG candidate definition, boundaries, and classification. 09-market-data owns candle observations; 13-drawing owns any chart representation.

INVARIANTS: FVG is a visible price-range relationship candidate, not proof of institutional activity; source candles remain immutable; no external data is used.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Detection is deterministic from immutable candle/context/rulebook inputs.
THREAD_SAFETY: Read-only detector is safe for concurrent calls.
RESOURCE_MANAGEMENT: Uses candle/evidence references only; no chart or image resources are retained.
SECURITY_REQUIREMENTS: Reject inadmissible, stale, incomplete, or externally sourced candles.
PRIVACY_REQUIREMENTS: Candidate contains no account credentials or unrelated desktop metadata.
LOGGING_POLICY: Log candidate identity, rulebook version, and rejection reason; no raw screenshot payload.
OBSERVABILITY: Expose candidate counts by direction/status and rejection reason.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Property-based three-candle geometry tests and rulebook-parameter contract tests.
UNIT_TESTS: Bullish/bearish gap geometry, boundary ordering, gap-size calculation, candidate status.
INTEGRATION_TESTS: 09 candle model, 09 freshness/completeness, confirmed structure context integration.
CONTRACT_TESTS: 13-drawing and 11-intelligence consume candidate references without altering source candles.
REGRESSION_TESTS: No hidden data, no fixed undocumented threshold, no institutional-order claim.
NEGATIVE_TESTS: No gap, overlapping ranges, forming candle, stale/incomplete data, precision conflict, unknown rulebook.
EDGE_CASE_TESTS: Equal boundary prices, tiny gap, large gap, partial viewport edges, sequence gap.
ACCEPTANCE_CRITERIA: Candidate exists only when the configured three-candle relationship and all declared evidence gates pass; otherwise no confirmed candidate is emitted.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Candidate boundary semantics and status vocabulary are versioned with the rulebook/schema.
BACKWARD_COMPATIBILITY: Any change to candle sequence or boundary meaning requires rulebook major version.
BREAKING_CHANGE_POLICY: Semantic changes require approved rulebook release, labeled evidence review, and downstream impact analysis.
DEPRECATION_POLICY: Deprecated FVG parameters require explicit replacement and retirement version.
MIGRATION_REQUIREMENTS: Historical candidates retain original candles/rulebook; re-evaluation creates a new result with lineage.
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

# Fair Value Gap (FVG) Candidate Detection Contract

## 1. Responsibility

This rule identifies candidate gaps between the ranges of three consecutive visible candles. It does not claim hidden order-book imbalance, institutional intent, guaranteed price movement, or a trading opportunity.

## 2. Required inputs and eligibility

The detector consumes an ordered sequence of immutable normalized candles from one symbol, timeframe, chart generation, and viewport context. Every candle used in a candidate MUST be closed, source-admissible, precision-resolved, time-resolved, and acceptable under the active freshness/completeness policy.

A forming candle, clipped/partial candle, unresolved timestamp, stale observation, or mixed-context sequence cannot establish a qualifying candidate.

## 3. Geometric candidate predicate

For three consecutive candles in chronological order C1, C2, C3:

- Bullish FVG candidate: low(C3) > high(C1). The open interval between high(C1) and low(C3) is the candidate gap.
- Bearish FVG candidate: high(C3) < low(C1). The open interval between high(C3) and low(C1) is the candidate gap.
- If the relevant boundaries touch or overlap, no geometric FVG candidate exists under this three-candle definition.

C2 is retained as the middle/displacement candle reference. Its direction, body/range relationship, and displacement qualification are evaluated only through explicit active rulebook parameters. No universal body ratio, minimum gap size, volatility multiple, or displacement threshold is invented by this document.

## 4. Boundaries and parameters

The candidate records exact lower and upper decimal boundaries derived from C1/C3, the three candle IDs, direction, gap size, timeframe, symbol, chart generation, and evidence references.

The active rulebook MUST explicitly declare:
- minimum qualifying gap size, if any, in the applicable price/precision context;
- whether a displacement predicate is required and its exact calculation;
- any context/structure eligibility condition;
- treatment of equal-boundary and precision-rounding cases;
- candidate status vocabulary and version.

If a required parameter is missing, unsupported, or incompatible, detection is UNAVAILABLE/UNKNOWN. The detector MUST NOT substitute a guessed default.

## 5. Output and separation

The output is an immutable FVG candidate, not a lifecycle state. Mitigation, fill, invalidation, retest, strength, and drawing visibility are separate responsibilities and MUST consume this candidate through its stable identity.

A candidate does not prove that resting orders exist in the gap or that price will revisit it.

## 6. Failure behavior

Invalid chronology, mixed symbol/timeframe/chart context, unresolved precision, stale/incomplete evidence, missing rulebook version, or invalid parameters prevents candidate qualification. Source candles are never modified to make a gap appear.

## 7. Dependency direction

visible closed candles + source-quality verdicts + optional confirmed structure context + versioned parameters → FVG candidate → lifecycle/conflict/intelligence/drawing consumers

The detector does not depend on downstream lifecycle or drawing state.

## 8. Required verification

Test bullish and bearish geometry, touching/overlapping ranges, chronological adjacency, closed versus forming candles, parameter absence, precision/time ambiguity, stale/incomplete evidence, reproducibility under one rulebook version, and rejection of external/hidden data.

