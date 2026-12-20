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

ALLOWED_DEPENDENCIES: 03-contracts operation-result/failure-reference contracts; 04-platform atomic filesystem guarantees; and 15-persistence evidence hash-integrity policy only.
FORBIDDEN_DEPENDENCIES: Domain business transaction meaning, application workflow orchestration, concrete database transaction APIs, and file-level rotation policy.
DEPENDENCY_DIRECTION: 15-persistence owns persistence atomicity and transaction-boundary requirements. Application/domain services choose business operation boundaries; adapters implement the guarantees without exposing backend internals.
UPSTREAM_DEPENDENCIES: 03-contracts operation-result and failure-report contracts; 04-platform atomic filesystem guarantees; 15-persistence evidence hash-integrity policy.
DOWNSTREAM_CONSUMERS: All 15-persistence storage/repository/backup/migration adapters; 16-application orchestration; crash recovery; 18-validation.
PUBLIC_INTERFACES: Persistence transaction-state vocabulary and atomicity protocol in sections 2–6; terminal operation outcomes are exposed through the 03 operation-result envelope.
INTERNAL_INTERFACES: Adapter-internal transaction mechanisms are implementation-defined and MUST NOT cross the public persistence boundary.
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: A persistence operation identity/idempotency key; declared transaction scope and required record/artifact set; expected record versions; immutable artifact bytes and associated metadata where applicable; required integrity profile/result; and platform atomicity capabilities for the target store/filesystem.
OUTPUTS: A transaction-state result from the declared vocabulary (COMMITTED, ABORTED, PENDING_RECOVERY, QUARANTINED, UNKNOWN), with transaction identity and verifiable state/evidence references. The enclosing operation outcome is separately represented by the 03 operation-result contract.
PRECONDITIONS: Transaction scope and required members are declared; operation/idempotency identity and expected versions are established; required integrity profile is approved and available; platform capabilities satisfy the requested atomicity protocol. If a required capability/profile is unknown, the transaction MUST NOT be marked COMMITTED.
POSTCONDITIONS: COMMITTED means all required durable components are verified and visible as one logical unit; ABORTED means no component is exposed as committed and rollback/cleanup is complete; other states remain non-success and are not exposed as committed. The caller receives a separate 03 operation-result envelope.
ERROR_CONTRACT: Transaction failures map through the 03 domain-error taxonomy (including CONFLICT, UNAVAILABLE, INTEGRITY_FAILURE, RESOURCE_EXHAUSTED, DEPENDENCY_FAILURE, or UNKNOWN as evidenced). Occurrence details use the 03 failure-report contract; the operation's terminal status/reference pairing uses the 03 operation-result contract. No transaction-specific public error-code namespace is created here.
FAILURE_BEHAVIOR: Crash, disk-full, flush/rename failure, database commit failure, or integrity mismatch leaves the transaction non-COMMITTED until recovery proves consistency. PENDING_RECOVERY, QUARANTINED, and UNKNOWN MUST NOT be translated to operation success. Uncertain externally visible effect is reported as INDETERMINATE until reconciled.
VALIDATION_RULES: Validate exact transaction membership, operation/idempotency identity, expected versions, required integrity results, staged/final artifact correspondence, durable commit evidence, and state-specific visibility. Reject partial record/artifact sets as COMMITTED. Validate terminal operation status separately under 03 operation-result invariants.
DATA_OWNERSHIP: 15-persistence owns transaction and atomicity guarantees. Domain/application owners define business operation semantics and boundaries; platform adapters own primitive transaction implementation.

INVARIANTS: No partial transaction is exposed as COMMITTED; COMMITTED requires all required components and integrity checks; ABORTED exposes no committed component; retries cannot duplicate artifacts; stale versions cannot overwrite; PENDING_RECOVERY/QUARANTINED/UNKNOWN are never success; transaction state and operation terminal status are distinct contracts.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Mandatory stable operation/idempotency identity, expected-version checks, and durable cross-process compare-and-swap/locking guarantees; duplicate submissions cannot create duplicate artifacts.
THREAD_SAFETY: Define if applicable.
RESOURCE_MANAGEMENT: Define if applicable.
SECURITY_REQUIREMENTS: TBD
PRIVACY_REQUIREMENTS: TBD
LOGGING_POLICY: TBD
OBSERVABILITY: TBD
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Verify database atomicity, staged artifact recovery, crash at every protocol boundary, duplicate operation IDs, version conflicts, disk-full, state/result separation, and no read of non-COMMITTED evidence.
UNIT_TESTS: Validate transaction-state transitions, exact membership, expected-version conflicts, duplicate operation identity, and no partial COMMITTED state.
INTEGRATION_TESTS: Verify database atomicity, artifact-plus-metadata staged commit/recovery, crash recovery, disk-full/flush/rename failures, and durable state visibility.
CONTRACT_TESTS: Verify transaction-state vocabulary remains distinct from 03 operation-result status; ensure each operation exposes the 03 result/failure reference pairing and no non-committed transaction is reported as successful.
REGRESSION_TESTS: TBD
NEGATIVE_TESTS: Partial artifact/metadata commit marked COMMITTED; PENDING_RECOVERY/UNKNOWN reported as success; duplicate operation creates duplicate artifact; stale version overwrites; non-COMMITTED evidence returned by normal reads.
EDGE_CASE_TESTS: Crash before/after each staged protocol step; commit succeeds but acknowledgement is lost; recovery sees missing/mismatched artifact; concurrent duplicate submissions; cleanup interrupted after abort.
ACCEPTANCE_CRITERIA: Every transaction has one explicit transaction state; only fully verified complete state is COMMITTED; transaction state is not confused with operation-result status; duplicate/revision conflicts are safe; uncertain states remain non-success; non-COMMITTED evidence is never returned by normal reads.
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

Every persistence transaction has one explicit transaction state:
- COMMITTED: all required durable components are verified and visible.
- ABORTED: no component is exposed as committed and cleanup/rollback is complete.
- PENDING_RECOVERY: interruption occurred and a recovery record exists.
- QUARANTINED: integrity or consistency cannot be established.
- UNKNOWN: commit state cannot be determined.

These values describe the persistence transaction, not the terminal outcome of the enclosing operation. Every public operation separately returns the 03-contracts operation-result envelope: SUCCEEDED is permitted only when the owning operation's postconditions are established; REJECTED/FAILED/CANCELLED/INDETERMINATE carry the required failure reference. A transaction state of PENDING_RECOVERY, QUARANTINED, or UNKNOWN MUST NOT be represented as operation success. If the external effect/commit result cannot be established, the operation outcome is INDETERMINATE pending reconciliation.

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

04 atomic primitives + 15 evidence hash-integrity → transaction-boundary policy → record immutability/storage/repository/migration consumers

This policy does not depend on repository contracts or storage schemas.

## 8. Required verification

Test database atomicity, staged artifact recovery, crash at every protocol boundary, duplicate operation IDs, version conflicts, disk-full, and no read of non-COMMITTED evidence.

