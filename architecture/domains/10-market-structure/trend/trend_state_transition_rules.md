<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0235
FILE_NAME: trend_state_transition_rules.md
FILE_PATH: architecture/domains/10-market-structure/trend/trend_state_transition_rules.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: trend
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines legal transitions between previously classified trend states and the structural evidence required for each transition.
SCOPE: Trend-state transition graph, transition preconditions, confirmation evidence, transition identity, and historical transition semantics.
OUT_OF_SCOPE: Initial trend-state classification, trend invalidation criteria, and intelligence-level significance assessment.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Current trend-state classification, trend invalidation verdicts, confirmed swing/BOS/CHoCH outputs, and rulebook version only.
FORBIDDEN_DEPENDENCIES: Changing trend state without confirmed structural evidence, reimplementing trend detection, external market feeds, and trade execution.
DEPENDENCY_DIRECTION: Consumes current trend state and newly classified structural facts to emit a state transition; intelligence interprets its consequences separately.
UPSTREAM_DEPENDENCIES: Trend-state classification; trend invalidation; confirmed swing/BOS/CHoCH outputs; rulebook version.
DOWNSTREAM_CONSUMERS: Structure event semantics, 11-intelligence trend-transition assessment, timeframe synthesis, and application analysis workflows.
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
DATA_OWNERSHIP: 10-market-structure owns trend-state transition rules and transition records. 11-intelligence owns interpretation of transition significance; source structure facts remain owned by detection rules.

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

# Trend-State Transition Contract

## 1. Responsibility

This contract governs legal transitions between established trend states. It compares a prior state with a separately classified new state and its invalidation/transition evidence; it does not detect swings or classify trend direction itself.

## 2. Required inputs

Inputs are:
- prior trend-state identity/value;
- newly evaluated trend-state classification from confirmed swing hierarchy;
- prior-state invalidation verdict;
- relevant confirmed BOS/CHoCH evidence;
- symbol/timeframe context, freshness, completeness, provenance, and rulebook version.

All inputs must refer to the same symbol/timeframe lineage and compatible rulebook versions.

## 3. Transition outcomes

Return exactly one:
- INITIALIZED: no prior state exists and a new directional/range state is established by the trend classifier.
- UNCHANGED: prior state remains valid and the new classification agrees.
- TRANSITION_PENDING: CHoCH or invalidation evidence suggests change, but the new state is not yet independently established.
- TRANSITION_CONFIRMED: prior state is invalidated and the new classification establishes a different state under the active rulebook.
- UNKNOWN: required evidence is stale, incomplete, conflicting, or incompatible.

A confirmed CHoCH alone MUST NOT automatically establish the opposite trend. A new trend state requires the new classification and the rulebook's transition prerequisites. No direct BULLISH-to-BEARISH or BEARISH-to-BULLISH shortcut may bypass the required evidence.

## 4. Legal state graph

The allowed states are BULLISH, BEARISH, RANGE, and UNKNOWN. The active rulebook defines legal transitions among them and the required evidence. UNKNOWN is not a directional state and cannot be treated as confirmation of either direction.

If the prior state is invalidated but the new classification is RANGE or UNKNOWN, the result is TRANSITION_PENDING or UNKNOWN rather than a fabricated opposite trend.

## 5. Output and historical semantics

The transition record retains prior state ID/value, new state ID/value where established, invalidation verdict, BOS/CHoCH evidence IDs, transition outcome, observation window, freshness/provenance, and rulebook version.

Transitions are immutable historical records. A later transition creates a new record; it does not rewrite the prior state or prior transition.

## 6. Failure behavior

Missing prior state, unresolved new classification, invalidation UNKNOWN, stale evidence, or rulebook incompatibility prevents TRANSITION_CONFIRMED. No wall-clock delay or narrative interpretation substitutes for structural evidence.

## 7. Dependency direction

prior trend state + new swing-derived classification + invalidation + BOS/CHoCH evidence + rulebook → trend-state transition → structure event / 11-intelligence / application consumers

Trend classification does not depend on transition output, preventing a cycle.

## 8. Required verification

Test initialization, unchanged state, pending CHoCH, invalidation without opposite trend, confirmed directional transition, range transition, stale evidence, and historical immutability.

