<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0426
FILE_NAME: README.md
FILE_PATH: README.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: repository-root
SUBDOMAIN: project-entrypoint
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Serves as the repository-root entrypoint by identifying the project and directing readers to authoritative architecture, safety, and validation documentation.
SCOPE: Concise project purpose and status disclaimer; repository navigation to authoritative domain documentation; links to governing architecture, safety, application, and validation entrypoints.
OUT_OF_SCOPE: Normative architecture policies, detailed domain specifications, canonical contract schemas, implementation instructions, release claims, and test/verification verdicts.
OWNER: 01-foundation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Authoritative repository documents and approved project metadata only; links must resolve to files present in this repository.
FORBIDDEN_DEPENDENCIES: Duplicating detailed policies/contracts, unsupported capability claims, unverified implementation status, external market-data claims, and links to non-authoritative drafts.
DEPENDENCY_DIRECTION: README points readers to authoritative source documents; it does not define or override their rules and must not become a dependency of architecture/domain specifications.
UPSTREAM_DEPENDENCIES: Approved repository identity, 01-foundation architecture/governance policies, 14-safety product boundaries, 16-application capability inventory, and 18-validation status evidence.
DOWNSTREAM_CONSUMERS: Repository visitors, contributors, reviewers, maintainers, and automated repository documentation checks.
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
DATA_OWNERSHIP: README owns only repository-level introductory wording and navigation links. All architecture rules, capabilities, data, contracts, and verification results remain owned by their designated domains.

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
# MT5.5

MT5.5 is the repository for the architecture and engineering specification of a human-operated MetaTrader 5 chart-observation and analysis system. This README is an entrypoint and navigation aid; it is not an implementation-status certificate.

## Authoritative documentation

- [Foundation architecture and governance](architecture/domains/01-foundation/)
- [Application workflows and capability inventory](architecture/domains/16-application/)
- [Safety, privacy, and prohibited operations](architecture/domains/14-safety/)
- [Validation and acceptance governance](architecture/domains/18-validation/)
- [Cross-domain public contracts](architecture/domains/03-contracts/)

## Reading and status rules

- The owning domain document is authoritative for its capability, data, or policy.
- A specification or catalog entry does not prove that the capability has been implemented or verified.
- Implementation, test evidence, and independent acceptance must be reported separately.
- Unknown, unsupported, or unverified behavior must not be presented as supported.
