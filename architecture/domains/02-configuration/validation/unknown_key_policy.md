<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0040
FILE_NAME: unknown_key_policy.md
FILE_PATH: architecture/domains/02-configuration/validation/unknown_key_policy.md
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
PRIMARY_RESPONSIBILITY: Defines the disposition of configuration keys that are not recognized by the active configuration schema version.
SCOPE: Unknown-key detection outcomes, strict rejection/warning behavior, approved compatibility exceptions, and diagnostic requirements.
OUT_OF_SCOPE: Recognized key/type definitions, source parsing, general error taxonomy, and configuration reload mechanics.
OWNER: 02-configuration
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Canonical configuration schema/version, configuration error policy, and approved backward-compatibility policy only.
FORBIDDEN_DEPENDENCIES: Inventing schema fields, silently accepting arbitrary unknown keys, deleting source values, and applying domain-specific business rules.
DEPENDENCY_DIRECTION: Schema determines whether a key is recognized; this policy determines the safe outcome when it is not, with no silent mutation of source documents.
UPSTREAM_DEPENDENCIES: Configuration schema and version; configuration error policy; foundation compatibility/deprecation policy.
DOWNSTREAM_CONSUMERS: Configuration validation, runtime snapshot publication, migration planning, and validation.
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
DATA_OWNERSHIP: 02-configuration owns unknown-key disposition policy. Schema owns recognized fields; foundation owns general compatibility governance.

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

# Unknown Configuration Key Policy

## 1. Responsibility

This policy defines the disposition of configuration keys not recognized by the active schema version. It does not define recognized fields or mutate source documents.

## 2. Default behavior

The default disposition is REJECT. An unknown key MUST NOT be silently ignored, copied into the active snapshot, coerced to a known key, or deleted from the source.

Unknown keys in an approved configuration namespace produce an explicit UNKNOWN_KEY error with source ID and safe key path.

## 3. Compatibility exceptions

A compatibility exception is allowed only when an explicit versioned allowlist entry identifies the exact key, source scope, owning domain, permitted disposition, reason, introduction/removal version, and expiry/review condition.

An allowlisted compatibility key is not treated as an ordinary recognized field and MUST NOT affect runtime behavior unless a schema version explicitly defines it. Expired or ambiguous exceptions revert to REJECT.

## 4. Version handling

A configuration document declares its schema version. A newer/older schema version is handled by the migration/compatibility policy; it is not treated as permission to ignore arbitrary unknown keys.

## 5. Failure behavior

Unknown or expired key, missing schema version, or ambiguous compatibility exception rejects the candidate. No warning-only behavior is permitted without a precise approved allowlist entry.

## 6. Dependency direction

02 canonical schema/version + 02 error policy + 01 compatibility governance → unknown-key disposition → configuration validation/lifecycle/snapshot

The schema owns known fields; this policy owns unknown-key behavior.

## 7. Required verification

Test strict rejection, exact allowlist match, expired exception, unknown key in unapproved source, schema-version mismatch, and no silent source mutation.

