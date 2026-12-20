<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0092
FILE_NAME: platform_signal_handling.md
FILE_PATH: architecture/domains/04-platform/runtime/platform_signal_handling.md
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
PRIMARY_RESPONSIBILITY: Defines normalization and safe propagation of operating-system process/session signals into platform runtime events.
SCOPE: Supported OS signal sources, signal identity mapping, safe handler constraints, duplicate/coalesced signal handling, and propagation to shutdown coordination.
OUT_OF_SCOPE: Application shutdown sequencing, terminal recovery policy, process restart decisions, and OS signal API implementation details.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Windows process/session signal adapter, platform runtime lifecycle, event envelope, and application shutdown request contracts only.
FORBIDDEN_DEPENDENCIES: Executing complex business logic in signal handlers, direct resource cleanup inside OS callbacks, order execution, and application workflow ownership.
DEPENDENCY_DIRECTION: OS adapters translate native signals into platform events; application coordinates shutdown and components perform their own bounded cleanup.
UPSTREAM_DEPENDENCIES: Windows process/session capabilities; platform runtime lifecycle; 03-contracts event/shutdown request contracts.
DOWNSTREAM_CONSUMERS: 16-application deterministic shutdown, resource cleanup registry, process supervision, and diagnostics.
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
DATA_OWNERSHIP: 04-platform owns OS-signal normalization and propagation semantics. 16-application owns shutdown order; component domains own cleanup behavior.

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

# Platform Process and Session Signal Handling Contract

## 1. Responsibility and boundary

This contract normalizes supported operating-system process/session notifications into platform runtime events and shutdown requests. It does not perform shutdown sequencing, restart processes, or execute resource cleanup inside native signal callbacks.

## 2. Signal identity and normalization

Each normalized signal records source, signal kind, process/session generation, observation time, correlation identity, and whether the source is authoritative or best-effort.

The adapter distinguishes graceful termination request, interrupt, console/session close, logoff/shutdown notification, and unsupported/unavailable signal sources. Native platform details are mapped to stable platform-neutral event kinds without claiming identical semantics where Windows does not provide them.

## 3. Native callback restrictions

Native signal/console callbacks MUST perform only bounded, non-blocking notification work. They MUST NOT:
- acquire arbitrary application locks;
- perform filesystem/database writes;
- invoke complex callbacks or domain workflows;
- close arbitrary resources;
- restart processes or interact with MT5;
- wait for worker completion.

The callback publishes a minimal immutable signal record to the approved runtime handoff. If handoff capacity is unavailable, the platform records a signal-delivery failure and invokes only the separately approved minimal fail-safe notification mechanism.

## 4. Duplicate and coalesced signals

Repeated equivalent signals for the same process/session generation may be coalesced only when the coalescing rule preserves the strongest required shutdown meaning and records the count/first/last observation. A later stronger signal MUST NOT be hidden by an earlier weaker signal.

Signals from an old process/session generation MUST NOT be applied to a replacement generation.

## 5. Propagation and ownership

The platform emits normalized events and a shutdown-request reference to 16-application. The application owns shutdown ordering and policy. Resource owners perform bounded cleanup through the cleanup registry. Process supervision consumes signal facts for its own supervision state but does not receive restart authorization from the signal itself.

## 6. Failure behavior

Unsupported signal source, callback exception, unavailable event handoff, or ambiguous process/session identity produces an explicit degraded/UNKNOWN signal status. The platform MUST NOT report graceful shutdown as complete merely because a signal was received.

## 7. Dependency direction

Windows process/session signal capabilities + platform runtime event envelope + application shutdown request contract → normalized signal propagation → application shutdown and process-supervision consumers.

The signal adapter does not depend on process restart policy or cleanup implementation.

## 8. Required verification

Test duplicate/coalesced signals, stronger signal precedence, old-generation signal rejection, callback non-blocking behavior, full event handoff, callback exception, session logoff/shutdown, and proof that receiving a signal does not claim cleanup or shutdown completion.
