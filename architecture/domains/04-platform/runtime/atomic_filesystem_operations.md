<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0085
FILE_NAME: atomic_filesystem_operations.md
FILE_PATH: architecture/domains/04-platform/runtime/atomic_filesystem_operations.md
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
PRIMARY_RESPONSIBILITY: Defines platform-level atomic file replacement and durability guarantees for filesystem writes.
SCOPE: Staged write sequence, atomic rename/replace semantics, flush/durability boundaries, partial-write recovery, and filesystem capability limitations.
OUT_OF_SCOPE: Persistence transaction boundaries, record schema, retention/deletion policy, and application configuration semantics.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Windows filesystem adapter capabilities, platform resource lifecycle, and approved persistence atomic-write requirements only.
FORBIDDEN_DEPENDENCIES: Domain-specific record schema, direct repository ownership, cross-domain transaction orchestration, and market-analysis logic.
DEPENDENCY_DIRECTION: Platform provides atomic filesystem primitives and guarantees; persistence composes them into repository transactions and evidence storage.
UPSTREAM_DEPENDENCIES: Windows filesystem capabilities; platform resource lifecycle; persistence atomic write requirements.
DOWNSTREAM_CONSUMERS: 15-persistence repositories, evidence storage/integrity, diagnostic artifact rotation, and configuration persistence.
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
DATA_OWNERSHIP: 04-platform owns OS-level atomic filesystem capability and guarantees. 15-persistence owns record transactions and storage models.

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

# Atomic Filesystem Operations Contract

## 1. Responsibility and boundary

This contract defines platform-level guarantees for staged file writes, atomic replacement, and filesystem durability reporting. It does not define multi-record persistence transactions, repository semantics, retention, or application workflows.

## 2. Path and staging preconditions

A write target MUST be resolved beneath an approved writable root and checked against path traversal and unexpected reparse-point/symlink redirection. The staging file MUST be created exclusively with a unique operation identity and restrictive permissions.

For atomic replacement, staging and target MUST reside on the same filesystem/volume and use a supported replacement primitive. A cross-volume move, copy-and-delete fallback, or non-atomic overwrite MUST NOT be represented as atomic.

## 3. Write and replace protocol

The platform operation follows this sequence:
1. validate root, target identity, expected version, and filesystem capabilities;
2. create a unique staging file in the target directory or same-volume staging area;
3. write the complete byte sequence and handle short/failed writes;
4. flush file content and required metadata using the strongest supported durability operation;
5. verify staged length and any caller-supplied digest;
6. atomically replace or create the target using the approved filesystem primitive;
7. flush directory/namespace metadata where the platform supports it;
8. return a result that distinguishes atomic namespace replacement from confirmed crash durability.

The prior target MUST remain intact if staging or pre-replacement validation fails. The operation MUST NOT silently fall back to truncating or copying over the target.

## 4. Guarantee levels

The result MUST distinguish:
- ATOMIC_REPLACEMENT_CONFIRMED: the target name changed atomically under the declared filesystem capability;
- DURABILITY_CONFIRMED: required file and namespace flushes completed under the documented platform guarantee;
- ATOMICITY_ONLY: atomic replacement is confirmed but crash durability is not fully established;
- NOT_ATOMIC: the requested atomic guarantee is unavailable;
- UNKNOWN: the resulting state cannot be established.

A caller MUST NOT infer DURABILITY_CONFIRMED from a successful write/close alone. If the required guarantee is unavailable, the caller receives a non-success result and decides whether to abort or use a separately approved weaker protocol.

## 5. Concurrency and idempotency

Concurrent writers MUST use an explicit expected-version or operation-identity condition and an approved coordination primitive. A stale writer MUST receive a conflict rather than silently overwrite a newer target.

The platform primitive does not define business idempotency. It reports exact operation identity, target identity, observed prior state, and final guarantee level so 15-persistence can compose a transaction.

## 6. Recovery and cleanup

Interrupted staging may leave temporary files. They MUST remain distinguishable from committed targets through unique names/operation metadata. Cleanup is permitted only when ownership, age/lease expiry, and non-commit status are established. Wildcard deletion and cleanup of unknown files are prohibited.

After an interruption around replacement, the platform MUST report UNKNOWN unless it can verify whether the old or new target is present and intact. Recovery logic belongs to the persistence consumer.

## 7. Security and metadata

Preserve or explicitly set the approved ACL/owner attributes for the target. Reject unsafe path redirection and unexpected file type changes. Do not follow attacker-controlled reparse points outside the approved root. Diagnostic output MUST exclude secrets and sensitive file contents.

## 8. Dependency direction

Windows filesystem capabilities + platform resource lifecycle → atomic filesystem primitive/guarantee → 15-persistence transactions, evidence storage, and configuration persistence.

The platform contract does not depend on persistence repository or record schemas.

## 9. Required verification

Test same-volume atomic replacement, cross-volume rejection, short write, disk full, flush failure, replacement failure, crash before/after replacement, stale concurrent writer, path traversal/reparse-point attack, ACL preservation, and cleanup refusal for unknown temporary files.
