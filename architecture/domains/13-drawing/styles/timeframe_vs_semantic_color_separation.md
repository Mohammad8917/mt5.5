<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0327
FILE_NAME: timeframe_vs_semantic_color_separation.md
FILE_PATH: architecture/domains/13-drawing/styles/timeframe_vs_semantic_color_separation.md
FILE_VERSION: 0.2.1
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: styles
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the invariant that timeframe identity and semantic drawing meaning are independent style dimensions.
SCOPE: Invariant and composition constraints keeping timeframe identity and semantic drawing meaning as independent style dimensions.
OUT_OF_SCOPE: Semantic token catalog; palette values; timeframe assignment table; theme adaptation algorithm; persistence.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved drawing identity, timeframe grouping, semantic style, palette, chart geometry, and market-structure evidence contracts only.
FORBIDDEN_DEPENDENCIES: Market-analysis detection implementation, order execution, direct chart mutation, and persistence backend internals.
DEPENDENCY_DIRECTION: Drawing validity policies consume chart/market evidence and publish validity state to lifecycle, reconciliation, and visibility consumers.
UPSTREAM_DEPENDENCIES: Approved drawing identity, chart/market structure evidence, and validity-state contracts.
DOWNSTREAM_CONSUMERS: Drawing monitoring, refresh, cleanup, reconciliation, and visibility consumers.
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
DATA_OWNERSHIP: Timeframe/semantic separation owns independence and composition invariants only. Token catalog, palette registry, mapping, theme adaptation, and persistence remain separately owned.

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

## Normative style-dimension separation rules

1. This document exclusively owns the invariant that timeframe identity and semantic drawing meaning are independent style dimensions.
2. A semantic token MUST retain the same meaning regardless of timeframe; a timeframe color MUST retain its timeframe association regardless of drawing meaning.
3. Neither dimension may overwrite, redefine, or impersonate the other. Any combined rendering MUST preserve both dimensions through an approved composition mechanism.
4. The semantic token catalog owns token meanings; timeframe mapping owns timeframe-to-color assignment; palette registry owns concrete values; theme adaptation owns contrast-safe rendering.
5. If the rendering platform cannot simultaneously represent both dimensions, the renderer MUST use a documented non-color channel (such as line pattern, marker, or metadata) or report a style conflict. It MUST NOT silently discard semantic meaning or timeframe identity.
6. This document MUST NOT define concrete token names, color values, mapping entries, or theme-specific adjustments.

## Acceptance criteria

- Changing timeframe does not change semantic meaning.
- Changing semantic category does not change timeframe identity.
- Combined rendering preserves both dimensions or reports an explicit conflict.
- No concrete palette/mapping/theme data is duplicated here.
