<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0095
FILE_NAME: resource_cleanup_registry.md
FILE_PATH: architecture/domains/04-platform/runtime/resource_cleanup_registry.md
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
PRIMARY_RESPONSIBILITY: Defines the platform runtime registry that tracks cleanup callbacks and ownership obligations for resources acquired through platform services.
SCOPE: Registration identity, owner association, deterministic cleanup ordering, exactly-once cleanup handling, and cleanup outcome tracking.
OUT_OF_SCOPE: Resource budget/leak thresholds, OS resource acquisition APIs, application shutdown order, and domain-specific business cleanup.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Platform resource lifecycle, timeout/cancellation primitives, and 03-contracts shutdown/lifecycle signals only.
FORBIDDEN_DEPENDENCIES: Owning domain business state, silently skipping registered cleanup, performing cleanup inside signal callbacks, and direct domain-private resource mutation.
DEPENDENCY_DIRECTION: Platform registry records and invokes cleanup obligations; resource owners supply cleanup actions and application orchestrates global shutdown.
UPSTREAM_DEPENDENCIES: Platform resource lifecycle; timeout/cancellation primitives; 03-contracts shutdown/lifecycle signals.
DOWNSTREAM_CONSUMERS: All Windows/platform adapters, application shutdown orchestration, diagnostics, and resource leak reporting.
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
DATA_OWNERSHIP: 04-platform owns cleanup registry mechanics and invocation guarantees. Each resource owner owns its cleanup action and business state; 16-application owns shutdown order.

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

# Platform Resource Cleanup Registry Contract

## 1. Responsibility and boundary

This contract defines registration and deterministic invocation of cleanup obligations for resources acquired through platform services. It does not acquire OS resources, define application shutdown order, or own domain/business cleanup semantics.

## 2. Registration record

Each registration MUST bind:
- unique cleanup registration ID and generation;
- owning component and resource identity/generation;
- cleanup callback/operation reference through an approved interface;
- dependency/predecessor relationships where ordering is required;
- registration time and lifecycle state;
- bounded cleanup deadline policy reference;
- final invocation and outcome evidence.

A resource owner is responsible for registering cleanup immediately after ownership is established. Borrowers MUST NOT register owner cleanup unless ownership transfer is explicit.

## 3. Registry lifecycle

Registration states are REGISTERED, DISARMED, CLEANUP_PENDING, CLEANING, CLEANED, CLEANUP_FAILED, and UNKNOWN.

Disarming is permitted only when the owner proves the resource has been transferred or released through its lifecycle contract. A registration MUST NOT be silently removed because its callback is inconvenient or failed.

## 4. Cleanup ordering and invocation

Cleanup order follows reverse dependency/acquisition order. The registry validates ordering constraints before invocation; unresolved cycles or missing owners block deterministic cleanup and are reported.

Cleanup callbacks execute outside registry locks. Each callback is invoked at most once per registration generation unless its contract explicitly declares safe idempotent retry. Retry must be recorded as a separate attempt and must not hide the prior failure.

The registry invokes cleanup only when requested by the owning lifecycle/shutdown orchestrator. It does not independently initiate global shutdown.

## 5. Outcomes

Each cleanup attempt returns CLEANED, ALREADY_RELEASED, FAILED, TIMED_OUT, CANCELLED, or UNKNOWN with registration/resource identity and evidence. Only CLEANED or verified ALREADY_RELEASED closes the obligation.

A failed, timed-out, or unknown cleanup remains outstanding and is escalated to the owner/orchestrator. The registry MUST NOT claim complete shutdown while mandatory cleanup obligations remain unresolved.

## 6. Concurrency and safety

Registration, disarm, and cleanup transitions are synchronized. Concurrent cleanup requests for the same generation are coalesced or return an explicit in-progress result; they MUST NOT invoke the same non-idempotent cleanup concurrently.

Callback exceptions are isolated and recorded. Secrets and sensitive resource contents are excluded from diagnostics.

## 7. Dependency direction

03-contracts shutdown/lifecycle signals + platform resource lifecycle + timeout/cancellation primitives → cleanup registry mechanics → resource owners and platform adapters.

The registry does not depend on worker/task lifecycle or resource-budget policy.

## 8. Required verification

Test registration ownership, duplicate registration, reverse dependency ordering, cycle detection, callback exception, timeout/cancellation, concurrent cleanup request, disarm authorization, retry accounting, and incomplete-shutdown reporting.
