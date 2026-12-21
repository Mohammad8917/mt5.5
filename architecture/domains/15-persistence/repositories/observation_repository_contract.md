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
PRIMARY_RESPONSIBILITY: Defines the 15-private adapter boundary implementing the 16-owned ObservationPersistencePort.
SCOPE: Adapter implementation coverage, opaque observation-envelope handling, and durable storage guarantees.
OUT_OF_SCOPE: Public port ownership/method semantics, Observation schema ownership, and visual extraction implementation.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03 generic repository rules/references; 16-owned ObservationPersistencePort; applicable 14-safety constraints; and 15-private storage/transaction/schema/retention services.
FORBIDDEN_DEPENDENCIES: 06 schema/implementation internals; 09/10/11/16 workflow implementations; consumer imports of 15-private APIs; and backend types/paths exposed across the port.
DEPENDENCY_DIRECTION: 16-owned ObservationPersistencePort → 15 adapter → storage; 06 owns payload meaning and supplies opaque schema-versioned envelopes; 15 does not depend on 06.
UPSTREAM_DEPENDENCIES: 03 generic rules/references; 16 public port declaration; applicable 14 constraints; 15-private storage/transaction/schema/retention services.
DOWNSTREAM_CONSUMERS: 15-persistence storage/transaction adapters only; cross-domain callers use the 16-owned public port.
PUBLIC_INTERFACES: NONE — this file defines no consumer-facing public port.
INTERNAL_INTERFACES: 15-private observation repository adapter and storage gateway; not exported.
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: TBD — typed contract required where applicable.
OUTPUTS: TBD — typed contract required where applicable.
PRECONDITIONS: TBD
POSTCONDITIONS: TBD
ERROR_CONTRACT: TBD
FAILURE_BEHAVIOR: TBD
VALIDATION_RULES: TBD
DATA_OWNERSHIP: 15 owns adapter implementation and durable storage guarantees. 06 exclusively owns Observation/Provenance/Lineage schema and meaning; 16 owns the public port.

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
# Observation Repository Adapter Contract

## 1. Responsibility

This file defines the 15-persistence internal adapter contract for implementing the consumer-owned ObservationPersistencePort. It does not define a public repository port, own Observation payload semantics, or declare a dependency for 06/09/10/11/16 consumers.

## 2. Public-port binding

The public port is owned exclusively by 16-application:
`architecture/domains/16-application/ports/observation_persistence_port.md`

15-persistence implements that port. The adapter MUST conform to the 03 generic repository-port rules and MUST NOT publish a competing 15-owned interface.

## 3. Payload and schema ownership

06-observation owns individual Observation, Observation Provenance, and Processing Lineage schemas/meaning; 09-market-data owns MarketObservationBatch identity, membership, ordering, and shared-context semantics. The adapter accepts and returns opaque, schema-versioned envelopes and stable 03 references. It MUST preserve schema identity/version and payload bytes/meaning for both 06-owned member records and 09-owned batch envelopes; it MUST NOT import 06 implementation modules, define 06 fields, normalize domain meaning, or reinterpret unknown versions.

## 4. Adapter operation coverage

The adapter provides implementation for the operations declared by the 16-owned port: append candidate, commit batch, retrieve by stable identity, query, and enumerate revisions/lineage. The exact typed request/result schema, method semantics, and consumer pre/postconditions are owned by 16 and remain subject to the method-specific contract work tracked separately from F-01.

Retention-governed deletion is a 15-internal lifecycle operation. It is not exposed as an Observation consumer method by this contract.

## 5. Persistence guarantees

The adapter preserves immutable committed payloads and stable identity bindings. Batch atomicity, idempotency, concurrency, recovery, and query execution guarantees are provided by 15 implementation mechanics only to the extent required by the approved 16 port contract and common 03 rules. No stronger guarantee may be claimed without explicit verification evidence.

## 6. Dependency boundary

`16 ObservationPersistencePort → 15 observation adapter → 15 storage/transaction services`

The adapter may depend on 03 generic contracts, 16 public port declarations as an interface boundary, 14-safety constraints where applicable, and 15-private storage/transaction/retention services. It MUST NOT depend on 06/09/10/11/16 workflow implementation, import 06 schema internals, or expose database/vendor/path types.

## 7. Private interfaces

Any repository class, storage gateway, transaction coordinator, or backend-specific API within 15 is private to 15. It MUST NOT be named as PUBLIC_INTERFACE or listed as a dependency of another domain. No cross-domain consumer may instantiate or call it directly.

## 8. Verification boundary

Verify that the adapter implements only the 16-owned port, preserves opaque 06 schema/version references, does not import 06 implementation, exposes no backend details, and does not create a reverse dependency or cycle. These are architectural requirements; execution evidence is not claimed by this document.
