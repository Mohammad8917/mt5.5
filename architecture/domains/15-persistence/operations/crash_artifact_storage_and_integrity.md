<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0359
FILE_NAME: crash_artifact_storage_and_integrity.md
FILE_PATH: architecture/domains/15-persistence/operations/crash_artifact_storage_and_integrity.md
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
PRIMARY_RESPONSIBILITY: Defines storage and integrity requirements for artifacts produced during process/runtime crashes.
SCOPE: Crash artifact classes, atomic persistence, integrity linkage, incomplete artifact handling, and recovery accessibility.
OUT_OF_SCOPE: Crash detection, runtime restart policy, and general evidence retention.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 04-platform runtime crash context/atomic filesystem, 03-contracts evidence/provenance, 14-safety privacy constraints, and 15-persistence evidence integrity/transaction policies only.
FORBIDDEN_DEPENDENCIES: Crash detection, process supervision/restart decisions, incident interpretation, and application recovery orchestration.
DEPENDENCY_DIRECTION: 15-persistence owns durable crash-artifact write/integrity mechanics. Runtime/platform domains detect and describe failures; recovery/application domains decide how to resume using verified artifacts.
UPSTREAM_DEPENDENCIES: 04-platform runtime crash context/atomic filesystem; 03-contracts evidence/provenance; 14-safety privacy constraints; 15-persistence evidence integrity/transaction.
DOWNSTREAM_CONSUMERS: Runtime recovery, diagnostics, evidence repositories, support export subject to 14-safety policy, and 18-validation.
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
DATA_OWNERSHIP: 15-persistence owns durable crash-artifact storage and integrity metadata. Runtime/platform domains own crash observations; application owns recovery decisions.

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

# Crash Artifact Storage and Integrity Contract

## 1. Responsibility

This contract defines durable handling of crash diagnostics and associated evidence. It does not define crash detection, runtime recovery decisions, or application logging semantics.

## 2. Accepted artifacts

Only explicitly approved crash artifacts may be persisted: bounded diagnostic records, crash metadata, approved stack/context snapshots, and referenced evidence artifacts. Each item must have a purpose, schema version, source/runtime identity, timestamp provenance, integrity manifest, and privacy classification.

Screenshots, window metadata, account context, and memory-derived data may contain sensitive content. Collection and persistence must be minimized and constrained by 14-safety privacy rules. Secrets, credentials, authentication tokens, and unrelated personal/account data MUST NOT be included.

## 3. Integrity and atomicity

Crash artifacts use the 15-persistence evidence hash-integrity and transaction-boundary policies. Artifact bytes and metadata are committed as one logical bundle. Only COMMITTED, integrity-verified artifacts are available to normal diagnostic queries.

## 4. Recovery separation

A crash artifact is evidence, not a recovery command. Recovery decisions are made by the owning runtime/application workflow using verified checkpoint and state contracts. Persisting a crash record MUST NOT automatically replay an action or restart a terminal interaction.

## 5. Retention and export

Retention and deletion follow the canonical 15-persistence lifecycle and 14-safety privacy constraints. Export requires an explicit authorized purpose and must preserve integrity/provenance references while minimizing unrelated content.

## 6. Failure behavior

Integrity mismatch, incomplete bundle, unknown source, privacy classification failure, or partial commit quarantines the artifact. No false COMMITTED status is permitted.

## 7. Dependency direction

04 runtime crash context + 03 evidence/provenance + 15 integrity/transaction + 14 privacy → crash artifact storage → diagnostic/backup/recovery consumers

## 8. Required verification

Test complete crash bundle, crash during persistence, hash mismatch, sensitive-content exclusion, retention/hold, and no automatic action replay.

