<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0035
FILE_NAME: runtime_profile_selection.md
FILE_PATH: architecture/domains/02-configuration/profiles/runtime_profile_selection.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 02-configuration
SUBDOMAIN: profiles
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines selection of the application runtime profile that determines which approved operational configuration set is active for a session.
SCOPE: Requested/default profile identity, selection precedence within the profile catalogue, unavailable/ambiguous outcomes, and selected profile reference.
OUT_OF_SCOPE: Platform capability detection, loading profile files, source precedence, and applying runtime snapshots.
OWNER: 02-configuration
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 02-configuration canonical schema/profile registry, 02 platform-profile resolution, and 14-safety non-overridable configuration constraints; the explicit operator/user profile request is an input defined by this contract.
FORBIDDEN_DEPENDENCIES: Selecting unsupported platform profiles, silently switching modes, reading configuration files, and implementing application workflows.
DEPENDENCY_DIRECTION: Application supplies requested mode and platform resolution; this policy selects one declared runtime profile and delegates acquisition/application.
UPSTREAM_DEPENDENCIES: 02 canonical schema/profile registry; 02 platform-profile resolution; 14-safety non-overridable constraints; explicit operator/user profile-request value.
DOWNSTREAM_CONSUMERS: Configuration file loading, configuration lifecycle, and runtime snapshot publication.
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
DATA_OWNERSHIP: 02-configuration owns runtime-profile selection semantics. 04-platform owns platform capability facts; 16-application owns use-case orchestration.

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

# Runtime Profile Selection Contract

## 1. Responsibility

This contract selects one approved application runtime profile for a session. It does not detect platform capabilities, read profile files, or apply runtime snapshots.

## 2. Required inputs

Inputs are an explicit operator/user profile request when supplied, the approved runtime-profile catalogue/version, the verified platform-profile reference, and configuration schema version.

## 3. Selection rules

- An explicit request must match one declared profile and be compatible with the resolved platform profile.
- When no explicit request exists, use a default only if the catalogue contains exactly one approved default for that platform/context.
- No default, multiple defaults, unsupported profile, or incompatible platform/profile pair returns BLOCKED/UNKNOWN.
- The resolver MUST NOT silently switch to a different operating mode or weaken safety configuration.

Profile names and available modes are catalogue data; this contract does not invent profile identifiers.

## 4. Output

Output is one immutable runtime-profile reference with requested/default provenance, platform-profile reference, catalogue/schema versions, and resolution reason.

## 5. Failure behavior

Ambiguous request, missing profile, unsupported combination, or stale platform facts blocks configuration activation. No "closest match" fallback is permitted.

## 6. Dependency direction

explicit request + 02 runtime profile catalogue + verified platform profile → selected runtime-profile reference → configuration acquisition/lifecycle

## 7. Required verification

Test explicit selection, unique default, no default, multiple defaults, unsupported profile, platform mismatch, and no silent profile substitution.

