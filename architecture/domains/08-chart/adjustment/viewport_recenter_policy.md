<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0163
FILE_NAME: viewport_recenter_policy.md
FILE_PATH: architecture/domains/08-chart/adjustment/viewport_recenter_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 08-chart
SUBDOMAIN: adjustment
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the decision criteria for repositioning the viewport center around an explicitly selected chart reference point.
SCOPE: Recenter target reference, acceptable centering tolerance, preservation of visible context, and recenter eligibility.
OUT_OF_SCOPE: Fit-to-content decisions, pan-state representation, zoom state, and input dispatch.
OWNER: 08-chart
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Chart geometry, viewport state, coordinate mapping, visible time/price ranges, and adjustment postconditions only.
FORBIDDEN_DEPENDENCIES: Selecting market-analysis targets, changing drawing ownership, terminal input implementation, and platform adapter internals.
DEPENDENCY_DIRECTION: Policy determines whether and where recentering is justified; pan/interaction workflows execute it and chart verification checks the result.
UPSTREAM_DEPENDENCIES: Chart geometry and coordinate mapping; viewport state and visible ranges; chart adjustment postconditions.
DOWNSTREAM_CONSUMERS: 05-interaction pan/recenter workflow and 16-application chart-maintenance orchestration.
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
DATA_OWNERSHIP: 08-chart owns recenter decision criteria and target-centering semantics. The caller supplies the target; interaction owns execution.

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
