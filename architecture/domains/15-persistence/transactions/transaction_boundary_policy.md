<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0373
FILE_NAME: transaction_boundary_policy.md
FILE_PATH: architecture/domains/15-persistence/transactions/transaction_boundary_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 15-persistence
SUBDOMAIN: transactions
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines transaction boundary and atomicity requirements for multi-record persistence operations.
SCOPE: Transaction scope, atomic commit/rollback expectations, consistency boundaries, and failure recovery semantics.
OUT_OF_SCOPE: Database transaction implementation, domain business workflow, and file-level atomic write mechanics.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 04-platform atomic filesystem/transaction guarantees, 15-persistence record immutability, and evidence hash-integrity policies only.
FORBIDDEN_DEPENDENCIES: Domain business transaction meaning, application workflow orchestration, concrete database transaction APIs, and file-level rotation policy.
DEPENDENCY_DIRECTION: 15-persistence owns persistence atomicity and transaction-boundary requirements. Application/domain services choose business operation boundaries; adapters implement the guarantees without exposing backend internals.
UPSTREAM_DEPENDENCIES: 04-platform atomic filesystem/transaction guarantees; 15-persistence record immutability and evidence hash-integrity policies.
DOWNSTREAM_CONSUMERS: All 15-persistence storage/repository/backup/migration adapters; 16-application orchestration; crash recovery; 18-validation.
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
DATA_OWNERSHIP: 15-persistence owns transaction and atomicity guarantees. Domain/application owners define business operation semantics and boundaries; platform adapters own primitive transaction implementation.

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

# Persistence Transaction Boundary Policy

## 1. Responsibility

This policy defines atomicity and commit-state semantics for persistence operations spanning one or more records/artifacts. It does not define business-operation meaning or backend-specific transaction APIs.

## 2. Transaction outcomes

Every persistence operation returns one explicit outcome:
- COMMITTED: all required durable components are verified and visible.
- ABORTED: no component is exposed as committed and cleanup/rollback is complete.
- PENDING_RECOVERY: interruption occurred and a recovery record exists.
- QUARANTINED: integrity or consistency cannot be established.
- UNKNOWN: commit status cannot be determined.

A caller MUST NOT treat PENDING_RECOVERY, QUARANTINED, or UNKNOWN as success.

## 3. Database-only transactions

Records that share one transactional store MUST commit atomically. Partial record sets are not exposed. Expected-version conflicts return a conflict result; silent overwrite is forbidden.

## 4. Artifact-plus-metadata transaction

A database transaction and filesystem/object-store write are not assumed to share one atomic transaction. Evidence writes MUST use an explicit staged protocol:
1. stage immutable artifact bytes;
2. flush durable bytes and compute integrity digests;
3. create metadata in STAGED state;
4. atomically promote the artifact to its final immutable locator;
5. verify final bytes/digests;
6. mark metadata COMMITTED in a durable transaction.

Only COMMITTED metadata may be returned by normal repository reads. Recovery reconciles STAGED records; mismatches are QUARANTINED, never silently accepted.

## 5. Idempotency and concurrency

Each operation has a stable operation ID/idempotency key and expected record version. Duplicate submissions return the prior operation outcome or an explicit conflict; they do not create duplicate artifacts. Cross-process concurrency uses durable compare-and-swap/locking guarantees.

## 6. Failure behavior

Crash, disk-full, fsync/rename failure, database commit failure, or integrity mismatch leaves the operation non-COMMITTED until recovery proves consistency. Temporary artifacts are not exposed as valid evidence.

## 7. Dependency direction

04 atomic primitives + 15 immutability/hash guarantees → transaction-boundary policy → all repository/storage/migration consumers

This policy does not depend on repository contracts or storage schemas.

## 8. Required verification

Test database atomicity, staged artifact recovery, crash at every protocol boundary, duplicate operation IDs, version conflicts, disk-full, and no read of non-COMMITTED evidence.

