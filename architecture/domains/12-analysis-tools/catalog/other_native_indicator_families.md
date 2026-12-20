<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0282
FILE_NAME: other_native_indicator_families.md
FILE_PATH: architecture/domains/12-analysis-tools/catalog/other_native_indicator_families.md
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
PRIMARY_RESPONSIBILITY: Defines the residual classification taxonomy for native indicators that do not belong to a separately governed named indicator family.
SCOPE: Residual family membership, stable indicator identity references, classification rationale, and rules preventing duplicate family ownership.
OUT_OF_SCOPE: Named indicator family definitions, indicator calculations, availability verification, and market-analysis interpretation.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Native indicator catalog identity/schema, named-family classification outcomes, and catalog version policy only.
FORBIDDEN_DEPENDENCIES: Duplicating named family entries, external market feeds, order execution, and runtime indicator implementation.
DEPENDENCY_DIRECTION: Assigns only otherwise-unclassified catalog entries to the residual family; named family owners retain precedence for their own entries.
UPSTREAM_DEPENDENCIES: Native indicator catalog identity/schema; named-family classification outcomes; catalog version compatibility.
DOWNSTREAM_CONSUMERS: Indicator metadata, availability, suitability/selection, and catalog completeness validation.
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
DATA_OWNERSHIP: 12-analysis-tools owns residual indicator classification and duplicate-prevention semantics. Named family files own their respective entries; canonical catalog owns inventory membership.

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

# Residual Native Indicator Classification Contract


## 1. Responsibility

This contract defines the residual classification for native indicators that do not belong to any separately governed named family. It owns residual assignment and duplicate-prevention semantics only.

## 2. Assignment rule

An indicator may enter the residual family only after:
- its canonical identity resolves in the native indicator catalog;
- the named-family classification set has been evaluated for the same catalog version;
- no named family has a supported claim to own the indicator;
- the residual assignment rationale and provenance are recorded.

Absence of classification evidence is not proof that an indicator belongs to the residual family.

## 3. Member metadata

Each residual member records canonical indicator identity, evaluated named-family outcomes/references, residual rationale, known input/output semantics, capability/parameter references where available, provenance, and catalog version.

The residual family must not duplicate family-specific capability definitions or claim semantic detail that has not been verified.

## 4. Invariants and failure behavior

Every indicator identity has at most one primary family per catalog version. If any named family classification is unresolved or conflicting, the candidate remains unclassified rather than being placed in the residual family. New named-family definitions require re-evaluation of affected residual entries.

## 5. Dependency direction

`native indicator catalog + named-family classification results → residual family assignment → catalog completeness validation`

Named families do not depend on this residual classification. This one-way dependency prevents circular family ownership.

## 6. Verification

Verify that every residual entry has completed named-family checks, a recorded rationale, unique identity, no duplicate primary assignment, and reproducible classification for the same catalog version.
