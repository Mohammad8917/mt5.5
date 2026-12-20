<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0215
FILE_NAME: level_touch_evidence_rules.md
FILE_PATH: architecture/domains/10-market-structure/levels/level_touch_evidence_rules.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: levels
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_TYPED_CONTRACT_AND_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the evidence criteria for determining whether a visible candle or price movement geometrically touched a stable candidate-level interval.
SCOPE: Touch tolerance derived from price precision, wick/body intersection, timeframe alignment, observation uncertainty, and valid/ambiguous touch outcomes.
OUT_OF_SCOPE: Level discovery, reaction/rejection interpretation, retest classification, and level strength scoring.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data normalized candle/price observations and precision, stable candidate-level identity from support/resistance candidate generation, structure evidence freshness, and rulebook version only.
FORBIDDEN_DEPENDENCIES: External market feeds, hidden order-book data, order execution, trade recommendations, and chart UI implementation.
DEPENDENCY_DIRECTION: Consumes stable candidate-level geometry and normalized price observations and emits geometric touch evidence; it does not qualify the level or interpret reaction/strength.
UPSTREAM_DEPENDENCIES: 09-market-data candle/price observations and precision; candidate level generation; structure evidence freshness.
DOWNSTREAM_CONSUMERS: Level reaction/rejection assessment, retest classification, level strength assessment, and breakout classification.
PUBLIC_INTERFACES: TBD
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Normative inputs defined below; canonical typed schema remains 03-contracts-owned and pending.
OUTPUTS: Normative semantic output defined below; canonical typed schema remains 03-contracts-owned and pending.
PRECONDITIONS: See normative specification below; executable enforcement pending implementation.
POSTCONDITIONS: See normative specification below; executable enforcement pending implementation.
ERROR_CONTRACT: TBD
FAILURE_BEHAVIOR: TBD
VALIDATION_RULES: See normative specification and acceptance scenarios below; independent validation pending.
DATA_OWNERSHIP: 10-market-structure owns touch-evidence rules and verdicts. 09-market-data owns source prices/precision; candidate identity is owned by level generation; qualification remains owned by strength assessment.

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

TEST_REQUIREMENTS: Acceptance scenarios below are specification-level; executable test IDs and implementation tests remain pending.
UNIT_TESTS: TBD
INTEGRATION_TESTS: TBD
CONTRACT_TESTS: TBD
REGRESSION_TESTS: TBD
NEGATIVE_TESTS: TBD
EDGE_CASE_TESTS: TBD
ACCEPTANCE_CRITERIA: See normative acceptance scenarios below; independent acceptance review pending.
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

## Normative specification — level touch evidence

### Ownership boundary
This file owns only the determination that a visible price observation geometrically interacted with a stable candidate-level identity. It does not discover levels, interpret rejection, classify retests, or decide breakout/sweep outcomes.

### Inputs and preconditions
A touch assessment requires a stable candidate-level identity and its canonical lower/upper bounds; a normalized OHLC observation or explicitly identified visible price observation; symbol precision and timeframe identity; source-evidence provenance and viewport bounds; evidence freshness; and the applicable rulebook version.
Missing level identity, invalid OHLC ordering, unknown precision, incompatible timeframe, stale evidence, or missing provenance MUST produce a typed invalid/indeterminate result rather than a positive touch.

### Geometric rule
For a candle observation with low L and high H, and a level interval [A, B], a geometric intersection exists when the candle range expanded only by the approved precision-derived tolerance intersects the level interval. The tolerance MUST come from the canonical precision contract and versioned rulebook parameters; no universal numeric tolerance is defined here.

The result MUST distinguish:
- intersected: observed range intersects the candidate-level interval;
- not_intersected: valid observation does not intersect it;
- ambiguous: geometry or source precision cannot be resolved;
- unavailable: evidence is stale, incomplete, or outside the admissible viewport.

Wick intersection and body intersection MUST be recorded as separate evidence attributes. A wick-only intersection MUST NOT be silently described as a body close or acceptance. A close relative to the level is a separate observed attribute, not part of the geometric touch verdict.

### Candle finality
An open/in-progress candle may emit provisional touch evidence only, explicitly marked provisional. It MUST NOT be treated as a final/confirmed touch event. A closed candle may emit a finalized touch assessment if all other preconditions pass. If the source cannot establish candle finality, the result is ambiguous.

### Output semantics
The semantic result must preserve candidate level ID, observation ID, timeframe, candle finality, wick/body intersection flags, close relation (below, inside, above, unknown), tolerance/precision basis, timestamp, freshness, provenance, rulebook version, and verdict. Stable field names and wire types are owned by 03-contracts.

### Prohibited inference
A touch does not imply level qualification/strength, rejection, a retest, a liquidity sweep, a breakout, or a BOS. Downstream classifiers MUST consume this evidence instead of independently reimplementing touch geometry.

### Acceptance scenarios
- Wick intersects but body does not: touch is recorded with wick-only evidence.
- Body intersects: both geometry flags are represented accurately.
- Candle range does not intersect: not_intersected.
- Open candle: provisional only.
- Missing precision/provenance or stale/out-of-viewport observation: no positive finalized touch.
- Repeated consumers of the same observation and level receive the same touch verdict.
