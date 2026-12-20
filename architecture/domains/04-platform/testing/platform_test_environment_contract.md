<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0099
FILE_NAME: platform_test_environment_contract.md
FILE_PATH: architecture/domains/04-platform/testing/platform_test_environment_contract.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 04-platform
SUBDOMAIN: testing
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the deterministic, isolated environment contract required to test platform adapters and runtime primitives.
SCOPE: Fixture setup/teardown, OS capability simulation boundaries, isolation from real user sessions, resource cleanup, and reproducibility guarantees.
OUT_OF_SCOPE: Individual test scenarios/assertions, CI workflow orchestration, production adapter behavior, and domain acceptance criteria.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Platform adapter interfaces, resource lifecycle/cleanup contracts, clock/queue/task contracts, and foundation test policy only.
FORBIDDEN_DEPENDENCIES: Tests that mutate a real MT5 account or place orders, leaking OS handles/resources, network/external market data dependence, and bypassing safety restrictions.
DEPENDENCY_DIRECTION: Platform supplies reusable environment fixtures and isolation guarantees; 18-validation owns test execution policy and each domain owns its test assertions.
UPSTREAM_DEPENDENCIES: Foundation test policy; platform adapter/runtime contracts; resource cleanup lifecycle; 14-safety test prohibitions.
DOWNSTREAM_CONSUMERS: Platform adapter unit/integration tests, 18-validation suites, and domain-owned integration tests.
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
DATA_OWNERSHIP: 04-platform owns platform test-environment fixtures and isolation guarantees. 18-validation owns validation governance; domains own their test cases and acceptance semantics.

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

# Platform Test Environment Contract

## 1. Responsibility and boundary

This contract defines deterministic, isolated fixtures and environment guarantees for testing platform adapters and runtime primitives. It does not own test-case assertions, CI orchestration, production adapter behavior, or domain acceptance semantics.

## 2. Environment identity and isolation

Every test environment MUST record:
- exact repository commit SHA and test-suite identity;
- Python implementation/version, OS release/build, architecture, and dependency environment;
- fixture/configuration version and capability profile;
- temporary root and resource ownership;
- external-service/network policy;
- cleanup result and evidence references.

Tests MUST run in isolated temporary roots and MUST NOT mutate a developer's real user data, real MetaTrader account, live broker session, or unrelated desktop state.

## 3. Safe platform test doubles

OS capabilities may be simulated through explicit test doubles with declared fidelity and limitations. A test double MUST NOT be represented as proof of real Windows API behavior. Native integration tests are separately labeled and run only in a controlled, non-production environment.

Market/terminal observations use deterministic fixtures or explicitly approved demo/test environments. Tests MUST NOT inject outside market data into production observation paths or perform real order placement.

## 4. Resource lifecycle

Every created process, window, file, handle, thread, queue, and temporary artifact is registered for cleanup. Teardown runs even after assertion/setup failure and records cleanup outcomes.

A test is not cleanly completed if mandatory resource cleanup is failed or UNKNOWN. Leaked resources are reported, not silently ignored.

## 5. Determinism and reproducibility

Tests use controlled clocks, deterministic event ordering, fixed fixture inputs, and explicit random seeds where randomness is required. No test may depend on the developer's current locale, timezone, display layout, active window, network availability, or wall-clock timing unless that dimension is the subject of the test.

## 6. Prohibited test behavior

Tests MUST NOT place orders, modify/close positions, change real account state, use production credentials, bypass 14-safety authorization, or interact with a real broker account. Any test requiring terminal interaction must use an isolated demo/test terminal with explicit authorization and verified target identity.

## 7. Failure behavior

Environment mismatch, unsupported OS capability, leaked resource, missing fixture, or nondeterministic external dependency produces an explicit BLOCKED/FAILED result. A skipped or unexecuted test is NOT_RUN, never PASS.

## 8. Dependency direction

Foundation test policy + platform adapter/runtime contracts + resource cleanup lifecycle + 14-safety prohibitions → reusable isolated test environment → domain test suites and 18-validation evaluation.

The environment contract does not own domain assertions or validation verdicts.

## 9. Required verification

Test isolation from real user data/accounts, fixture reproducibility, simulated-vs-native evidence labeling, teardown after failure, cleanup verification, controlled clocks/locales, and proof that no real order can be placed by the test environment.
