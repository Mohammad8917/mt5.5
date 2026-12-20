<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0360
FILE_NAME: diagnostic_artifact_atomic_write_and_rotation.md
FILE_PATH: architecture/domains/15-persistence/operations/diagnostic_artifact_atomic_write_and_rotation.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 15-persistence
SUBDOMAIN: operations
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines atomic persistence and rotation mechanics for diagnostic artifacts.
SCOPE: Atomic write lifecycle, rotation boundaries, partial-write recovery, and file integrity expectations.
OUT_OF_SCOPE: Diagnostic content redaction, retention duration policy, and diagnostic export authorization.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Diagnostic record contracts, 04-platform atomic filesystem operations, and 15-persistence transaction/retention/evidence-integrity policies only.
FORBIDDEN_DEPENDENCIES: Diagnostic content generation, privacy/redaction policy ownership, export authorization, and application incident interpretation.
DEPENDENCY_DIRECTION: 15-persistence owns atomic write, rotation, and partial-file recovery mechanics. 14-safety defines privacy/redaction constraints; diagnostic producers own content and application/export consumers own authorization.
UPSTREAM_DEPENDENCIES: Diagnostic record contracts; 04-platform atomic filesystem operations; 15-persistence transaction boundary, retention, and evidence integrity.
DOWNSTREAM_CONSUMERS: Diagnostic repositories, observability consumers, runtime recovery, authorized export adapters, and 18-validation.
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
DATA_OWNERSHIP: 15-persistence owns file-level write/rotation lifecycle. Producing domains own diagnostic content; 14-safety owns redaction/privacy rules; export authorization remains 14-safety owned.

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

# Diagnostic Artifact Atomic Write and Rotation Contract

## 1. Responsibility

This contract defines crash-safe writing and rotation of diagnostic files. It does not own diagnostic content semantics, retention durations, or evidence provenance.

## 2. Atomic write protocol

Every diagnostic artifact MUST be written to a unique staging location, flushed to durable storage, integrity-hashed, and validated before promotion to its final immutable locator. Promotion uses the 04-platform atomic filesystem operation supported by the target filesystem; the containing directory metadata is flushed where the platform requires it.

The final record is marked COMMITTED only after the final bytes and metadata are verified. A crash before commit leaves a recoverable STAGED state; a hash mismatch is QUARANTINED.

## 3. Rotation rules

Rotation is driven only by the canonical 15-persistence retention/deletion decision and explicit diagnostic size/count policy. Rotation MUST NOT delete the only valid copy of a diagnostic artifact or bypass a legal hold/integrity incident.

Rotation is versioned and records the exact artifact IDs/locators, policy version, and deletion result. No wildcard deletion or overwrite-in-place is permitted.

## 4. Recovery

On startup, reconcile staging records and final artifacts. Complete promotion only when expected hashes/metadata match; otherwise quarantine. Orphan staging files are not automatically deleted until their transaction identity and retention eligibility are established.

## 5. Failure behavior

Disk-full, flush/rename failure, hash mismatch, metadata mismatch, or uncertain commit returns non-COMMITTED and preserves enough state for recovery. No partial diagnostic file is exposed as complete.

## 6. Dependency direction

04 atomic filesystem + 15 integrity/transaction/retention contracts → diagnostic atomic-write/rotation adapter

## 7. Required verification

Test crash at every write boundary, atomic promotion, hash mismatch, disk-full, orphan staging, legal hold, and no overwrite-in-place.

