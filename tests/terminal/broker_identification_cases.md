<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0432
FILE_NAME: broker_identification_cases.md
FILE_PATH: tests/terminal/broker_identification_cases.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: test-specification
SUBDOMAIN: terminal
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines evidence-based test cases for verifying correct identification of the broker organization and trading-server endpoint associated with an MT5 terminal.
SCOPE: Observed broker/server labels, ambiguous aliases, demo/live distinctions when evidenced, stale/conflicting identity evidence, and expected match/mismatch/indeterminate verdicts.
OUT_OF_SCOPE: Broker/server identity production models, terminal connection implementation, and external broker directory discovery.
OWNER: test-specification
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 07-terminal broker/server identity and verification contracts, 06-observation visual evidence, and deterministic terminal test fixtures only.
FORBIDDEN_DEPENDENCIES: Tests that connect to or trade a live account, rely on external broker directories as proof, or infer identity from unverified labels.
DEPENDENCY_DIRECTION: Tests compare controlled terminal-observed evidence to expected identity contracts and preserve unknown/conflict outcomes.
UPSTREAM_DEPENDENCIES: 07-terminal broker/server identity and verification; 06-observation evidence; terminal test environment contract.
DOWNSTREAM_CONSUMERS: CI terminal identity tests, 18-validation evidence review, and terminal adapter owners.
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
DATA_OWNERSHIP: Test specification owns broker/server identification cases and expected verdicts. 07-terminal owns identity semantics; 06-observation owns evidence capture.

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
