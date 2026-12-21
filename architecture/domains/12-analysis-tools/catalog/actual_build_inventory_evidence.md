<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0269
FILE_NAME: actual_build_inventory_evidence.md
FILE_PATH: architecture/domains/12-analysis-tools/catalog/actual_build_inventory_evidence.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: catalog
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the evidence package and provenance record proving which native MT5 tools and indicators were observed in a specific target build.
SCOPE: Evidence artifact references, capture method, terminal/build binding, inventory coverage, reviewer/verifier identity, and evidence freshness.
OUT_OF_SCOPE: Structured inventory schema, catalog taxonomy, compatibility interpretation, and tool selection.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 07-terminal build identity evidence, native tool/indicator catalog identifiers, 06-observation evidence/provenance, and 03-contracts canonical evidence/provenance reference contracts only.
FORBIDDEN_DEPENDENCIES: Treating undocumented claims as proof, editing source evidence, external tool registries as local evidence, and making suitability decisions.
DEPENDENCY_DIRECTION: 12-analysis-tools produces the target-build evidence package; 16-application coordinates durable submission through its EvidenceSubmissionPort; 15-persistence implements the adapter; inventory and availability policies consume immutable references to produce capability status.
UPSTREAM_DEPENDENCIES: 07-terminal target-build identity; 06-observation visual evidence; native tool/indicator catalog; 03 evidence/provenance references.
DOWNSTREAM_CONSUMERS: 16-application evidence submission workflow; target-build inventory; tool availability/compatibility; unsupported disposition; and 18-validation independent review.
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
DATA_OWNERSHIP: 12 owns required evidence semantics for native tool inventory. 07 owns build facts; 06 owns original frames; 16 owns the consumer-owned submission port; 15 owns adapter and durable evidence storage mechanics.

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

# Actual Build Inventory Evidence Package Contract

## 1. Responsibility

This contract defines the evidence package required to substantiate observations about native MT5 tools and indicators in one exact terminal build. It owns the evidence manifest, provenance links, and evidence-quality declarations.

It does not own the captured screenshot/artifact bytes, terminal build identity, normalized inventory membership, compatibility verdict, or availability verdict.

## 2. Scope identity

Every evidence package MUST be bound to:
- one terminal installation/environment reference;
- one exact terminal build identity from 07-terminal;
- one observation session/reference;
- one evidence capture method and version;
- one approved catalog version used to classify observed items;
- one evidence-package version.

Evidence from a different terminal, build, session, or catalog version MUST NOT be silently reused as proof for the current target.

## 3. Evidence package contents

The package manifest MUST include:
- evidence package identity and version;
- terminal/environment/build references;
- observation/session reference and timestamp;
- source artifact references owned by 06-observation;
- capture/provenance metadata sufficient to establish origin and integrity;
- catalog identity references for each classified tool/indicator;
- observed/not-observed/ambiguous classification for each examined subject;
- scope of examination and explicit limitations;
- completeness declaration with the basis for claiming completeness;
- reviewer/verification status where required.

The package references artifacts; it does not duplicate or become owner of their bytes.

## 4. Evidence semantics

Evidence classifications are:
- `OBSERVED_PRESENT`: positive evidence identifies the subject in the exact scoped build/environment.
- `OBSERVED_ABSENT`: evidence establishes absence only when the examination method and scope are complete enough for absence to be meaningful.
- `AMBIGUOUS`: evidence cannot distinguish the subject from alternatives or cannot resolve identity.
- `NOT_EXAMINED`: no conclusion about presence or absence is supported.

`NOT_EXAMINED` and `AMBIGUOUS` MUST NOT be converted to `OBSERVED_ABSENT`. A package MUST NOT claim complete inventory solely because a capture session ended.

## 5. Completeness and integrity

Completeness is scoped, never global by assumption. The manifest MUST state which catalog families, capability classes, terminal surfaces, and observation procedures were examined. Any unexamined scope remains explicitly incomplete.

Evidence integrity requires immutable artifact references and the integrity/provenance fields defined by the owning evidence contract. This document does not invent hash algorithms or storage locations; it references the authoritative evidence-integrity contract.

## 6. Inputs and outputs

Inputs are source artifacts and capture metadata from 06-observation, terminal/build identity from 07-terminal, and approved catalog identities/version.

Outputs are an immutable evidence package manifest, per-subject evidence classifications, and an explicit completeness declaration for the examined scope.

## 7. Failure behavior

- Missing terminal/build identity: package invalid for build-specific claims.
- Missing source artifact reference: affected claim is unsubstantiated.
- Ambiguous identity: classify AMBIGUOUS.
- Incomplete examination: completeness is false/partial; absence cannot be inferred.
- Conflicting evidence: preserve references and classify AMBIGUOUS pending resolution.
- Integrity/provenance failure: evidence is invalid and cannot support availability.
- Unknown catalog identity: do not classify by fuzzy name; preserve as unclassified observation for review.

## 8. Dependency direction

`07-terminal identity + 06-observation artifacts + catalog identities → evidence package → target-build inventory`

This package does not consume target-build inventory, compatibility, availability, suitability, selection, or lifecycle state. It is an upstream proof source, not a verdict consumer.

## 9. Required verification

Tests must prove exact build/session binding, artifact provenance resolution, incomplete-scope handling, distinction between absence and not-examined, ambiguity preservation, integrity failure rejection, and no evidence reuse across mismatched build identities.

## 10. Readiness limitation

The typed terminal identity, observation-session, artifact-provenance, and evidence-integrity contracts are cross-domain prerequisites. Until those schemas are ratified and contract-tested, this package specification is normative but not implementation-ready.
