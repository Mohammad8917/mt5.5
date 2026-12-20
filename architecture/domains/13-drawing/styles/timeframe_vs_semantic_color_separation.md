<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0327
FILE_NAME: timeframe_vs_semantic_color_separation.md
FILE_PATH: architecture/domains/13-drawing/styles/timeframe_vs_semantic_color_separation.md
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
PRIMARY_RESPONSIBILITY: Defines the invariant that timeframe identity and semantic drawing meaning are independent style dimensions.
SCOPE: Separation rules, precedence/composition constraints, and prevention of color meaning collisions between dimensions.
OUT_OF_SCOPE: Concrete timeframe-to-color mapping, semantic token catalog, and theme adaptation implementation.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: None; this is the foundational style-dimension separation invariant.
FORBIDDEN_DEPENDENCIES: Market-analysis detection implementation, order execution, direct chart mutation, and persistence backend internals.
DEPENDENCY_DIRECTION: Defines the independent timeframe-color and semantic-style dimensions consumed by style/mapping policies.
UPSTREAM_DEPENDENCIES: None.
DOWNSTREAM_CONSUMERS: Semantic style tokens; timeframe color mapping; palette/theme adaptation; drawing proposal/style validation.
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
DATA_OWNERSHIP: 13-drawing owns the invariant separating timeframe identity from semantic drawing meaning; palette definitions, timeframe-to-token assignments, and semantic token definitions remain owned by their respective style policies.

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

# Timeframe-versus-Semantic Color Separation

## 1. Responsibility

This contract enforces the separation between a drawing's originating timeframe and its semantic meaning. It does not define concrete colors or detect market structures.

## 2. Primary invariant

Timeframe identity owns the drawing's base color assignment. Semantic meaning MUST NOT overwrite or redefine that timeframe color.

Semantic meaning is expressed through non-timeframe dimensions such as:
- line pattern/style;
- line width class;
- marker/shape;
- label/text token;
- fill/border treatment where supported.

A style renderer may combine these dimensions, but it MUST preserve their independent identities.

## 3. Prohibited coupling

- A semantic token MUST NOT select or mutate the timeframe palette token.
- A timeframe mapping MUST NOT redefine semantic meaning.
- Theme adaptation may transform rendered color values for contrast, but MUST NOT change the logical timeframe-to-palette mapping.
- Persistence stores logical tokens/versions, not a rendered color interpreted as semantic meaning.

## 4. Failure behavior

If timeframe identity or mapping is unknown, the renderer MUST NOT guess a color from semantic meaning. If semantic style is unknown, it MUST NOT change the timeframe color. The unresolved dimension remains UNKNOWN and is reported explicitly.

## 5. Dependency direction

independent style-dimension invariant → semantic style tokens / timeframe mapping / theme adaptation → drawing rendering

This invariant is foundational and has no upstream dependency.

## 6. Required verification

Test timeframe color stability across semantic types, semantic style stability across timeframes, theme adaptation without mapping changes, and unknown-dimension handling.

