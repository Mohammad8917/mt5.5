<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0347
FILE_NAME: prohibited_action_policy.md
FILE_PATH: architecture/domains/14-safety/policy/prohibited_action_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 14-safety
SUBDOMAIN: policy
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the authoritative policy list of prohibited interaction/terminal actions under the current product safety scope.
SCOPE: Prohibited action categories, non-bypassability, policy precedence, and change-control requirements.
OUT_OF_SCOPE: Permitted keyboard/mouse action allowlists, UI navigation workflows, and future phase gate approval.
OWNER: 14-safety
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Foundational product-scope decisions and canonical terminal/action contracts only.
FORBIDDEN_DEPENDENCIES: Permitted-action allowlist ownership, navigation workflow sequencing, direct input dispatch, and market-analysis logic.
DEPENDENCY_DIRECTION: This file is the sole normative owner of the prohibited-action policy. Interaction and terminal adapters enforce it; they must not maintain conflicting copies.
UPSTREAM_DEPENDENCIES: Foundational product-scope decisions and canonical terminal/action contracts.
DOWNSTREAM_CONSUMERS: 05-interaction input workflows, 07-terminal adapters, 16-application orchestration, and 18-validation.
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
DATA_OWNERSHIP: 14-safety owns prohibited-action classifications and policy precedence. Interaction and terminal domains own enforcement mechanisms, not policy duplication.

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
