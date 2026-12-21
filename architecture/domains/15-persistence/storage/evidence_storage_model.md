<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0370
FILE_NAME: evidence_storage_model.md
FILE_PATH: architecture/domains/15-persistence/storage/evidence_storage_model.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 15-persistence
SUBDOMAIN: storage
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the persisted storage representation and association model for evidence artifacts and their metadata.
SCOPE: Evidence artifact/metadata association, content-addressed references, integrity fields, storage locator, and versioning.
OUT_OF_SCOPE: Evidence capture, provenance semantics, retention policy, and repository operation contract.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03-contracts evidence-reference/provenance contracts, 14-safety evidence privacy constraints, and 15-persistence evidence hash-integrity/record-immutability/transaction/schema-migration/UTC timestamp policies only.
FORBIDDEN_DEPENDENCIES: Evidence capture, provenance decision-making, privacy classification, retention scheduling, and concrete storage engine implementation.
DEPENDENCY_DIRECTION: 15-persistence owns physical artifact/metadata association and storage representation. Evidence-producing domains own artifact bytes and provenance facts; 14-safety constrains privacy and 15-persistence retention policy governs lifecycle.
UPSTREAM_DEPENDENCIES: 03-contracts evidence-reference/provenance; 14-safety evidence privacy constraints; 15-persistence hash integrity, record immutability, transaction boundary, schema migration, and UTC timestamp policies.
DOWNSTREAM_CONSUMERS: 15-persistence Evidence adapter; 16 EvidenceSubmissionPort adapter; 18 EvidenceReviewPort adapter; backup/recovery adapters. Evidence-producing domains and reviewers do not access this storage model directly.
PUBLIC_INTERFACES: NONE — this is an internal 15-persistence storage representation, not a public port.
INTERNAL_INTERFACES: 15-private artifact/metadata association, locator, and storage representation; adapter-only.
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: TBD — typed contract required where applicable.
OUTPUTS: TBD — typed contract required where applicable.
PRECONDITIONS: TBD
POSTCONDITIONS: TBD
ERROR_CONTRACT: TBD
FAILURE_BEHAVIOR: TBD
VALIDATION_RULES: TBD
DATA_OWNERSHIP: 15-persistence owns physical evidence storage representation and atomic artifact/metadata linkage. Producing domains own artifact bytes/provenance; 14-safety owns privacy constraints.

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

# Evidence Storage Model

## 1. Responsibility

This model defines the physical persistence representation and artifact/metadata association for evidence. It does not own evidence provenance semantics, capture, retention, or repository operations.

## 2. Storage records

The physical model must preserve, without reinterpretation:
- evidence artifact identity/reference;
- opaque storage locator and media type;
- exact byte length and immutable content hash/algorithm profile;
- canonical metadata/manifest hash;
- source provenance and capture references;
- UTC timestamp references with source/precision status;
- privacy classification supplied by the owning source/safety policy;
- schema version and lifecycle state.

The logical evidence/provenance fields remain owned by 03-contracts and the producing domain. This storage model defines how those references and artifact bytes are durably associated.

## 3. Artifact/metadata atomicity

A screenshot/image and its metadata are one logical evidence bundle. A bundle may contain multiple related artifacts, but the manifest MUST bind all members and their hashes.

The storage lifecycle is:
- STAGED: artifact bytes and metadata are being persisted; invisible to normal reads.
- COMMITTED: every artifact exists at its immutable final locator and all hashes/manifest checks pass.
- QUARANTINED: integrity or association cannot be established.
- ABORTED: staging failed and no committed evidence is exposed.

The implementation follows the 15-persistence transaction-boundary protocol. A record MUST NOT be COMMITTED if any required artifact or metadata member is missing or mismatched.

## 4. Locator and immutability

Storage locators are opaque references, not public filesystem paths. Artifact bytes are immutable after commit. Replacement creates a new artifact identity/revision; it never overwrites bytes behind an existing evidence reference.

Staged temporary files and unreferenced artifacts are recoverable/cleanup candidates only through the retention lifecycle; no ad hoc deletion is allowed.

## 5. Read behavior

Normal repository reads return only COMMITTED artifacts. Every read may request integrity verification; failed verification quarantines the artifact and prevents normal consumption. Metadata-only lookup must still expose integrity/lifecycle status.

## 6. Dependency direction

03 evidence reference/provenance + hash/immutability/transaction/schema/time policies → evidence storage model → evidence repository contract/adapters

This model does not depend on repository operations.

## 7. Required verification

Test image+metadata atomicity, multi-artifact bundle, crash at each staging boundary, hash mismatch, missing metadata, missing bytes, immutable committed locator, and no read of STAGED evidence.

