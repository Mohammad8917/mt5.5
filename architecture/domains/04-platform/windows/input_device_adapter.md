<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0102
FILE_NAME: input_device_adapter.md
FILE_PATH: architecture/domains/04-platform/windows/input_device_adapter.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 04-platform
SUBDOMAIN: windows
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the Windows adapter contract for issuing explicitly authorized keyboard and mouse input events to a verified foreground target.
SCOPE: Input event normalization, supported device capabilities, target/focus preconditions, dispatch result, and native input failure mapping.
OUT_OF_SCOPE: Action allowlist policy, authorization, human confirmation, interaction workflow sequencing, and chart coordinate mapping.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03-contracts authorized-action exchange, 04-platform window/focus adapter, desktop-session constraints, monotonic clock/deadline primitives, and platform resource lifecycle only.
FORBIDDEN_DEPENDENCIES: Unapproved input injection, order/trade shortcuts, direct domain logic, market analysis, and bypassing focus/authorization checks.
DEPENDENCY_DIRECTION: Adapter performs only the exact low-level input payload bound to an authorized-action exchange; 05-interaction decides the workflow and 14-safety controls permission without the platform adapter importing either workflow.
UPSTREAM_DEPENDENCIES: 03-contracts authorized-action exchange; 04-platform window/focus adapter; desktop-session constraints; monotonic clock/deadline; platform resource lifecycle.
DOWNSTREAM_CONSUMERS: 05-interaction navigation/drawing/focus workflows and post-action verification.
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
DATA_OWNERSHIP: 04-platform owns Windows input injection adapter and native result semantics. 05-interaction owns permitted action vocabulary/workflow; 14-safety owns authorization.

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

# Windows Input Dispatch Adapter Contract

## 1. Responsibility

This contract defines the low-level Windows keyboard/pointer event dispatch boundary. It accepts only an exact input payload already bound to an authorized-action exchange. It does not own semantic action allowlists, human confirmation, authorization policy, chart coordinate mapping, or interaction workflow sequencing.

## 2. Typed request semantics

A dispatch request MUST reference:
- one immutable 03-contracts authorized-action exchange;
- the exact platform window reference and window incarnation;
- one bounded ordered sequence of normalized input primitives;
- the payload reference that is identical to the authorized-action payload;
- a monotonic deadline and cancellation reference;
- a unique dispatch/request identity.

The normalized primitive vocabulary is limited to key-down, key-up, pointer-move, pointer-button-down, pointer-button-up, and wheel events. Each primitive declares its key/button identifier, coordinate space where applicable, and event order. The adapter MUST NOT accept arbitrary executable payloads, scripts, or unbounded native message sequences.

The authorized-action exchange must be GRANTED, unexpired, unrevoked, and bound to the exact target and payload. The adapter MUST reject a missing or mismatched exchange. It does not issue authorization or human confirmation.

## 3. Preconditions

Before the first event and before any subsequent event after a focus/session interruption, the adapter MUST verify:
- the target window reference still identifies the same window incarnation;
- the target process/window association remains valid;
- the target is foreground and enabled;
- the desktop session is interactive and unlocked;
- the authorization exchange remains valid;
- the monotonic deadline has not expired;
- cancellation has not been requested.

A target mismatch, focus loss, locked/disconnected session, expiry, or cancellation stops the sequence immediately. The adapter MUST NOT redirect remaining events to another window.

## 4. Dispatch and result semantics

The adapter reports one explicit result:
- DISPATCHED: all requested primitives were accepted by the native dispatch mechanism.
- PARTIAL: only a prefix was dispatched before interruption/failure; the exact last completed event index is reported.
- REJECTED: preconditions or authorization-envelope validation failed before dispatch.
- FAILED: native dispatch failed with a known failure outcome.
- UNKNOWN: the adapter cannot establish which events reached the target.

DISPATCHED proves dispatch acceptance only. It does not prove that MT5 applied the intended state change. 05-interaction must verify the action-specific postcondition using fresh 06-observation evidence.

## 5. Safety and prohibited operations

The adapter MUST NOT expose an unrestricted input-injection API that bypasses the authorized-action exchange. It MUST NOT synthesize or issue order-execution actions. The 14-safety prohibited-action policy remains authoritative; a grant cannot override a prohibited action.

The adapter does not interpret chart semantics or decide whether a key/mouse gesture is allowed for a workflow. 05-interaction validates semantic action allowlists and constructs the exact authorized payload before dispatch.

## 6. Concurrency, cancellation, and resource lifecycle

Input sequences for one target are serialized. Overlapping sequences, stale queued events, and replay after an UNKNOWN/PARTIAL outcome are rejected unless a new authorized action is issued. Every wait is bounded by the monotonic deadline. Native handles/resources are released on every terminal outcome.

A PARTIAL or UNKNOWN result MUST NOT be retried automatically because the prior sequence may have changed the target state.

## 7. Dependency direction

03-contracts authorized-action exchange + 04-platform window/focus/session/clock primitives → Windows input dispatch adapter → 05-interaction postcondition verification

The adapter does not depend on 05-interaction allowlist/workflow modules or 07-terminal binding internals.

## 8. Required verification

Test missing/expired/revoked/mismatched authorization, wrong target incarnation, focus loss, locked session, cancellation between events, deadline expiry, partial dispatch, unknown native outcome, event ordering, sequence serialization, and prohibition on dispatch without an authorized-action exchange.

