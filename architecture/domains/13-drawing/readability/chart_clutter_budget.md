<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0319
FILE_NAME: chart_clutter_budget.md
FILE_PATH: architecture/domains/13-drawing/readability/chart_clutter_budget.md
FILE_VERSION: 0.3.1
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: readability
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines chart readability constraints and a bounded clutter budget for the number/density of managed drawings.
SCOPE: Quantitative readability budget and overload classification for density and visual footprint of managed drawings on a chart.
OUT_OF_SCOPE: Semantic importance scoring; timeframe visibility eligibility; drawing validity; cleanup eligibility; deletion authorization; chart geometry acquisition; priority ranking.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved chart geometry, drawing identity/ownership, revision, validity, style, visibility, and interaction contracts only.
FORBIDDEN_DEPENDENCIES: Market-analysis algorithms, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Drawing models and policies consume chart/market evidence and publish managed drawing state to interaction/presentation consumers.
UPSTREAM_DEPENDENCIES: Approved chart, drawing identity, ownership, style, validity, and interaction contracts.
DOWNSTREAM_CONSUMERS: Drawing lifecycle, reconciliation, presentation, persistence, and validation consumers.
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
DATA_OWNERSHIP: Chart clutter budget owns density measurement, budget thresholds, and overload findings only. Any priority/rank is an explicit externally supplied input; visibility, validity, cleanup, and geometry sourcing remain separately owned.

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

## Normative chart-clutter-budget rules

1. This document exclusively owns measurement of managed-drawing visual density, configured clutter budgets, and overload classification.
2. Measurements MUST consume verified chart plot geometry, visible managed-drawing inventory, resolved geometry/footprint estimates, and active viewport scope. Unknown geometry or incomplete inventory MUST yield indeterminate budget status.
3. Budget dimensions MAY include object count, occupied plot area, overlap density, label/text footprint, and per-layer density. Each dimension MUST define units, scope, threshold, and measurement version.
4. The budget MUST distinguish within_budget, approaching_limit, exceeded, and indeterminate. Thresholds MUST be explicit and configurable by chart context.
5. Any priority/rank used to order candidate presentation MUST be supplied as an explicit input by an identified upstream owner and retain provenance/version. This document MUST NOT calculate semantic importance or invent a priority score. If no priority input is available, the budget MUST report overload without claiming an optimal keep/hide order.
6. Timeframe visibility is owned by timeframe_visibility_policy. This document MAY consume its visible inventory but MUST NOT redefine visibility.
7. Exceeding a budget MUST produce an overload finding and pressure category only. It MUST NOT hide, retire, clean up, or delete drawings.
8. Cleanup eligibility and removal authorization remain separately owned and require their own evidence/gates.

## Acceptance criteria

- Every budget metric declares units, scope, and threshold.
- Incomplete inventory or unverified geometry cannot yield within_budget.
- Priority is supplied with provenance or omitted; this evaluator does not create one.
- Visibility decisions are consumed, not duplicated.
- Exceeded budget produces a finding, not automatic hiding/deletion.
- The budget evaluator is read-only.
