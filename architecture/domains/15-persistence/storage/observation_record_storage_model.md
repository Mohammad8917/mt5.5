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

ALLOWED_DEPENDENCIES: 03-contracts stable identity/evidence/provenance references and 15-persistence immutability/transaction/schema-migration/UTC timestamp policies only.
FORBIDDEN_DEPENDENCIES: OCR/capture algorithms, market-data normalization rules, market-structure interpretation, and concrete database engine internals.
DEPENDENCY_DIRECTION: 15 owns the opaque observation envelope and physical storage representation; 06 owns individual Observation/Provenance/Lineage meaning; 09 owns MarketObservationBatch meaning. External use cases reach stored records only through consumer-owned ports.
UPSTREAM_DEPENDENCIES: 03-contracts stable identity/evidence/provenance references; 15-persistence record immutability, transaction boundary, schema migration, and UTC timestamp policies.
DOWNSTREAM_CONSUMERS: 15-persistence Observation adapter, backup/recovery adapters, and 16/18 consumers through their declared public ports only. 09/10 consume source-owned observation/batch contracts, not this private storage model.
PUBLIC_INTERFACES: NONE — this is an internal 15-persistence storage representation, not a public port.
INTERNAL_INTERFACES: 15-private opaque observation envelope, physical representation, and indexes; adapter-only.
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: TBD — typed contract required where applicable.
OUTPUTS: TBD — typed contract required where applicable.
PRECONDITIONS: TBD
POSTCONDITIONS: TBD
ERROR_CONTRACT: TBD
FAILURE_BEHAVIOR: TBD
VALIDATION_RULES: TBD
DATA_OWNERSHIP: 15 owns the opaque envelope, physical storage representation, and indexes. 06 owns individual observation payload meaning; 09 owns MarketObservationBatch meaning.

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
# Observation Record Storage Envelope

## 1. Responsibility

This model defines the persistence-owned envelope and physical representation for observation records. It does not define observation semantics or duplicate the 06-observation payload schema.

## 2. Generic envelope

Each stored observation record binds:
- stable record and batch identity;
- opaque payload reference or exact canonical payload bytes;
- source payload schema ID/version owned by 06-observation;
- capture/source/provenance references from 03-contracts;
- UTC event/ingest timestamps and clock provenance;
- integrity/commit status, transaction identity, and retention-class reference.

The payload is opaque to 15-persistence. Persistence MUST NOT inspect or reinterpret observation fields.

## 3. Serialization and integrity

The envelope preserves exact payload bytes and schema identity. Canonicalization rules for the observation payload are owned by 06-observation; 15-persistence records the declared canonicalization/schema version and applies the approved integrity/immutability policies.

No record is COMMITTED while required integrity status is unavailable or unverified.

## 4. Transaction and lifecycle

A batch is committed atomically. Partial batch writes are not visible as committed records. Corrections create a new record/revision with lineage; committed payload bytes are immutable.

## 5. Query/index boundary

Indexes may use stable envelope fields such as record identity, source reference, schema version, and UTC timestamps. They MUST NOT duplicate or reinterpret domain-specific observation semantics.

## 6. Dependency direction

06 observation payload schema → opaque schema reference/payload → 15 generic storage envelope and repository adapter

15-persistence does not import 06-observation schema definitions.

## 7. Required verification

Test opaque payload round-trip, schema-version preservation, exact-byte integrity, atomic batch commit, partial-write invisibility, immutability, and query indexes limited to envelope fields.

