<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0364
FILE_NAME: analysis_repository_contract.md
FILE_PATH: architecture/domains/15-persistence/repositories/analysis_repository_contract.md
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
PRIMARY_RESPONSIBILITY: Defines the persistence repository contract for storing, retrieving, and superseding analysis records.
SCOPE: Analysis-specific repository operations, identity/query semantics, lifecycle persistence, and consistency guarantees.
OUT_OF_SCOPE: Analysis proposal schema ownership, generic repository port semantics, and analysis interpretation.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 11-intelligence analysis record contract, 03-contracts generic repository/stable identity contracts, 14-safety privacy/authorization constraints, and 15-persistence analysis storage/transaction/schema/retention contracts only.
FORBIDDEN_DEPENDENCIES: Analysis proposal/interpretation rules, market data acquisition, chart presentation, and concrete database engine implementation.
DEPENDENCY_DIRECTION: 11-intelligence defines analysis record meaning and lifecycle semantics; 15-persistence defines the storage-facing repository contract and adapters. Application services depend on the port, not backend internals.
UPSTREAM_DEPENDENCIES: 11 analysis record schema; 03 generic repository/stable identity; 14-safety privacy/authorization constraints; 15-persistence analysis storage model, transaction boundary, schema migration, and retention policy.
DOWNSTREAM_CONSUMERS: 11-intelligence analysis services; 16-application orchestration; 15-persistence analysis repository adapters.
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
DATA_OWNERSHIP: 15-persistence owns repository operations and persistence guarantees. 11-intelligence owns analysis record schema and semantic content; application owns orchestration.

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

# Analysis Repository Contract

## 1. Responsibility

This contract defines storage-facing operations for immutable analysis records and their revision/supersession history. It does not own analysis semantics, scoring, or workflow orchestration.

## 2. Operations

The repository port MUST provide:
- append a new analysis record/revision;
- retrieve by stable analysis ID and revision;
- query by request/correlation, symbol/timeframe, source references, and rulebook/model versions;
- retrieve revision/supersession lineage;
- retrieve the latest accepted revision under an explicit query policy;
- submit retention-authorized deletion and retrieve its audit result.

## 3. Write semantics

Append is idempotent by operation/record identity. A revision update must include the expected prior revision; concurrent changes return a conflict. The repository MUST NOT overwrite an accepted analysis record or choose business meaning for the latest record.

## 4. Read semantics

Queries preserve source schema version, exact timestamps, source evidence references, and rulebook/model/tool versions. Incompatible records return explicit compatibility status rather than being silently reinterpreted.

## 5. Ownership and retention

11-intelligence owns logical analysis record schema and semantics. 15-persistence owns repository and storage guarantees. Retention/deletion is executed only through the 15-persistence retention lifecycle and applicable 14-safety constraints.

## 6. Dependency direction

11 analysis schema + 03 generic repository/identity + 15 analysis storage/transaction/schema/retention → analysis repository port → 11/16 consumers and persistence adapters

## 7. Required verification

Test append-only revisions, expected-version conflict, lineage retrieval, exact query semantics, schema compatibility, and retention authorization.

