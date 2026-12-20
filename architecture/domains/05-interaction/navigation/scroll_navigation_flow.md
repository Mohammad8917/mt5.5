<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0116
FILE_NAME: scroll_navigation_flow.md
FILE_PATH: architecture/domains/05-interaction/navigation/scroll_navigation_flow.md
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
PRIMARY_RESPONSIBILITY: Defines the interaction sequence for scrolling the active chart viewport within its current symbol and timeframe.
SCOPE: Scroll intent, target chart binding, direction/extent input, cancellation, and post-scroll state verification handoff.
OUT_OF_SCOPE: Symbol/timeframe switching, zoom-level changes, viewport fit/recenter policy, and chart state model ownership.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 07-terminal verified target, 08-chart viewport/scroll state, 05 target/focus/mouse-keyboard allowlists/authorization/expiry/timing/postcondition contracts, 04-platform input adapter, 06-observation capture, and 14-safety authorization only.
FORBIDDEN_DEPENDENCIES: Market interpretation, direct chart-state mutation, drawing lifecycle, and platform input implementation internals.
DEPENDENCY_DIRECTION: Interaction submits approved scroll input to the platform and requests fresh chart verification; 08-chart owns resulting viewport state.
UPSTREAM_DEPENDENCIES: 07-terminal verified target; 08-chart viewport/scroll state; 05 target/focus/allowlists/authorization/expiry/timing/postcondition; 04-platform input adapter; 06-observation capture; 14-safety authorization.
DOWNSTREAM_CONSUMERS: 08-chart viewport state, 06-observation post-action capture, and 16-application chart workflow.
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
DATA_OWNERSHIP: 05-interaction owns scroll input sequencing. 08-chart owns viewport state/semantics; 04-platform owns input injection.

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

# Chart Scroll Navigation Flow

## 1. Responsibility

This flow moves the active chart viewport through an explicitly permitted MT5 UI scroll action. It does not change symbol/timeframe, choose zoom, or infer market data outside the visible chart.

## 2. Preconditions

The exact chart/window/terminal generation is verified and focused. Current symbol, timeframe, viewport boundaries, scroll mode, and geometry generation are observed. Requested direction/extent is bounded by an approved navigation profile. The mouse/keyboard mapping and exact 14-safety authorization are valid.

## 3. Ordered sequence

1. Capture the current chart snapshot and visible time/price ranges.
2. Validate scroll direction/extent and ensure the request is chart-scoped.
3. Revalidate target/focus, session state, and authorization expiry.
4. Dispatch the registered scroll/pan input through the 04-platform adapter.
5. Capture fresh evidence and verify the resulting viewport through 08-chart.
6. Recompute coordinate mapping before any subsequent chart-coordinate action.

## 4. Invariants

Scroll MUST preserve symbol and timeframe. It MUST NOT be interpreted as zoom or price-scale change. Data outside the newly observed visible viewport remains unavailable until it is actually rendered and captured; no external or hidden history is substituted.

## 5. Outcomes

Return VERIFIED_CHANGED, VERIFIED_UNCHANGED, REJECTED_OUT_OF_PROFILE, FAILED, or UNKNOWN. Only fresh viewport verification proves the scroll result.

## 6. Failure behavior

Focus loss, target mismatch, stale viewport, expired grant, partial/unknown dispatch, or incomplete capture stops the flow. Do not repeat scroll blindly; reconcile current viewport first.

## 7. Dependency direction

08 current viewport + approved scroll intent + 14 grant + 05/04 input boundary → scroll navigation → 06 evidence / 08 viewport verification

## 8. Required verification

Test both directions, bounded extent, symbol/timeframe preservation, no zoom side effect, newly loaded visible evidence, stale mapping, focus loss, and partial dispatch.

