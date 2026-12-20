<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0103
FILE_NAME: process_adapter_boundary.md
FILE_PATH: architecture/domains/04-platform/windows/process_adapter_boundary.md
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
PRIMARY_RESPONSIBILITY: Defines the Windows adapter contract for observing and controlling operating-system process instances.
SCOPE: Process enumeration within approved scope, PID/creation-time identity, executable metadata, liveness/exit observation, and permitted launch/termination primitives.
OUT_OF_SCOPE: Terminal logical identity, terminal generation semantics, application restart sequencing, and window focus/input.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Windows process APIs, 03-contracts stable identifier semantics, 04-platform clock/deadline primitives, and platform resource lifecycle only.
FORBIDDEN_DEPENDENCIES: Market analysis, direct domain state access, arbitrary process termination, and owning MT5-specific target selection/recovery policy.
DEPENDENCY_DIRECTION: Adapter exposes raw process facts/primitives; 07-terminal binds them to MT5 identity and 16-application/platform supervision coordinates authorized lifecycle actions.
UPSTREAM_DEPENDENCIES: Windows OS support policy; 04-platform clock/deadline management; 04-platform platform resource lifecycle; 03-contracts stable identifier contract.
DOWNSTREAM_CONSUMERS: 07-terminal discovery/identity/generation; generic process supervision; application bootstrap/restart; diagnostics.
PUBLIC_INTERFACES: WindowsProcessAdapter.enumerate(scope, deadline) → ProcessEnumerationResult; inspect(process_ref, deadline) → ProcessInspectionResult; wait_for_exit(process_ref, deadline) → ProcessExitResult; launch(request) → ProcessLaunchResult only for explicitly application-owned child processes; terminate(request) → ProcessTerminationResult only for explicitly authorized application-owned child processes.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Explicit bounded discovery scope; opaque process-incarnation reference; monotonic deadline; typed application-owned child launch/termination request with authorization reference.
OUTPUTS: Immutable process-incarnation reference; raw process facts; executable metadata; liveness/exit observation; enumeration coverage; typed operation outcome.
PRECONDITIONS: Caller supplies bounded deadline and approved scope; process reference includes PID plus creation-time identity; lifecycle request identifies an application-owned child and exact incarnation.
POSTCONDITIONS: Every observation is tied to one process incarnation; lifecycle result distinguishes accepted/completed/denied/timeout/unknown; MT5 terminal process is never terminated by generic supervision.
ERROR_CONTRACT: ACCESS_DENIED; PROCESS_NOT_FOUND; PROCESS_EXITED; PID_REUSED; ENUMERATION_INCOMPLETE; INVALID_PROCESS_REFERENCE; DEADLINE_EXPIRED; NATIVE_API_FAILURE; OUTCOME_UNKNOWN.
FAILURE_BEHAVIOR: Preserve incomplete/unknown outcomes; never downgrade to PID-only identity or treat incomplete enumeration as absence.
VALIDATION_RULES: Validate PID and creation-time pair, scope bounds, deadline, executable metadata shape, process-reference incarnation, and lifecycle ownership/authorization.
DATA_OWNERSHIP: 04-platform owns native process adapter behavior and raw process facts. 07-terminal owns terminal-to-process identity; 16-application owns restart workflow sequencing.

INVARIANTS: PID alone is never a process identity; process facts never establish MT5 terminal identity; generic supervision cannot terminate MT5.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Concurrent observations are allowed; lifecycle operations on the same process incarnation are serialized.
THREAD_SAFETY: Adapter methods are thread-safe or explicitly serialized per process incarnation; native handles are not shared unsafely.
RESOURCE_MANAGEMENT: Native process handles are scoped to one operation and closed on every success/failure/timeout path.
SECURITY_REQUIREMENTS: Least-privilege process access; no unrestricted process termination; lifecycle actions bind to exact process incarnation and authorization.
PRIVACY_REQUIREMENTS: Command lines, environment blocks, session/user details, and full executable paths are sensitive and minimized.
LOGGING_POLICY: Log opaque process reference and reason code only; redact command line, environment, user/session details, and secrets.
OBSERVABILITY: Expose enumeration completeness, access-denied counts, process-exit outcomes, and adapter failures without sensitive process payloads.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Native adapter tests and deterministic fake-process contract tests are required before implementation acceptance.
UNIT_TESTS: Process-reference validation, PID/creation-time binding, outcome mapping, deadline validation.
INTEGRATION_TESTS: Windows enumeration, inspection, access denial, process exit, executable metadata, handle cleanup.
CONTRACT_TESTS: 07-terminal consumes opaque process-incarnation references without depending on native handles.
REGRESSION_TESTS: PID reuse cannot bind to an earlier incarnation; generic supervision never terminates MT5.
NEGATIVE_TESTS: PID-only termination, missing creation time, stale reference, incomplete enumeration treated as NOT_FOUND, unauthorized lifecycle request.
EDGE_CASE_TESTS: PID reuse, process exit during inspect, permission changes, process creation during enumeration, timeout.
ACCEPTANCE_CRITERIA: Every process observation identifies an incarnation; uncertainty remains explicit; no generic MT5 termination path exists.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: Windows versions explicitly approved by 04-platform Windows support policy; other platforms require separate adapters.
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Opaque process-reference and outcome semantics are versioned; native HANDLE values never cross the public boundary.
BACKWARD_COMPATIBILITY: Changes to process-incarnation identity or lifecycle outcome semantics require versioned migration.
BREAKING_CHANGE_POLICY: Any change weakening incarnation binding or lifecycle restrictions requires an approved ADR and safety review.
DEPRECATION_POLICY: Deprecated native adapter calls require replacement contract and removal version.
MIGRATION_REQUIREMENTS: Persisted PID values must never be migrated as verified process identities; re-observation is mandatory.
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

# Windows Process Adapter Contract

## 1. Responsibility

This contract defines the Windows adapter boundary for observing process instances and exposing narrowly scoped process lifecycle primitives. It owns native process facts and adapter-level resource handling; 07-terminal owns MT5 terminal identity/generation, and 16-application owns application lifecycle orchestration.

## 2. Process incarnation identity

A process observation MUST distinguish a process incarnation, not merely a PID. Its minimum identity is:

- operating-system process identifier;
- process creation-time evidence obtained from the operating system;
- an opaque process-reference value scoped to the observed incarnation.

A PID MUST NOT be treated as a durable identity because Windows may reuse it after process exit. If creation-time evidence is unavailable or inconsistent, the process incarnation is UNKNOWN and MUST NOT be bound as a verified target.

The adapter MAY report executable path, file identity/version metadata, parent-process reference, session association, and liveness as separate observations. These facts MUST NOT be collapsed into terminal identity or used alone to prove that a process is the intended MT5 terminal.

## 3. Observation operations

The adapter exposes bounded operations to:

- enumerate processes only within an explicitly supplied discovery scope;
- inspect one exact process incarnation;
- report liveness/exit observation;
- obtain executable metadata and process-session facts;
- wait for exit using a bounded monotonic deadline.

Enumeration results MUST identify incomplete or permission-limited coverage. An empty result MUST NOT be reported as proof that no matching process exists when enumeration was incomplete.

## 4. Lifecycle restrictions

Process launch or termination is not implicitly authorized by possession of a process reference.

- Launch is limited to application-owned child processes through an explicit application lifecycle request.
- Generic supervision MUST NOT terminate an MT5 terminal process. Terminal restart/recovery requires the separate 07-terminal policy and 16-application orchestration path, with 14-safety restrictions applied.
- Termination, where permitted for an application-owned child, MUST bind to the exact process incarnation and an explicit lifecycle authorization; PID-only termination is forbidden.
- The adapter MUST NOT expose an unrestricted "kill arbitrary process" operation.
- A timeout or lost observation MUST NOT be interpreted as permission to terminate.

## 5. Inputs and outputs

Inputs are a bounded discovery scope, an exact process-incarnation reference, or a separately authorized lifecycle request.

Outputs are immutable process observations, an explicit coverage/liveness outcome, or a typed adapter failure. Outcomes MUST distinguish at least FOUND, NOT_FOUND, ACCESS_DENIED, INCOMPLETE, EXITED, and UNKNOWN where applicable.

The adapter returns raw operating-system facts. It does not resolve terminal candidates, rank MT5 installations, or decide whether a process is safe to restart.

## 6. Preconditions and postconditions

- Every operation has a finite monotonic deadline.
- Inspection and lifecycle operations revalidate the process incarnation immediately before acting.
- A successful observation identifies the exact incarnation and the observation time domain.
- A lifecycle operation reports whether it was accepted, completed, denied, timed out, or left in an unknown state.
- No successful return may be inferred solely from dispatch acceptance; completion requires a separately observed postcondition.

## 7. Failure behavior and security

Access denial, process exit during inspection, PID reuse, incomplete enumeration, malformed native metadata, and timeout MUST remain distinguishable. The adapter MUST NOT fabricate missing facts or fall back to PID-only identity.

Process command lines, environment blocks, user/session details, and executable paths may contain sensitive information. They MUST be minimized, access-controlled, and excluded from routine logs unless an explicitly approved diagnostic need exists. Secrets MUST never be copied into identifiers or logs.

## 8. Dependency direction

`Windows process APIs → 04-platform process observations/references → 07-terminal identity and generation / 04-platform generic supervision / 16-application orchestration`

The adapter MUST NOT import terminal-domain policy, application workflows, market analysis, or private state from another domain.

## 9. Required verification

Verify PID reuse rejection, process exit during inspection, incomplete enumeration, access denial, executable metadata mismatch, exact-incarnation lifecycle binding, timeout handling, prohibition on generic MT5 termination, and absence of secret-bearing identifiers/logs.

