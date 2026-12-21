<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0356
FILE_NAME: evidence_hash_integrity.md
FILE_PATH: architecture/domains/15-persistence/integrity/evidence_hash_integrity.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 15-persistence
SUBDOMAIN: integrity
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines cryptographic integrity requirements for persisted evidence artifacts and their associated metadata.
SCOPE: Hash algorithm/version metadata, content-to-metadata binding, verification timing, and integrity failure outcomes.
OUT_OF_SCOPE: Evidence capture provenance, evidence reference contract shape, and evidence retention policy.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03-contracts evidence-reference/provenance contracts and 04-platform atomic-filesystem operations only.
FORBIDDEN_DEPENDENCIES: Evidence capture/interpretation, source-domain evidence semantics, UI presentation, and privacy-policy ownership.
DEPENDENCY_DIRECTION: 15-persistence owns the integrity mechanism and verification lifecycle. Evidence producers supply immutable source bytes and metadata through the approved contract; consumers verify without rewriting source evidence.
UPSTREAM_DEPENDENCIES: 03-contracts evidence-reference/provenance contracts; 04-platform atomic-filesystem operations.
DOWNSTREAM_CONSUMERS: 15-persistence evidence/storage/backup adapters; 18-validation receives integrity outcomes only through its EvidenceReviewPort; authorized export workflows consume approved public outcomes, not this internal mechanism.
PUBLIC_INTERFACES: NONE — no consumer-facing integrity API is defined here; verification outcomes are surfaced through consumer-owned ports.
INTERNAL_INTERFACES: 15-private hashing/verification engine and integrity metadata implementation; not imported by external domains.
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: TBD — typed contract required where applicable.
OUTPUTS: TBD — typed contract required where applicable.
PRECONDITIONS: TBD
POSTCONDITIONS: TBD
ERROR_CONTRACT: TBD
FAILURE_BEHAVIOR: TBD
VALIDATION_RULES: TBD
DATA_OWNERSHIP: 15-persistence owns content hashing, hash metadata, and verification mechanics. Evidence producers own source artifact content and provenance facts; 14-safety owns privacy constraints.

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

# Evidence Hash Integrity Contract

## 1. Responsibility

This contract defines content and metadata integrity hashing for persisted evidence. It does not own evidence provenance, storage layout, retention, or cryptographic key management.

## 2. Hash profile

Every digest record MUST retain an explicit algorithm identifier, canonicalization-profile identifier, and profile version. Algorithm selection is a blocking architecture decision that requires an approved cryptographic policy/ADR before implementation.

SHA-256 may be evaluated as a baseline candidate, but this document does not approve it as the project default. Until an algorithm/profile is approved, integrity status is UNAVAILABLE and evidence MUST NOT be marked COMMITTED under a fabricated or implicit digest profile.

For each artifact, the approved profile must define:
- artifact_hash over the exact immutable artifact bytes;
- metadata_hash over canonical metadata bytes;
- manifest_hash over a canonical manifest binding artifact identity, byte length, media type, artifact hash, metadata hash, provenance reference, capture-time reference, and schema/profile versions.

Canonical metadata serialization MUST be deterministic: UTF-8, stable field ordering, fixed number/string encoding, no NaN/infinity, and a declared canonicalization-profile version. Hash input bytes are never normalized or re-encoded after capture.

## 3. Verification

Verification recomputes the artifact, metadata, and manifest digests and compares them with the immutable stored values. Return VERIFIED, MISMATCH, UNAVAILABLE, or UNKNOWN with the exact artifact/manifest reference and algorithm profile.

A mismatch MUST quarantine the artifact from normal consumption and raise an integrity incident. It MUST NOT be silently repaired by overwriting the expected hash.

## 4. Security limits

A digest proves byte consistency only relative to a trusted expected digest. It does not, by itself, prove authenticity against an actor able to rewrite both artifact and metadata. Digital signatures/MACs require a separately approved key-management contract; this policy MUST NOT claim authenticity without it.

## 5. Algorithm migration

A new algorithm/profile is additive and versioned. Existing digests remain immutable. Migration computes and stores a new digest record linked to the prior digest after verifying the original bytes. No historical hash is replaced in place.

## 6. Dependency direction

03 evidence reference/provenance + exact artifact bytes + 04 atomic filesystem guarantees → hash/verification contract → 15 storage/repository/backup consumers

This policy does not depend on the storage model that persists its outputs.

## 7. Required verification

Test exact-byte hashing, metadata canonicalization, manifest binding, tamper mismatch, missing bytes, unapproved-algorithm fail-closed behavior, algorithm-version mismatch, and no authenticity claim from a bare digest.

