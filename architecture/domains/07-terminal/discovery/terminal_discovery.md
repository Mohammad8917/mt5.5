<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0144
FILE_NAME: terminal_discovery.md
FILE_PATH: architecture/domains/07-terminal/discovery/terminal_discovery.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 07-terminal
SUBDOMAIN: discovery
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the discovery process and candidate record semantics for locating installed MT5 terminal instances and running terminal processes.
SCOPE: Approved discovery sources, candidate attributes, discovery coverage, duplicate candidate handling, and incomplete/unavailable discovery outcomes.
OUT_OF_SCOPE: Candidate ranking/resolution, stable identity verification, process supervision, and window focus execution.
OWNER: 07-terminal
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 04-platform process/window discovery interfaces, executable/path identity contracts, and terminal candidate record schema only.
FORBIDDEN_DEPENDENCIES: Direct OS process enumeration implementation, arbitrary filesystem crawling outside approved sources, market-analysis, and trading operations.
DEPENDENCY_DIRECTION: Terminal discovery consumes platform discovery adapters and emits candidate records; resolution and verification are separate terminal-domain responsibilities.
UPSTREAM_DEPENDENCIES: 04-platform process/window discovery contracts; terminal/process/window identity models; approved installation discovery policy.
DOWNSTREAM_CONSUMERS: Terminal candidate resolution, terminal identity verification, target binding, and application composition.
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
DATA_OWNERSHIP: 07-terminal owns terminal candidate semantics and discovery policy. 04-platform owns OS process/filesystem/window discovery primitives.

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
