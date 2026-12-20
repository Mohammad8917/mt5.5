<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0124
FILE_NAME: window_focus_policy.md
FILE_PATH: architecture/domains/05-interaction/window/window_focus_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 05-interaction
SUBDOMAIN: window
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the precondition and monitoring policy for ensuring input is directed only to the intended verified terminal window.
SCOPE: Focus acquisition requirement, focus verification, focus-loss detection, safe abort on mismatch, and revalidation before sensitive input.
OUT_OF_SCOPE: Window discovery/identity schema, target selection, OS focus API implementation, and action authorization policy.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Verified target-window selection, 07-terminal target binding, 04-platform focus/foreground interfaces, and 14-safety fail-closed authorization only.
FORBIDDEN_DEPENDENCIES: Sending input when focus is unknown/lost, forcing focus on an unverified window, direct OS focus APIs, and bypassing authorization.
DEPENDENCY_DIRECTION: Interaction verifies focus through platform interfaces before dispatch; target identity remains terminal-owned and focus primitives remain platform-owned.
UPSTREAM_DEPENDENCIES: Target window selection; 07-terminal target binding; 04-platform focus/foreground contract; 14-safety fail-closed gate.
DOWNSTREAM_CONSUMERS: All keyboard/mouse/drawing/navigation workflows and post-action verification.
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
DATA_OWNERSHIP: 05-interaction owns focus preconditions and safe-abort policy. 04-platform owns focus primitives; 07-terminal owns target identity; 14-safety owns protected-action authorization.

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

# Window Focus Policy

## 1. Responsibility

This policy defines the focus precondition and safe-abort behavior required before and during interaction with the selected terminal window. It does not discover/select windows, implement OS focus APIs, or authorize semantic actions.

## 2. Required inputs

Inputs are a selected target-window record, the matching verified 07-terminal binding, 04-platform foreground/focus observations and focus operation, desktop-session state, a bounded monotonic deadline, and the applicable 14-safety authorization outcome for the focus operation.

## 3. Focus protocol

1. Revalidate the exact selected window incarnation and its process association.
2. Confirm the desktop session is interactive and unlocked.
3. Request foreground activation through the 04-platform adapter.
4. Obtain a fresh foreground observation for the same window incarnation.
5. Proceed only when the observed foreground target exactly matches the selected target.
6. Revalidate focus immediately before every input sequence and at required sequence checkpoints.

A dispatched or accepted focus request is not proof of focus. Only a fresh foreground observation can establish FOCUSED.

## 4. Outcomes

Return one of FOCUSED, FOCUS_DENIED, TARGET_STALE, SESSION_UNAVAILABLE, AUTHORIZATION_DENIED, TIMED_OUT, or UNKNOWN. UNKNOWN is non-permissive.

## 5. Safe-abort invariant

If focus is lost, unknown, denied, or associated with a different window, no keyboard/mouse event may be dispatched. The active sequence is cancelled; the system must not redirect input to another window or retry indefinitely.

## 6. Dependency direction

selected target + 07-terminal binding + 04-platform focus/session observations + 14-safety authorization → focus verdict → input/navigation/drawing workflows

Target selection is upstream; focus policy does not feed back into target selection.

## 7. Required verification

Test successful focus observation, Windows foreground denial, focus loss between events, HWND reuse, process mismatch, locked/disconnected session, timeout, and no input after UNKNOWN.

