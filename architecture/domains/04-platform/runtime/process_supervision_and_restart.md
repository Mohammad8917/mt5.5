<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0093
FILE_NAME: process_supervision_and_restart.md
FILE_PATH: architecture/domains/04-platform/runtime/process_supervision_and_restart.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 04-platform
SUBDOMAIN: runtime
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines platform supervision of application-owned worker processes, including liveness observation and bounded restart mechanics.
SCOPE: Process liveness monitoring, restart eligibility interface, restart count/backoff enforcement, child-process containment, and terminal failure escalation.
OUT_OF_SCOPE: Terminal-specific recovery eligibility, application-wide restart workflow, terminal process identity semantics, and business state restoration.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Windows process adapter, watchdog/liveness, signal handling, clock/deadline, resource budgets, and application restart authorization interface only.
FORBIDDEN_DEPENDENCIES: Restarting MT5 terminal without terminal/application authorization, blind restart loops, restoring business state, and direct domain-private process control.
DEPENDENCY_DIRECTION: Platform provides generic worker-process supervision mechanics; application authorizes workflow-level restart and 07-terminal governs terminal-specific target recovery.
UPSTREAM_DEPENDENCIES: Windows process adapter; watchdog/liveness; signal handling; clock/deadline; resource budget; 07-terminal recovery policy.
DOWNSTREAM_CONSUMERS: 16-application restart orchestration, runtime bootstrap, diagnostics, and 07-terminal process association where explicitly applicable.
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
DATA_OWNERSHIP: 04-platform owns generic process supervision/restart mechanics. 07-terminal owns terminal-specific recovery policy; 16-application owns application restart orchestration and safe-resume.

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

# Platform Process Supervision and Restart Contract

## 1. Responsibility and boundary

This contract defines generic supervision and bounded restart mechanics for application-owned worker processes. It does not own application-wide restart decisions, terminal-specific recovery eligibility, business-state restoration, or terminal process control.

## 2. Process identity binding

Every supervised process is bound to an immutable process identity including PID, creation/start identity, executable identity/path as verified, parent/supervisor identity, and generation. PID alone is never sufficient because it may be reused.

All observation, termination, and restart operations MUST bind to the exact process generation. A stale identity, executable mismatch, or ambiguous parent relationship blocks control actions.

## 3. Liveness and restart eligibility

The watchdog supplies liveness facts; it does not authorize restart. Restart eligibility is a separate application decision bound to the exact process identity, failure reason, restart policy version, and recovery context.

This platform contract may enforce an already authorized restart request only for an application-owned worker process. It MUST NOT restart the MetaTrader 5 terminal or any user/broker-owned process. Terminal-specific recovery remains under 07-terminal and 16-application authorization.

## 4. Bounded restart mechanics

A restart policy MUST define:
- maximum attempts within a declared observation window;
- monotonic backoff/deadline behavior;
- conditions that reset or do not reset the attempt counter;
- process identity and executable validation before launch;
- startup readiness evidence and bounded startup deadline;
- terminal escalation after exhaustion.

No infinite restart loop, immediate retry storm, or restart based solely on a missed heartbeat is permitted.

## 5. Child-process containment

The supervisor tracks only processes it explicitly owns or has authority to supervise. Child-process containment and cleanup use exact process-generation identity. The supervisor MUST NOT terminate unrelated processes or traverse process trees without explicit ownership/authorization.

## 6. Failure and recovery states

Report STARTING, RUNNING, SUSPECTED_UNRESPONSIVE, RESTART_AUTHORIZED, RESTARTING, HEALTHY, FAILED, RESTART_EXHAUSTED, and UNKNOWN with identity and evidence. UNKNOWN identity or authorization blocks termination/restart.

A failed restart leaves the service in FAILED/UNKNOWN and escalates to application orchestration. The supervisor does not restore domain state or declare the application ready.

## 7. Dependency direction

Windows process adapter + watchdog/liveness + normalized signal facts + monotonic deadlines + resource budget + explicit application restart authorization → generic process supervision → 16-application restart orchestration.

The supervisor does not depend on application restart orchestration internals or terminal-specific recovery policy.

## 8. Required verification

Test PID reuse, executable mismatch, stale generation, missed heartbeat false positive, authorized bounded restart, retry exhaustion, backoff, child containment, unauthorized MT5 restart rejection, and no restart loop.
