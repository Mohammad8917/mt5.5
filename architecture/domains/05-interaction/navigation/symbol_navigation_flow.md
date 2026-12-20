<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0117
FILE_NAME: symbol_navigation_flow.md
FILE_PATH: architecture/domains/05-interaction/navigation/symbol_navigation_flow.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 05-interaction
SUBDOMAIN: navigation
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the interaction sequence for changing the active terminal chart to a requested symbol.
SCOPE: Requested symbol validation handoff, target chart binding, symbol-switch input, cancellation, and visible symbol postcondition verification.
OUT_OF_SCOPE: Canonical symbol identity, broker symbol availability, market data acquisition, and analysis timeframe role assignment.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 07-terminal verified target binding, 06-observation visible UI evidence, 08-chart chart/symbol state, 09-market-data canonical symbol identity, 05 target/focus/keyboard-allowlist/authorization/expiry/timing/postcondition contracts, 04-platform input adapter, and 14-safety authorization only.
FORBIDDEN_DEPENDENCIES: Inventing unavailable symbols, changing broker/account state, external market feeds, order execution, and direct terminal APIs.
DEPENDENCY_DIRECTION: Interaction performs only the requested UI symbol switch; terminal owns selected symbol state and observation verifies the visible result.
UPSTREAM_DEPENDENCIES: 07-terminal verified target binding; 06-observation visible UI evidence; 08-chart current chart/symbol state; 09-market-data canonical symbol identity; 05 target/focus/keyboard allowlist/authorization/expiry/timing/postcondition; 04-platform input adapter; 14-safety authorization.
DOWNSTREAM_CONSUMERS: 08-chart symbol/timeframe observation, 09-market-data observation context, and 16-application analysis workflow.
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
DATA_OWNERSHIP: 05-interaction owns symbol-switch input sequencing. 07-terminal owns terminal selection facts; 08-chart owns visible chart identity; 09-market-data owns normalized symbol identity.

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

# Symbol Navigation Interaction Flow

## 1. Responsibility

This flow changes the active chart symbol through the verified MT5 user interface and verifies the visible result. It does not define canonical symbol identity, broker availability, market data, or analysis timeframe roles.

## 2. Preconditions

- The requested symbol is represented by a canonical 09-market-data symbol identity.
- The active terminal's UI provides positive evidence that the exact symbol is available/selectable.
- The selected terminal/chart/window identity and generation are verified.
- The current chart symbol is observed before the action.
- A registered keyboard/mouse mapping exists for the exact navigation action.
- The target is FOCUSED and 14-safety authorization/required confirmation is valid.
- The action payload binds the exact requested symbol and target chart.

A symbol that is absent, ambiguous, or only inferred from external data is rejected. No spelling/alias is guessed.

## 3. Ordered sequence

1. Validate canonical symbol identity and UI availability evidence.
2. Capture the pre-action chart state and bind the current symbol/chart generation.
3. Select/focus the exact terminal window and chart context.
4. Obtain exact-action authorization and validate expiry.
5. Execute the registered UI selection sequence through 04-platform input dispatch.
6. Capture fresh post-action evidence.
7. Verify through 08-chart that the displayed symbol exactly matches the requested canonical identity and the chart target/generation remains correct.

## 4. Completion semantics

Return VERIFIED_CHANGED, VERIFIED_UNCHANGED, REJECTED_UNAVAILABLE, FAILED, or UNKNOWN. Only VERIFIED_CHANGED proves a symbol switch. Dispatch acceptance is not success.

## 5. Failure behavior

Unavailable symbol, alias ambiguity, focus loss, stale target, expired grant, timeout, or partial/unknown dispatch stops the flow. Do not try another spelling or switch to a similar symbol automatically.

## 6. Dependency direction

09 canonical symbol + 07 terminal availability + 08 chart state + 14 grant + 05/04 input boundary → symbol navigation → 08 visible symbol verification → 09 observation context / 16 workflow

## 7. Required verification

Test available/unavailable symbol, alias ambiguity, exact visible symbol, target mismatch, focus loss, partial dispatch, and no inferred symbol fallback.

