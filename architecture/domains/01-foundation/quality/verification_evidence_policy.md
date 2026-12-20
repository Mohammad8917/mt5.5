<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0013
FILE_NAME: verification_evidence_policy.md
FILE_PATH: architecture/domains/01-foundation/quality/verification_evidence_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 01-foundation
SUBDOMAIN: quality
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the cross-project admissibility criteria for evidence used to substantiate engineering, architecture, and acceptance claims.
SCOPE: Evidence authenticity, provenance, freshness, reproducibility, completeness, traceability, and limits on what evidence can prove.
OUT_OF_SCOPE: Evidence storage/hash implementation, test execution orchestration, and domain-specific acceptance thresholds.
OWNER: 01-foundation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Engineering invariants, authoritative-reference policy, 03-contracts evidence/provenance contracts, and ADR governance only.
FORBIDDEN_DEPENDENCIES: Accepting unverifiable screenshots/logs, stale or unattributed artifacts, altering source evidence, and claiming more than evidence supports.
DEPENDENCY_DIRECTION: Evidence producers preserve provenance; persistence protects stored artifacts; independent validation reviews evidence fitness against a stated claim.
UPSTREAM_DEPENDENCIES: Engineering invariants; authoritative-reference policy; 03-contracts evidence/provenance; ADR policy.
DOWNSTREAM_CONSUMERS: 18-validation independent evidence review, all domain acceptance evaluations, architecture decisions, and quality gates.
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
DATA_OWNERSHIP: 01-foundation owns cross-project evidence admissibility policy. 15-persistence owns durable integrity/storage; 18-validation owns independent review.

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


# Verification Evidence Admissibility Policy

## 1. Responsibility and ownership

This policy defines the project-wide conditions under which evidence may support an engineering or acceptance claim. It does not define domain-specific pass thresholds, execute tests, capture evidence, or implement evidence storage.

Evidence producers own the correctness of their claims and source context. 03-contracts owns evidence/provenance reference shapes. 15-persistence owns durable storage and integrity mechanics. 18-validation owns independent evidence review and admissibility verdicts. Domain owners own acceptance criteria.

## 2. Claim-to-evidence binding

Every material verification claim MUST identify:
- the exact claim and the criterion or requirement it addresses;
- the responsible domain and accountable claim owner;
- repository, commit/tree baseline, artifact or target identity, and relevant version;
- evidence reference(s), producer identity, capture/execution context, and timestamp;
- the verification method and its version;
- the scope actually observed or tested;
- known limitations, exclusions, and unresolved uncertainty.

Evidence without a specific claim/criterion binding is contextual information only and cannot satisfy an acceptance gate.

## 3. Admissibility dimensions

Evidence is admissible only when all applicable dimensions are established:

- **Provenance:** source, producer, target, baseline, capture/execution context, and lineage are traceable.
- **Integrity:** the stored artifact and associated metadata have a verified integrity result under an approved 15-persistence hash profile. An unapproved or unavailable profile is not a pass.
- **Freshness:** evidence was produced against the exact relevant baseline and has not been invalidated by a material change.
- **Completeness:** the evidence covers the entire scope required by the claim; omissions and sampling limits are explicit.
- **Relevance:** the evidence directly supports the stated claim and criterion, rather than a nearby or inferred property.
- **Reproducibility:** the method, tool/validator version, environment, inputs, and required execution context are recorded sufficiently to repeat the verification where repeatability applies.
- **Independence:** where independent review is required, the reviewer is not the producer and conflicts are disclosed.
- **Privacy:** evidence is minimized to what is necessary; credentials, secrets, and unrelated personal/account data are excluded or redacted without destroying the facts needed for verification.

A failure or unknown in a mandatory dimension prevents admissibility.

## 4. Scope and limits of proof

Evidence proves only what its method and recorded scope can observe.

- A screenshot proves visible pixels and visible UI state at capture; it does not prove hidden application state, persistence, successful dispatch, or an unobserved postcondition.
- A log proves that the recorded event was emitted by the identified logging source; without trusted provenance it does not prove the underlying event occurred as described.
- A test result proves only the tested version, inputs, environment, assertions, and coverage.
- A static inspection proves only the inspected source/tree snapshot and the properties the inspection method can detect.
- A hash proves byte consistency relative to a trusted expected digest; it does not alone establish authorship, origin, or authenticity.
- A successful input dispatch does not prove the requested UI action completed; a separately observed postcondition is required.

Claims MUST NOT exceed these limits. Absence of observed failure is not proof of success.

## 5. Freshness and invalidation

Evidence MUST be considered stale when any claim-relevant source, contract, configuration, target generation, dependency, validator, test definition, or baseline changes. The evidence owner or validator must identify the invalidation relationship; where relevance cannot be determined, status is UNKNOWN/BLOCKED rather than current.

No prior evidence may be silently rebound to a new baseline. Reuse is permitted only where an approved compatibility/reuse rule explicitly establishes that the change cannot affect the claim, with the rationale and rule version recorded.

## 6. Evidence disposition

18-validation assigns one of the following review outcomes:
- PASS: provenance, integrity, freshness, completeness, relevance, and required independence are verified for the stated claim.
- FAIL: valid evidence contradicts the claim or violates an admissibility requirement.
- BLOCKED: required source, metadata, integrity profile, scope, or review is missing.
- UNKNOWN: evidence is ambiguous, stale, contradictory, or cannot be trusted.

Only PASS evidence may satisfy a mandatory acceptance criterion. BLOCKED and UNKNOWN are non-permissive. Evidence rejection does not authorize alteration of the original artifact; correction creates a new artifact/version with lineage.

## 7. Privacy and secure handling

Evidence collection MUST be purpose-limited and data-minimized. Secrets, passwords, authentication tokens, account identifiers not needed for the claim, and unrelated personal data MUST NOT be included in ordinary evidence artifacts. Redaction must be recorded and must not conceal a fact material to the claim. Access and retention are governed by the owning safety and persistence policies; this policy does not redefine those controls.

## 8. Dependency direction

Claim/criterion owner + evidence producer → immutable evidence and provenance references → 15-persistence integrity verification → 18-validation independent review → acceptance/quality gate.

This policy is normative and upstream. It does not depend on the validator or storage implementation that enforces it.

## 9. Required verification

Conformance evidence must cover wrong baseline, wrong target generation, missing producer/context, tampered artifact, unapproved hash profile, stale evidence, incomplete screenshot/viewport, unsupported inference from logs, missing postcondition, reviewer conflict, privacy leakage, and claim scope exceeding the evidence.
