<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0365
FILE_NAME: evidence_repository_contract.md
FILE_PATH: architecture/domains/15-persistence/repositories/evidence_repository_contract.md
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
PRIMARY_RESPONSIBILITY: Defines the 15-private adapter boundary implementing the 16-owned EvidenceSubmissionPort and 18-owned EvidenceReviewPort.
SCOPE: Adapter implementation coverage, opaque evidence artifacts/manifests, and durable storage/integrity mechanics.
OUT_OF_SCOPE: Public port ownership/method semantics, evidence-producer schema ownership, raw capture implementation, and privacy-policy ownership.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03 generic evidence/provenance references; 16-owned EvidenceSubmissionPort; 18-owned EvidenceReviewPort; 14-safety constraints; and 15-private storage/integrity/transaction/retention services.
FORBIDDEN_DEPENDENCIES: Producer schema/implementation internals; 16/18 workflow implementations; consumer imports of 15-private APIs; and backend types/paths exposed across public ports.
DEPENDENCY_DIRECTION: 16 EvidenceSubmissionPort and 18 EvidenceReviewPort → 15 adapter → storage/integrity services; evidence producers own artifact meaning; 14 supplies privacy constraints; 15 does not depend on producers or consumers.
UPSTREAM_DEPENDENCIES: 03 generic references; 16/18 public port declarations; 14-safety privacy/authorization constraints; 15-private storage/integrity/transaction/retention services.
DOWNSTREAM_CONSUMERS: 15-persistence storage/integrity/transaction adapters only; cross-domain callers use the 16- or 18-owned public ports.
PUBLIC_INTERFACES: NONE — the public interfaces are owned by 16-application and 18-validation, not by 15.
INTERNAL_INTERFACES: 15-private evidence adapter, integrity service, quarantine, and retention/deletion lifecycle interfaces; not exported.
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: TBD — typed contract required where applicable.
OUTPUTS: TBD — typed contract required where applicable.
PRECONDITIONS: TBD
POSTCONDITIONS: TBD
ERROR_CONTRACT: TBD
FAILURE_BEHAVIOR: TBD
VALIDATION_RULES: TBD
DATA_OWNERSHIP: 15 owns adapter implementation, durable storage, and integrity/retention mechanics. Producers own artifact/provenance meaning; 03 owns generic reference shape; 14 owns privacy constraints; 16/18 own their public ports.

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
# Evidence Repository Adapter Contract

## 1. Responsibility

This file defines the 15-persistence internal adapter contract for implementing consumer-owned evidence ports. It does not define a public repository port, own producer evidence meaning, or grant consumers direct access to persistence internals.

## 2. Public-port bindings

Two public ports are intentionally separate because their use cases and owners differ:

- Evidence submission/store: 16-application owns `EvidenceSubmissionPort` at `architecture/domains/16-application/ports/evidence_submission_port.md`.
- Independent evidence retrieval/review: 18-validation owns `EvidenceReviewPort` at `architecture/domains/18-validation/ports/evidence_review_port.md`.

15-persistence implements both public ports. This adapter contract is not itself a consumer-facing port and MUST NOT be treated as one.

## 3. Payload and reference ownership

Each evidence-producing domain owns its artifact content, producer-specific metadata, and provenance facts. 03-contracts owns only canonical stable evidence/provenance reference shapes. 14-safety owns privacy and authorized-purpose constraints. 15 accepts opaque artifacts/manifests and references; it MUST NOT own source meaning, privacy classification policy, or producer schema fields.

## 4. Adapter operation coverage

The adapter implements the store operation exposed by the 16-owned EvidenceSubmissionPort and the artifact/metadata retrieval, integrity-result access, and bounded query operations exposed by the 18-owned EvidenceReviewPort.

Quarantine and authorized deletion are 15-internal lifecycle operations in this scope. They are not exposed as public methods by this adapter contract. A future external command port requires a separately identified consumer use case and an approved owner; no implicit owner is assigned here.

## 5. Persistence guarantees

The adapter maintains the required artifact/manifest association, immutable committed content, durable references, and transaction/storage mechanics. It returns integrity and lifecycle facts without redefining their semantic state model. A stored or committed record is not automatically an authenticity or authorization claim. No algorithm/profile or cross-layer status mapping is selected by this F-01 contract.

## 6. Dependency boundary

`16 EvidenceSubmissionPort ─┐`
`                         ├→ 15 evidence adapter → 15 storage/integrity/transaction services`
`18 EvidenceReviewPort ────┘`

The adapter may depend on 03 generic evidence/provenance references, the two consumer-owned public port declarations, 14-safety privacy/authorization constraints, and 15-private storage/integrity/transaction/retention services. It MUST NOT depend on 06/11/13/16/18 implementations, import producer schema internals, or expose database/vendor/path types.

## 7. Private lifecycle operations

Quarantine, retention scheduling, deletion eligibility, purge, and deletion verification remain within 15-persistence lifecycle ownership unless a separately approved public use case is established. 14-safety constraints are inputs to those operations; 14 does not own the adapter or private persistence interface.

## 8. Verification boundary

Verify that the adapter implements only the 16 and 18 consumer-owned ports, preserves opaque producer-owned payloads/references, enforces the privacy constraints supplied by 14, exposes no backend details, and creates no reverse dependency or cycle. These are architectural requirements; execution evidence is not claimed by this document.
