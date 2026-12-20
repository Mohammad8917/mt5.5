<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0219
FILE_NAME: support_resistance_level_detection_rules.md
FILE_PATH: architecture/domains/10-market-structure/levels/support_resistance_level_detection_rules.md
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
PRIMARY_RESPONSIBILITY: Defines generation and identity of candidate support/resistance price regions from confirmed visible swing-price observations.
SCOPE: Candidate generation, confirmed-swing membership, price clustering/tolerance, candidate boundaries, and candidate lineage.
OUT_OF_SCOPE: Level strength scoring, reaction/rejection assessment, role reversal, retest classification, and trade entry/exit decisions.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data normalized price observations/precision, confirmed swing outputs, and rulebook version only.
FORBIDDEN_DEPENDENCIES: External market feeds, direct terminal drawing, hidden liquidity/order-book claims, order execution, and position sizing.
DEPENDENCY_DIRECTION: Generates provisional candidate regions from confirmed swing-price evidence; touch, reaction, strength, qualification, retest, and role transitions are separate downstream rules.
UPSTREAM_DEPENDENCIES: 09-market-data observed price/precision; confirmed swing outputs; rulebook version.
DOWNSTREAM_CONSUMERS: Level-touch evidence; reaction/rejection; strength/qualification; retest/role-reversal; visible liquidity-reference rules.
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
DATA_OWNERSHIP: 10-market-structure owns candidate level generation and candidate identity only. Qualification/strength and interaction evidence are owned by separate rules; 09-market-data owns observed prices and precision.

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

# Support/Resistance Candidate Generation Contract

## 1. Responsibility

This rule generates candidate support/resistance regions from confirmed visible swing-price observations. It owns candidate identity and geometric bounds only. It does not qualify strength, assess reactions, or classify role reversal.

## 2. Required inputs

Inputs are confirmed swing highs/lows, normalized observed prices, resolved symbol precision, timeframe, visible observation provenance, freshness/completeness, and the approved rulebook version.

## 3. Candidate generation

- A confirmed swing high may seed a resistance-side candidate; a confirmed swing low may seed a support-side candidate.
- Distinct confirmed swing observations may be grouped into an equal-high/equal-low candidate region only under the active rulebook's explicit clustering and tolerance parameters.
- A single swing-derived candidate and a multi-member cluster MUST remain distinguishable.
- Cluster membership must preserve every member swing ID and source observation ID.
- Chaining is prohibited: each new member is compared with the declared anchor/band rule, not merely with any member already admitted.
- Price bounds are derived reproducibly from member prices and the declared rulebook aggregation method.
- No universal pip/point/percentage/ATR tolerance or minimum touch count is defined here; all such parameters require explicit rulebook values.
- No candidate may be seeded from unconfirmed swings, hidden history, external market feeds, or off-viewport values.

## 4. Candidate output

The candidate record contains candidate ID, side (SUPPORT/RESISTANCE), kind (SINGLE_SWING/CLUSTER), lower/upper price bounds, member swing IDs, symbol/timeframe, precision reference, source provenance, freshness/completeness, rulebook identity/version, and state.

Candidate state is CANDIDATE, AMBIGUOUS, STALE, or REJECTED. This file MUST NOT emit QUALIFIED or STRONG.

## 5. Qualification boundary

A candidate becomes qualified only through the separate strength/qualification assessment after independently produced touch and reaction evidence is available. Touch evidence may reference a candidate level; it does not itself qualify the level.

## 6. Failure behavior

Missing precision, unresolved swing confirmation, mixed timeframe/symbol, stale evidence, or incompatible rulebook version prevents a valid candidate. Conflicting members remain ambiguous; no arbitrary cluster winner is selected.

## 7. Dependency direction

confirmed swings + visible prices/precision + rulebook → candidate level → touch/reaction/retest evidence → strength/qualification

Candidate generation does not depend on touch evidence, preventing a dependency cycle.

## 8. Required verification

Test single-swing candidates, multi-member clusters, duplicate-member rejection, chaining prevention, precision conflicts, stale evidence, mixed timeframe rejection, and separation of candidate from qualified level.

