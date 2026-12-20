<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0207
FILE_NAME: change_of_character_rules.md
FILE_PATH: architecture/domains/10-market-structure/breaks/change_of_character_rules.md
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
PRIMARY_RESPONSIBILITY: Defines the criteria for identifying a change of character in an established directional market structure.
SCOPE: Prior confirmed structural bias, opposing structural break reference, required confirmation, CHoCH classification, and indeterminate outcomes.
OUT_OF_SCOPE: Generic BOS classification, initial trend-state vocabulary, trend-transition significance assessment, and trade/forecast decisions.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Confirmed swing hierarchy, BOS classifications, trend-state classifications, normalized price observations, and rulebook version only.
FORBIDDEN_DEPENDENCIES: External market feeds, redefining swing confirmation, intelligence-layer interpretation, order execution, and UI/drawing logic.
DEPENDENCY_DIRECTION: Consumes prior structural state and confirmed opposing break evidence to classify a CHoCH event; trend-state transition and intelligence assess consequences separately.
UPSTREAM_DEPENDENCIES: 09-market-data observations; confirmed swing and BOS rules; trend-state classification; structure evidence freshness; rulebook version.
DOWNSTREAM_CONSUMERS: Trend-state transition rules, structure event semantics, conflict handling, and 11-intelligence trend-transition assessment.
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
DATA_OWNERSHIP: 10-market-structure owns CHoCH detection and classification. 11-intelligence owns interpretation of its significance; source observations and swing facts remain separately owned.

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

# Change of Character (CHoCH) Contract

## 1. Responsibility

This contract identifies a confirmed opposing structural break against an already established directional trend. It does not independently establish a new trend or replace BOS classification.

## 2. Required inputs

Inputs are an established prior trend-state reference, its rulebook-defined protected opposing swing, a confirmed opposing break predicate, normalized visible observations, candle finality, freshness/completeness, provenance, and the active rulebook version.

The trend state and protected swing must be compatible in symbol, timeframe, and structure generation.

## 3. CHoCH predicate

- A CHoCH candidate exists only when a directional trend is already established and price challenges the protected structure in the opposing direction.
- The configured closed-candle break/acceptance condition must be satisfied before the result is confirmed.
- The protected swing selection, tolerance, acceptance window, and confirmation requirements are explicit rulebook parameters.
- A wick through the protected level without the required acceptance is not a confirmed CHoCH.
- If prior trend state is RANGE, UNKNOWN, or absent, the opposing movement is not CHoCH; it remains an unclassified structural break candidate.
- A confirmed CHoCH marks a potential structural character change, not automatic confirmation of the opposite trend.

## 4. Output and lifecycle

The output retains prior trend-state ID, protected swing ID, prior direction, opposing break direction, evidence candle IDs, confirmation window, freshness/completeness, provenance, rulebook version, and one state: CANDIDATE, CONFIRMED, INDETERMINATE, or UNAVAILABLE.

Trend-state transition is a separate consumer. It must evaluate subsequent structural evidence before establishing a new trend.

## 5. Failure behavior

No prior directional state, unconfirmed protected swing, stale/incomplete evidence, or ambiguous close/time resolution prevents confirmed CHoCH. The rule MUST NOT infer a new trend from a single wick or from an intelligence narrative.

## 6. Dependency direction

established trend + protected confirmed swing + opposing visible break evidence + rulebook → CHoCH → trend-state transition / event / conflict consumers

CHoCH does not depend on trend-state transition output, preventing a cycle.

## 7. Required verification

Test opposing break in bullish/bearish states, range/unknown state, wick-only movement, closed-candle confirmation, missing protected swing, and no automatic new-trend promotion.

