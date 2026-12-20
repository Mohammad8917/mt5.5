<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0050
FILE_NAME: provenance_reference_contract.md
FILE_PATH: architecture/domains/03-contracts/evidence/provenance_reference_contract.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 03-contracts
SUBDOMAIN: evidence
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the stable public reference schema for attributing a fact or artifact to its origin and transformation lineage.
SCOPE: Source identity, acquisition method, producer/version reference, transformation lineage links, event/capture timestamps, and attribution semantics.
OUT_OF_SCOPE: Evidence artifact locator/integrity digest, capture implementation, transformation algorithms, and domain-specific interpretation.
OWNER: 03-contracts
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Stable identifier contract, evidence reference, processing lineage concepts, and trace/correlation context only.
FORBIDDEN_DEPENDENCIES: Owning original facts/artifacts, storing transformation payloads, untraceable derivations, and implementation-specific processing details as universal fields.
DEPENDENCY_DIRECTION: Producers attach provenance references to derived facts; source domains own lineage content and persistence stores records without changing their meaning.
UPSTREAM_DEPENDENCIES: Stable identifier contract; evidence reference contract; 06-observation processing lineage; trace context.
DOWNSTREAM_CONSUMERS: All domain data/evidence contracts, persistence provenance storage, validation, and support/audit consumers.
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
DATA_OWNERSHIP: 03-contracts owns provenance-reference shape and semantics. Source domains own provenance facts and transformation lineage; 15-persistence owns durable storage.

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

# Provenance Reference Contract


## 1. Responsibility

This contract defines the common public reference shape used to attribute a fact or artifact to its source and transformation lineage. It owns provenance-reference semantics only.

It does not own original evidence bytes, source-domain provenance records, transformation payloads, capture algorithms, or persistence.

## 2. Canonical provenance reference

A provenance reference MUST contain:
- `provenance_id`: stable identifier for the reference;
- `source_domain`: registered source-domain namespace;
- `source_entity_ref`: opaque reference to the source entity or observation;
- `producer_ref`: opaque identity of the producer/component;
- `producer_version`: producer/specification version when applicable;
- `acquisition_method_ref`: opaque reference to the source acquisition method;
- `source_evidence_ref`: evidence reference when the provenance claim is evidence-backed;
- `transformation_lineage_ref`: reference to the source-owned processing lineage when transformations occurred;
- `observed_at`: source observation time, when applicable;
- `recorded_at`: time the provenance reference was created;
- `correlation_ref`: optional trace/request correlation;
- `schema_version`.

The reference fields are opaque and must resolve through their owning contracts.

## 3. Semantic rules

- Provenance identifies origin and transformation history; it does not prove that the source fact is correct or current.
- A provenance reference does not replace the evidence artifact reference.
- Source identity, producer identity, and transformation identity are distinct.
- Every transformation that changes a fact's meaning or representation must be traceable to an immutable lineage record.
- If source origin is unknown, the record must state that explicitly; it must not fabricate a source.
- Missing timestamps remain absent/unknown, not synthesized from recording time.
- Provenance references are immutable; corrections create a superseding reference linked to the prior record.

## 4. Inputs and outputs

Inputs are source-owned entity/evidence references, producer/method identities, transformation lineage references, and timestamps.

Output is a validated, immutable provenance reference. Source domains retain ownership of detailed provenance facts and transformation records.

## 5. Failure behavior

Unregistered source domain, malformed stable IDs, unresolved mandatory evidence/lineage references, or inconsistent timestamps invalidate the reference. Missing optional provenance fields are explicitly unknown; consumers requiring those fields must fail closed.

## 6. Dependency direction

`source entity + evidence + processing lineage → provenance reference → normalized facts / audit consumers`

The provenance-reference contract does not depend on downstream normalized data or analysis interpretation.

## 7. Required verification

Tests must prove source identity resolution, evidence/lineage reference integrity, distinction of observed_at and recorded_at, immutable supersession, explicit unknown origin, and no fabricated provenance.
