<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0333
FILE_NAME: timeframe_visibility_policy.md
FILE_PATH: architecture/domains/13-drawing/visibility/timeframe_visibility_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: visibility
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines which managed drawings should be visible for a given active chart timeframe and under what visibility conditions.
SCOPE: Timeframe-to-drawing visibility rules, visibility state, inherited/default behavior, and visibility conflict handling.
OUT_OF_SCOPE: Timeframe color mapping, chart timeframe navigation, and drawing lifecycle creation/removal.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 13-drawing managed identity/grouping/validity state and 08-chart active chart/timeframe state only.
FORBIDDEN_DEPENDENCIES: Market-analysis detection implementation, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Determines the visibility state of each managed drawing for the active chart timeframe; presentation and interaction workflows consume the result.
UPSTREAM_DEPENDENCIES: 13-drawing managed identity/grouping/validity; 08-chart active chart/timeframe state.
DOWNSTREAM_CONSUMERS: 13-drawing presentation/rendering and chart-clutter policy; 05-interaction postcondition/reconciliation workflows.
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
DATA_OWNERSHIP: 13-drawing owns only timeframe-based visibility-profile rules, visibility outcomes, and their decision evidence for an exact drawing/chart context. Managed drawing identity and validity states are owned by their respective 13-drawing contracts; active chart/timeframe state and source evidence remain owned by 08-chart and their source domains.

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

# Timeframe Drawing Visibility Policy

## 1. Responsibility

This policy determines whether a managed drawing should be visible on the active chart timeframe. It does not create/remove drawings, navigate timeframes, or assign colors.

## 2. Required inputs

Inputs are managed drawing ID/revision, source timeframe group, active chart timeframe, drawing validity state, and an approved visibility-profile version.

## 3. Visibility outcomes

Return exactly one:
- VISIBLE: the profile requires the drawing to be rendered in the current chart context.
- HIDDEN: the profile explicitly excludes it from the current chart context.
- DIMMED: the profile permits a reduced-emphasis presentation while retaining visibility.
- UNKNOWN: timeframe/group/profile/validity context is insufficient or incompatible.

The visibility profile must explicitly define behavior for each supported source/active timeframe relationship. No universal hide/show assumption is made by this contract.

INVALIDATED, EXPIRED, or UNKNOWN validity states cannot be presented as current valid analysis. Their visibility, if retained for audit/history, must be explicitly marked as historical/invalid rather than normal.

## 4. Separation

Visibility is independent from timeframe color mapping and semantic style. Hiding an object does not remove it or change its identity. Color mapping does not imply visibility.

## 5. Output and failure behavior

Output is an immutable visibility decision with drawing ID/revision, active timeframe, profile version, validity reference, and reason. Missing profile or unknown timeframe yields UNKNOWN; no drawing mutation is implied.

## 6. Dependency direction

managed drawing group + validity + active chart timeframe + visibility profile → visibility decision → presentation/rendering/clutter consumers

This policy does not depend on interaction postcondition or chart mutation.

## 7. Required verification

Test each configured source/active timeframe pair, unknown profile, stale/invalid drawing, visibility-color independence, and no removal from HIDDEN state.

