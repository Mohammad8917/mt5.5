<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0291
FILE_NAME: indicator_input_source_metadata.md
FILE_PATH: architecture/domains/12-analysis-tools/metadata/indicator_input_source_metadata.md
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
PRIMARY_RESPONSIBILITY: Defines metadata describing the source and provenance of values supplied to an indicator input parameter.
SCOPE: Input value origin, default/user/system source classification, source evidence, and override provenance.
OUT_OF_SCOPE: Indicator parameter schema, parameter validation, and indicator catalog identity.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Indicator identity/metadata, exact parameter schema and candidate-configuration references, and approved provenance/source-reference contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, market interpretation, and runtime drawing/indicator implementation.
DEPENDENCY_DIRECTION: Input-source provenance is attached to a concrete configuration value and consumed by validation/audit; it does not determine schema, validity, availability, or suitability.
UPSTREAM_DEPENDENCIES: Indicator identity/metadata; parameter schema; candidate configuration reference; approved provenance/source-reference contract.
DOWNSTREAM_CONSUMERS: Parameter validation/audit, suitability evidence, and indicator attachment configuration consumers.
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
DATA_OWNERSHIP: This file owns provenance classification for concrete indicator input values. Parameter schema owns definitions; parameter validation owns validity; lifecycle owns instance state.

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

# Indicator Input Source Provenance Contract

## 1. Responsibility

This contract records where a concrete indicator input/parameter value came from and the provenance of any override. It owns source classification and lineage only.

It does not define the parameter, hold the canonical parameter value, validate the value, calculate the indicator, or determine availability/suitability.

## 2. Scope and binding

Each provenance record MUST bind to:
- one indicator identity;
- one parameter identity from an exact parameter schema version;
- one configuration identity/version;
- one source classification;
- one source reference or explicit source declaration;
- a creation/override timestamp and lineage reference, where applicable.

The provenance record must identify the exact configuration value it describes without becoming a second owner of that value.

## 3. Source classifications

The source classification MUST use an approved, versioned vocabulary. At minimum, the vocabulary must distinguish:
- `USER_SUPPLIED`: explicitly entered or selected by a human;
- `SCHEMA_DEFAULT`: taken from a declared default in the exact parameter schema and explicitly applied by the configuration workflow;
- `SYSTEM_DERIVED`: derived by an approved system process with a traceable source and derivation reference;
- `IMPORTED_CONFIGURATION`: loaded from a previously recorded configuration with its origin and version preserved.

An unknown or unapproved source kind is invalid. The vocabulary may be extended only through an explicit versioned change; implementations must not map unknown values to SYSTEM_DERIVED.

## 4. Override and lineage rules

When a value is overridden:
- a new provenance record is created;
- the prior provenance reference is retained as lineage;
- the new source kind and source reference are explicit;
- the override actor/process and timestamp are recorded;
- the previous record is not rewritten.

A schema default is not considered applied merely because a schema contains one. The configuration workflow must explicitly choose it and record that decision.

Imported values must retain their original source lineage; import does not convert them into user-supplied values.

## 5. Inputs and outputs

Inputs are indicator/parameter/schema/configuration identities, source classification, source reference, and override lineage.

Outputs are immutable provenance records and deterministic lookup by configuration/parameter identity. The actual parameter value is supplied to and owned by the configuration/validation path; this provenance contract stores only the source and lineage metadata.

## 6. Failure behavior

- Missing parameter/schema/configuration identity: reject provenance record.
- Unknown source kind: reject.
- SYSTEM_DERIVED without derivation/source reference: reject.
- SCHEMA_DEFAULT without exact schema default and explicit application decision: reject.
- Override without prior lineage where a prior value exists: mark lineage incomplete and block authoritative audit acceptance.
- Conflicting provenance for the same configuration revision: reject or return an explicit conflict; never choose one silently.

## 7. Dependency direction

`indicator metadata + parameter schema → configuration value + source provenance → parameter validation / audit consumers`

This record may be consumed by validation and audit, but it does not depend on validation outcome, availability, suitability, selection, or runtime instance state.

## 8. Required verification

Tests must prove source-kind validation, default provenance requirements, user-supplied source recording, imported lineage preservation, immutable override history, rejection of unknown source kinds, and absence of canonical value/validation ownership in this contract.
