<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0206
FILE_NAME: breakout_false_breakout_classification_rules.md
FILE_PATH: architecture/domains/10-market-structure/breaks/breakout_false_breakout_classification_rules.md
FILE_VERSION: 0.3.2
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: breaks
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the classification criteria distinguishing a sustained breakout from a failed or false breakout around a qualified reference level.
SCOPE: Classification of the post-attempt outcome around a qualified reference level as sustained, failed/returned, or indeterminate.
OUT_OF_SCOPE: Initial break-attempt detection and identity; structural BOS confirmation; CHoCH meaning; initial level discovery; raw price observation ownership; trading action selection.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Canonical break-attempt evidence, 09-market-data normalized candle/price observations, qualified level and swing references, level reaction/retest evidence, structure invalidation, and rulebook version only.
FORBIDDEN_DEPENDENCIES: External market feeds, hidden order-book claims, order execution, position sizing, and chart presentation implementation.
DEPENDENCY_DIRECTION: Consumes an already identified break attempt and classifies its subsequent visible outcome; it does not own initial level discovery or BOS semantics.
UPSTREAM_DEPENDENCIES: break_attempt_detection_rules.md; 09-market-data candle/price observations; support/resistance and level-retest evidence; structure evidence freshness; rulebook version.
DOWNSTREAM_CONSUMERS: Structure conflict handling, trend transition classification, liquidity sweep interpretation, and 11-intelligence.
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
DATA_OWNERSHIP: 10-market-structure breakout classification owns follow-through and failed/sustained outcome only. break_attempt_detection_rules.md owns initial attempt identity/crossing evidence; BOS owns structural swing-break confirmation; source observations and level identity remain separately owned.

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

## Normative breakout-outcome boundary rules

1. This document owns the classification of what happens after a qualified break attempt around a reference level: sustained continuation, failed/returned outcome, or indeterminate.
2. The break-attempt identity, target level identity, direction, source candle evidence, and observation window MUST be consumed from break_attempt_detection_rules.md and its source references. This document MUST NOT silently create a second level identity or redefine source price observations.
3. The classification MUST distinguish the canonical initial attempt evidence from subsequent follow-through and return/rejection evidence. It MUST NOT redetect or assign a second attempt identity. An initial excursion alone MUST NOT be labelled a sustained breakout.
4. For a structural swing reference, BOS confirmation is independently owned by break_of_structure_rules.md. This classifier MAY consume the BOS result as context but MUST NOT duplicate its structural eligibility or completed-candle confirmation decision.
5. A single price episode MAY produce both a BOS event and a breakout-outcome event. They MUST retain distinct event types and share the same underlying source-event/subject references.
6. A failed/returned breakout outcome MUST NOT retroactively erase a confirmed BOS. Any later structural invalidation or reversal requires its own canonical event/rule.
7. The result MUST distinguish sustained, failed/returned, and indeterminate, preserve observation-window bounds and rule version, and retain all source evidence references.
8. This classifier MUST NOT select trades, positions, stop-loss, take-profit, or chart annotations.

## Acceptance criteria

- An initial excursion without required follow-through cannot be classified as sustained.
- BOS structural confirmation is consumed rather than reimplemented.
- A failed breakout remains a separate outcome and cannot rewrite BOS.
- Non-structural reference-level break attempts can be classified without being mislabelled BOS.
- Missing/stale follow-through evidence yields indeterminate.
- Tests cover sustained, failed/returned, ambiguous, gap, stale, and incomplete observation windows.
