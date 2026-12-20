<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0325
FILE_NAME: timeframe_color_persistence_policy.md
FILE_PATH: architecture/domains/13-drawing/styles/timeframe_color_persistence_policy.md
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
PRIMARY_RESPONSIBILITY: Defines how a drawing's assigned timeframe color mapping is retained and restored across application/terminal restarts and chart sessions.
SCOPE: Persistence key/association requirements, restoration behavior, mapping version compatibility, and missing/corrupt color state handling.
OUT_OF_SCOPE: Semantic style-token vocabulary and meaning, timeframe-to-palette assignment decisions, palette/token definitions, rendered theme adaptation, and physical drawing storage implementation.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 13-drawing managed identity/timeframe grouping/color mapping/palette versions and the technology-neutral 03-contracts Repository Port only.
FORBIDDEN_DEPENDENCIES: Market-analysis logic, drawing geometry, terminal input implementation, 15-persistence adapter implementations, and persistence backend internals.
DEPENDENCY_DIRECTION: This domain policy depends on the technology-neutral Repository Port owned by 03-contracts; 15-persistence implements that port and consumes this policy through downstream adapters to store and restore the logical timeframe-color state.
UPSTREAM_DEPENDENCIES: 13-drawing managed identity, timeframe grouping, color mapping, palette registry; 03-contracts technology-neutral Repository Port.
DOWNSTREAM_CONSUMERS: 13-drawing restoration/reconciliation; 15-persistence repository adapters implementing the 03-contracts Repository Port; 18-validation.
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
DATA_OWNERSHIP: 13-drawing owns only the persistence-facing logical timeframe-color assignment record for a managed drawing, including its retained identity/version references and restoration-compatibility outcome. Semantic style-token vocabulary/meaning is owned by semantic_style_tokens.md; timeframe-to-palette assignment is owned by timeframe_color_mapping_policy.md; palette/token definitions are owned by timeframe_palette_registry.md; rendered theme resolution is owned by color_contrast_and_theme_adaptation.md; physical storage is owned by 15-persistence.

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

# Timeframe Color Persistence Policy

## 1. Responsibility

This policy defines the logical timeframe-color state that must be retained and restored for managed drawings. It does not implement storage or assign colors.

## 2. Persisted identity

Persist:
- managed drawing ID and revision;
- source timeframe identity/group;
- timeframe mapping ID/version;
- palette ID/version and logical color-token ID;
- compatibility/migration status.

Do not persist only a rendered RGB/hex value as the identity of the timeframe assignment. Theme-specific rendered values are resolved at presentation time from the active palette/theme.

## 3. Restore behavior

On restore, the system validates drawing identity, mapping version, palette version, and timeframe support. If compatible, it restores the logical token and resolves the current theme representation.

If the mapping/palette version is missing, incompatible, or unavailable, the color state is UNKNOWN/UNAVAILABLE and must not be silently remapped. Historical persisted versions remain traceable; migration requires an explicit versioned migration policy.

## 4. Dependency direction

13-drawing logical color assignment + 03-contracts technology-neutral Repository Port → 15-persistence repository adapter → drawing restore/reconciliation

This policy does not depend on storage implementation details.

## 5. Required verification

Test restart persistence, mapping/palette version mismatch, theme change, missing token, managed drawing replacement lineage, and no raw-color-only identity.

