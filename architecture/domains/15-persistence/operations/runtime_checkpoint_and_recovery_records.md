<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0362
FILE_NAME: runtime_checkpoint_and_recovery_records.md
FILE_PATH: architecture/domains/15-persistence/operations/runtime_checkpoint_and_recovery_records.md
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
PRIMARY_RESPONSIBILITY: Defines persisted checkpoint and recovery-record formats needed to resume or diagnose runtime state after interruption.
SCOPE: Checkpoint identity, recovery record linkage, consistency markers, and recovery-readiness semantics.
OUT_OF_SCOPE: Runtime recovery algorithm, process supervision, and application-specific state transition policy.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 04-platform runtime lifecycle/clock context, source-domain state snapshot contracts, 03-contracts stable identity/trace references, and 15-persistence immutability/integrity/UTC timestamp policies only.
FORBIDDEN_DEPENDENCIES: Runtime state machine ownership, process supervision, application recovery decisions, and market-analysis logic.
DEPENDENCY_DIRECTION: 16-application owns the RecoveryCheckpointPersistencePort and recovery use-case semantics; 15-persistence implements the port and owns durable checkpoint record format/storage/integrity; source domains own snapshot schema and meaning.
UPSTREAM_DEPENDENCIES: 04-platform runtime lifecycle/clock context; source-domain snapshot contracts; 03 stable identity/trace; 15-persistence immutability/integrity/UTC timestamp.
DOWNSTREAM_CONSUMERS: 15-persistence checkpoint adapters; 16-application recovery workflow through RecoveryCheckpointPersistencePort; diagnostics; 18-validation through approved evidence references only.
PUBLIC_INTERFACES: NONE — the consumer-facing RecoveryCheckpointPersistencePort is owned by 16-application.
INTERNAL_INTERFACES: 15-private checkpoint record format, repository adapter, and storage gateway; not exported.
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: TBD — typed contract required where applicable.
OUTPUTS: TBD — typed contract required where applicable.
PRECONDITIONS: TBD
POSTCONDITIONS: TBD
ERROR_CONTRACT: TBD
FAILURE_BEHAVIOR: TBD
VALIDATION_RULES: TBD
DATA_OWNERSHIP: 15 owns durable checkpoint record format, storage, and integrity mechanics. 16 owns the public recovery port and recovery decisions; each source domain owns its snapshot schema and semantic meaning.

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

# Runtime Checkpoint and Recovery Record Contract

## 1. Responsibility

This contract defines durable checkpoint/recovery record content and state semantics. It does not decide when the application should restart or replay an interaction.

## 2. Checkpoint content

A checkpoint MUST bind:
- checkpoint ID, schema version, and runtime/process generation;
- application/configuration/contract versions;
- current workflow/correlation identity;
- last known committed domain-state references;
- observation/evidence/analysis references required to reconstruct context;
- UTC timestamp provenance and source clock status;
- outstanding operation IDs and their explicit state (never inferred complete);
- integrity/commit status.

Secrets, credentials, and unbounded in-memory snapshots MUST NOT be persisted.

## 3. In-flight operation rule

An action that was dispatched but lacks a verified postcondition MUST be checkpointed as PARTIAL/UNKNOWN/PENDING_RECONCILIATION, never as completed. Recovery MUST re-observe and reconcile the target before considering any continuation. No automatic replay of state-changing input is permitted.

## 4. Restore protocol

Restore validates checkpoint integrity, schema compatibility, runtime generation, source references, and current terminal/chart state. Any target/window/authorization reference from the prior process must be revalidated; prior focus or authorization is not carried forward.

## 5. Outcomes

Return RESTORE_READY, RESTORE_BLOCKED, RECOVERY_REQUIRED, or UNKNOWN with exact checkpoint and validation references.

## 6. Failure behavior

Corrupt checkpoint, incompatible schema, missing source evidence, uncertain operation state, or target-generation mismatch blocks restore. The prior committed checkpoint remains immutable.

## 7. Dependency direction

04 runtime lifecycle + 03 identity/trace + 15 immutability/time/integrity → checkpoint record contract → 16 application recovery consumers and 15 repository adapters

## 8. Required verification

Test clean checkpoint, crash during checkpoint, in-flight input, schema mismatch, stale target, missing evidence, and no automatic replay.
