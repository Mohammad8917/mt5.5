<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0357
FILE_NAME: record_immutability_policy.md
FILE_PATH: architecture/domains/15-persistence/integrity/record_immutability_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 15-persistence
SUBDOMAIN: integrity
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines immutability and append-only constraints for persisted records that must preserve audit or evidence history.
SCOPE: Immutable record classes, permitted append/correction patterns, tamper detection, and revision semantics.
OUT_OF_SCOPE: Domain data ownership, record schema definitions, and backup/restore execution.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03-contracts stable identifier/version contracts, 14-safety privacy constraints, 15-persistence evidence hash integrity, and transaction-boundary policy only.
FORBIDDEN_DEPENDENCIES: Domain-specific record field definitions, domain decision semantics, backup transport, and UI presentation.
DEPENDENCY_DIRECTION: 15-persistence owns persisted-record immutability and append/correction mechanics. Source domains own record meaning and schema; corrections must preserve the original audit trail.
UPSTREAM_DEPENDENCIES: 03-contracts stable identifier/version contracts; 14-safety privacy constraints; 15-persistence evidence hash integrity and transaction-boundary policy.
DOWNSTREAM_CONSUMERS: 15-persistence storage models/repositories/migration/retention/backup; 18-validation.
PUBLIC_INTERFACES: Normative immutability, append/correction, supersession, and deletion-separation rules in sections 2–6; no callable API is defined.
INTERNAL_INTERFACES: Not applicable; this file specifies persistence policy and does not define implementation modules.
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: A committed record's stable identity and version; record class/owning-domain schema reference; correction reason and actor/source reference; provenance reference; prior-record reference for supersession; expected version for conditional writes; integrity/manifest references where applicable; and separately authorized retention-deletion request/reference.
OUTPUTS: Either an unchanged prior committed record plus a newly appended immutable superseding version, or an explicit non-success outcome. A deletion request is handled only through the separate retention/deletion lifecycle and produces auditable, verifiable deletion evidence; this policy does not itself delete records.
PRECONDITIONS: The target record identity/version is resolvable; the owning domain's record meaning/schema remains authoritative; a correction supplies prior-record linkage, reason, actor/source, and provenance; conditional writes supply the expected version; applicable integrity and transaction guarantees are available.
POSTCONDITIONS: The prior committed record's content and identity remain unchanged. A correction is represented by a new version linked to its predecessor. No immutable record is overwritten using last-write-wins. Any deletion is separately authorized, retention-governed, audited, and verified.
ERROR_CONTRACT: Missing/malformed identity or version maps to the 03-contracts INVALID_INPUT category; expected-version conflict maps to CONFLICT; detected hash mismatch maps to INTEGRITY_FAILURE. Failure occurrence details conform to the 03 failure-report contract and operation outcomes to the 03 operation-result contract. No new public error codes are introduced here.
FAILURE_BEHAVIOR: Missing identity/version, revision conflict, integrity mismatch, or incomplete commit prevents exposure as COMMITTED. Preserve the prior committed version. Integrity mismatch quarantines the affected record; never rewrite the expected digest to force acceptance. Unknown commit state remains non-success pending reconciliation.
VALIDATION_RULES: Validate stable identity and version; verify expected-version condition; require predecessor/reason/actor-or-source/provenance for corrections; verify applicable evidence hash/manifest references; enforce transaction commit state; reject in-place mutation and last-write-wins; ensure deletion is routed through retention policy and applicable safety constraints.
DATA_OWNERSHIP: 15-persistence owns persisted-record immutability mechanics. Source domains own record content and semantic corrections; no persistence policy may silently rewrite source meaning.

INVARIANTS: Committed immutable record identity/content never change; correction creates a linked new version; supersession never erases history; concurrent writes use expected-version/compare-and-swap semantics; deletion is separate from mutation and must be audited/verified; integrity mismatch quarantines and never authorizes digest replacement; prior committed state survives failed correction.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Mandatory for the historical record classes listed in section 2 after commit; a mutable projection is permitted only when explicitly defined by the owning domain and kept separate from historical records.
CONCURRENCY_SAFETY: Mandatory expected-version/compare-and-swap for concurrent writes; stale-version writes fail explicitly and cannot overwrite a newer committed version.
THREAD_SAFETY: Define if applicable.
RESOURCE_MANAGEMENT: Define if applicable.
SECURITY_REQUIREMENTS: TBD
PRIVACY_REQUIREMENTS: TBD
LOGGING_POLICY: TBD
OBSERVABILITY: TBD
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Verify append-only corrections, supersession lineage, concurrent-write conflicts, deletion separation, hash-mismatch quarantine, incomplete-commit handling, and preservation of prior committed records.
UNIT_TESTS: Reject in-place mutation; append correction with predecessor linkage; validate correction metadata; reject stale expected version; preserve prior version after failed write.
INTEGRATION_TESTS: Verify transaction failure preserves prior committed version; integrity mismatch quarantines; retention deletion is separate and leaves auditable deletion evidence.
CONTRACT_TESTS: Verify stable identity/version references, expected-version conflict semantics, correction/supersession linkage, and non-success mapping through 03 result/failure contracts.
REGRESSION_TESTS: TBD
NEGATIVE_TESTS: Last-write-wins overwrite; correction without predecessor/reason/provenance; missing version; stale expected version; hash mismatch followed by digest rewrite; deletion bypassing retention authorization.
EDGE_CASE_TESTS: Concurrent corrections against one version; crash during supersession; uncertain commit; retention deletion after supersession; integrity mismatch on a historical predecessor.
ACCEPTANCE_CRITERIA: No committed historical record is mutated in place; every correction creates a verifiable predecessor link; stale concurrent writes cannot overwrite; integrity mismatch quarantines; deletion cannot bypass retention/safety controls; failed operations preserve prior committed state.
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

# Persisted Record Immutability Policy

## 1. Responsibility

This policy defines append-only and immutability requirements for persisted records whose history must remain auditable. It does not define domain fields or retention schedules.

## 2. Immutable record classes

Evidence manifests, observation records/batches, analysis revisions, drawing audit records, authorization/audit references, and recovery checkpoints are immutable after commit unless their owning domain explicitly defines a mutable projection separate from the historical record.

## 3. Correction and supersession

A correction MUST create a new record/version referencing the prior record and recording the reason, actor/source, and provenance. The original content and identity remain unchanged. Supersession does not erase the prior record.

No last-write-wins update is permitted for immutable records. Concurrent writes must use an expected-version/compare-and-swap condition; conflicts are explicit.

## 4. Deletion separation

Immutability prohibits in-place alteration, not an authorized retention deletion. Deletion is a separate lifecycle operation governed exclusively by the 15-persistence retention/deletion policy and applicable 14-safety constraints. Deletion must be audited and verified; it must not rewrite surviving records to conceal the deletion.

## 5. Integrity binding

Immutable evidence records retain the hash/manifest references required by the evidence-integrity policy. A hash mismatch quarantines the record; it does not authorize rewriting the expected digest.

## 6. Failure behavior

Missing identity/version, concurrent revision conflict, failed integrity check, or incomplete commit prevents the record from being exposed as committed. Recovery must preserve the prior committed version.

## 7. Dependency direction

03 stable identity/version + evidence integrity + transaction guarantees → immutability policy → repositories/storage/retention/migration consumers

This policy does not depend on repository implementations or retention schedules.

## 8. Required verification

Test append-only corrections, supersession, concurrent-write conflicts, deletion separation, hash mismatch quarantine, and preservation of prior committed records.

