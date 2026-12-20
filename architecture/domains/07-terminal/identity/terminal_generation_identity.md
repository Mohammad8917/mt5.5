<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0147
FILE_NAME: terminal_generation_identity.md
FILE_PATH: architecture/domains/07-terminal/identity/terminal_generation_identity.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 07-terminal
SUBDOMAIN: identity
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines a unique identity for one runtime generation/incarnation of a stable MT5 terminal instance across restart or replacement boundaries.
SCOPE: Generation token semantics, generation advancement triggers, stale-reference rejection, and comparison between terminal incarnations.
OUT_OF_SCOPE: Stable terminal installation identity, OS process identity schema, and startup/shutdown orchestration.
OWNER: 07-terminal
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Stable terminal identity, process-incarnation observations, terminal lifecycle events, and platform process start/exit evidence only.
FORBIDDEN_DEPENDENCIES: Creating OS process IDs, process supervision, reusing a prior generation after restart, market analysis, and trading operations.
DEPENDENCY_DIRECTION: A terminal generation is created/advanced when the terminal incarnation changes; process identity is evidence for the transition, not the generation's logical owner.
UPSTREAM_DEPENDENCIES: Stable terminal identity; 04-platform process start/exit/creation-time evidence; terminal lifecycle events.
DOWNSTREAM_CONSUMERS: Terminal snapshot, target binding, chart/observation generation checks, and stale reference rejection.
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
DATA_OWNERSHIP: 07-terminal owns terminal generation identity and transition semantics. 04-platform owns raw process incarnation evidence; application owns restart workflow sequencing.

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
