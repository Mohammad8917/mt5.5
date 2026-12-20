<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0032
FILE_NAME: configuration_source_precedence.md
FILE_PATH: architecture/domains/02-configuration/loading/configuration_source_precedence.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 02-configuration
SUBDOMAIN: loading
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines deterministic precedence and conflict resolution when approved configuration sources provide competing values for the same key.
SCOPE: Source ranking, override eligibility, merge order, conflict detection, and deterministic resolution outcomes.
OUT_OF_SCOPE: Reading/decoding source data, environment variable parsing, schema validation, and secret resolution.
OWNER: 02-configuration
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 02-configuration file/environment loading and canonical schema contracts, 01-foundation override/compatibility policy, and 14-safety non-overridable constraints only.
FORBIDDEN_DEPENDENCIES: Reading source files, parsing environment strings, inventing implicit precedence, and resolving secret material.
DEPENDENCY_DIRECTION: Precedence consumes parsed source values and selects the authoritative value; source loaders own parsing and schema validation follows merge.
UPSTREAM_DEPENDENCIES: 02-configuration file/environment loading and canonical schema; 01-foundation override/compatibility rules; 14-safety non-overridable constraints.
DOWNSTREAM_CONSUMERS: Configuration schema validation, configuration lifecycle, and immutable runtime snapshot publication.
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
DATA_OWNERSHIP: 02-configuration owns cross-source precedence/merge semantics. Source-specific loading and schema validation remain separately owned.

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

# Configuration Source Precedence and Merge Policy

## 1. Responsibility

This policy resolves competing values from approved configuration sources into one deterministic candidate value set. It does not read/decode sources, define field schemas, or resolve secrets.

## 2. Per-key precedence

Precedence is declared per configuration key or schema group. There is no implicit global source order. Each schema entry identifies permitted source classes and an explicit rank/merge rule.

If two sources provide the same key at equal precedence and the schema does not define a deterministic merge, the candidate is rejected as a conflict. The system MUST NOT choose based on filesystem order, environment enumeration order, load timing, or dictionary iteration.

## 3. Merge semantics

Each key declares one merge mode: REPLACE, APPEND_UNIQUE, DEEP_MERGE, or CONFLICT_ON_DUPLICATE. Merge modes are allowed only where the field's owner has defined their meaning. Secret references and security-critical values default to conflict-on-duplicate unless their owning policy explicitly permits an override.

## 4. Defaults and overrides

Defaults are explicit schema/profile values with an owning domain and version. An absent value is not automatically equivalent to a default. Overrides require an approved source class and cannot weaken 14-safety constraints or bypass 03/14 authorization policy.

## 5. Output

Output is an immutable merged candidate with per-key source provenance, selected value/reference, merge rule, source precedence version, and conflict list. Raw secret material is never part of the merged configuration; only opaque secret references may appear.

## 6. Failure behavior

Unknown source class, equal-rank conflict, unapproved override, invalid merge rule, or missing required source produces REJECTED. No last-loaded-wins fallback is permitted.

## 7. Dependency direction

approved source documents + per-key schema precedence → deterministic merge → schema validation/lifecycle

## 8. Required verification

Test deterministic merge order, equal-rank conflict, per-key override, each merge mode, missing defaults, secret-reference conflict, and no implicit precedence.

