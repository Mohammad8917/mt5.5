<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0231
FILE_NAME: swing_confirmation_rules.md
FILE_PATH: architecture/domains/10-market-structure/swings/swing_confirmation_rules.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: swings
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the evidence and conditions required to promote a detected swing candidate into a confirmed swing point.
SCOPE: Confirmation window, subsequent price evidence, confirmation status, candidate invalidation before confirmation, and confirmation timestamp/reference.
OUT_OF_SCOPE: Candidate generation, major/minor significance classification, and higher-level trend interpretation.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Swing candidate records, subsequent 09-market-data normalized candle/price observations, evidence freshness policy, and rulebook version only.
FORBIDDEN_DEPENDENCIES: Creating candidate pivots, confirming on incomplete future evidence, rewriting source candles, external market feeds, and order execution.
DEPENDENCY_DIRECTION: Consumes provisional swing candidates and subsequent observations; emits confirmed or rejected status while preserving the original candidate lineage.
UPSTREAM_DEPENDENCIES: Swing candidate detection; 09-market-data subsequent candle/price observations; structure evidence freshness; rulebook version.
DOWNSTREAM_CONSUMERS: Major/minor swing classification, BOS/CHoCH, trend state, dealing-range and support/resistance detection.
PUBLIC_INTERFACES: SwingConfirmationEvaluator.evaluate(candidate_ref, subsequent_candle_refs, quality_verdict_refs, rulebook_ref) → SwingConfirmationResult.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Immutable swing candidate; subsequent normalized visible candle references from same context; closed/forming status; freshness/completeness/precision/time/provenance verdicts; exact rulebook version and confirmation-window parameters.
OUTPUTS: Immutable PENDING, CONFIRMED, REJECTED, AMBIGUOUS, or UNAVAILABLE result with candidate lineage, confirmation window candle refs, evidence boundary, and rulebook version.
PRECONDITIONS: Candidate is valid; subsequent candles are chronologically ordered and context-compatible; required confirmation window and tie/invalidation parameters are declared by approved rulebook.
POSTCONDITIONS: CONFIRMED requires complete eligible closed-candle evidence; later breaks create new events and do not rewrite historical confirmation.
ERROR_CONTRACT: CANDIDATE_INVALID; CONFIRMATION_WINDOW_INCOMPLETE; EVIDENCE_STALE; EVIDENCE_INCOMPLETE; TIME_ORDER_UNKNOWN; PRECISION_UNRESOLVED; RULEBOOK_UNKNOWN.
FAILURE_BEHAVIOR: Keep PENDING/AMBIGUOUS/UNAVAILABLE as appropriate; never promote on elapsed wall time, forming candle, hidden history, or incomplete viewport.
VALIDATION_RULES: Validate candidate context, right-side window length, candle closure, chronology, precision, source freshness/completeness, and rulebook parameters.
DATA_OWNERSHIP: 10-market-structure owns swing confirmation criteria and confirmed/rejected state. Candidate geometry is owned by swing detection; raw observations remain 09-market-data owned.

INVARIANTS: Confirmation is immutable historical fact; candidate detection and major/minor classification are separate; no future data outside visible scope.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Evaluation is deterministic from immutable candidate/candle/rulebook inputs.
THREAD_SAFETY: Read-only evaluator is safe for concurrent use.
RESOURCE_MANAGEMENT: Uses observation references only; no image/frame buffers retained.
SECURITY_REQUIREMENTS: Reject external/hidden market data and stale source references.
PRIVACY_REQUIREMENTS: No credentials or unrelated desktop metadata.
LOGGING_POLICY: Log candidate/result identity and reason code; omit raw screenshot content.
OBSERVABILITY: Expose counts by confirmation state and reason.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Right-side window boundary tests, forming candle rejection, ambiguity, and later-break immutability tests.
UNIT_TESTS: Window completeness, confirmation predicate, invalidation, tie policy.
INTEGRATION_TESTS: Swing candidate detector and 09 observation quality contracts.
CONTRACT_TESTS: BOS/CHoCH/major-minor consumers accept only confirmed swing references.
REGRESSION_TESTS: No confirmation from incomplete future window or elapsed wall time.
NEGATIVE_TESTS: Missing candles, forming candle, stale evidence, unresolved time, external candle injection.
EDGE_CASE_TESTS: Equal extrema, overlapping candidates, viewport edge, later structural break.
ACCEPTANCE_CRITERIA: Only complete, fresh, closed, context-compatible evidence can confirm a candidate.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Confirmation states and window semantics are versioned by rulebook/schema.
BACKWARD_COMPATIBILITY: Changes to confirmation window/predicate require rulebook version review.
BREAKING_CHANGE_POLICY: Semantic changes require major rulebook release and evidence review.
DEPRECATION_POLICY: Deprecated confirmation parameters require explicit replacement.
MIGRATION_REQUIREMENTS: Historical confirmation records remain immutable and retain their original evidence window.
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

# Swing Confirmation Contract

## 1. Responsibility

This contract decides whether a provisional swing candidate has sufficient subsequent visible evidence to become a confirmed swing. It does not generate candidate geometry or assign major/minor significance.

## 2. Required inputs

Inputs are one immutable swing candidate, subsequent normalized visible candles from the same symbol/timeframe/chart context, candle-finality status, market-data freshness/completeness verdicts, source provenance, and the exact approved rulebook version.

The configured right-side confirmation window and invalidation/tie policy MUST be explicit rulebook parameters.

## 3. Confirmation states

Return exactly one:
- PENDING: required subsequent closed-candle window is not yet complete.
- CONFIRMED: the complete configured window is present, evidence is admissible/fresh, and no rulebook-defined invalidation condition occurred.
- REJECTED: subsequent admissible evidence positively violates the candidate predicate.
- AMBIGUOUS: ties, conflicting observations, or unresolved source/precision/time prevent a decision.
- UNAVAILABLE: required evidence is stale, incomplete, or outside the permitted viewport.

A forming candle cannot satisfy a closed-candle confirmation requirement. Confirmation is not inferred from elapsed wall-clock time.

## 4. Immutability and later breaks

A CONFIRMED swing is immutable as a historical fact: it records that the confirmation predicate passed at a specific evidence boundary. A later price break does not retroactively erase confirmation; it creates a separate structural-break/invalidation event under the applicable rule. The confirmed swing retains its original source and confirmation lineage.

## 5. Output

The confirmation record retains candidate ID, confirmed/rejected state, confirmation-window candle IDs, first/last observation references, timeframe, rulebook version, freshness/completeness verdicts, provenance, and confirmation boundary.

## 6. Failure behavior

Missing right-side evidence, stale observations, unresolved precision, or incompatible context MUST NOT produce CONFIRMED. No hidden or external candle may complete the window.

## 7. Dependency direction

swing candidate + subsequent visible candles + quality verdicts + rulebook → swing confirmation → major/minor classification / BOS / levels / trend

The candidate detector does not consume confirmation output.

## 8. Required verification

Test pending windows, successful confirmation, candidate invalidation, equal-extreme ambiguity, forming candles, stale/incomplete evidence, and later break without retroactive deletion.

