<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0077
FILE_NAME: python_runtime_compatibility.md
FILE_PATH: architecture/domains/04-platform/compatibility/python_runtime_compatibility.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 04-platform
SUBDOMAIN: compatibility
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_BODY_DEFINED_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the verified interpreter capability and compatibility matrix for each Python release supported by the project.
SCOPE: Interpreter feature availability, runtime behavior differences, compatibility test evidence, and release-specific constraints.
OUT_OF_SCOPE: Authoritative support-range policy, project coding standards, dependency package selection, and interpreter installation.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Authoritative Python version policy, verified Python documentation/capability evidence, and platform runtime requirements only.
FORBIDDEN_DEPENDENCIES: Changing the supported version range without policy approval, unsupported interpreter assumptions, and feature-domain implementation dependencies.
DEPENDENCY_DIRECTION: This compatibility specification records verified interpreter facts; the version-policy requirement defines which releases are supported and validation proves conformance.
UPSTREAM_DEPENDENCIES: Section 19 Python version policy; official interpreter capability evidence; foundation language/toolchain decisions.
DOWNSTREAM_CONSUMERS: All Python source owners, packaging/CI, dependency compatibility, and 18-validation.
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
DATA_OWNERSHIP: 04-platform owns the Python interpreter compatibility matrix and verified runtime facts. Section 19 requirement owns support policy; foundation owns coding standards.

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

# Python Runtime Compatibility Matrix

## 1. Responsibility

This document records verified runtime capabilities and compatibility evidence for the Python release lines selected by Section 19. It does not choose the supported range or claim compatibility without executed evidence.

## 2. Support boundary

The project minimum is Python 3.13. Supported release lines extend from 3.13 through the latest stable Python release, subject to the authoritative Section 19 policy and upstream security lifecycle. Python 3.12 is unsupported.

## 3. Compatibility matrix

Each supported minor release requires a versioned matrix entry containing:
- exact interpreter implementation/version and patch release tested;
- operating system/version and architecture;
- standard-library/runtime capabilities relied upon;
- dependency lock/environment identity;
- packaging/install/import results;
- static analysis/type-check and contract-test evidence;
- known limitations and compatibility status.

Each entry has exactly one status: SUPPORTED_VERIFIED, UNVERIFIED, or UNSUPPORTED. Only SUPPORTED_VERIFIED may support a compatibility claim.

## 4. Verification rules

The matrix must test Python 3.13 and every supported stable minor line through the latest stable release. Each CI run pins the exact patch version tested; the phrase latest stable is resolved at validation time and is not an unpinned runtime dependency.

No capability is inferred from a version number alone. An absent test result is UNVERIFIED. Python 3.12 must fail the project support check.

## 5. Dependency and platform separation

Interpreter compatibility is distinct from third-party dependency compatibility and MT5 terminal-build compatibility. Those are verified by their owning platform/terminal contracts and are linked as evidence, not duplicated here.

## 6. Failure behavior

Missing interpreter evidence, unsupported platform combinations, dependency conflicts, or unverified runtime behavior blocks SUPPORTED_VERIFIED status. No fallback to Python 3.12 is allowed.

## 7. Required verification

Test the minimum version, latest stable version, each supported minor line, unsupported 3.12 rejection, package installation/import, static analysis, and contract-test execution.

