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
DATA_OWNERSHIP: 04-platform owns native process adapter behavior and raw process facts. 07-terminal owns terminal-to-process identity; 16-application owns restart workflow sequencing.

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

