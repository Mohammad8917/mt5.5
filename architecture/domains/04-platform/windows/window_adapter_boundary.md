<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0105
FILE_NAME: window_adapter_boundary.md
FILE_PATH: architecture/domains/04-platform/windows/window_adapter_boundary.md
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
PRIMARY_RESPONSIBILITY: Defines the Windows adapter contract for discovering, inspecting, identifying, and controlling the foreground/focus state of native application windows.
SCOPE: Window enumeration within approved scope, HWND identity, process association, title/visibility/geometry observations, focus/foreground operations, and native failure mapping.
OUT_OF_SCOPE: Process launch/termination, monitor topology, screen pixel capture, keyboard/mouse injection, and terminal-specific target selection policy.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Windows OS/window APIs, 04-platform process adapter references, desktop-session constraints, display metadata adapter, and platform resource lifecycle only.
FORBIDDEN_DEPENDENCIES: Market analysis, chart geometry semantics, OCR, domain business state, and direct application interaction workflow implementation.
DEPENDENCY_DIRECTION: Adapter exposes native window facts and focus primitives through platform-neutral contracts; 07-terminal verifies terminal association and 05-interaction decides when focus is required.
UPSTREAM_DEPENDENCIES: Windows OS support policy; 04-platform process adapter; 04-platform desktop-session constraints; 04-platform display metadata adapter; 04-platform platform resource lifecycle.
DOWNSTREAM_CONSUMERS: 07-terminal window identity/binding; 05-interaction target selection/focus; 06-observation capture targeting; application runtime.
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
DATA_OWNERSHIP: 04-platform owns native Windows window adapter behavior and raw HWND/geometry/focus facts. 07-terminal owns terminal-to-window binding; 05-interaction owns focus workflow policy.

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

# Windows Window Adapter Contract

## 1. Responsibility

This contract defines the Windows adapter boundary for discovering and inspecting native windows and performing a narrowly scoped foreground/focus operation when requested by the interaction layer. It owns raw HWND/window facts and native adapter outcomes; it does not own interaction workflow policy or input dispatch.

## 2. Window incarnation and identity

An HWND is a reusable operating-system handle and MUST NOT be treated as a durable window identity by itself.

A window observation MUST include:
- the observed HWND as an ephemeral native handle;
- the exact process-incarnation reference associated with the window;
- an observation/incarnation reference scoped to the observation;
- visibility and enabled-state facts;
- observed title metadata, subject to privacy minimization;
- geometry in a declared coordinate space;
- observation time and freshness information.

If the HWND cannot be correlated to an exact process incarnation, the window association is UNKNOWN. Reuse of the same HWND after destruction MUST be treated as a new window incarnation.

## 3. Observation operations

The adapter exposes bounded operations to enumerate windows within an approved scope and inspect one exact observed window incarnation. It reports process association, visibility, enabled state, foreground status, title metadata, and geometry without interpreting chart or market semantics.

Geometry MUST declare whether coordinates are physical pixels or logical/DPI-scaled units. The adapter MUST NOT silently mix coordinate spaces. Display topology and DPI facts are supplied by the separate display metadata adapter.

## 4. Foreground/focus operation

The adapter may expose a focus/foreground request only for a window reference supplied by 05-interaction after 07-terminal target binding has been verified.

Immediately before the native operation, the adapter MUST revalidate:
- the HWND still identifies the same window incarnation;
- the window remains associated with the bound process incarnation;
- the target is not destroyed or otherwise invalid;
- the desktop session is interactive and permitted by platform constraints.

The adapter reports the native result and a subsequent foreground observation. A request being dispatched or accepted MUST NOT be reported as proof that the window became foreground. Windows may deny foreground activation; such denial is an explicit outcome.

This adapter MUST NOT synthesize keyboard or mouse input. Input dispatch belongs to the separate input-device adapter and 05-interaction workflow, subject to 14-safety authorization.

## 5. Inputs and outputs

Inputs are an approved window-discovery scope, an exact window-incarnation reference, or a focus request tied to a verified terminal target binding.

Outputs are immutable window observations and explicit outcomes such as FOUND, NOT_FOUND, DESTROYED, ACCESS_DENIED, FOCUS_GRANTED, FOCUS_DENIED, STALE_TARGET, and UNKNOWN where applicable.

## 6. Failure behavior and privacy

Destroyed/reused HWNDs, process association changes, locked/disconnected desktop sessions, access denial, DPI/geometry uncertainty, and foreground-lock denial MUST remain distinguishable. The adapter MUST NOT retry indefinitely or report focus success without a fresh foreground observation.

Window titles and geometry can expose user activity or private content. Collect only what is required for target verification; redact or omit full titles from routine logs and persisted diagnostics unless separately approved.

## 7. Dependency direction

`Windows window APIs + process adapter references + desktop-session constraints → 04-platform window observations/focus primitive → 07-terminal binding / 05-interaction focus workflow / 06-observation capture targeting`

The adapter MUST NOT depend on chart geometry semantics, OCR, market analysis, or application-private workflow state.

## 8. Required verification

Verify HWND reuse, destroyed windows, process/window mismatch, stale target rejection, desktop lock/disconnect, foreground activation denial, coordinate-space/DPI declaration, no input dispatch from this adapter, and privacy-safe diagnostics.

