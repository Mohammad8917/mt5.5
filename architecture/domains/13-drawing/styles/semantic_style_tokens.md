<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0323
FILE_NAME: semantic_style_tokens.md
FILE_PATH: architecture/domains/13-drawing/styles/semantic_style_tokens.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: styles
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines semantic style tokens that express the meaning/category of a managed drawing independently of its timeframe or theme color.
SCOPE: Semantic style token vocabulary, token-to-purpose mapping, and stable meaning across visual themes.
OUT_OF_SCOPE: Timeframe color assignment, palette registry, rendering implementation, and per-object persisted color values.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 13-drawing timeframe-versus-semantic separation invariant only.
FORBIDDEN_DEPENDENCIES: Market-analysis logic, drawing geometry, terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Defines semantic non-color style tokens; drawing proposals/renderers consume them while timeframe mapping remains independent.
UPSTREAM_DEPENDENCIES: 13-drawing timeframe-versus-semantic separation invariant.
DOWNSTREAM_CONSUMERS: 13-drawing creation/update proposals; contrast/theme adaptation; chart rendering/presentation; 15-persistence.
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
DATA_OWNERSHIP: 13-drawing owns only the semantic style-token vocabulary, stable token identities, token-to-purpose definitions, and non-color style dimensions. Timeframe-to-palette assignments are owned by timeframe_color_mapping_policy.md; palette/token definitions are owned by timeframe_palette_registry.md; theme-resolved rendered attributes are owned by color_contrast_and_theme_adaptation.md; persistence storage is owned by 15-persistence.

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

# Semantic Drawing Style Tokens

## 1. Responsibility

This contract defines stable tokens that express what a drawing means visually without selecting its timeframe color. It does not own market-structure detection or actual rendering.

## 2. Token dimensions

A semantic style token may select:
- line pattern class;
- width class;
- marker/shape class;
- label class;
- fill/border treatment where supported.

It MUST NOT select the timeframe palette token or persist a raw rendered color.

## 3. Semantic vocabulary

The registry must support distinct semantic categories required by approved drawing types, including support, resistance, swing high/low, BOS, CHoCH, fair-value-gap, order-block, liquidity reference, and invalid/obsolete status where applicable.

Each token has a stable token ID, semantic purpose, supported drawing types, style-dimension values, version, and compatibility status. The vocabulary is additive/versioned; removing or changing token meaning is a breaking semantic change.

## 4. Validation

Every drawing type must reference a registered semantic token. Unknown tokens are not silently mapped to a similar style. Token values must remain independent of timeframe identity and theme.

## 5. Inputs and outputs

Input is a registered semantic category/drawing type.

Output is an immutable semantic style-token reference and its non-color style dimensions.

## 6. Dependency direction

timeframe/semantic separation invariant → semantic style token registry → drawing proposals/rendering/theme adaptation

## 7. Required verification

Test semantic token stability across timeframes, no timeframe-color mutation, unknown-token rejection, supported drawing-type compatibility, and version migration.

