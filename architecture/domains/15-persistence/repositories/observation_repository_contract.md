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

ALLOWED_DEPENDENCIES: 03-contracts generic repository-port and stable identity/evidence/provenance references; 14-safety privacy/authorization constraints; and 15-persistence generic observation envelope/storage/transaction/schema/retention contracts only.
FORBIDDEN_DEPENDENCIES: OCR/capture implementation, observation interpretation, market-structure analysis, chart presentation, and concrete storage backend internals.
DEPENDENCY_DIRECTION: 06-observation owns payload schema/semantics and consumes this 15-persistence observation-specific port, which conforms to the 03 generic repository-port contract; 15-persistence accepts an opaque schema-versioned envelope and does not import 06 implementation or schema definitions.
UPSTREAM_DEPENDENCIES: 03 generic repository-port and stable identity/evidence/provenance references; 14-safety privacy/authorization constraints; 15-persistence generic observation storage envelope, transaction boundary, schema migration, and retention policy.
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
# Observation Repository Port Contract

## 1. Responsibility

This contract defines generic durable operations for schema-versioned observation envelopes. It does not own observation payload semantics or query/business rules.

## 2. Ownership boundary

06-observation owns the logical payload schema, provenance meaning, and observation lifecycle. 15-persistence owns this public generic repository port, the opaque envelope, and storage/transaction guarantees. The port carries the 06 schema ID/version as opaque metadata; it does not import 06 fields.

## 3. Operations

The port supports:
- append a candidate observation envelope;
- commit an observation batch atomically;
- retrieve by stable record/batch identity;
- query by approved envelope metadata and source/time references;
- enumerate revisions/lineage;
- request retention-governed deletion through the canonical 15 policy.

All operations return typed 03 result/error references and explicit commit/failure state.

## 4. Invariants

Committed payload bytes and identity are immutable. Duplicate idempotency keys return the original committed result or a stable conflict; they do not create duplicate records. Batch commit is all-or-nothing. Queries never expose uncommitted records as accepted.

## 5. Privacy and authorization

14-safety privacy/authorization constraints apply to reads, exports, and deletion. The repository does not grant access based on possession of an ID. Authorization is checked by the approved application/safety boundary.

## 6. Failure behavior

Missing schema reference, integrity failure, transaction uncertainty, incompatible schema version, unauthorized access, or storage failure returns a typed non-success result. No partial success is fabricated.

## 7. Dependency direction

06 observation producer/consumer → 15 observation-specific repository port (conforming to the 03 generic repository-port contract) → 15 storage adapter

15-persistence does not depend on 06-observation implementation or schema internals.

## 8. Required verification

Test append, atomic batch, duplicate idempotency, immutable committed bytes, query filtering, schema-version preservation, retention deletion authorization, and transaction failure.

