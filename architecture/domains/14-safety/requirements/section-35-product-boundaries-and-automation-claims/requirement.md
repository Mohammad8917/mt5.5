<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0352
FILE_NAME: requirement.md
FILE_PATH: architecture/domains/14-safety/requirements/section-35-product-boundaries-and-automation-claims/requirement.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 14-safety
SUBDOMAIN: requirements
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines requirements for truthful product capability statements and strict separation between visual assistance and automated trading claims.
SCOPE: Permitted capability claims, prohibited automation claims, explicit limitations, and evidence needed to substantiate public statements.
OUT_OF_SCOPE: Future automated-trading phase approval, actual market analysis rules, and user-interface wording implementation.
OWNER: 14-safety
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved product capability inventory, product-scope requirements, and verifiable evidence/provenance contracts only.
FORBIDDEN_DEPENDENCIES: Market-analysis implementation, trading/order execution, unsupported capability claims, and user-interface copy implementation.
DEPENDENCY_DIRECTION: 14-safety owns the normative claim-evidence rules. Product/presentation owners may publish only claims substantiated by capability owners and verified evidence.
UPSTREAM_DEPENDENCIES: Approved product capability inventory, product-scope requirements, and evidence/provenance contracts.
DOWNSTREAM_CONSUMERS: 16-application product orchestration, 17-presentation public/product claims, all capability-owning domains, and 18-validation.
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
DATA_OWNERSHIP: 14-safety owns claim admissibility and evidence requirements. Capability domains own implementation facts; presentation owns wording and publication.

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
