<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0083
FILE_NAME: requirement.md
FILE_PATH: architecture/domains/04-platform/requirements/section-19-python-version-policy/requirement.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 04-platform
SUBDOMAIN: requirements
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_BODY_DEFINED_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the authoritative policy for the minimum and supported Python interpreter versions and governs changes to that support range.
SCOPE: Minimum supported version, supported release window, end-of-support rules, compatibility exceptions, and mandatory approval/verification before policy changes.
OUT_OF_SCOPE: Detailed interpreter feature matrix, per-release test implementation, dependency pinning, and source coding standards.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Foundation language/toolchain ADRs, official Python release lifecycle evidence, and platform compatibility verification requirements only.
FORBIDDEN_DEPENDENCIES: Conflicting minimum-version declarations in other files, claiming unsupported releases, and silently changing the support window.
DEPENDENCY_DIRECTION: This is the single normative owner of the Python support range; all compatibility matrices, packaging metadata, and CI jobs must conform to it.
UPSTREAM_DEPENDENCIES: Foundation language/toolchain ADRs; official Python release lifecycle and security support information.
DOWNSTREAM_CONSUMERS: Python runtime compatibility matrix; section 04 compatibility acceptance; packaging/CI; all Python source and dependency owners.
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
DATA_OWNERSHIP: 04-platform owns authoritative Python interpreter support policy. 01-foundation owns language/toolchain governance; compatibility/test files implement and verify the policy.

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

# Section 19 — Authoritative Python Version Support Policy

## 1. Responsibility

This is the single authoritative owner of the project's supported Python version range and the approval process for changing it.

## 2. Minimum and supported range

- Minimum supported Python version: 3.13.
- Supported range: Python 3.13 through the latest stable Python release, including stable minor releases in that interval that remain within the approved upstream security/support lifecycle.
- Python 3.12 and every earlier release are unsupported.
- The latest stable release is resolved from the official Python release record at each compatibility-validation and release event; it is not treated as an unpinned runtime dependency.

The project MUST NOT claim support for a release line until Section 04 compatibility evidence is complete.

## 3. Support lifecycle

Each supported minor line has an explicit lifecycle status: SUPPORTED, DEPRECATION_PLANNED, or UNSUPPORTED. Removal of a previously supported line requires an approved ADR, security/support rationale, impact assessment, migration notice, and updated CI/packaging evidence.

Upstream end-of-life or security-support changes trigger a review; they do not silently rewrite the project policy.

## 4. Enforcement

All source metadata, package configuration, CI matrices, installers, documentation, and developer environments MUST agree with this policy. Conflicting minimum-version declarations are defects. Python 3.12 must be rejected by automated support checks.

## 5. Compatibility boundary

This policy defines interpreter versions only. Third-party dependency versions, operating-system support, MT5 terminal builds, and platform-specific adapters are governed by their respective owning contracts.

## 6. Change approval

A support-range change requires:
- an approved architecture decision;
- current official Python release/security lifecycle evidence;
- compatibility matrix impact assessment;
- updated dependency/package/CI/installer configuration;
- independent 18-validation acceptance.

No exception may add Python 3.12 support without an explicit policy revision.

## 7. Required verification

Verify the declared minimum is 3.13, all supported stable lines are represented in the matrix, latest stable is resolved from authoritative release evidence, 3.12 is rejected, and every policy change is independently reviewed.

