<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0205
FILE_NAME: break_of_structure_rules.md
FILE_PATH: architecture/domains/10-market-structure/breaks/break_of_structure_rules.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: breaks
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the criteria for classifying a confirmed break of a previously established market-structure swing level.
SCOPE: Reference swing eligibility, structural level selection, break direction, close/acceptance evidence, confirmation requirements, and BOS classification output.
OUT_OF_SCOPE: Change-of-character meaning, false-breakout outcome classification, swing detection, and trade-entry decisions.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data normalized candle/price observations, 10-market-structure confirmed swing/level outputs, structure evidence freshness, and rulebook version contracts only.
FORBIDDEN_DEPENDENCIES: Raw screen/OCR access, external market feeds, indicator attachment, order execution, position sizing, and chart drawing implementation.
DEPENDENCY_DIRECTION: Consumes confirmed swing/level and normalized price evidence; publishes a BOS classification without changing the source swing or level.
UPSTREAM_DEPENDENCIES: 09-market-data candle/price observation contracts; swing candidate/confirmation and major/minor classification; support/resistance level contracts; rulebook version.
DOWNSTREAM_CONSUMERS: Change-of-character, trend-state classification/transition, structure event semantics, and 11-intelligence interpretation.
PUBLIC_INTERFACES: BreakOfStructureClassifier.evaluate(trend_state_ref, protected_swing_ref, visible_observation_refs, quality_verdict_refs, rulebook_ref) → BOSClassificationResult.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Established directional trend-state reference; rulebook-selected confirmed protected swing; normalized visible closed-candle/price observations; freshness/completeness/precision/provenance verdicts; exact rulebook version and break parameters.
OUTPUTS: Immutable BOS classification with prior trend, protected swing, direction, initiating/confirming candle refs, acceptance evidence, timeframe/context, quality verdicts, rulebook version, and status.
PRECONDITIONS: Trend is established and directional; protected swing is confirmed and context-compatible; required candles are closed, fresh, complete, precision/time resolved, and admissible.
POSTCONDITIONS: BOS is emitted only when the explicit close/acceptance predicate passes; wick-only movement or range/unknown trend cannot be confirmed BOS.
ERROR_CONTRACT: TREND_NOT_ESTABLISHED; PROTECTED_SWING_UNCONFIRMED; OBSERVATION_STALE; OBSERVATION_INCOMPLETE; PRICE_UNRESOLVED; RULEBOOK_UNKNOWN; CONTEXT_MISMATCH.
FAILURE_BEHAVIOR: Return unavailable/indeterminate with reason; do not infer trend or substitute generic breakout for BOS.
VALIDATION_RULES: Validate trend direction, protected swing role, symbol/timeframe/generation, closed-candle requirement, configured break buffer/acceptance window, and rulebook compatibility.
DATA_OWNERSHIP: 10-market-structure owns BOS criteria and classification results. 09-market-data owns source observations; swing/level subdomains own their reference structures.

INVARIANTS: BOS is distinct from generic breakout and CHoCH; classification preserves exact prior state and source evidence.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Evaluation is deterministic from immutable state/observation/rulebook inputs.
THREAD_SAFETY: Read-only classifier is safe for concurrent calls.
RESOURCE_MANAGEMENT: Uses immutable references; no platform or chart resources.
SECURITY_REQUIREMENTS: No external market data or trading API inputs.
PRIVACY_REQUIREMENTS: No account credentials or unrelated desktop data in classification.
LOGGING_POLICY: Log classification identity, rulebook version, and reason code; no raw screenshot content.
OBSERVABILITY: Expose confirmed/candidate/unavailable outcomes and reason categories.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Bullish/bearish predicate, wick-only rejection, range/unknown trend, and source-quality contract tests.
UNIT_TESTS: Direction-specific protected swing and close acceptance.
INTEGRATION_TESTS: Swing, trend-state, 09 market-data quality and rulebook integration.
CONTRACT_TESTS: CHoCH/trend transition consume BOS output without reverse dependency.
REGRESSION_TESTS: No BOS without established trend and confirmed protected swing.
NEGATIVE_TESTS: Wick-only break, forming candle, stale source, unknown trend, unconfirmed swing.
EDGE_CASE_TESTS: Equal boundary, exact buffer threshold, multiple protected-swing candidates.
ACCEPTANCE_CRITERIA: Only the active rulebook's fully evidenced predicate produces confirmed BOS.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: BOS outcome semantics are versioned by rulebook and result schema.
BACKWARD_COMPATIBILITY: Predicate/parameter changes require rulebook version compatibility review.
BREAKING_CHANGE_POLICY: Semantic changes require rulebook major version and labeled evidence review.
DEPRECATION_POLICY: Deprecated BOS parameters require explicit replacement.
MIGRATION_REQUIREMENTS: Historical BOS results retain prior trend/swing/rulebook evidence; new evaluation creates a new result.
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

# Break of Structure (BOS) Contract

## 1. Responsibility

This contract classifies a confirmed structural break in the direction of an already established market-structure trend. It does not define generic breakout outcomes or change-of-character semantics.

## 2. Required inputs

Inputs are:
- current established trend-state reference and direction;
- the confirmed protected swing reference appropriate to that direction;
- normalized visible candle/price observations;
- candle finality, freshness, completeness, precision, and provenance verdicts;
- the active rulebook version and explicit break/acceptance parameters.

The protected swing must be confirmed and must belong to the same symbol/timeframe/structure context. Provisional swings are ineligible.

## 3. BOS predicate

- In an established bullish state, the relevant protected high-side structural reference is tested for an upward break.
- In an established bearish state, the relevant protected low-side structural reference is tested for a downward break.
- The configured close/acceptance condition must be satisfied by admissible closed-candle evidence.
- The break buffer, tolerance, confirmation window, and protected-swing selection rule are explicit rulebook parameters.
- A wick crossing without the required close/acceptance condition is not a confirmed BOS.
- If trend direction is RANGE, UNKNOWN, or not established, a directional crossing is not classified as BOS; it remains a generic structural-break candidate or unavailable outcome.

A BOS is a structural classification, not a forecast or trading instruction.

## 4. Output

The BOS record retains prior trend-state ID, protected swing ID, break direction, initiating/confirming candle IDs, close/acceptance evidence, timeframe, freshness/completeness, provenance, rulebook identity/version, and verdict.

## 5. Failure behavior and separation

Stale, partial, ambiguous, or conflicting evidence cannot produce confirmed BOS. A generic breakout does not become BOS without the confirmed protected-swing and established-trend predicates. A failed breakout is classified by the separate breakout-outcome rule and does not erase the BOS evidence history.

## 6. Dependency direction

confirmed trend state + protected confirmed swing + visible observations + rulebook → BOS classification → CHoCH/trend transition/event/conflict consumers

BOS does not depend on CHoCH or downstream trend-transition output.

## 7. Required verification

Test bullish and bearish breaks, wick-only crossing, closed-candle acceptance, unknown/range trend, unconfirmed swing rejection, stale evidence, and separation from generic breakout.

