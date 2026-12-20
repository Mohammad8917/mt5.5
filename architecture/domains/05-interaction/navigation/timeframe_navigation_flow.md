<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0118
FILE_NAME: timeframe_navigation_flow.md
FILE_PATH: architecture/domains/05-interaction/navigation/timeframe_navigation_flow.md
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
PRIMARY_RESPONSIBILITY: Defines the interaction sequence for changing the active chart to a requested timeframe interval.
SCOPE: Timeframe request validation handoff, target chart binding, timeframe-switch input, cancellation, and visible timeframe postcondition verification.
OUT_OF_SCOPE: Supported timeframe catalogue ownership, timeframe role assignment, market data semantics, and chart viewport/zoom policy.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 07-terminal verified target binding, 06-observation visible UI evidence, 08-chart chart/timeframe state, 09-market-data timeframe identity, 05 target/focus/keyboard-allowlist/authorization/expiry/timing/postcondition contracts, 04-platform input adapter, and 14-safety authorization only.
FORBIDDEN_DEPENDENCIES: Inventing unsupported intervals, altering symbol selection, market interpretation, order execution, and direct terminal APIs.
DEPENDENCY_DIRECTION: Interaction performs the requested timeframe UI switch; chart/terminal state owners publish the resulting selection and market-data observes its time context.
UPSTREAM_DEPENDENCIES: 07-terminal verified target binding; 06-observation visible UI evidence; 08-chart current chart/timeframe state; 09-market-data timeframe identity; 05 target/focus/keyboard allowlist/authorization/expiry/timing/postcondition; 04-platform input adapter; 14-safety authorization.
DOWNSTREAM_CONSUMERS: 08-chart timeframe/viewport state, 09-market-data time context, and 16-application multi-timeframe workflow.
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
DATA_OWNERSHIP: 05-interaction owns timeframe-switch input sequencing. 08-chart owns visible chart timeframe state; 09-market-data owns timeframe semantics; 11-intelligence owns analysis roles.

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

# Timeframe Navigation Interaction Flow

## 1. Responsibility

This flow changes the active chart timeframe through the verified MT5 user interface and verifies the visible result. It does not own timeframe identity, supported interval catalogues, or analysis-role assignment.

## 2. Preconditions

- Requested interval has a canonical 09-market-data timeframe identity.
- The active terminal/UI positively exposes the exact requested interval as supported.
- Current symbol, chart identity, terminal generation, and timeframe are observed.
- Target window/chart is verified and FOCUSED.
- A registered keyboard/mouse mapping exists for the requested interval.
- 14-safety authorization/required confirmation is valid and bound to the exact target/action.

Unsupported or unobserved intervals are rejected. The workflow MUST NOT invent a custom interval or substitute a nearby interval.

## 3. Ordered sequence

1. Validate requested timeframe identity and terminal capability evidence.
2. Capture pre-action chart state, including current symbol and timeframe.
3. Select/focus the exact terminal window/chart.
4. Obtain authorization and validate expiry.
5. Dispatch the registered timeframe-selection UI sequence.
6. Capture fresh post-action evidence.
7. Verify through 08-chart that the exact requested timeframe is displayed and the symbol/terminal generation did not change.

## 4. Completion semantics

Return VERIFIED_CHANGED, VERIFIED_UNCHANGED, REJECTED_UNSUPPORTED, FAILED, or UNKNOWN. Only VERIFIED_CHANGED proves a timeframe switch. A nearby interval is never accepted as equivalent.

## 5. Failure behavior

Unsupported interval, focus loss, target mismatch, expired grant, stale capture, or partial/unknown dispatch stops the flow. Do not retry with another interval automatically.

## 6. Dependency direction

09 timeframe identity + 07 terminal capability + 08 chart state + 14 grant + 05/04 input boundary → timeframe navigation → 08 visible timeframe verification → 09 observation context / 16 multi-timeframe workflow

## 7. Required verification

Test every supported interval, unsupported interval rejection, exact displayed timeframe, preserved symbol, focus loss, and no substitution.

