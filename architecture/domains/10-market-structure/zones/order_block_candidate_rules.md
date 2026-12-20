<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0238
FILE_NAME: order_block_candidate_rules.md
FILE_PATH: architecture/domains/10-market-structure/zones/order_block_candidate_rules.md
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
PRIMARY_RESPONSIBILITY: Defines criteria for identifying candidate order-block zones from visible structural price action preceding a qualified displacement.
SCOPE: Candidate origin candle/region, preceding structure context, displacement linkage, directional classification, zone bounds, and invalidation evidence.
OUT_OF_SCOPE: Claims about institutional orders or hidden order flow, FVG identification, supply/demand zone generalization, and trade execution.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data normalized candle/price observations, confirmed swing and BOS/CHoCH outputs, structure invalidation, and rulebook version only.
FORBIDDEN_DEPENDENCIES: External market feeds, broker order-flow/depth data, claims of actual institutional positioning, order execution, and chart UI implementation.
DEPENDENCY_DIRECTION: Consumes visible price and confirmed structural events to identify a candidate zone; it does not assert that real institutional orders exist at that price.
UPSTREAM_DEPENDENCIES: 09-market-data OHLC/timeframe/precision; confirmed swing/BOS/CHoCH outputs; structure invalidation; rulebook version.
DOWNSTREAM_CONSUMERS: Structure conflict handling, 11-intelligence alternative/confluence/confidence and Level Four reporting, 13-drawing proposal consumers.
PUBLIC_INTERFACES: OrderBlockCandidateDetector.evaluate(ordered_candles, confirmed_structure_events, structure_context_ref, freshness_ref, completeness_ref, uncertainty_refs, rulebook_ref) → OrderBlockDetectionResult.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Ordered immutable visible closed-candle references; confirmed BOS/CHoCH or other explicitly approved structural displacement reference; symbol/timeframe/chart context; freshness/completeness/uncertainty verdicts; active rulebook version and explicit candidate parameters.
OUTPUTS: Immutable order-block candidate with direction, selected source candle/range boundaries, displacement/structure event references, selection rationale, timeframe/context, evidence lineage, rulebook version, and candidate status.
PRECONDITIONS: Source candles are closed, ordered, precision/time resolved, fresh, complete, and admissible; qualifying structural event is confirmed and context-compatible; selection parameters are explicit.
POSTCONDITIONS: Candidate is traceable to exact visible candle(s) and confirmed structural event; candidate does not assert actual resting orders or institutional ownership.
ERROR_CONTRACT: STRUCTURE_EVENT_UNCONFIRMED; CANDLE_SEQUENCE_INVALID; CANDIDATE_SELECTION_AMBIGUOUS; PRECISION_UNRESOLVED; SOURCE_STALE; SOURCE_INCOMPLETE; RULEBOOK_UNKNOWN; PARAMETER_INVALID; CONTEXT_MISMATCH.
FAILURE_BEHAVIOR: Return AMBIGUOUS/UNKNOWN/UNAVAILABLE when multiple candidates or insufficient evidence exist; never force-select an arbitrary candle.
VALIDATION_RULES: Require explicit rulebook definition of qualifying displacement, candidate selection window, opposing-candle predicate, boundary mode, tie resolution, and invalidation reference.
DATA_OWNERSHIP: 10-market-structure owns visible order-block candidate rules and classifications only. It does not own or claim access to actual orders, liquidity providers, or hidden order flow.

INVARIANTS: Order-block is a visible price-action candidate label only; no claim of actual institutional orders, broker depth, or hidden flow; source candles remain immutable.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Detection is deterministic from immutable candle/event/rulebook inputs.
THREAD_SAFETY: Read-only detector is safe for concurrent calls.
RESOURCE_MANAGEMENT: Uses references only; no chart/image resources are retained.
SECURITY_REQUIREMENTS: Reject external/broker order-flow data and inadmissible candle sources.
PRIVACY_REQUIREMENTS: No credentials, account identifiers, or unrelated desktop metadata in candidate records.
LOGGING_POLICY: Log candidate identity and rulebook/rejection reason; do not log raw screenshots.
OBSERVABILITY: Expose candidate counts, ambiguous selection counts, and rejection reasons.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Deterministic candidate selection tests, ambiguity tests, and rulebook parameter validation.
UNIT_TESTS: Opposing-candle selection, displacement linkage, boundary mode, tie/ambiguity handling.
INTEGRATION_TESTS: 09 visible candle models, confirmed BOS/CHoCH, freshness/completeness and invalidation contracts.
CONTRACT_TESTS: 13-drawing and 11-intelligence consume candidate refs only.
REGRESSION_TESTS: No institutional-order claim, no broker depth/order API, no arbitrary last-candle selection.
NEGATIVE_TESTS: Unconfirmed structural event, no qualifying displacement, multiple equally valid candidates, stale/incomplete evidence, unknown parameters.
EDGE_CASE_TESTS: Consecutive opposing candles, doji/neutral candle, overlapping candidates, gap/displacement sequence, partial viewport.
ACCEPTANCE_CRITERIA: A candidate is emitted only when one exact rulebook-defined visible candle selection is supported by a confirmed structural event and admissible evidence.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Candidate selection and boundary semantics are versioned with the rulebook/schema.
BACKWARD_COMPATIBILITY: Any change to candidate selection semantics requires rulebook major version.
BREAKING_CHANGE_POLICY: Semantic changes require approved rulebook release, labeled evidence review, and downstream impact analysis.
DEPRECATION_POLICY: Deprecated selection parameters require explicit replacement and retirement version.
MIGRATION_REQUIREMENTS: Historical candidates retain original source candle/event/rulebook references; re-evaluation creates a new version.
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

# Order Block Candidate Detection Contract

## 1. Responsibility

This rule identifies a candidate price zone associated with a visible opposing candle or explicitly defined candle group preceding a qualifying directional displacement. It does not assert that actual institutional orders, hidden liquidity, or broker order-book positions exist at that price.

## 2. Required inputs and eligibility

Inputs are ordered immutable visible candles, a confirmed structural displacement event (such as an approved BOS/CHoCH reference where required), symbol/timeframe/chart context, source freshness/completeness/uncertainty verdicts, and the active rulebook version.

All source candles MUST be closed, admissible, precision/time resolved, and from one coherent context. The displacement event MUST be confirmed and refer to the same symbol/timeframe/structure generation.

## 3. Candidate selection predicate

The active rulebook MUST define all of the following before a candidate can be emitted:
- what qualifies as displacement and which confirmed structural event is required;
- the look-back/selection window preceding the displacement leg;
- whether the selected source is the last opposing-direction candle, a defined consolidation group, or another explicit pattern;
- how neutral/doji candles and consecutive opposing candles are handled;
- whether the zone boundary uses the full candle range, body range, or another explicitly specified visible boundary;
- tie-breaking and ambiguity behavior;
- any size, volatility, or context threshold and its units.

This document does not impose a universal candle-selection rule or numeric threshold. If the approved rulebook does not define one of these parameters, the result is UNAVAILABLE rather than a guessed candidate.

## 4. Candidate output

The immutable candidate records:
- candidate identity and bullish/bearish direction;
- selected source candle/group IDs and exact boundary prices;
- linked displacement and confirmed structural-event IDs;
- selection-window and selection-rationale references;
- symbol, timeframe, chart/viewport generation, precision, and time context;
- freshness/completeness/uncertainty verdicts;
- source provenance and rulebook identity/version;
- candidate state and any ambiguity/rejection reason.

A candidate zone is a classification of visible price action. It is not evidence that a market participant placed an order there.

## 5. Failure and ambiguity behavior

If multiple source candles satisfy the rulebook predicate and the tie policy does not resolve them, return AMBIGUOUS and retain the alternatives. If the required structural event is unconfirmed, source evidence is stale/incomplete, or context is inconsistent, do not emit a qualified candidate.

The detector MUST NOT access broker depth, order-book, external market feeds, or hidden terminal data to strengthen a candidate.

## 6. Dependency direction

visible closed candles + confirmed structural event + source-quality verdicts + explicit rulebook parameters → order-block candidate → lifecycle/conflict/intelligence/drawing consumers

The detector does not depend on downstream invalidation, drawing, or intelligence output.

## 7. Required verification

Test last-opposing-candle selection only when explicitly configured, multiple candidate ambiguity, neutral/doji handling, boundary modes, displacement linkage, missing parameters, unconfirmed BOS/CHoCH, stale/incomplete evidence, and prohibition on hidden order-flow claims.

