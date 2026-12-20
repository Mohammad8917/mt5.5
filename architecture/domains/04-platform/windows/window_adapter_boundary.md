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
PUBLIC_INTERFACES: WindowsWindowAdapter.enumerate(scope, deadline) → WindowEnumerationResult; inspect(window_ref, deadline) → WindowInspectionResult; set_foreground(window_ref, authorization_ref, deadline) → FocusOperationResult; verify_foreground(window_ref, deadline) → FocusObservationResult.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Approved desktop-session scope; opaque window-incarnation reference; associated process-incarnation reference; explicit focus request authorization reference; monotonic deadline.
OUTPUTS: Immutable window-incarnation reference; raw HWND/visibility/title/geometry facts; process association; foreground/focus observation; typed native outcome.
PRECONDITIONS: Interactive unlocked desktop session; target window reference remains bound to one HWND incarnation and process incarnation; focus request is explicitly authorized; deadline is valid.
POSTCONDITIONS: Focus request reports dispatch/OS acceptance separately from verified foreground state; no result implies input dispatch or application-level success.
ERROR_CONTRACT: WINDOW_NOT_FOUND; WINDOW_DESTROYED; HWND_REUSED; PROCESS_ASSOCIATION_MISMATCH; ACCESS_DENIED; SESSION_LOCKED; SESSION_NONINTERACTIVE; FOCUS_DENIED; DEADLINE_EXPIRED; OUTCOME_UNKNOWN.
FAILURE_BEHAVIOR: On target mismatch, destroyed window, locked session, or unknown focus outcome, return explicit failure and never retarget another window.
VALIDATION_RULES: Validate HWND incarnation, process association, desktop session, target visibility/enabled state, authorization reference, and monotonic deadline.
DATA_OWNERSHIP: 04-platform owns native Windows window adapter behavior and raw HWND/geometry/focus facts. 07-terminal owns terminal-to-window binding; 05-interaction owns focus workflow policy.

INVARIANTS: HWND alone is not durable identity; window identity binds HWND incarnation to process incarnation; focus acceptance is not proof of foreground state.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Window enumeration/inspection may be concurrent; foreground mutations are serialized per desktop session.
THREAD_SAFETY: Native window calls follow documented Windows thread/session constraints; adapter protects shared native resources.
RESOURCE_MANAGEMENT: Native handles/references are scoped and invalidated on window destruction or process exit; cleanup occurs on all outcomes.
SECURITY_REQUIREMENTS: Focus operations require explicit authorization; no hidden focus stealing; no bypass of 05-interaction or 14-safety policy.
PRIVACY_REQUIREMENTS: Window titles, executable paths, desktop/session metadata may be sensitive and are minimized.
LOGGING_POLICY: Do not log full window titles or sensitive paths by default; use opaque references and reason codes.
OBSERVABILITY: Expose enumeration coverage, focus outcome, session availability, and native failure reason codes.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Deterministic fake-window contract tests plus Windows integration tests for HWND reuse, session, and focus behavior.
UNIT_TESTS: Window-reference binding, process association, result mapping, deadline checks.
INTEGRATION_TESTS: Window enumeration/inspection, focus verification, session locked/noninteractive, destroyed window.
CONTRACT_TESTS: 07-terminal and 05-interaction consume opaque references and do not depend on HWND internals.
REGRESSION_TESTS: No HWND-only identity; no focus result treated as input/action success; no automatic retarget.
NEGATIVE_TESTS: Stale HWND, process mismatch, unauthorized focus, locked session, focus denied, deadline expired.
EDGE_CASE_TESTS: HWND reuse, window destroyed during operation, process exit, multiple foreground changes, desktop switch.
ACCEPTANCE_CRITERIA: Every window reference binds an incarnation and process; focus result is independently verified; uncertainty blocks downstream input.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: Windows versions explicitly approved by 04-platform Windows support policy.
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Public window references are opaque/versioned; raw HWND values are adapter-internal.
BACKWARD_COMPATIBILITY: Changes to window identity or focus outcome semantics require versioned migration.
BREAKING_CHANGE_POLICY: Any change weakening process/window binding or focus verification requires approved ADR and safety review.
DEPRECATION_POLICY: Deprecated native window operations require replacement contract and removal version.
MIGRATION_REQUIREMENTS: Existing HWND values cannot be migrated as verified window identities; rediscovery and re-verification are mandatory.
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

