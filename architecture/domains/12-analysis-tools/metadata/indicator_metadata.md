<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0292
FILE_NAME: indicator_metadata.md
FILE_PATH: architecture/domains/12-analysis-tools/metadata/indicator_metadata.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: metadata
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the canonical metadata model for an individual indicator independent of its runtime instance.
SCOPE: Indicator identity, family, purpose descriptor, input/output declarations, platform/build requirements, and capability references.
OUT_OF_SCOPE: Indicator runtime instance state, parameter values, and indicator calculation implementation.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Native indicator catalog identity, family metadata, stable-identifier representation, capability profile references, parameter schema references, and provenance contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, market interpretation, and runtime drawing/indicator implementation.
DEPENDENCY_DIRECTION: Indicator descriptive and semantic metadata is consumed by capability, parameter, availability, suitability, and lifecycle contracts; it does not consume their runtime results.
UPSTREAM_DEPENDENCIES: Native indicator catalog identity; authoritative family metadata; capability profile; parameter schema; provenance contracts.
DOWNSTREAM_CONSUMERS: Indicator availability, parameter configuration, suitability, and attachment lifecycle consumers.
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
DATA_OWNERSHIP: This file owns indicator-specific descriptive and semantic metadata. Catalog owns membership; capability profile owns operational capability declarations; parameter schema owns configurable fields; runtime state remains lifecycle-owned.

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

# Indicator Metadata Contract

## 1. Responsibility

This contract defines the descriptive and indicator-specific semantic metadata for one indicator identity. It explains what the indicator represents and identifies its declared inputs/outputs and authoritative capability/configuration references.

It does not own catalog membership, operational capability verdicts, parameter field definitions, concrete input values, build compatibility, availability, suitability, calculation implementation, or runtime instance state.

## 2. Required metadata

Each indicator metadata record MUST reference:
- one stable indicator identity;
- one canonical indicator catalog entry and family reference;
- one metadata schema/version;
- an indicator purpose and semantic description;
- declared input semantics and source requirements;
- declared output semantics and interpretation limits;
- capability-profile reference, where applicable;
- parameter-schema reference, where configurable;
- provenance references for claims and source definitions.

Input/output descriptions MUST define semantic meaning and units where known. They MUST NOT imply that data is currently available or that an indicator is loaded or calculating.

## 3. Field ownership boundaries

- Catalog identity and family membership are owned by the native indicator catalog and family metadata.
- Operational support/operation declarations are owned by the capability profile.
- Parameter IDs, types, defaults, and bounds are owned by parameter schema.
- The provenance of a concrete configured input value (user/default/system source) is owned by indicator input-source metadata.
- Build compatibility and current availability are owned by their evaluation contracts.
- Calculation output values and runtime instance state are not owned by this metadata record.

This file MUST reference these records rather than duplicating their fields.

## 4. Invariants

- One record describes one indicator identity.
- Semantic input/output declarations are versioned and immutable per metadata version.
- Units and source semantics are explicit; unknown semantics remain explicitly unknown.
- Capability and parameter references resolve to the exact versions they name.
- No local installation, availability, active attachment, or calculation-success claim may be inferred from this record.
- Conflicting semantic declarations invalidate the metadata record until resolved by its owner.

## 5. Inputs and outputs

Inputs are the approved catalog identity/family reference, indicator semantic source definitions, capability-profile reference, parameter-schema reference, and provenance.

Outputs are an immutable, versioned indicator metadata record and deterministic lookup by indicator identity/version.

## 6. Failure behavior

Missing identity, unresolved family/capability/parameter references, missing provenance, invalid version, or contradictory input/output semantics invalidate the record. Consumers must not replace missing semantic data with assumptions from an indicator name.

## 7. Dependency direction

`catalog identity/family → indicator metadata → availability / suitability / lifecycle consumers`

Indicator metadata must not depend on availability, compatibility verdicts, suitability, selection, validation outcomes, or runtime instance state.

## 8. Required verification

Tests must prove identity uniqueness, reference resolution, semantic input/output versioning, no duplicate parameter/capability ownership, no availability inference, and immutable historical metadata lookup.
