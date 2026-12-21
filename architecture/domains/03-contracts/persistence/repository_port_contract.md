<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0062
FILE_NAME: repository_port_contract.md
FILE_PATH: architecture/domains/03-contracts/persistence/repository_port_contract.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 03-contracts
SUBDOMAIN: persistence
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the technology-neutral public contract and dependency rules for repository ports used by domain and application consumers.
SCOPE: Typed repository operation inputs/outputs, identity lookup semantics, consistency guarantees, transaction/error boundaries, and port stability.
OUT_OF_SCOPE: Concrete database schemas, storage adapters, entity-specific repository behavior, and persistence transaction implementation.
OWNER: 03-contracts
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Stable identifier and operation-result contracts, plus only the entity/evidence contracts explicitly referenced by an individual repository port.
FORBIDDEN_DEPENDENCIES: Database vendor types, storage paths, schema implementation, domain business rules, and direct infrastructure dependencies in consumers.
DEPENDENCY_DIRECTION: Each consuming domain/Application use case depends on the concrete public port it owns; that port conforms to the technology-neutral interoperability rules defined here in 03-contracts; 15-persistence implements the consumer-owned port through an adapter and owns storage guarantees. Consumers do not depend on a concrete port owned by 03 or on a 15-private interface.
UPSTREAM_DEPENDENCIES: 03 stable identifier and operation-result contracts; only explicitly referenced entity/evidence contracts. Failure detail is consumed opaquely through the operation-result failure reference.
DOWNSTREAM_CONSUMERS: Consumer-owned concrete repository-port contracts; 15-persistence adapters; and reviewers validating the ownership registry.
PUBLIC_INTERFACES: Technology-neutral rules in this file; concrete public ports are declared only by their owning consumer domains.
INTERNAL_INTERFACES: None; this contract does not define persistence-private interfaces.
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Each domain-specific port MUST declare its own typed operation request. Common identity fields MUST use 03 stable identifiers; optional correlation uses the approved trace reference. No universal entity payload or query shape is imposed.
OUTPUTS: Every operation returns the 03 operation-result envelope. SUCCEEDED references one operation-specific, domain-owned result payload; non-success statuses reference one 03 failure report. Payload schemas remain owned by the declaring domain.
PRECONDITIONS: Each port method declares its required identity, schema/version, authorization boundary, consistency, and concurrency preconditions. Possession of an identifier is never authorization.
POSTCONDITIONS: SUCCEEDED is valid only after the method-specific postconditions are established. Uncertain external or durable effects MUST be represented as INDETERMINATE until reconciled.
ERROR_CONTRACT: 03 operation-result status/reference invariants apply. failure_ref resolves to the 03 failure-report contract; its error descriptor conforms to the 03 domain-error taxonomy. Domain-specific codes remain owned by the originating domain.
FAILURE_BEHAVIOR: Invalid requests are REJECTED; established unsuccessful attempts are FAILED; uncertain outcomes are INDETERMINATE. Invalid or missing result/failure references invalidate the envelope and block dependent operations.
VALIDATION_RULES: Validate registered stable identifiers, method-specific request schema/version, declared concurrency/consistency preconditions, result-status/reference pairing, and opaque backend boundaries. Unknown semantics MUST NOT be inferred.
DATA_OWNERSHIP: 03-contracts owns generic port interoperability rules. The domain declaring a specific port owns its operation and payload semantics. 15-persistence owns implementations and durable storage guarantees.

INVARIANTS: Repository consumers depend only on public ports; storage implementations are replaceable; backend paths/vendor types never cross the port; each method declares consistency/idempotency/concurrency semantics; no operation reports success without established postconditions; unknown effects remain INDETERMINATE.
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

TEST_REQUIREMENTS: Contract tests MUST verify request typing, stable identity, result/failure reference pairing, indeterminate outcomes, declared concurrency/consistency semantics, and absence of backend leakage.
UNIT_TESTS: TBD
INTEGRATION_TESTS: TBD
CONTRACT_TESTS: Verify every status/reference combination, method-specific request/response schema, duplicate/idempotency behavior where declared, concurrency conflicts, indeterminate reconciliation, and backend independence.
REGRESSION_TESTS: TBD
NEGATIVE_TESTS: TBD
EDGE_CASE_TESTS: TBD
ACCEPTANCE_CRITERIA: Each concrete repository port declares typed methods and their pre/postconditions; all outcomes conform to 03 result/error contracts; no infrastructure-specific type or path is exposed; required contract tests pass.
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
REFERENCES: 03 stable_identifier_contract.md; 03 operation_result_contract.md; 03 domain_error_taxonomy.md; 03 failure_report_contract.md.
ARCHITECTURE_APPROVAL: PENDING
CODE_REVIEW_STATUS: PENDING
LAST_REVIEWED: NOT_YET_REVIEWED
REVIEWER: PENDING
-->
# Repository Port Contract

## 1. Responsibility and authority

This contract defines the technology-neutral rules for public repository ports and maintains the authoritative ownership registry for the concrete ports covered here. It does not define entity schemas, domain meaning, concrete adapter classes, database structures, storage paths, or persistence algorithms.

03-contracts owns only the generic interoperability protocol: stable identity references, operation-result envelopes, failure references, compatibility boundaries, and the rules in this document. It does not own any concrete repository port.

## 2. Non-overlapping ownership model

The following ownership rules are normative:

1. **03-contracts** owns generic, technology-neutral repository-port rules only. It may register the identity and owner of a concrete port, but it MUST NOT define that port's use-case methods or domain payload schema.
2. **The consuming domain or Application use case** owns each concrete public port it requires. It alone defines that port's method surface, request/result types, operation semantics, and use-case pre/postconditions.
3. **The source domain** owns the schema, fields, invariants, and semantic meaning of every payload it produces. Port ownership MUST NOT transfer payload meaning to the consumer or to Persistence.
4. **15-persistence** owns adapter implementations, durable storage mechanics, transaction execution, storage-level integrity mechanics, and recovery of persistence operations. It does not own consumer-facing public ports or source-domain payload semantics.
5. A 15-private interface is an implementation detail. It MUST be explicitly labelled private, MUST NOT be registered as a public port, and MUST NOT be imported, invoked, or named as a dependency by another domain.
6. A persistence adapter implements a consumer-owned port. It MUST NOT depend on the consumer's implementation or import consumer-private modules. The public port definition is the only contract dependency in that direction.

## 3. Normative concrete-port ownership registry

Each row identifies one operation or operation family and exactly one public-port owner. Rows marked INTERNAL are not public ports and have no external consumer.

| Repository area | Operation | Payload/schema meaning owner | Source schema/reference contract(s) | Public port owner | Port identity and exact path/version | Implementer |
|---|---|---|---|---|---|---|
| Observation | Append candidate observation | 06-observation | 06 observation provenance and lineage contracts v0.1.0; 03 evidence/provenance refs v0.1.0 | 16-application | ObservationPersistencePort — `architecture/domains/16-application/ports/observation_persistence_port.md` v0.1.0 | 15-persistence |
| Observation | Commit observation batch | 06-observation (member records); 09-market-data (batch semantics) | 06 provenance/lineage contracts v0.1.0; 09 market_observation_batch.md v0.1.0; 03 evidence/provenance refs v0.1.0 | 16-application | ObservationPersistencePort — `architecture/domains/16-application/ports/observation_persistence_port.md` v0.1.0 | 15-persistence |
| Observation | Retrieve observation by stable identity | 06-observation | 06 observation provenance and lineage contracts v0.1.0; 03 evidence/provenance refs v0.1.0 | 16-application | ObservationPersistencePort — `architecture/domains/16-application/ports/observation_persistence_port.md` v0.1.0 | 15-persistence |
| Observation | Query observations | 06-observation | 06 observation provenance and lineage contracts v0.1.0; 03 evidence/provenance refs v0.1.0 | 16-application | ObservationPersistencePort — `architecture/domains/16-application/ports/observation_persistence_port.md` v0.1.0 | 15-persistence |
| Observation | Enumerate revisions/lineage | 06-observation | 06 observation provenance and lineage contracts v0.1.0; 03 evidence/provenance refs v0.1.0 | 16-application | ObservationPersistencePort — `architecture/domains/16-application/ports/observation_persistence_port.md` v0.1.0 | 15-persistence |
| Observation | Retention-governed deletion | 06-observation | 06 source schema contracts; 15 retention lifecycle contracts | INTERNAL — 15 lifecycle | No public consumer port | 15-persistence |
| Analysis | Save analysis candidate | 11-intelligence | 11 analysis-cycle context and Level-Four report contracts v0.1.0 | 16-application | AnalysisPersistencePort — `architecture/domains/16-application/ports/analysis_persistence_port.md` v0.1.0 | 15-persistence |
| Analysis | Commit accepted analysis revision | 11-intelligence | 11 analysis-cycle context and Level-Four report contracts v0.1.0 | 16-application | AnalysisPersistencePort — `architecture/domains/16-application/ports/analysis_persistence_port.md` v0.1.0 | 15-persistence |
| Analysis | Retrieve analysis by stable identity/cycle | 11-intelligence | 11 analysis-cycle context and Level-Four report contracts v0.1.0 | 16-application | AnalysisPersistencePort — `architecture/domains/16-application/ports/analysis_persistence_port.md` v0.1.0 | 15-persistence |
| Analysis | Supersede an analysis revision | 11-intelligence | 11 analysis-cycle context and Level-Four report contracts v0.1.0 | 16-application | AnalysisPersistencePort — `architecture/domains/16-application/ports/analysis_persistence_port.md` v0.1.0 | 15-persistence |
| Evidence | Store evidence bundle | Source-producing domain; canonical reference shape in 03 | 03 evidence_reference_contract.md and provenance_reference_contract.md v0.1.0; producer schema is source-specific | 16-application | EvidenceSubmissionPort — `architecture/domains/16-application/ports/evidence_submission_port.md` v0.1.0 | 15-persistence |
| Evidence | Retrieve committed artifact | Source-producing domain; canonical reference shape in 03 | 03 evidence_reference_contract.md and provenance_reference_contract.md v0.1.0; producer schema is source-specific | 18-validation | EvidenceReviewPort — `architecture/domains/18-validation/ports/evidence_review_port.md` v0.1.0 | 15-persistence |
| Evidence | Retrieve committed metadata/manifest | Source-producing domain; canonical reference shape in 03 | 03 evidence_reference_contract.md and provenance_reference_contract.md v0.1.0; producer schema is source-specific | 18-validation | EvidenceReviewPort — `architecture/domains/18-validation/ports/evidence_review_port.md` v0.1.0 | 15-persistence |
| Evidence | Request/consume integrity verification result | 15 owns integrity mechanism; source owns expected content | 03 evidence references v0.1.0; 15 integrity/storage mechanics v0.1.0 | 18-validation | EvidenceReviewPort — `architecture/domains/18-validation/ports/evidence_review_port.md` v0.1.0 | 15-persistence |
| Evidence | Query evidence for an independent review | Source-producing domain; canonical reference shape in 03 | 03 evidence_reference_contract.md and provenance_reference_contract.md v0.1.0; producer schema is source-specific | 18-validation | EvidenceReviewPort — `architecture/domains/18-validation/ports/evidence_review_port.md` v0.1.0 | 15-persistence |
| Evidence | Quarantine an artifact | 15-persistence lifecycle/integrity mechanics | 15 internal integrity/lifecycle contracts | INTERNAL — 15 lifecycle | No public consumer port | 15-persistence |
| Evidence | Authorized deletion/purge | 15-persistence retention lifecycle; 14-safety owns privacy constraints | 14 privacy constraints v0.1.0; 15 retention lifecycle v0.1.0 | INTERNAL — 15 lifecycle | No public consumer port | 15-persistence |
| Recovery | Discover/retrieve approved checkpoint or backup | Source domains own snapshot schemas; 15 owns checkpoint record/storage format | Source snapshot contracts; 15 checkpoint/backup policies v0.1.0 | 16-application | RecoveryCheckpointPersistencePort — `architecture/domains/16-application/ports/recovery_checkpoint_persistence_port.md` v0.1.0 | 15-persistence |

The registry does not complete the method-specific contracts. Typed request/result schemas, detailed preconditions, postconditions, failure mappings, idempotency, concurrency, and per-method acceptance criteria remain required before implementation readiness. Those details MUST be completed by the listed public-port owner, not invented by 15-persistence.

## 4. Payload ownership and opaque envelopes

A public port MUST reference the authoritative source-owned schema and version. The consumer-owned port may define how the use case transports or references that payload, but MUST NOT redefine the source fields or their meaning.

For this registry:
- 06-observation owns observation and observation-provenance payload semantics.
- 11-intelligence owns analysis-cycle, analysis-result, and report payload semantics.
- Each evidence-producing domain owns its artifact content and domain-specific provenance facts.
- 03-contracts owns only generic stable evidence/provenance reference shapes.
- 15-persistence stores and returns schema-versioned opaque envelopes. It MUST NOT import 06/11/producer schema internals, reinterpret payload fields, or silently migrate domain meaning.

## 5. Typed operation boundary

Each concrete public port MUST declare, for every method:
- a typed request and result schema with an explicit schema version;
- stable identifier namespace and uniqueness scope;
- required authorization/purpose references where applicable;
- consistency, expected-revision, idempotency, and concurrency preconditions;
- method-specific postconditions and the evidence required to establish them;
- timeout, cancellation, and failure behavior;
- compatibility and deprecation behavior.

No universal entity payload, query filter, pagination, transaction guarantee, or retention rule is imposed by this generic contract.

## 6. Common result and failure boundary

Every method MUST use the 03 operation-result envelope. The status/reference pairing is authoritative:
- SUCCEEDED: exactly one valid result reference and no failure reference;
- REJECTED, FAILED, CANCELLED, or INDETERMINATE: a valid failure reference and no successful result reference.

A command receipt, queued request, partially written record, or unverified postcondition is not success. If an operation may have taken effect but the final state cannot be established, it MUST return INDETERMINATE and require reconciliation before retry or dependent mutation.

Transaction state, integrity state, and operation result are separate state layers. This contract does not collapse or remap them.

## 7. Dependency and call graphs

The only permitted public dependency direction is:

`consumer use case → consumer-owned public port → 15-persistence adapter → storage/platform facilities`

The payload data flow is separate:

`source domain → source-owned versioned payload/reference → consumer use case → public port → opaque 15 envelope`

Consequences:
- An adapter MUST NOT import a domain consumer, its workflow implementation, or its private schema.
- A source domain MUST NOT import a 15 adapter or private persistence module.
- A public port MUST NOT import database/vendor types, storage paths, or adapter classes.
- No persistence-to-consumer reverse edge is allowed.
- No cycle is permitted in ownership, imports, calls, or data-flow dependencies.
- A reference/identifier is not authorization and does not grant access.

## 8. Consumer and adapter boundaries

Consumers invoke only the exact public port they own or are explicitly authorized to consume through an application workflow. A consumer MUST NOT call a 15-private repository method, instantiate a persistence adapter, reach a database/session/path, or depend on storage implementation details.

15-persistence may maintain private interfaces between its own adapters and storage services. Such interfaces MUST be named and documented as private to 15-persistence and MUST NOT appear in another domain's ALLOWED_DEPENDENCIES, UPSTREAM_DEPENDENCIES, or PUBLIC_INTERFACES.

## 9. Verification requirements

Architecture acceptance MUST independently verify:
- exactly one owner for every public port and operation row;
- every public port is defined in the owner domain identified by this registry;
- each source payload schema remains owned by its producing domain;
- each 15 repository contract is adapter-only and declares no consumer-facing public port;
- consumers reference owner-domain public ports, not 15-private interfaces;
- adapter-to-port implementation direction without adapter-to-consumer dependency;
- absence of forbidden reverse edges and cycles in ownership, import, call, and data-flow dependencies;
- exact path, branch-owner, and version references;
- consistency between this registry, 15 adapter contracts, consumer ports, and workflows.

Specification-level cases are not executed-test evidence. A PASS requires a repeatable check and retained result evidence against the exact branch SHAs under review.

## 10. Readiness boundary

F-01 is not closed by this registry alone. It remains BLOCKED until the owner-specific contracts and consumer references are aligned and independent architecture acceptance is completed. Even after F-01 acceptance, no implementation is ready until the method-specific contract requirements in section 5 are complete. Missing ownership or graph evidence MUST remain BLOCKED/UNVERIFIED; it MUST NOT be inferred.
