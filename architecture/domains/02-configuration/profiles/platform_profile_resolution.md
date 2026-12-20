<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0034
FILE_NAME: platform_profile_resolution.md
FILE_PATH: architecture/domains/02-configuration/profiles/platform_profile_resolution.md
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
PRIMARY_RESPONSIBILITY: Defines resolution of the configuration profile matching the verified operating-system and runtime platform capability context.
SCOPE: Platform identity inputs, supported platform profile mapping, unsupported/ambiguous outcomes, and selected platform profile reference.
OUT_OF_SCOPE: Runtime mode/profile selection, reading profile files, and applying runtime configuration snapshots.
OWNER: 02-configuration
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 04-platform verified platform capability/compatibility contracts and 02-configuration canonical schema/profile registry only.
FORBIDDEN_DEPENDENCIES: Detecting OS capabilities through direct system calls, selecting user operating mode, and applying configuration values.
DEPENDENCY_DIRECTION: 04-platform supplies verified platform facts; configuration resolves the corresponding platform profile and loaders acquire its values.
UPSTREAM_DEPENDENCIES: 04-platform verified platform capability/compatibility contracts; 02-configuration canonical schema/profile registry.
DOWNSTREAM_CONSUMERS: Configuration file loading, runtime profile selection, and configuration snapshot construction.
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
DATA_OWNERSHIP: 02-configuration owns platform-profile resolution logic. 04-platform owns verified platform capability facts; 02-configuration owns profile contents.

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

# Platform Profile Resolution Contract

## 1. Responsibility

This contract selects the configuration profile matching verified platform capability facts. It does not detect the operating system or apply profile values.

## 2. Required inputs

Inputs are verified 04-platform capability/compatibility facts and their evidence references, the declared platform-profile catalogue/version, and configuration schema version.

## 3. Resolution rules

Every profile declares an explicit predicate over verified platform facts and a unique profile identity. Resolution must produce exactly one matching supported profile.

No match returns UNSUPPORTED_PLATFORM. Multiple matches return AMBIGUOUS_PROFILE. Missing/unknown capability facts return UNKNOWN and cannot be treated as a match.

The resolver MUST NOT perform direct OS/system calls or infer capabilities from a display string or hostname.

## 4. Output

Output is one immutable platform-profile reference with catalogue/schema versions, matched capability evidence, and resolution reason.

## 5. Failure behavior

Unsupported, ambiguous, stale, or incomplete platform evidence blocks profile selection and configuration activation. No fallback to a generic profile is permitted unless the catalogue explicitly defines and approves one.

## 6. Dependency direction

04 verified platform facts + 02 profile catalogue/schema → platform profile reference → runtime profile selection/configuration loading

## 7. Required verification

Test exact match, no match, multiple matches, unknown capability, stale platform facts, catalogue version mismatch, and no implicit fallback.

