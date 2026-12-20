<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0366
FILE_NAME: observation_repository_contract.md
FILE_PATH: architecture/domains/15-persistence/repositories/observation_repository_contract.md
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
PRIMARY_RESPONSIBILITY: Defines the persistence repository contract for storing, retrieving, and querying normalized visual/market observation records.
SCOPE: Observation-specific repository operations, batch/record identity, provenance linkage, and retrieval consistency.
OUT_OF_SCOPE: Observation schema ownership, visual extraction implementation, and generic repository port semantics.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 06-observation observation/batch contracts, 03-contracts evidence/provenance and generic repository port, 14-safety privacy/authorization constraints, and 15-persistence observation storage/transaction/schema/retention contracts only.
FORBIDDEN_DEPENDENCIES: OCR/capture implementation, observation interpretation, market-structure analysis, chart presentation, and concrete storage backend internals.
DEPENDENCY_DIRECTION: 06-observation owns observation schema and semantics; 15-persistence owns the storage-facing repository contract and adapters. Consumers query through the port without depending on storage internals.
UPSTREAM_DEPENDENCIES: 06 observation/batch schema; 03 evidence/provenance and generic repository port; 14-safety privacy/authorization constraints; 15-persistence observation storage model, transaction boundary, schema migration, and retention policy.
DOWNSTREAM_CONSUMERS: 06-observation producers; 09-market-data/10-market-structure/11-intelligence consumers; 16-application; 15-persistence adapters.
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
DATA_OWNERSHIP: 15-persistence owns observation repository operations and storage guarantees. 06-observation owns observation schema, provenance, and semantic meaning.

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

# Observation Repository Contract

## 1. Responsibility

This contract defines persistence operations for immutable normalized observation records and batches. It does not own observation semantics, extraction, or market interpretation.

## 2. Operations

The repository port MUST provide:
- append one complete observation batch;
- retrieve a batch or record by stable identity;
- query records by canonical symbol/timeframe/time/source references;
- retrieve batch completeness/schema/integrity status;
- retrieve source evidence/provenance references;
- submit retention-authorized deletion and retrieve its audit result.

## 3. Write semantics

Batch append is atomic and idempotent by batch/operation identity. A committed batch is immutable. A duplicate identity with different payload is a conflict. The repository MUST preserve source field values, precision, ordering, and schema version.

## 4. Read semantics

Queries return only committed records and preserve exact timestamp/precision/source references. Partial batches, integrity failures, and schema incompatibilities are explicit outcomes, never silently filtered into apparently complete results.

## 5. Ownership and retention

06-observation owns logical observation schema and provenance. 15-persistence owns repository operations. Retention/deletion is executed only through the 15-persistence retention lifecycle and applicable 14-safety constraints.

## 6. Dependency direction

06 observation schema + 03 evidence/repository references + 15 observation storage/transaction/schema/retention → observation repository port → 09/10/11/16 consumers

## 7. Required verification

Test atomic batch append, duplicate conflict, query precision/order, committed-only reads, source evidence linkage, schema migration, and retention authorization.

