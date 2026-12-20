<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0038
FILE_NAME: configuration_error_policy.md
FILE_PATH: architecture/domains/02-configuration/validation/configuration_error_policy.md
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
PRIMARY_RESPONSIBILITY: Defines classification, fail-safe handling, and propagation requirements for configuration acquisition, parsing, merge, and validation failures.
SCOPE: Configuration-specific error categories, safe diagnostic context, startup/reload blocking behavior, and typed propagation requirements.
OUT_OF_SCOPE: Canonical project-wide error taxonomy, configuration schema structure, unknown-key classification, and log transport.
OWNER: 02-configuration
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Configuration schema/loading/precedence/secret-reference contracts, 03-contracts domain error taxonomy, and 14-safety redaction policy only.
FORBIDDEN_DEPENDENCIES: Leaking secret values, silently ignoring malformed required values, inventing generic error codes, and implementing recovery orchestration.
DEPENDENCY_DIRECTION: Configuration stages produce source errors; this policy classifies them and blocks activation/publication when required configuration is invalid.
UPSTREAM_DEPENDENCIES: Configuration schema; file/environment loading; source precedence; secret-reference policy; 03-contracts domain error taxonomy; 14-safety redaction.
DOWNSTREAM_CONSUMERS: Configuration lifecycle, runtime snapshot publication, application startup/reload, and validation.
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
DATA_OWNERSHIP: 02-configuration owns configuration-specific error classification and fail-safe behavior. 03-contracts owns shared error identifiers; 14-safety owns redaction.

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

# Configuration Error Classification and Failure Policy

## 1. Responsibility

This policy classifies failures arising during configuration acquisition, decoding, merge, schema validation, profile selection, secret-reference validation, and snapshot publication. It does not replace the canonical 03-contracts error taxonomy.

## 2. Configuration failure stages

Every failure records stage, source/profile/candidate reference, canonical key path where safe, stable 03 error reference, severity, and reason code.

Local failure categories include:
- SOURCE_NOT_FOUND / SOURCE_UNREADABLE;
- DECODE_FAILED;
- SOURCE_CONFLICT;
- SCHEMA_INVALID / TYPE_MISMATCH / CONSTRAINT_VIOLATION;
- UNKNOWN_KEY;
- PROFILE_UNAVAILABLE / PROFILE_AMBIGUOUS;
- SECRET_REFERENCE_INVALID / SECRET_PROVIDER_UNAVAILABLE;
- CONFIGURATION_REJECTED;
- SNAPSHOT_PUBLICATION_FAILED / PUBLICATION_UNKNOWN.

These are stage classifications mapped to stable 03-contracts error identifiers; this file does not create competing global error IDs.

## 3. Severity and activation

Errors affecting required sources, required fields, safety/security fields, profile identity, secret references, or snapshot consistency are fatal to the candidate. A warning is allowed only where the schema explicitly marks the source/field optional and the owning policy defines the warning behavior.

No malformed required value may be silently ignored or replaced by an implicit default.

## 4. Diagnostic safety

Error details may include source ID, canonical key path, expected type/constraint, actual type, stage, and stable reason code. Raw values are omitted for secret/sensitive fields. 14-safety redaction applies before logs, reports, or exports.

## 5. Propagation

Failures return typed outcomes to configuration lifecycle and runtime snapshot publication. Fatal errors result in REJECTED/BLOCKED; uncertain publication results require reconciliation. The active snapshot is never partially modified.

## 6. Dependency direction

loaders/precedence/schema/profile/secret-reference stages + 03 error taxonomy + 14 redaction → configuration error classification → lifecycle/snapshot/application consumers

## 7. Required verification

Test each failure stage, fatal versus optional source, unknown key, secret redaction, stable 03 mapping, publication uncertainty, and no default substitution.

