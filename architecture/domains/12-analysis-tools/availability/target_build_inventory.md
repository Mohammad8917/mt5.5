<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0266
FILE_NAME: target_build_inventory.md
FILE_PATH: architecture/domains/12-analysis-tools/availability/target_build_inventory.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: availability
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the structured inventory of the actual MT5 terminal build and the native tool/indicator capabilities observed for that build.
SCOPE: Target build identity reference, observed tool/indicator inventory membership, build-specific capability status, and inventory completeness.
OUT_OF_SCOPE: Evidence artifact/provenance record, per-tool compatibility rules, session availability checks, and tool selection.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 07-terminal target build identity, native tool/indicator catalog/version, and actual build inventory evidence package only.
FORBIDDEN_DEPENDENCIES: Assuming unobserved tools exist, using external build registries as proof of local availability, order execution, and indicator implementation internals.
DEPENDENCY_DIRECTION: Inventory composes terminal-owned build facts and catalog identities; availability/compatibility services evaluate individual entries using its references.
UPSTREAM_DEPENDENCIES: 07-terminal target build metadata; native tool/indicator catalog/version; actual build inventory evidence package.
DOWNSTREAM_CONSUMERS: Native tool compatibility and tool/indicator availability; disposition/suitability consume only derived verdicts, not raw inventory assumptions.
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
DATA_OWNERSHIP: This file owns normalized build-scoped inventory records and completeness semantics. 07-terminal owns build facts; evidence package owns proof manifest; catalog owns identity.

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

# Target-Build Tool and Indicator Inventory Contract

## 1. Responsibility

This contract defines the normalized, versioned inventory of native tools and indicators evidenced for one exact MT5 terminal build. It owns structured membership and completeness semantics derived from evidence packages.

It does not own source evidence artifacts, terminal build facts, compatibility verdicts, current-session availability, suitability, or selection.

## 2. Inventory identity and scope

Each inventory snapshot MUST reference:
- one exact terminal build identity from 07-terminal;
- one terminal installation/environment scope where applicable;
- one or more actual-build evidence package references;
- one catalog schema/content version;
- one inventory schema/version;
- an explicit examination scope and completeness state.

An inventory for one build MUST NOT be reused for a different build without a separately justified compatibility contract. An inventory's completeness is limited to the exact declared examination scope.

## 3. Inventory entry model

Each entry MUST include:
- stable catalog identity reference, if resolved;
- source classification (native drawing tool or native indicator);
- evidence classification;
- evidence package/artifact references;
- observed capability references where positively evidenced;
- any ambiguity/unresolved identity marker;
- the inventory snapshot/version.

Evidence classifications are inherited from the evidence package: `OBSERVED_PRESENT`, `OBSERVED_ABSENT`, `AMBIGUOUS`, or `NOT_EXAMINED`. The inventory MUST NOT upgrade or reinterpret the source evidence.

Unclassified observations may be retained for review but MUST NOT be treated as catalog entries or selectable capabilities.

## 4. Completeness semantics

The inventory MUST declare:
- `COMPLETE_FOR_DECLARED_SCOPE`;
- `PARTIAL`;
- `UNKNOWN`.

A complete inventory means the declared scope was examined under an approved procedure with valid evidence. It does not mean every possible MT5 capability outside that scope was examined.

Absence can support a negative conclusion only when:
- the inventory is complete for the relevant family/capability scope;
- the evidence package explicitly classifies the subject as OBSERVED_ABSENT;
- the absence semantics are valid for that examination method.

A missing entry in a PARTIAL or UNKNOWN inventory means NOT_EXAMINED, not absent.

## 5. Inputs and outputs

Inputs are exact terminal build identity, approved catalog version, evidence package references, and the declared examination scope.

Outputs are an immutable inventory snapshot, normalized entries, explicit completeness status, and deterministic lookup by catalog identity.

The inventory MUST NOT output COMPATIBLE, AVAILABLE, SUITABLE, or SELECTED. Those are separate verdicts owned by their respective contracts.

## 6. Failure behavior

- Missing or mismatched build identity: reject inventory for authoritative build-specific use.
- Invalid evidence package: reject affected entries or the snapshot when completeness is compromised.
- Unknown catalog version: inventory cannot be authoritative.
- Conflicting evidence: classify affected entry AMBIGUOUS.
- Incomplete scope: mark PARTIAL or UNKNOWN; never infer absence.
- Duplicate conflicting entries: reject snapshot pending reconciliation.
- Unresolved identity: preserve as unclassified; do not fuzzy-match.

## 7. Dependency direction

`07-terminal build identity + catalog version + evidence packages → target-build inventory → compatibility / availability`

The inventory does not depend on compatibility, availability, suitability, selection, or lifecycle. These services consume it.

## 8. Required verification

Tests must prove build-scope isolation, evidence reference integrity, completeness semantics, no absence inference from partial inventories, ambiguity preservation, duplicate detection, and the prohibition on publishing availability/suitability verdicts.

## 9. Readiness limitation

The typed terminal build identity, catalog version, evidence package, and examination-scope contracts must be cross-tested before this inventory can be considered implementation-ready.
