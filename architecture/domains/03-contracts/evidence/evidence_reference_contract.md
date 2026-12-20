<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0049
FILE_NAME: evidence_reference_contract.md
FILE_PATH: architecture/domains/03-contracts/evidence/evidence_reference_contract.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 03-contracts
SUBDOMAIN: evidence
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the stable public reference schema for identifying and locating one evidence artifact together with its integrity and availability metadata.
SCOPE: Evidence identifier, artifact locator/reference, media/type metadata, digest reference, capture/creation time, and availability state.
OUT_OF_SCOPE: Evidence capture, provenance chain, cryptographic hash implementation, artifact storage, and retention policy.
OWNER: 03-contracts
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Stable identifier contract only; artifact locators and digest references remain opaque interoperable values.
FORBIDDEN_DEPENDENCIES: Owning artifact bytes/content, prescribing capture methods, exposing secrets in locators, and implementing storage/repository backends.
DEPENDENCY_DIRECTION: Source domains create evidence and references; persistence stores artifacts and integrity metadata; consumers resolve the reference through approved repository ports.
UPSTREAM_DEPENDENCIES: Stable identifier contract only.
DOWNSTREAM_CONSUMERS: Observation/drawing/authorization audit records, persistence evidence repository, diagnostic bundle assembly, and independent evidence review.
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
DATA_OWNERSHIP: 03-contracts owns evidence-reference shape and interoperability semantics. Source domains own artifact content; 15-persistence owns durable storage/integrity.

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

# Evidence Reference Contract

## 1. Responsibility

This contract defines the stable public reference to one evidence artifact, including the metadata required to identify its type, provenance, integrity state, and retrieval availability. It does not own artifact bytes, capture, storage, hashing implementation, or retention.

## 2. Canonical reference fields

Each evidence reference MUST contain:
- `evidence_id`: stable identifier in the registered evidence namespace;
- `artifact_kind`: approved semantic category for the evidence;
- `media_type`: media/content type when applicable;
- `locator_ref`: opaque locator or repository reference; consumers MUST NOT parse backend-specific details;
- `source_provenance_ref`: reference to the source-domain provenance record;
- `created_at`: UTC timestamp when the evidence artifact/reference was created;
- `captured_at`: UTC timestamp of the underlying observation, when applicable;
- `integrity_result_ref`: opaque reference to the integrity verification owned by 15-persistence;
- `integrity_state`: `VERIFIED`, `UNVERIFIED`, `FAILED`, or `UNKNOWN`;
- `availability_state`: `AVAILABLE`, `UNAVAILABLE`, or `UNKNOWN`;
- `reference_schema_version`.

Optional metadata MUST be explicitly versioned and must not redefine the meaning of these fields.

## 3. Semantic rules

- The evidence ID identifies the artifact/reference, not the business entity described by the artifact.
- The provenance reference identifies why and from where the evidence was produced; it does not replace the artifact reference.
- Integrity state and retrieval availability are independent. An artifact may be retrievable but integrity-unverified; it may be integrity-verified but temporarily unavailable.
- `VERIFIED` requires a successful result from the authoritative integrity owner. The reference contract does not calculate or independently assert a digest.
- `FAILED` means the integrity owner has positively established an integrity failure. Missing verification is `UNVERIFIED` or `UNKNOWN`, not FAILED.
- `UNKNOWN` availability is not equivalent to AVAILABLE.
- A locator is opaque and must not expose secrets, credentials, or private storage implementation details.
- Evidence references are immutable. Changes to artifact bytes or provenance create a new evidence identity/reference.

## 4. Inputs and outputs

Inputs are an evidence identity, artifact kind/media metadata, source provenance reference, locator reference, timestamps, and integrity/availability results from their owning domains.

Output is an immutable, versioned evidence-reference record. Retrieval is performed through the approved repository port; this contract does not prescribe a storage backend.

## 5. Failure behavior

- Missing evidence ID or schema version: invalid reference.
- Missing provenance for evidence that requires source attribution: invalid for authoritative use.
- Missing locator and no repository-resolvable reference: UNAVAILABLE or invalid reference according to repository contract.
- Missing integrity result: UNVERIFIED, never VERIFIED.
- Integrity failure: FAILED; consumers requiring trustworthy evidence MUST reject it.
- Unknown availability: consumers MUST NOT assume retrieval.
- Malformed timestamps/media metadata or mismatched identity: reject reference.
- Locator containing credentials/secrets: reject and invoke the 14-safety redaction policy.

## 6. Ownership and dependency direction

03-contracts owns the reference shape and interoperability semantics. Source domains own artifact content and provenance. 15-persistence owns durable storage, digest calculation, integrity verification, and retention. Consumers resolve the reference through approved repository ports.

Permitted flow:

`source artifact + source provenance → evidence reference → persistence integrity result → evidence-consuming domains`

The reference contract MUST NOT depend on storage implementation details or source-domain capture procedures.

## 7. Required verification

Tests must prove identifier uniqueness, provenance resolution, opaque locator handling, independent integrity/availability states, missing-integrity fail-closed behavior, immutable references, timestamp semantics, and rejection of secret-bearing locators.

## 8. Readiness limitation

The exact locator constraints, integrity-result schema, provenance-reference schema, and repository-port response must be ratified with 06-observation and 15-persistence before this reference can be considered implementation-ready.
