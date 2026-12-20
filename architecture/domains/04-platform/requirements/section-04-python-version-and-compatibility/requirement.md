<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0081
FILE_NAME: requirement.md
FILE_PATH: architecture/domains/04-platform/requirements/section-04-python-version-and-compatibility/requirement.md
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
PRIMARY_RESPONSIBILITY: Defines acceptance requirements for verifying MT5.5 compatibility across the project-supported Python interpreter releases and platform environments.
SCOPE: Required interpreter test matrix, compatibility evidence, dependency/runtime verification, and failure criteria for unsupported combinations.
OUT_OF_SCOPE: Authoritative version support decision, compatibility fact catalogue, source coding standards, and package installation implementation.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Section 19 Python version policy, Python runtime compatibility matrix, foundation language/toolchain decisions, and validation gate contracts only.
FORBIDDEN_DEPENDENCIES: Changing the supported range, claiming compatibility without executed evidence, and duplicating general Python style/typing rules.
DEPENDENCY_DIRECTION: This requirement states what must be verified; section 19 owns the support policy and 18-validation owns independent evaluation of evidence.
UPSTREAM_DEPENDENCIES: Section 19 Python version policy; Python runtime compatibility facts; foundation toolchain decisions.
DOWNSTREAM_CONSUMERS: CI interpreter matrix, packaging, Python source owners, and 18-validation.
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
DATA_OWNERSHIP: 04-platform owns platform/Python compatibility acceptance requirements. Section 19 owns supported-version policy; 18-validation owns conformance verdicts.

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

# Section 04 — Python Version and Compatibility Acceptance Requirements

## 1. Responsibility

This requirement defines the evidence needed to prove that MT5.5 supports the Python release range owned by Section 19. It does not choose or change that range.

## 2. Mandatory support matrix

The compatibility matrix MUST include Python 3.13 and every stable minor release from 3.13 through the latest stable release that Section 19 declares supported. For each supported minor line, validation uses an exact pinned patch release and records its environment identity.

Python 3.12 is explicitly unsupported and must fail packaging/CI support checks.

## 3. Required verification dimensions

For each supported interpreter/platform combination, verify:
- interpreter startup and runtime capability assumptions;
- dependency resolution and lockfile installation;
- package build/install and import;
- platform adapter integration;
- static analysis and type checking;
- contract and regression tests;
- packaging/installer behavior where applicable.

The exact test commands, environment, tool versions, exit status, and evidence references must be retained.

## 4. Acceptance criteria

A release line is accepted only when all mandatory verification dimensions pass on the exact pinned interpreter/environment. Missing or unexecuted tests yield BLOCKED, not PASS. A version declared in metadata but not verified by evidence is not supported.

## 5. Change control

The support range is owned by Section 19. Any change requires an approved ADR, compatibility impact assessment, updated matrix, packaging/CI changes, and independent validation. This requirement MUST NOT silently alter the minimum version.

## 6. Dependency direction

Section 19 support policy → runtime compatibility matrix → CI/packaging verification → 18-validation verdict

## 7. Required verification

Test Python 3.13, latest stable, each supported minor line, Python 3.12 rejection, dependency resolution, packaging, imports, static analysis, and contract tests.

