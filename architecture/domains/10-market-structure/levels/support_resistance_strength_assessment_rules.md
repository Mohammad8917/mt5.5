<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0221
FILE_NAME: support_resistance_strength_assessment_rules.md
FILE_PATH: architecture/domains/10-market-structure/levels/support_resistance_strength_assessment_rules.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: levels
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the assessment of relative support/resistance level strength from accumulated visible interaction evidence for a candidate level.
SCOPE: Strength factors, touch/reaction quality inputs, evidence independence constraints, strength classes, and insufficient-evidence/uncertain outcomes.
OUT_OF_SCOPE: Candidate level discovery, individual touch/reaction detection, role reversal, and trade sizing/entry decisions.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Candidate support/resistance levels, level-touch evidence, level reaction/rejection assessments, structure evidence freshness/provenance, and rulebook version only.
FORBIDDEN_DEPENDENCIES: Counting correlated touches as independent without justification, inventing volume/order-flow evidence, external market feeds, and order execution.
DEPENDENCY_DIRECTION: Consumes candidate level plus independently produced touch/reaction evidence and emits strength/qualification; downstream retest/role-reversal rules consume only qualified results.
UPSTREAM_DEPENDENCIES: Candidate support/resistance detection; touch evidence; reaction/rejection assessment; structure evidence freshness; rulebook version.
DOWNSTREAM_CONSUMERS: Qualified-level consumers including retest/role-reversal, liquidity-reference, breakout, conflict, and 11-intelligence rules.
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
DATA_OWNERSHIP: 10-market-structure owns aggregate level strength and qualification verdicts. Candidate identity and individual touch/reaction evidence remain owned by their producing rules.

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

# Support/Resistance Strength and Qualification Contract

## 1. Responsibility

This rule evaluates the aggregate strength of a candidate support/resistance level and decides whether it may be promoted to a qualified level. It does not generate candidates or recompute individual touch/reaction evidence.

## 2. Required inputs

Inputs are one candidate level, its immutable member swing references, independently produced touch-evidence records, reaction/rejection assessments, freshness/provenance verdicts, symbol precision, timeframe, and exact rulebook version.

Retest and role-reversal history are downstream of qualification and MUST NOT be required to create the initial qualified level. They may contribute to later strength reassessment only through a separately versioned lifecycle rule.

## 3. Strength dimensions

The assessment may consider only evidence explicitly admitted by the rulebook, such as:
- number of distinct confirmed swing members;
- number of independent, non-duplicated touch episodes;
- reaction/rejection quality and direction;
- evidence freshness and completeness;
- timeframe consistency;
- source uncertainty and provenance quality.

Correlated captures of the same candle/episode MUST NOT count as independent touches. A touch record and its reaction record are related evidence, not two independent touches.

No universal numeric score, minimum touch count, weighting, or strength threshold is defined here. Every parameter and aggregation method must be explicit, versioned, and reproducible. Unsupported evidence such as hidden order flow, DOM depth, volume not visibly observed, or external market data MUST NOT contribute.

## 4. Qualification outcomes

Return exactly one:
- QUALIFIED: all mandatory rulebook criteria pass and evidence is admissible.
- CANDIDATE: valid candidate exists but qualification criteria are not yet met.
- AMBIGUOUS: evidence conflicts or uncertainty prevents a reliable verdict.
- STALE: required evidence is no longer admissible.
- REJECTED: candidate violates a mandatory qualification condition.

Strength classification is a separate field whose values and boundaries must be declared in the active rulebook. The evaluator MUST NOT invent a numeric score or silently map missing evidence to weak/strong.

## 5. Output and lifecycle

The result retains the same stable candidate-level ID through qualification, member swing IDs, touch/reaction evidence IDs, distinct episode count, timeframe, precision, freshness, provenance, rulebook version, qualification outcome, and strength class. Qualification changes the level state, not its identity.

A qualified level is immutable as a historical qualification result. Later evidence creates a new assessment/supersession or invalidation record; it does not rewrite the prior assessment.

## 6. Failure behavior

Missing rulebook parameters, duplicate/correlated evidence, stale observations, precision conflict, or missing provenance prevents QUALIFIED. The rule MUST preserve the candidate and reason codes rather than discard it.

## 7. Dependency direction

candidate level + touch evidence + reaction evidence + freshness/provenance + rulebook → strength/qualification verdict → qualified-level consumers

This rule does not depend on retest or role-reversal outputs, preventing a dependency cycle.

## 8. Required verification

Test independent versus duplicate touches, candidate versus qualified outcomes, missing parameters, stale evidence, conflicting reactions, no hidden-volume inference, and reproducible strength classification.

