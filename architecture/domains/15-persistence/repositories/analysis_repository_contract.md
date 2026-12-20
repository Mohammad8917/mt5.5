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

ALLOWED_DEPENDENCIES: 03-contracts generic repository-port, stable identity/provenance references; 14-safety privacy/authorization constraints; and 15-persistence generic analysis envelope/storage/transaction/schema/retention contracts only.
FORBIDDEN_DEPENDENCIES: Analysis proposal/interpretation rules, market data acquisition, chart presentation, and concrete database engine implementation.
DEPENDENCY_DIRECTION: 11-intelligence owns analysis payload schema/semantics and consumes this 15-persistence analysis-specific port, which conforms to the 03 generic repository-port contract; 15-persistence accepts an opaque schema-versioned envelope and does not import 11 implementation or schema definitions.
UPSTREAM_DEPENDENCIES: 03 generic repository-port contract and stable identity/provenance references; 14-safety privacy/authorization constraints; 15-persistence generic analysis storage envelope, transaction boundary, schema migration, and retention policy.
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
# Analysis Repository Port Contract

## 1. Responsibility

This contract defines generic durable operations for schema-versioned analysis envelopes. It does not own analysis semantics, acceptance criteria, or analytical calculations.

## 2. Ownership boundary

11-intelligence owns the logical analysis payload schema, model/rulebook meaning, and analysis lifecycle. 15-persistence owns this public generic repository port, opaque envelope, and storage/transaction guarantees. The port carries the 11 schema ID/version as opaque metadata; it does not import 11 fields.

## 3. Operations

The port supports:
- save an analysis candidate envelope;
- commit an accepted analysis revision;
- retrieve by stable record/analysis-cycle identity;
- query by approved source/version/time envelope metadata;
- enumerate revisions and lineage;
- request retention-governed deletion through the canonical 15 policy.

All operations return typed 03 result/error references and explicit commit/failure state.

## 4. Invariants

Committed records are immutable. Corrections/re-analysis create new revisions with explicit lineage. A candidate is not exposed as accepted until transaction and integrity postconditions pass. Duplicate idempotency keys return the original result or a stable conflict.

## 5. Privacy and authorization

14-safety privacy/authorization constraints apply to reads, exports, and deletion. The repository does not grant access based on possession of an ID.

## 6. Failure behavior

Missing schema/source reference, integrity failure, transaction uncertainty, incompatible schema version, unauthorized access, or storage failure returns a typed non-success result. No partial success is fabricated.

## 7. Dependency direction

11 analysis producer/consumer → 15 analysis-specific repository port (conforming to the 03 generic repository-port contract) → 15 storage adapter

15-persistence does not depend on 11-intelligence implementation or schema internals.

## 8. Required verification

Test candidate save, accepted commit, immutable revisions, lineage, duplicate idempotency, query filtering, schema-version preservation, retention deletion authorization, and transaction failure.

