<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0333
FILE_NAME: timeframe_visibility_policy.md
FILE_PATH: architecture/domains/13-drawing/visibility/timeframe_visibility_policy.md
FILE_VERSION: 0.2.1
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: visibility
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines which managed drawings should be visible for a given active chart timeframe and under what visibility conditions.
SCOPE: Deterministic eligibility and state rules for showing or hiding managed drawings according to the active chart timeframe and explicit visibility conditions.
OUT_OF_SCOPE: Timeframe grouping identity; timeframe color mapping; drawing validity transitions; chart timeframe navigation; drawing creation/removal authorization.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved drawing identity, validity, timeframe grouping/visibility, chart state, interaction postcondition, and evidence contracts only.
FORBIDDEN_DEPENDENCIES: Market-analysis detection implementation, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Drawing validity/verification/visibility models are consumed by drawing lifecycle, reconciliation, and presentation consumers.
UPSTREAM_DEPENDENCIES: Approved drawing identity, chart state, timeframe, and evidence contracts.
DOWNSTREAM_CONSUMERS: Drawing monitoring, lifecycle, reconciliation, and chart presentation consumers.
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
DATA_OWNERSHIP: Timeframe visibility policy owns visibility eligibility and visibility decision only. Grouping, validity, color assignment, navigation, and lifecycle mutation remain separately owned.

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

## Normative timeframe-visibility rules

1. This document exclusively owns the decision whether a managed drawing is eligible to be visible for the active chart timeframe and declared visibility conditions.
2. Visibility MUST consume canonical timeframe-group membership and active chart timeframe identity. It MUST NOT infer group membership from color, labels, or approximate timeframe names.
3. The policy MUST distinguish visible, hidden_by_timeframe, hidden_by_explicit_rule, blocked_by_invalid_state, and indeterminate outcomes with reason and policy version.
4. Visibility eligibility MUST consume the canonical drawing validity state and chart-state admissibility verdict. It MUST NOT redefine validity or chart verification.
5. Hiding a drawing is a visibility-state decision, not deletion, retirement, or loss of managed identity. Hidden drawings MUST remain addressable and eligible for later visibility reevaluation.
6. Timeframe color mapping is independent of visibility. A drawing MUST NOT be hidden solely because its color mapping is missing; style resolution is reported separately.
7. This policy MUST NOT navigate charts, create/update/remove objects, or mutate their geometry.

## Acceptance criteria

- Visibility is determined from canonical timeframe identity and grouping.
- Hidden state is distinguishable from removed/retired state.
- Invalid or unverifiable prerequisites produce explicit blocked/indeterminate outcomes.
- Color assignment cannot affect visibility eligibility.
- Visibility evaluation has no lifecycle mutation side effects.
