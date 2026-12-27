<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0221
FILE_NAME: support_resistance_strength_assessment_rules.md
FILE_PATH: architecture/domains/10-market-structure/levels/support_resistance_strength_assessment_rules.md
FILE_VERSION: 0.3.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: levels
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the assessment of relative support/resistance level strength from accumulated, qualified visible interaction evidence.
SCOPE: Strength aggregation, evidence independence/de-duplication, contribution normalization, calibrated weighting/thresholds, strength classes, and insufficient-evidence outcomes.
OUT_OF_SCOPE: Candidate level discovery; touch/episode detection; reaction/rejection semantics; retest and role-reversal detection; cross-through/breakout classification; source freshness measurement; trade sizing/entry decisions.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Qualified support/resistance levels, level-touch and reaction assessments, retest/role-reversal history, and evidence freshness/provenance only.
FORBIDDEN_DEPENDENCIES: Counting correlated touches as independent without justification, inventing volume/order-flow evidence, external market feeds, and order execution.
DEPENDENCY_DIRECTION: Consumes independently owned level interaction facts and evaluates aggregate strength; it does not modify the source touch or reaction records.
UPSTREAM_DEPENDENCIES: Support/resistance detection; touch evidence; reaction/rejection assessment; retest/role reversal; structure evidence freshness.
DOWNSTREAM_CONSUMERS: Market-structure conflict handling, 11-intelligence confluence/confidence, and Level Four reporting.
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
DATA_OWNERSHIP: 10-market-structure owns level strength criteria and classification. Source observations and individual interaction evidence remain owned by their producing rules/domains.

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

## Normative strength-aggregation rules

1. This document owns only the aggregation and classification of level strength. It MUST consume qualified, traceable evidence produced by its canonical source rules and MUST NOT redefine how those source facts are detected or classified.
2. The assessment SHOULD consume the following independently owned evidence dimensions when available: confirmed pivot origins, distinct touch episodes, assessed reaction/rejection outcomes, classified cross-through outcomes, qualified retest/role-reversal events, and evidence recency/freshness metadata.
3. Every contribution MUST retain its source evidence identity, producer/rule version, level identity, and temporal context. Repeated representations of the same underlying event MUST be de-duplicated before aggregation.
4. Touch validity, tolerance, wick/body intersection, and touch-episode boundaries are exclusively defined by the level-touch evidence rules. This assessment MUST use the producer's qualified touch/episode records as-is; it MUST NOT segment candles into episodes or redefine a touch.
5. Reaction and rejection semantics, including what qualifies as departure, magnitude, and response quality, are exclusively defined by the level reaction/rejection assessment. This assessment MUST consume its verdict and evidence references; mere contact MUST NOT be independently upgraded to rejection here.
6. Cross-through and breakout/failed-breakout meanings are owned by their respective structural classification rules. This assessment MAY define only how an already classified cross-through outcome contributes to aggregate strength; it MUST NOT reclassify the event.
7. Retest and support/resistance role-reversal detection are owned by their respective rules. This assessment MAY consume qualified outputs as evidence dimensions but MUST NOT infer a retest or role transition itself.
8. Freshness measurement and evidence-age validity are owned by the source/evidence policy. This assessment MUST consume the supplied freshness verdict and reference context; stale, incomplete, or unknown evidence MUST NOT be treated as fresh.
9. Correlated observations, repeated representations of one market event, and overlapping evidence MUST NOT be counted as independent contributions without a documented independence basis. De-duplication MUST preserve the original evidence references.
10. Weights, thresholds, normalization, and strong/medium/weak boundaries MUST be explicit, versioned, and validated against representative data before becoming normative. Unvalidated constants MUST NOT be treated as universal across symbols, price scales, volatility regimes, or timeframes.
11. Any numeric score is descriptive evidence strength unless independently calibrated and approved for probabilistic interpretation. It MUST NOT be presented as a probability of price reaction or trade success.
12. The assessment MUST support insufficient-evidence and indeterminate outcomes. It MUST NOT force a strong/medium/weak label when the qualified evidence is inadequate.

## Required outputs

The result MUST identify the level, aggregation-rule version, source evidence references grouped by dimension, de-duplication/independence decisions, consumed freshness verdict, strength class or insufficient-evidence outcome, and uncertainty/quality limitations. If a numeric score is emitted, its semantics, range, normalization, and calibration status MUST be declared. The output MUST NOT duplicate or mutate source touch, reaction, cross-through, retest, or role-reversal records.

## Acceptance criteria

- Touch and episode semantics are consumed from the touch-evidence producer and are not independently reimplemented here.
- Reaction/rejection contributions trace to the reaction-assessment output; contact alone cannot be promoted to rejection.
- Cross-through, retest, and role-reversal evidence retains its source classification and is not re-detected by the strength aggregator.
- Consecutive bars already grouped into one touch episode cannot inflate the touch contribution.
- Correlated or duplicate evidence cannot be silently counted more than once.
- Stale or unknown-freshness evidence cannot increase strength as if current.
- A numeric score is never described as a probability without calibration evidence and approval.
- Tests cover de-duplication, independent evidence dimensions, source-verdict preservation, freshness uncertainty, weighting boundaries, and insufficient evidence.
