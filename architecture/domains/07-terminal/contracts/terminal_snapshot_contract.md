<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0142
FILE_NAME: terminal_snapshot_contract.md
FILE_PATH: architecture/domains/07-terminal/contracts/terminal_snapshot_contract.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 07-terminal
SUBDOMAIN: contracts
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the public terminal-domain snapshot contract aggregating terminal identity, process/window association, build metadata, connection, lifecycle, and runtime state references.
SCOPE: Snapshot identity, capture time, constituent terminal-owned references, generation consistency, completeness, and verification status.
OUT_OF_SCOPE: Chart-domain snapshot, cross-domain generic envelope, screenshot/evidence artifact storage, and acquisition implementation.
OWNER: 07-terminal
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Terminal identity/process/window association, build metadata, broker/server connection, terminal lifecycle/runtime/readiness, and verification contracts only.
FORBIDDEN_DEPENDENCIES: Chart-specific geometry/state, market-data observations, drawing state, direct platform adapter internals, and persistence schema.
DEPENDENCY_DIRECTION: 07-terminal publishes this aggregate through its public contract; 08-chart and application consumers depend on the contract rather than terminal internals.
UPSTREAM_DEPENDENCIES: Terminal identity and generation; process/window association; build metadata; broker/server/connection; lifecycle/runtime/readiness; verification.
DOWNSTREAM_CONSUMERS: 08-chart chart snapshot composition, 06-observation capture context, 16-application orchestration, and validation.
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
DATA_OWNERSHIP: 07-terminal owns terminal snapshot composition and consistency semantics. 04-platform owns raw process/window observations; 08-chart owns chart snapshot; 03-contracts owns generic cross-domain envelopes.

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
