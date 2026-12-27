<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0323
FILE_NAME: semantic_style_tokens.md
FILE_PATH: architecture/domains/13-drawing/styles/semantic_style_tokens.md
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
PRIMARY_RESPONSIBILITY: Defines semantic style tokens that express the meaning/category of a managed drawing independently of its timeframe or theme color.
SCOPE: Canonical vocabulary of stable semantic style tokens that encode drawing meaning independently of timeframe, palette, and chart theme.
OUT_OF_SCOPE: Concrete color values/palette registry; timeframe-to-color mapping; theme contrast adaptation; persistence; drawing geometry.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved drawing identity, timeframe grouping, semantic style token, palette registry, theme, and persistence contracts only.
FORBIDDEN_DEPENDENCIES: Market-analysis logic, drawing geometry, terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Drawing style policies are consumed by managed drawing lifecycle and presentation; persistence adapters implement the declared persistence boundary.
UPSTREAM_DEPENDENCIES: Approved drawing identity/timeframe grouping and style/palette contracts.
DOWNSTREAM_CONSUMERS: Drawing lifecycle, chart rendering/presentation, and persistence consumers.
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
DATA_OWNERSHIP: Semantic style tokens own semantic meaning and token identifiers only. Palette, timeframe mapping, theme adaptation, and persistence remain separately owned.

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

## Normative semantic-style-token rules

1. This document exclusively owns the semantic token vocabulary, stable token identifiers, and the meaning associated with each token.
2. Each token MUST express one semantic drawing purpose/category and MUST have a stable machine-readable identifier independent of its rendered color.
3. Semantic tokens MUST NOT encode timeframe identity, theme identity, palette index, or a specific RGB/ARGB value.
4. A drawing MUST reference a semantic token rather than infer meaning from color, line width, or visual appearance.
5. Token deprecation MUST preserve historical interpretation and provide an explicit replacement/migration mapping; silent semantic reassignment is forbidden.
6. Concrete color values belong to the palette registry; timeframe color family assignment belongs to timeframe mapping; theme-specific contrast belongs to theme adaptation.
7. This document MUST NOT prescribe rendering order, persistence keys, or chart mutation.

## Acceptance criteria

- Every token has one stable identifier and one documented semantic meaning.
- Token meaning remains stable across timeframe and theme changes.
- No token requires a particular RGB value to retain its meaning.
- Deprecated tokens remain historically interpretable.
- Timeframe, palette, theme, and persistence decisions are not duplicated here.
