<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0231
FILE_NAME: swing_confirmation_rules.md
FILE_PATH: architecture/domains/10-market-structure/swings/swing_confirmation_rules.md
FILE_VERSION: 0.2.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: swings
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the evidence and conditions required to promote a detected swing candidate into a confirmed swing point.
SCOPE: Confirmation window, subsequent price evidence, confirmation status, candidate invalidation before confirmation, and confirmation timestamp/reference.
OUT_OF_SCOPE: Candidate generation, major/minor significance classification, and higher-level trend interpretation.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Swing candidate records, subsequent 09-market-data normalized candle/price observations, evidence freshness policy, and rulebook version only.
FORBIDDEN_DEPENDENCIES: Creating candidate pivots, confirming on incomplete future evidence, rewriting source candles, external market feeds, and order execution.
DEPENDENCY_DIRECTION: Consumes provisional swing candidates and subsequent observations; emits confirmed or rejected status while preserving the original candidate lineage.
UPSTREAM_DEPENDENCIES: Swing candidate detection; 09-market-data subsequent candle/price observations; structure evidence freshness; rulebook version.
DOWNSTREAM_CONSUMERS: Major/minor swing classification, BOS/CHoCH, trend state, dealing-range and support/resistance detection.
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
DATA_OWNERSHIP: 10-market-structure owns swing confirmation criteria and confirmed/rejected state. Candidate geometry is owned by swing detection; raw observations remain 09-market-data owned.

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

## Normative confirmation rules

1. A swing candidate is provisional evidence, not a confirmed structural point. No downstream consumer may use it as a confirmed swing.
2. Confirmation MUST use only completed, validated candle observations. A forming candle MUST NOT satisfy a confirmation condition.
3. The confirmation rule MUST define its required right-side evidence window explicitly and version that rule. A candidate MUST remain pending until the entire required window is complete and its observations pass continuity, freshness, and completeness checks.
4. The candidate's occurrence time and its confirmation time are distinct facts. Preserve both; never rewrite the occurrence time to imply that the swing was knowable earlier. Downstream consumers MUST NOT treat the swing as available before its confirmation time.
5. Preserve candidate identity and lineage through confirmation, rejection, or invalidation. The result MUST identify the evidence window and the rule version used.
6. Missing, stale, discontinuous, or unsafe observations MUST produce a pending, rejected, or indeterminate outcome according to an explicit reason. Missing candles MUST NOT be silently interpolated to complete a confirmation window.
7. Equal-price extrema and other ambiguous candidate geometries MUST follow an explicit, versioned tie policy. An implementation MUST NOT silently choose a tie behavior that is absent from the approved rulebook.
8. Confirmation MUST be deterministic for the same normalized input observations, rule version, and configuration.

## Required outcomes

The confirmation result MUST distinguish at least: confirmed, pending, rejected, invalidated-before-confirmation, and indeterminate. Each non-confirmed outcome MUST carry a machine-readable reason and preserve the original candidate reference.

## Acceptance criteria

- A candidate is never confirmed before all required subsequent evidence is complete.
- A forming candle cannot confirm a swing.
- The candidate occurrence time remains unchanged while confirmation time records when the evidence became sufficient.
- A gap, stale observation, or incomplete window cannot be treated as valid continuous evidence.
- Reprocessing identical normalized observations with the same rule version produces the same result and lineage.
- Tests cover both swing-high and swing-low candidates, boundary windows, equal extrema, missing observations, invalidation before confirmation, and confirmation-time ordering.

