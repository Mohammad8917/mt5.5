<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0230
FILE_NAME: swing_candidate_detection.md
FILE_PATH: architecture/domains/10-market-structure/swings/swing_candidate_detection.md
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
PRIMARY_RESPONSIBILITY: Defines generation of candidate swing highs and lows from visible candle sequences.
SCOPE: Candidate pivot geometry, neighboring candle context, candidate identity, timeframe-local boundaries, and incomplete-evidence handling.
OUT_OF_SCOPE: Swing confirmation, major/minor classification, BOS/CHoCH detection, and trend interpretation.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data normalized OHLC/timeframe/precision contracts and market-structure rulebook version only.
FORBIDDEN_DEPENDENCIES: External market feeds, treating candidates as confirmed swings, indicator selection, order execution, and chart UI implementation.
DEPENDENCY_DIRECTION: Consumes normalized visible candles and emits provisional swing candidates; confirmation is a separate stage and downstream rules must not treat candidates as confirmed.
UPSTREAM_DEPENDENCIES: 09-market-data OHLC/timeframe/precision; rulebook version.
DOWNSTREAM_CONSUMERS: Swing confirmation rules and candidate diagnostics only; confirmed-swing consumers receive output only after confirmation.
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
DATA_OWNERSHIP: 10-market-structure owns swing candidate geometry and provisional candidate records. 09-market-data owns source candles and provenance; confirmation is separately owned within 10-market-structure.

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

# Swing Candidate Detection Contract

## 1. Responsibility

This contract generates provisional swing-high and swing-low candidates from normalized visible candle observations. It does not confirm swings or classify their structural significance.

## 2. Required inputs

Inputs are a single-context market-observation batch, normalized OHLC candles, symbol precision, timeframe, source provenance/freshness, and an approved rulebook version containing the candidate window and equality policy.

Only admissible visible observations may be used. Mixed symbols, timeframes, chart generations, or incompatible rulebook versions are rejected.

## 3. Candidate predicates

For a candidate high, the anchor candle's high is compared with the configured left-side neighboring closed candles. For a candidate low, the anchor candle's low is compared with the configured left-side neighboring closed candles.

The candidate window, equality/tie policy, and any precision-derived tolerance MUST be explicit rulebook parameters. This file defines no universal lookback count or numeric tolerance.

A candidate is provisional until the configured right-side confirmation window is complete. Equal highs/lows, plateaus, overlapping candidates, and ties are retained as explicit ambiguity or grouped candidate evidence according to the active rulebook; the detector MUST NOT choose an arbitrary winner.

## 4. Output

Each candidate contains candidate identity, kind (HIGH/LOW), anchor candle reference, left/right context references, timeframe, observed price, candidate state, viewport coverage, source provenance, rulebook identity/version, and reason codes.

Candidate state is one of PROVISIONAL, PENDING_RIGHT_CONTEXT, AMBIGUOUS, or REJECTED. This file MUST NOT emit CONFIRMED.

## 5. Failure behavior

Incomplete visible history, stale evidence, unresolved precision, malformed OHLC, missing context candles, or incompatible timeframe yields PENDING/AMBIGUOUS/UNAVAILABLE. The detector MUST NOT obtain missing neighbors from hidden history or an external feed.

## 6. Dependency direction

09-market-data visible candles/precision + approved freshness + rulebook version → swing candidates → swing confirmation

Confirmed swing consumers must depend on the separate confirmation result, never directly on candidates.

## 7. Required verification

Test local extrema, equal highs/lows, plateau handling, incomplete left/right context, partial candles, stale evidence, precision mismatch, and strict exclusion of hidden history.

