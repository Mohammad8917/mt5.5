<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0220
FILE_NAME: support_resistance_role_reversal_rules.md
FILE_PATH: architecture/domains/10-market-structure/levels/support_resistance_role_reversal_rules.md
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
PRIMARY_RESPONSIBILITY: Defines when an established support or resistance level changes to the opposite structural role after a confirmed break and qualifying retest.
SCOPE: Prior level role, confirmed break prerequisite, retest/reaction evidence, role transition state, and reversal invalidation.
OUT_OF_SCOPE: Initial level detection, breakout-versus-false-breakout classification, and trade-entry decisions.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Qualified support/resistance identity from strength assessment, BOS and breakout classification, level-touch/reaction/retest outputs, and structure evidence freshness only.
FORBIDDEN_DEPENDENCIES: Changing level identity without evidence, inferring reversal from a single touch, external market feeds, order execution, and chart UI implementation.
DEPENDENCY_DIRECTION: Consumes established level and independently classified break/retest evidence to determine role transition; does not detect the initial level or the breakout itself.
UPSTREAM_DEPENDENCIES: Support/resistance candidate generation and strength/qualification; BOS/breakout classification; level touch, reaction, and retest evidence; freshness policy.
DOWNSTREAM_CONSUMERS: Structure conflict handling, 11-intelligence interpretation, and 13-drawing proposal consumers.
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
DATA_OWNERSHIP: 10-market-structure owns support/resistance role-reversal criteria and transition state. Initial level identity and raw price observations remain separately owned.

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

# Support/Resistance Role-Reversal Contract

## 1. Responsibility

This rule determines whether an already qualified support/resistance level has changed its structural role after a confirmed break and a distinct qualifying retest. It does not detect levels or classify the original break.

## 2. Required inputs

Inputs are an immutable qualified-level identity and prior role, confirmed break/BOS evidence, distinct retest result, subsequent reaction evidence, freshness/provenance, and the active rulebook version.

## 3. Role transition

A role reversal may be confirmed only when:
- the prior level was QUALIFIED;
- a valid break in the direction required by the rulebook is confirmed;
- price subsequently separates from the level and produces a distinct retest;
- the retest outcome and reaction evidence satisfy the versioned role-hold criteria;
- all observations are fresh, complete, same-symbol/timeframe, and traceable.

A resistance-to-support transition and support-to-resistance transition are separate directional cases. A break alone, one touch, or a single wick MUST NOT establish role reversal.

The required separation, retest window, tolerance, close/acceptance predicate, and reaction criteria are explicit rulebook parameters. This contract defines no universal thresholds.

## 4. Outcomes and identity

Return one of CANDIDATE, CONFIRMED_ROLE_REVERSAL, REJECTED, PENDING, AMBIGUOUS, or UNAVAILABLE.

The output preserves the original qualified-level ID and role, new role, break ID, retest ID, reaction ID, observation window, freshness/provenance, and rulebook version. Role change creates a new immutable state/transition record; it does not rewrite the original level or historical interactions.

## 5. Failure behavior

Missing qualified-level status, no confirmed break, no distinct retest, stale evidence, or ambiguous response prevents CONFIRMED_ROLE_REVERSAL. The system MUST NOT promote a candidate level directly to a reversed qualified level.

## 6. Dependency direction

qualified level + confirmed break + retest + reaction + freshness + rulebook → role-reversal transition → downstream level consumers / 11-intelligence

This rule does not feed back into candidate generation or initial strength qualification.

## 7. Required verification

Test both role directions, break without retest, continuous contact, wick-only retest, stale evidence, and preservation of original level identity.

