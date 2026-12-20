<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0119
FILE_NAME: zoom_navigation_flow.md
FILE_PATH: architecture/domains/05-interaction/navigation/zoom_navigation_flow.md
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
PRIMARY_RESPONSIBILITY: Defines the interaction sequence for changing chart magnification/zoom through explicitly permitted user-interface controls.
SCOPE: Zoom intent, target chart binding, bounded zoom input, cancellation, and post-zoom verification handoff.
OUT_OF_SCOPE: Viewport fit/recenter decision policy, chart zoom state schema, price-axis scale mode, and coordinate transformation.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 07-terminal verified target, 08-chart zoom/scale/viewport state, 05 target/focus/mouse-keyboard allowlists/authorization/expiry/timing/postcondition contracts, 04-platform input adapter, 06-observation capture, and 14-safety authorization only.
FORBIDDEN_DEPENDENCIES: Changing symbol/timeframe, selecting market-analysis targets, direct chart-state mutation, and platform input implementation internals.
DEPENDENCY_DIRECTION: Interaction issues approved zoom input and requests verification; 08-chart owns zoom state and dependent geometry/range recalculation.
UPSTREAM_DEPENDENCIES: 07-terminal verified target; 08-chart zoom/scale/viewport state; 05 target/focus/allowlists/authorization/expiry/timing/postcondition; 04-platform input adapter; 06-observation capture; 14-safety authorization.
DOWNSTREAM_CONSUMERS: 08-chart zoom/viewport generation and visible ranges, 06-observation post-action capture, and application chart maintenance.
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
DATA_OWNERSHIP: 05-interaction owns zoom input sequencing. 08-chart owns zoom/scale/viewport state and recalculation semantics; platform owns injection.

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

# Chart Zoom Navigation Flow

## 1. Responsibility

This flow changes chart magnification through an explicitly permitted MT5 UI control and verifies the resulting viewport. It does not decide the desired zoom level, fit/recenter policy, or price-axis scale mode.

## 2. Preconditions

The target chart/window and generation are verified and focused. Current symbol, timeframe, viewport, zoom state, and price-axis scale mode are observed. The requested zoom direction/step is within an approved bounded profile. A registered input mapping and exact 14-safety authorization are available.

## 3. Ordered sequence

1. Capture current chart/viewport state and geometry generation.
2. Validate the requested zoom operation against the approved profile.
3. Revalidate target/focus and authorization expiry.
4. Dispatch the registered zoom input through the 04-platform adapter.
5. Capture fresh post-action evidence and verify the new zoom/visible-range state through 08-chart.
6. Confirm symbol, timeframe, and price-axis scale mode remain unchanged unless the explicit action contract states otherwise.

## 4. Invariants

Zoom MUST NOT change symbol or timeframe. It MUST NOT silently toggle a different price-scale mode. Coordinate mappings from the prior viewport become stale after zoom and must be recomputed before any subsequent chart-coordinate action.

## 5. Outcomes

Return VERIFIED_CHANGED, VERIFIED_UNCHANGED, REJECTED_OUT_OF_PROFILE, FAILED, or UNKNOWN. Only fresh 08-chart verification proves the zoom state changed.

## 6. Failure behavior

Focus loss, target change, stale geometry, expired authorization, unsupported zoom control, or partial/unknown dispatch stops the flow. Do not repeat zoom blindly because the first input may have taken effect.

## 7. Dependency direction

08 current chart/viewport + approved zoom intent + 14 grant + 05/04 input boundary → zoom navigation → 06 evidence / 08 viewport verification

## 8. Required verification

Test zoom-in/out, bounds, stale geometry invalidation, symbol/timeframe preservation, scale-mode preservation, focus loss, and partial dispatch.

