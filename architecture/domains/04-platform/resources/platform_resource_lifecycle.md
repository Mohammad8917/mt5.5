<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0084
FILE_NAME: platform_resource_lifecycle.md
FILE_PATH: architecture/domains/04-platform/resources/platform_resource_lifecycle.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 04-platform
SUBDOMAIN: resources
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines platform-level ownership and lifecycle semantics for operating-system resources acquired by platform adapters.
SCOPE: Resource acquisition ownership, handle validity, deterministic release, transfer rules, and OS-resource cleanup guarantees.
OUT_OF_SCOPE: Generic cross-domain resource lifecycle contract, cleanup registry implementation, resource budget thresholds, and domain-owned data lifecycle.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03-contracts generic resource lifecycle contract, platform adapter interfaces, and approved shutdown/cancellation contracts only.
FORBIDDEN_DEPENDENCIES: Owning domain business resources, persistence record retention, application lifecycle orchestration, and adapter-specific API implementation.
DEPENDENCY_DIRECTION: Platform adapters implement OS-resource lifecycle within this policy; application/domain components own their higher-level resource semantics and register cleanup through approved interfaces.
UPSTREAM_DEPENDENCIES: 03-contracts resource lifecycle contract; platform process/window/capture/input adapter interfaces; shutdown/cancellation policy.
DOWNSTREAM_CONSUMERS: All Windows adapters, resource cleanup registry, process supervision, and application shutdown orchestration.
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
DATA_OWNERSHIP: 04-platform owns OS-resource lifecycle guarantees and adapter obligations. 03-contracts owns generic lifecycle contract; domain owners own business/resource semantics.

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

# Platform Resource Lifecycle Contract

## 1. Responsibility and boundary

This contract defines lifecycle obligations for operating-system resources acquired by platform adapters. It specializes the generic 03-contracts resource-lifecycle contract for native handles and platform resources. It does not own application/domain resource meaning or application shutdown orchestration.

## 2. Resource ownership

Every acquired OS resource MUST have:
- one explicit owning component responsible for release;
- a stable resource identity and generation/lifetime boundary;
- an acquisition result that distinguishes valid, unavailable, and failed states;
- a declared release operation and expected terminal state;
- an explicit borrowing or ownership-transfer rule for every consumer.

Ownership MUST NOT be inferred from object reachability, global state, or the current thread. A borrowed resource MUST NOT be released by a borrower unless ownership transfer is explicit and verified.

## 3. Lifecycle states

The platform adapter MUST represent at least:
- UNACQUIRED: no resource is owned;
- ACQUIRING: acquisition is in progress;
- OWNED: acquisition succeeded and the owner is responsible for release;
- BORROWED: a consumer holds a bounded non-owning reference;
- RELEASING: release is in progress;
- RELEASED: release is confirmed;
- INVALID: the operating system reports the handle/resource is no longer usable;
- UNKNOWN: ownership or release outcome cannot be established.

Use after RELEASED or INVALID is prohibited. UNKNOWN MUST NOT be treated as valid or safely released.

## 4. Release and transfer rules

Release MUST be explicit, bounded, and idempotent where the operating-system API permits. The owner records the release outcome and prevents new borrows once RELEASING begins.

Ownership transfer requires an explicit transfer operation that identifies the new owner and generation. If transfer confirmation fails, the original owner retains responsibility unless the OS state proves otherwise.

Cleanup MUST occur in reverse dependency/acquisition order where resources depend on one another. Finalizers/destructors MAY be a last-resort safety net but MUST NOT be the primary correctness mechanism.

## 5. Concurrency and cancellation

Resource state transitions MUST be synchronized so that concurrent release, borrow, and transfer cannot create double-close, use-after-close, or leaked ownership. Cancellation during acquisition/release MUST leave an explicit recoverable state; cancellation MUST NOT silently abandon an owned handle.

Long-running release operations must have bounded deadlines and report incomplete cleanup. The contract does not choose operation-specific timeout values.

## 6. Failure behavior

Acquisition failure returns no usable handle. Partial acquisition MUST release every resource whose ownership was established, and report cleanup failures separately. A release failure remains RELEASE_FAILED/UNKNOWN and is observable; it MUST NOT be reported as RELEASED.

Invalidated handles are not reused. Reacquisition creates a new generation so stale references cannot target the new resource accidentally.

## 7. Shutdown integration

Platform adapters expose cleanup through the generic lifecycle/cleanup interfaces. Application/runtime orchestration determines shutdown order and deadlines. Platform resource owners MUST make cleanup safe to invoke during orderly shutdown and recovery without performing application-level restart decisions.

## 8. Dependency direction

03 generic resource lifecycle + platform adapter/OS handle contracts + shutdown/cancellation primitives → platform resource lifecycle obligations → Windows adapters and cleanup registry.

The platform resource contract does not depend on application orchestration or domain resource schemas.

## 9. Required verification

Test acquisition failure, partial acquisition cleanup, idempotent release, concurrent borrow/release, transfer success/failure, use-after-release rejection, OS handle invalidation, cancellation during cleanup, and reverse-order release.
