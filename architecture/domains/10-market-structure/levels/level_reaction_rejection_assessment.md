<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0213
FILE_NAME: level_reaction_rejection_assessment.md
FILE_PATH: architecture/domains/10-market-structure/levels/level_reaction_rejection_assessment.md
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
PRIMARY_RESPONSIBILITY: Defines assessment criteria for how price visibly reacts to a previously identified reference level.
SCOPE: Reaction event classification, rejection evidence, response magnitude/structure, approach context, and assessment uncertainty after a level interaction.
OUT_OF_SCOPE: Initial support/resistance detection, touch detection, retest classification, aggregate level strength, and trading entry decisions.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data candle/price observations, candidate/qualified support-resistance level references, level-touch evidence, and structure evidence freshness only.
FORBIDDEN_DEPENDENCIES: External market feeds, order execution, position sizing, hidden order-flow inference, and chart UI implementation.
DEPENDENCY_DIRECTION: Consumes a candidate/qualified level and independently established touch evidence to assess the reaction; touch and level detection remain separate responsibilities.
UPSTREAM_DEPENDENCIES: 09-market-data candle/price observations; candidate level generation; level-touch evidence; structure evidence freshness.
DOWNSTREAM_CONSUMERS: Level strength assessment, breakout/false-breakout classification, role reversal, 11-intelligence evidence synthesis.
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
DATA_OWNERSHIP: 10-market-structure owns level reaction/rejection assessment semantics. 09-market-data owns price observations; candidate level generation and touch evidence are separate capabilities.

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

## Normative specification — level reaction and rejection

### Ownership boundary
This file owns the semantic assessment of price response after a candidate or qualified level interaction. It consumes the canonical touch evidence and does not re-detect the touch, rediscover the level, classify a later retest, or decide a breakout/sweep verdict.

### Required inputs
A reaction assessment requires a candidate or qualified level identity, finalized or explicitly provisional touch evidence, subsequent normalized visible price observations, timeframe, source provenance, freshness state, and rulebook version. It MUST retain the touch-evidence identity it consumes.

### Assessment dimensions
The assessment MUST keep the following dimensions separate:
1. Approach context: direction and observable path by which price reached the level.
2. Response direction: movement away from the level after interaction, if any.
3. Response magnitude/structure: measurable visible response under versioned rulebook parameters.
4. Rejection evidence: evidence that price interacted with the level and then returned/closed away from it in the direction opposite the approach.
5. Observation completeness: whether the required response window is complete and based on admissible closed observations.

A rejection label MUST NOT be assigned from a touch alone. A touch followed by no completed response window is pending or indeterminate, not rejection. A response that fails the versioned rejection criteria remains reaction_observed or no_rejection_evidence; it MUST NOT be upgraded by narrative interpretation.

### Parameter governance
Any minimum response distance, candle count, time window, close condition, or magnitude threshold MUST be declared in the versioned market-structure rulebook and be reproducible. This file MUST NOT introduce hidden constants or universal thresholds. Parameter absence or incompatible rulebook versions requires abstention.

### Output semantics
The output must reference the exact touch ID and candidate/qualified level ID and carry approach direction, response direction, response measurements, observation window, candle-finality status, freshness, provenance, rulebook version, and one explicit assessment state: pending, reaction_observed, rejection_supported, no_rejection_evidence, ambiguous, or unavailable. rejection_supported is an evidence classification, not a guarantee of future reversal.

### Acceptance scenarios
- Touch without subsequent observations is pending, not rejection.
- A completed response meeting the active rulebook criteria is rejection_supported.
- A response in the approach direction is not rejection.
- Incomplete/open candles cannot finalize rejection.
- Stale or contradictory response evidence yields ambiguous/unavailable.
- The same touch evidence is not recalculated by the sweep or breakout classifier.
