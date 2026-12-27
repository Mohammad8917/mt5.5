<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0221
FILE_NAME: support_resistance_strength_assessment_rules.md
FILE_PATH: architecture/domains/10-market-structure/levels/support_resistance_strength_assessment_rules.md
FILE_VERSION: 0.2.0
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
SCOPE: Strength factors, touch/reaction quality inputs, evidence independence constraints, strength classes, and insufficient-evidence/uncertain outcomes.
OUT_OF_SCOPE: Candidate level discovery, individual touch/reaction detection, role reversal, and trade sizing/entry decisions.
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

## Normative strength-assessment rules

1. Strength MUST be derived only from qualified, traceable interaction evidence owned by the relevant market-structure rules. A level's existence or calculated price alone does not establish strength.
2. The assessment SHOULD consider distinct evidence dimensions where available: independent confirmed pivot origins, distinct touch episodes, reaction/rejection quality, cross-through outcomes, and evidence recency/freshness.
3. Consecutive candles belonging to one uninterrupted visit to a level zone MUST NOT be counted as multiple independent touch episodes. Episode boundaries MUST follow an explicit rule.
4. Correlated observations, repeated representations of the same market event, and overlapping evidence MUST NOT be counted as independent contributions without a documented independence basis.
5. A rejection contribution requires evidence that price interacted with the level and subsequently departed in a manner satisfying the separately owned rejection criteria. Mere contact is not a rejection.
6. Cross-through evidence MUST remain distinguishable from a touch or rejection and MUST be represented with its direction, time, and source evidence. Its interpretation or contribution MUST be defined by the approved versioned strength rule.
7. Recency MUST be measured against an explicit observation reference and timeframe context. Stale or incomplete history MUST reduce the certainty of the assessment or produce an insufficient-evidence outcome; it MUST NOT be treated as fresh evidence.
8. Any numeric score is a descriptive evidence-strength measure unless independently calibrated and approved for a probabilistic interpretation. It MUST NOT be presented as a probability of price reaction or trade success.
9. Weights, thresholds, normalization, and strong/medium/weak boundaries MUST be explicit, versioned, and validated against representative data before they are normative. Unvalidated constants MUST NOT be copied from an implementation or treated as universal across symbols, price scales, volatility regimes, or timeframes.
10. The assessment MUST be able to return insufficient evidence or indeterminate strength. It MUST NOT force a strong/medium/weak label when the evidence does not support one.

## Required outputs

The result MUST identify the level, rule version, evidence references by dimension, independence/correlation treatment, freshness context, strength class or insufficient-evidence outcome, and any uncertainty or quality limitations. If a numeric score is emitted, its semantics and range MUST be declared.

## Acceptance criteria

- Consecutive bars in one visit cannot inflate the touch count.
- Contact without a qualifying departure cannot be counted as a confirmed rejection.
- Correlated evidence cannot be silently double-counted.
- Cross-throughs remain distinguishable from rejections.
- Stale or incomplete evidence cannot increase strength as if it were current.
- A numeric score is never described as a probability without calibration evidence and approval.
- Tests cover repeated contacts, separated episodes, rejection, cross-through, duplicate/correlated evidence, recency, missing history, and insufficient evidence.

