<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0382
FILE_NAME: crash_reporting_and_diagnostics.md
FILE_PATH: architecture/domains/16-application/operations/crash_reporting_and_diagnostics.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 16-application
SUBDOMAIN: operations
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the application-level response workflow for converting an observed application crash into a bounded, correlated crash report.
SCOPE: Crash-report trigger handling, incident identity assignment, diagnostic reference association, report completeness checks, and handoff to authorized support processes.
OUT_OF_SCOPE: Crash detection/process supervision, durable crash artifact storage, diagnostic bundle assembly, redaction/export authorization, and root-cause analysis.
OWNER: 16-application
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Runtime crash event and diagnostic/evidence reference contracts, application correlation contracts, 14-safety redaction/export authorization, and 15-persistence crash-artifact repository ports only.
FORBIDDEN_DEPENDENCIES: Detecting process termination, storing crash artifacts directly, bypassing redaction/authorization, collecting unbounded raw data, and deciding automatic restart.
DEPENDENCY_DIRECTION: Platform/runtime reports crash facts; application coordinates a report from references; persistence stores artifacts and safety policy governs disclosure.
UPSTREAM_DEPENDENCIES: 04-platform/runtime crash events; 03-contracts diagnostic/evidence references; 14-safety privacy/export policies; 15-persistence crash artifact repository.
DOWNSTREAM_CONSUMERS: Diagnostic bundle assembly, diagnostic/support workflow, and operator-facing incident reporting.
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
DATA_OWNERSHIP: 16-application owns crash-report coordination and report-level correlation only. Crash detection belongs to platform/runtime; durable artifacts to persistence; disclosure policy to safety.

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
