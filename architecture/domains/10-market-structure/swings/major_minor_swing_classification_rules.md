<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0229
FILE_NAME: major_minor_swing_classification_rules.md
FILE_PATH: architecture/domains/10-market-structure/swings/major_minor_swing_classification_rules.md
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
PRIMARY_RESPONSIBILITY: Defines classification of confirmed swing points into major and minor structural significance.
SCOPE: Major/minor classification criteria, context window, structural relevance, hierarchy constraints, and evidence thresholds.
OUT_OF_SCOPE: Swing candidate detection, swing confirmation, trend-state classification, and market forecasting.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Confirmed swing records, symbol/timeframe context, and rulebook version only.
FORBIDDEN_DEPENDENCIES: Generating swing candidates, confirming unconfirmed pivots, changing raw observations, external market feeds, and order execution.
DEPENDENCY_DIRECTION: Consumes confirmed swing points and classifies their hierarchy/significance before downstream trend and break rules; it does not consume those downstream classifications.
UPSTREAM_DEPENDENCIES: Swing confirmation; 09-market-data timeframe/price observations; rulebook version.
DOWNSTREAM_CONSUMERS: Trend-state classification; BOS/CHoCH; dealing-range selection; support/resistance candidate generation.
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
DATA_OWNERSHIP: 10-market-structure owns major/minor swing significance classification. Candidate generation and confirmation are separate structure-owned responsibilities; raw observations remain 09-market-data owned.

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

# Major/Minor Swing Hierarchy Contract

## 1. Responsibility

This rule classifies already confirmed swing points into major or minor structural hierarchy. It does not detect or confirm swings and does not use downstream BOS/CHoCH results to assign the hierarchy.

## 2. Required inputs

Inputs are confirmed swing records, their timeframe/symbol context, neighboring confirmed swing sequence, freshness/provenance, and the exact rulebook version.

## 3. Classification semantics

- MAJOR: a confirmed swing that satisfies the rulebook's higher-level structural significance predicate within the declared timeframe context.
- MINOR: a confirmed swing nested within or subordinate to the applicable major structure under the rulebook's hierarchy.
- UNCLASSIFIED: evidence or hierarchy is insufficient, ambiguous, stale, or incompatible.

Major/minor classification MUST be relative to a declared timeframe and structure context. The same price pivot may be major on one timeframe and minor on another; identities must remain distinct by context.

The rulebook must explicitly define hierarchy, minimum contextual evidence, tie handling, and any distance/sequence parameters. This contract does not invent a universal candle count, percentage, ATR, or swing-distance threshold.

## 4. Invariants

- Only CONFIRMED swings may be classified.
- Classification preserves the original swing ID and confirmation lineage.
- A swing cannot be both MAJOR and MINOR in the same hierarchy context/version.
- Downstream BOS/CHoCH and trend rules cannot retroactively change the historical hierarchy classification; reassessment creates a new versioned result.
- Structural break outputs MUST NOT be inputs to this classifier, preventing a dependency cycle.

## 5. Output

The result retains swing ID, hierarchy class, timeframe/context, parent major-swing reference where applicable, evidence window, freshness/provenance, and rulebook version.

## 6. Failure behavior

Insufficient context, conflicting hierarchy, stale observations, or missing rulebook parameters yields UNCLASSIFIED. No unconfirmed candidate is promoted.

## 7. Dependency direction

confirmed swings + timeframe context + rulebook → major/minor hierarchy → trend-state / BOS/CHoCH / level rules

## 8. Required verification

Test major/minor distinction across timeframes, nested minor swings, insufficient hierarchy, ties, stale evidence, and no dependence on BOS/CHoCH.

