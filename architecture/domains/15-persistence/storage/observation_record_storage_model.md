<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0371
FILE_NAME: observation_record_storage_model.md
FILE_PATH: architecture/domains/15-persistence/storage/observation_record_storage_model.md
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
PRIMARY_RESPONSIBILITY: Defines the persisted storage representation for normalized visual and market observation records.
SCOPE: Observation record/batch schema, source/evidence references, precision, provenance linkage, and indexes.
OUT_OF_SCOPE: Observation extraction semantics, market interpretation, and repository operation contract.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 06-observation observation/batch contracts, 03-contracts evidence/provenance references, and 15-persistence immutability/transaction/schema-migration/UTC timestamp policies only.
FORBIDDEN_DEPENDENCIES: OCR/capture algorithms, market-data normalization rules, market-structure interpretation, and concrete database engine internals.
DEPENDENCY_DIRECTION: 06-observation owns logical observation fields and provenance semantics; 15-persistence owns physical storage schema, indexes, and serialization. Repository adapters must preserve the source contract.
UPSTREAM_DEPENDENCIES: 06-observation observation/batch contracts; 03-contracts evidence/provenance references; 15-persistence record immutability, transaction boundary, schema migration, and UTC timestamp policies.
DOWNSTREAM_CONSUMERS: 15-persistence observation repository/adapters; 09-market-data and 10-market-structure consumers; backup/recovery; 18-validation.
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
DATA_OWNERSHIP: 15-persistence owns physical observation storage representation and indexes. 06-observation owns logical observation schema, provenance, and meaning.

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

# Observation Record Storage Model

## 1. Responsibility

This model defines the durable physical representation of normalized observation records and batches. 06-observation owns the logical schema, field meaning, provenance, and observation lifecycle.

## 2. Storage representation

Each persisted batch preserves:
- canonical batch identity and schema version;
- symbol/timeframe/chart/terminal context references;
- observation record identities and ordering;
- exact event/observed timestamps and time-source status;
- normalized observation payload in the owning 06 schema version;
- source evidence/provenance references;
- precision/completeness/freshness status references;
- integrity and commit-state metadata.

The persistence layer MUST NOT reinterpret market values, infer missing OHLCV fields, or normalize a value differently from the 06/09 source contracts.

## 3. Evidence linkage

Observation records reference evidence artifacts by stable evidence reference. Raw screenshots are stored once in the evidence store; observation rows MUST NOT duplicate image bytes or replace provenance with a file path.

## 4. Immutability and atomicity

Committed observation batches and records are immutable. Corrections create new versions/records with explicit supersession references. Batch commit is atomic: readers see the entire committed batch or none of it.

## 5. Indexing and query boundaries

Indexes may support exact symbol, timeframe, observation time, batch ID, and source evidence reference queries. Indexes MUST NOT change source ordering or discard precision. Query results expose schema version and provenance references.

## 6. Failure behavior

Schema mismatch, missing source evidence reference, invalid timestamp status, or incomplete batch commit prevents the batch from being exposed as committed.

## 7. Dependency direction

06 observation schema + 03 evidence refs + 15 integrity/transaction/time/migration policies → observation storage model → observation repository contract/adapters

## 8. Required verification

Test complete batch atomicity, source schema preservation, evidence references, exact precision/time, duplicate IDs, migration, and no screenshot-byte duplication.

