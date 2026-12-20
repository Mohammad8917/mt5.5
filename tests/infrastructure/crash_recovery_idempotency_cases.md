<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0427
FILE_NAME: crash_recovery_idempotency_cases.md
FILE_PATH: tests/infrastructure/crash_recovery_idempotency_cases.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: test-specification
SUBDOMAIN: infrastructure
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the deterministic test-case catalogue for verifying idempotent recovery after runtime/process crash interruption.
SCOPE: Crash points, repeated recovery attempts, partially completed operations, duplicate replay, and expected exactly-once/idempotent outcomes.
OUT_OF_SCOPE: Recovery implementation, persistence schema, production process supervision, and generic fault-injection engine.
OWNER: test-specification
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved recovery/checkpoint/operation-result contracts, deterministic test fixtures, and platform fault-injection test interfaces only.
FORBIDDEN_DEPENDENCIES: Tests that place orders, mutate real broker accounts, depend on live market data, or accept recovery without verified state/evidence.
DEPENDENCY_DIRECTION: Test cases inject controlled crash states and assert repeatable recovery outcomes; implementation and evidence evaluation remain separate.
UPSTREAM_DEPENDENCIES: 15-persistence checkpoint/recovery contracts; 16-application recovery workflow; 04-platform process supervision; test fixtures.
DOWNSTREAM_CONSUMERS: CI infrastructure tests, 18-validation evidence review, and owners of recovery implementations.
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
DATA_OWNERSHIP: Test specification owns crash-recovery idempotency scenarios and expected assertions. Runtime/persistence/application domains own implementation; 18-validation owns verdict review.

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
