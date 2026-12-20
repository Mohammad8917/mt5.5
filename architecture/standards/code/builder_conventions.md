<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0416
FILE_NAME: builder_conventions.md
FILE_PATH: architecture/standards/code/builder_conventions.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: architecture-standards
SUBDOMAIN: code-governance
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines project-wide conventions for constructing and composing objects/services without leaking construction concerns into domain behavior.
SCOPE: Constructor/factory responsibilities, dependency injection through explicit parameters, immutable construction inputs, validation at construction boundaries, and prohibition on hidden service locators.
OUT_OF_SCOPE: Resource lifecycle ownership, application composition-root location, dependency injection framework selection, and domain-specific algorithms.
OWNER: architecture-standards
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 01-foundation composition-root/dependency rules, public contracts, and 04-platform construction/runtime interfaces only.
FORBIDDEN_DEPENDENCIES: Global mutable registries, hidden service locators, service construction inside domain entities, and builder abstractions without a concrete invariant need.
DEPENDENCY_DIRECTION: Composition root/factories construct services through public interfaces; constructed components do not depend on their builders.
UPSTREAM_DEPENDENCIES: Composition-root boundary; dependency-direction rules; public interfaces; platform runtime contracts.
DOWNSTREAM_CONSUMERS: All Python component/service construction, 16-application composition root, and code review.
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
DATA_OWNERSHIP: Architecture standards own construction conventions. 16-application owns composition root; domain owners own service semantics.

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
