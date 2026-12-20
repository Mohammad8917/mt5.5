<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0365
FILE_NAME: evidence_repository_contract.md
FILE_PATH: architecture/domains/15-persistence/repositories/evidence_repository_contract.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 15-persistence
SUBDOMAIN: repositories
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the persistence repository contract for storing, retrieving, and verifying evidence artifact records and references.
SCOPE: Evidence-specific repository operations, artifact/metadata association, integrity verification access, and retention lifecycle integration.
OUT_OF_SCOPE: Evidence reference schema ownership, raw capture implementation, and generic repository port semantics.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03-contracts generic repository-port and evidence-reference/provenance contracts; 14-safety privacy/authorization constraints; and 15-persistence evidence storage/hash-integrity/transaction/retention contracts only.
FORBIDDEN_DEPENDENCIES: Capture/OCR implementation, privacy classification ownership, diagnostic export authorization, and concrete storage backend implementation.
DEPENDENCY_DIRECTION: 06-observation and other evidence producers define artifact/provenance meaning; 15-persistence defines repository operations and storage guarantees. 14-safety constraints apply to access and retention.
UPSTREAM_DEPENDENCIES: 03 generic repository-port and evidence-reference/provenance contracts; 14-safety privacy/authorization constraints; 15-persistence evidence storage model, hash integrity, transaction boundary, and retention policy.
DOWNSTREAM_CONSUMERS: 06-observation and other evidence producers; 13-drawing/14-safety/16-application consumers; 15-persistence evidence adapters.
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
DATA_OWNERSHIP: 15-persistence owns evidence repository operations, artifact/metadata atomic persistence, and integrity verification access. Producing domains own artifact content/provenance; 14-safety owns privacy constraints.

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

# Evidence Repository Contract

## 1. Responsibility

This contract defines the storage-facing operations for persisting, retrieving, and verifying evidence artifacts and their metadata. It does not own capture, provenance semantics, hash algorithms, or storage layout.

## 2. Operations

The repository port MUST provide:
- create/store one evidence bundle using the atomic staged-commit protocol;
- retrieve a committed artifact/manifest by stable evidence reference;
- retrieve metadata without exposing raw storage locators;
- verify artifact, metadata, and manifest integrity;
- query evidence by approved provenance/target/time references;
- quarantine an integrity-failed artifact;
- submit a retention-authorized deletion request and retrieve its verification result.

Repository methods return typed success/failure outcomes and stable evidence references. They MUST NOT expose backend paths or permit unverified direct mutation.

## 3. Write semantics

A store operation is idempotent by operation/evidence identity. The repository returns COMMITTED only after all artifact bytes, metadata, manifest, and integrity checks are durable. STAGED/UNKNOWN records are not visible through normal reads.

A duplicate evidence ID with different bytes/metadata is a conflict, not an overwrite.

## 4. Read semantics

Reads return immutable content/metadata references plus integrity and lifecycle status. Integrity verification failure quarantines the record and prevents normal consumer access. A repository read MUST NOT silently repair or rewrite the artifact.

## 5. Retention boundary

The repository does not decide retention duration or deletion eligibility. It executes only a valid deletion command from the 15-persistence retention lifecycle and records a verifiable deletion outcome. 14-safety privacy constraints and any active legal hold remain mandatory.

## 6. Dependency direction

03 generic repository-port rules + 03 evidence references + 15 evidence storage/hash/transaction/retention contracts → 15 evidence-specific repository port → producers/consumers and backend adapters

## 7. Required verification

Test atomic bundle store, idempotency, duplicate conflict, committed-only reads, hash mismatch quarantine, authorized deletion, and no raw path exposure.

