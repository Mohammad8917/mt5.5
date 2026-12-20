<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0098
FILE_NAME: worker_and_task_lifecycle.md
FILE_PATH: architecture/domains/04-platform/runtime/worker_and_task_lifecycle.md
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
PRIMARY_RESPONSIBILITY: Defines lifecycle states and transition guarantees for platform-managed worker tasks and execution units.
SCOPE: Task/worker creation, scheduling handoff, running, completion, cancellation, failure, join, and retirement semantics.
OUT_OF_SCOPE: Queue capacity/backpressure, event subscription lifecycle, process restart, and domain-specific task algorithms.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Bounded queue, concurrency/thread-safety, timeout/cancellation, resource cleanup, and platform error contracts only.
FORBIDDEN_DEPENDENCIES: Owning application use-case state, domain task payload semantics, event subscription ownership, and process supervision policy.
DEPENDENCY_DIRECTION: Platform defines execution-unit lifecycle; application owns use-case lifecycle and domain owners own task meaning and result semantics.
UPSTREAM_DEPENDENCIES: Bounded queue/backpressure; concurrency policy; timeout/cancellation; resource cleanup registry; platform error contracts.
DOWNSTREAM_CONSUMERS: All platform workers/tasks, event dispatch, observation stream, process supervision, and application runtime.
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
DATA_OWNERSHIP: 04-platform owns worker/task lifecycle mechanics and states. 16-application owns workflow lifecycle; domain owners own task payloads and business outcomes.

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

# Platform Worker and Task Lifecycle Contract

## 1. Responsibility and boundary

This contract defines lifecycle states and transition guarantees for platform-managed execution units. It does not own application use-case lifecycle, task payload meaning, queue capacity, event subscription lifetime, or process restart policy.

## 2. Identity and ownership

Every worker/task MUST have a stable identity, generation, owner, creation context, and lifecycle version. A restarted or recreated execution unit receives a new generation; stale handles and completion messages MUST NOT be attributed to the new generation.

The platform owns execution mechanics. The submitting application/domain owner retains responsibility for task intent, payload meaning, result interpretation, and business-level completion.

## 3. Lifecycle states

A task follows explicit states:
- CREATED: accepted for lifecycle management but not started;
- STARTING: execution resources are being acquired;
- RUNNING: task body is active;
- CANCELLING: cooperative cancellation requested;
- COMPLETED: task finished and its result/postcondition is verified;
- FAILED: task ended with a known failure;
- CANCELLED: task acknowledged cancellation and no completion is claimed;
- TERMINATION_UNKNOWN: execution state cannot be established;
- RETIRED: terminal state and owned resources have been reconciled.

Only valid, declared transitions are allowed. A terminal state cannot silently transition back to RUNNING. Retry creates a new task generation or operation identity.

## 4. Start and execution

A task starts only after required resources, queue admission, owner identity, and cancellation/deadline context are valid. Start failure returns a typed result and releases every resource whose ownership was established.

The platform MUST NOT execute arbitrary callbacks while holding lifecycle registry locks. Task payloads are passed through declared immutable or ownership-transferred envelopes; mutable shared state requires the concurrency policy.

## 5. Completion and failure

Completion is reported only after the task's execution body has returned and required platform cleanup/postconditions are established. A dequeued item or worker thread exit alone does not prove business completion.

Exceptions are captured with correlation and task identity, sanitized according to safety policy, and surfaced as FAILED. An unobservable or forcibly interrupted execution becomes TERMINATION_UNKNOWN, not FAILED or COMPLETED by assumption.

## 6. Cancellation and join

Cancellation is cooperative and scoped to the exact task generation. The caller waits only to a declared monotonic deadline. A wait timeout does not imply the task stopped; it returns a pending/unknown termination state.

The platform MUST NOT terminate unrelated threads. Resource cleanup and task retirement remain separate observable steps.

## 7. Shutdown and recovery

Application orchestration determines global shutdown order and deadlines. The platform exposes stop-accepting, cancellation, bounded join, and terminal-state inspection. It does not decide which business workflows may be resumed after restart.

## 8. Dependency direction

Bounded queue + concurrency policy + timeout/cancellation + cleanup registry + platform error contracts → worker/task lifecycle mechanics → application/domain execution consumers.

Worker/task lifecycle does not own queue, concurrency, or cleanup-registry policy.

## 9. Required verification

Test valid/invalid transitions, generation isolation, start failure cleanup, task exception, cancellation acknowledgement, join timeout, termination unknown, resource cleanup, duplicate completion, and no false business-success inference.
