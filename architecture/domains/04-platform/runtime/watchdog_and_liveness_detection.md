<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0097
FILE_NAME: watchdog_and_liveness_detection.md
FILE_PATH: architecture/domains/04-platform/runtime/watchdog_and_liveness_detection.md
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
PRIMARY_RESPONSIBILITY: Defines platform watchdog criteria for detecting stalled or non-responsive runtime workers from liveness evidence.
SCOPE: Heartbeat contract consumption, liveness deadlines, missed-signal classification, false-positive control, and watchdog event reporting.
OUT_OF_SCOPE: Restart eligibility/backoff, component-specific health probes, application readiness aggregation, and resource leak measurement.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Clock/deadline management, worker/task lifecycle, process adapter, platform signal/event contracts, and dependency health interfaces only.
FORBIDDEN_DEPENDENCIES: Restarting workers directly, declaring application readiness, inspecting domain-private state, and treating absence of heartbeat as proof of business failure.
DEPENDENCY_DIRECTION: Watchdog emits liveness facts and failure events; process supervision decides restart mechanics and application aggregates health.
UPSTREAM_DEPENDENCIES: Clock/deadline management; worker/task lifecycle; process adapter; platform signal/event contracts.
DOWNSTREAM_CONSUMERS: Process supervision, dependency health/failure isolation, 16-application health/readiness, and diagnostics.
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
DATA_OWNERSHIP: 04-platform owns watchdog/liveness detection criteria and verdict facts. Process supervision owns restart mechanics; application owns aggregate readiness.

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

# Platform Watchdog and Liveness Detection Contract

## 1. Responsibility and boundary

This contract defines detection and reporting of runtime-worker liveness from explicit heartbeat/progress evidence. It does not restart workers, declare application readiness, or infer business correctness from process responsiveness.

## 2. Liveness registration

Each monitored worker declares an identity/generation, owner, heartbeat/progress source, expected reporting interval, permitted grace policy, and monotonic deadline rule. The watchdog MUST NOT monitor an unidentified or stale worker generation.

A heartbeat proves only that the reporting point executed. It does not prove that downstream work, persistence, market analysis, or business postconditions completed.

## 3. Detection semantics

The watchdog evaluates observations using monotonic time and reports:
- HEALTHY: a current heartbeat/progress observation satisfies the registered liveness rule;
- LATE: the expected interval/grace boundary has been exceeded but failure is not established;
- UNRESPONSIVE: the approved liveness deadline has expired with current identity/evidence;
- UNKNOWN: heartbeat source, identity, clock, or observation freshness cannot be established;
- STOPPED: the worker lifecycle contract reports a verified terminal state.

The policy MUST account for scheduler delay, system load, suspension, debugger pauses, and expected blocking operations to reduce false positives. A missing heartbeat alone does not establish a business failure.

## 4. Evidence and freshness

Each verdict binds worker identity/generation, last heartbeat/progress time, detection time, deadline policy version, observation source, and confidence/reason. Stale evidence is not reused as current health.

Clock anomalies or generation changes invalidate the prior liveness assessment and return UNKNOWN until a new valid observation is obtained.

## 5. Escalation boundary

The watchdog emits liveness facts/events to process supervision, dependency health, diagnostics, and application health consumers. It does not select restart, terminate processes, cancel unrelated tasks, or modify domain state.

## 6. Failure behavior

Unavailable heartbeat source, invalid clock, duplicate/stale generation, or conflicting observations produce UNKNOWN. The watchdog MUST NOT convert UNKNOWN into HEALTHY or automatically initiate restart.

## 7. Dependency direction

Monotonic clock/deadline + worker/task lifecycle + process identity + signal/event contracts → watchdog liveness assessment → process supervision and application health consumers.

Process supervision consumes watchdog facts; the watchdog does not depend on restart mechanics.

## 8. Required verification

Test healthy/late/unresponsive thresholds, scheduler delay, load spikes, system suspend/resume, clock anomalies, stale generation, heartbeat source failure, and proof that watchdog verdicts do not authorize restart.
