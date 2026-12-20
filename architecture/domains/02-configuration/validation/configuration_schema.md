<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0039
FILE_NAME: configuration_schema.md
FILE_PATH: architecture/domains/02-configuration/validation/configuration_schema.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 02-configuration
SUBDOMAIN: validation
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the canonical structural schema of recognized configuration documents and the constraints of each configuration field.
SCOPE: Recognized keys, field types, required/optional status, value constraints, default ownership references, and schema version/evolution boundaries.
OUT_OF_SCOPE: Source loading, source precedence, unknown-key disposition, secret provider implementation, and runtime snapshot publication.
OWNER: 02-configuration
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved product/domain configuration requirements, 03-contracts stable identifier/version references, 01-foundation schema evolution policy, and 14-safety privacy-classification constraints only.
FORBIDDEN_DEPENDENCIES: Embedding runtime platform detection, parsing source formats, silently accepting undeclared fields, and defining domain business invariants.
DEPENDENCY_DIRECTION: Schema defines valid configuration shape; source loaders decode values, precedence merges them, and validation/error policy enforces constraints.
UPSTREAM_DEPENDENCIES: Product/domain configuration requirements; 03 stable identifier/version references; 01 schema compatibility/change policy; 14-safety privacy-classification constraints.
DOWNSTREAM_CONSUMERS: Configuration loading/validation, profile selection, runtime snapshot construction, and all configuration consumers.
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
DATA_OWNERSHIP: 02-configuration owns canonical configuration field schema and structural constraints. Domain owners own business invariants; platform owns environment facts.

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

# Canonical Configuration Schema

## 1. Responsibility

This schema defines the canonical structure and constraints of recognized configuration fields. It does not read sources, determine source precedence, resolve secrets, or define domain business invariants.

## 2. Field definition

Every configuration field is registered with:
- canonical key path and stable field identity;
- owning domain/requirement reference;
- value type and nullability;
- required/optional status;
- explicit default or NO_DEFAULT;
- allowed source classes and per-key precedence/merge rule;
- value constraints and enum vocabulary where applicable;
- sensitivity/privacy classification;
- mutability/reload effect (live-safe, next-operation, restart-required, or safety-critical);
- schema version and compatibility status.

No key, default, threshold, or profile is invented by this meta-schema. Domain owners must approve concrete field definitions and values.

## 3. Supported type categories

The schema may declare boolean, integer, decimal, string, enum, list, mapping, duration, path/reference, and opaque SecretReference types. Exact constraints and serialization are field-specific and versioned.

A SecretReference is an opaque reference type. Plaintext secret values are not valid configuration values.

## 4. Defaults and required fields

Every default has an explicit owning domain, value, rationale, and schema version. Absence of a required value is an error. Optional fields without a declared default remain absent; the loader MUST NOT invent one.

## 5. Validation

Validation checks exact type, nullability, range/precision, enum membership, collection constraints, cross-field dependencies declared by the owning domain, source eligibility, and schema-version compatibility.

Business invariants remain owned by their domains. Configuration validation may check their declared configuration preconditions but does not implement business logic.

## 6. Profile registry

The canonical schema also owns the registry structure for platform and runtime profiles. Each profile entry has a stable ID/version, owner, explicit platform compatibility predicate where applicable, approved default status, and reference to its versioned configuration values. Profile names and concrete settings are supplied by their owning domain; this schema does not invent them.

A platform/runtime profile is selectable only when exactly one approved entry matches the verified context.

## 7. Schema evolution

Every schema has an explicit version. Breaking field meaning/type/default/source policy changes require a new version, owner approval, compatibility/migration policy, and validation evidence. Unknown fields are handled by the separate unknown-key policy.

## 8. Dependency direction

domain requirements + 03 stable identity/version + 01 schema evolution policy → canonical configuration schema → loaders/precedence/validation/profile/snapshot consumers

The schema does not depend on secret-reference handling; it owns the opaque reference type that policy consumes.

## 9. Required verification

Test exact types, required/optional fields, explicit defaults, source allowlists, secret-reference type, profile registry uniqueness, cross-field constraints, version migration, and unknown-key separation.

