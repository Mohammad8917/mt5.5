<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0115
FILE_NAME: mouse_action_allowlist.md
FILE_PATH: architecture/domains/05-interaction/input/mouse_action_allowlist.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 05-interaction
SUBDOMAIN: input
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the explicit mouse action vocabulary that interaction workflows are permitted to request.
SCOPE: Approved pointer movement, click/drag/scroll action identifiers, coordinate/button parameter constraints, prohibited mouse actions, and controlled allowlist change requirements.
OUT_OF_SCOPE: Keyboard permissions, authorization policy, coordinate mapping, and mouse injection implementation.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 14-safety prohibited-action policy, 03-contracts authorized-action/action identity contracts, 04-platform input dispatch primitives, and 08-chart time-price coordinate mapping only.
FORBIDDEN_DEPENDENCIES: Unlisted button/action combinations, one-click trading/order controls, unverified coordinate targets, direct injection APIs, and treating allowlist membership as authorization.
DEPENDENCY_DIRECTION: Workflows may request only allowlisted mouse actions using current verified coordinates and must still obtain action-specific safety authorization; platform performs injection.
UPSTREAM_DEPENDENCIES: 14-safety prohibited-action policy; 03-contracts authorized-action/action identity; 04-platform input-device adapter; 08-chart time-price coordinate mapping.
DOWNSTREAM_CONSUMERS: Navigation/drawing/focus workflows and validation.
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
DATA_OWNERSHIP: 05-interaction owns mouse action vocabulary and allowlist. 14-safety owns prohibited-action policy; 08-chart owns coordinates; 04-platform owns mouse injection.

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

# Mouse Action Allowlist

## 1. Responsibility

This allowlist defines the semantic mouse actions permitted for interaction workflows. It does not own screen geometry, authorization, or native mouse injection.

## 2. Permitted action classes

Only explicitly registered, tested actions are permitted:
- pointer movement within a verified chart viewport;
- chart-canvas click for an allowlisted navigation/selection purpose;
- bounded chart drag/pan;
- chart zoom/scroll where supported by the active workflow;
- selection, creation, update, or removal of approved chart drawing objects through the 13-drawing proposal/lifecycle path.

Each action declares its purpose and exact target region. Generic click-anywhere or drag-anywhere operations are not permitted.

## 3. Prohibited targets and actions

The allowlist MUST reject:
- clicks or drags in one-click trading, order entry, buy/sell, close/modify order, pending-order, lot-size, or trade-panel controls;
- unverified screen coordinates or coordinates from an obsolete chart/viewport generation;
- actions outside the verified chart canvas when the action is chart-scoped;
- unregistered button combinations, macros, or gestures with unknown effects.

Order execution remains prohibited regardless of target focus or authorization.

## 4. Coordinate requirements

Every chart-coordinate action must consume a current 08-chart time-price coordinate mapping and viewport/geometry generation. Coordinates declare their coordinate space and must be revalidated against current geometry before dispatch. A stale mapping is rejected; no coordinate is guessed from a prior screenshot.

## 5. Authorization separation

Allowlist membership is necessary but not sufficient. The workflow must obtain an exact-action authorization and any required human confirmation. The platform adapter receives only the resulting authorized-action exchange.

## 6. Failure behavior

Unknown target region, stale geometry, mapping uncertainty, prohibited trade-control region, unsupported button gesture, or missing authorization blocks dispatch.

## 7. Dependency direction

14-safety prohibited policy + 03 action identity + 04 input primitives + 08 coordinate mapping → 05 mouse allowlist → interaction workflow → authorized-action exchange → 04 dispatch

## 8. Required verification

Test chart-canvas boundaries, stale coordinates, DPI/scale changes, prohibited trade-panel regions, unknown gestures, drawing-object workflows, and authorization separation.

