<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0270
FILE_NAME: arrows_markers_tool_family.md
FILE_PATH: architecture/domains/12-analysis-tools/catalog/arrows_markers_tool_family.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: catalog
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the catalog taxonomy and capability metadata for native arrow and marker drawing tools.
SCOPE: Arrow/marker tool identities, visual/anchor semantics, supported properties, and family membership references.
OUT_OF_SCOPE: General graphical-object taxonomy, shapes, drawing state reconciliation, and drawing execution workflow.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Native drawing catalog identity/schema, shared graphical-object taxonomy, catalog version policy, and approved drawing capability vocabulary only.
FORBIDDEN_DEPENDENCIES: Market interpretation, external market data feeds, order execution, drawing lifecycle implementation, and UI rendering internals.
DEPENDENCY_DIRECTION: Family metadata specializes the canonical drawing catalog; availability and suitability consume it without depending on family implementation details.
UPSTREAM_DEPENDENCIES: Native drawing catalog identity/schema; graphical-object taxonomy; catalog version compatibility; approved drawing capability vocabulary.
DOWNSTREAM_CONSUMERS: Tool descriptors, tool availability, suitability/selection, and 13-drawing proposal/lifecycle consumers.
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
DATA_OWNERSHIP: 12-analysis-tools owns arrow/marker family taxonomy and capability metadata. 13-drawing owns actual managed drawing records and lifecycle; 17-presentation owns rendering.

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

# Arrow and Marker Drawing Tool Family Contract


## 1. Responsibility

Defines family membership and declarative capability metadata for native arrow and marker drawing tools. It does not own the canonical tool catalog, graphical-object base taxonomy, chart rendering, managed drawing lifecycle, or market interpretation.

## 2. Membership and identity

A member must resolve to one canonical drawing-tool identity and have authoritative evidence that its primary function is to place an arrow, marker, or symbol-like chart annotation. The family owns classification rationale and family-specific metadata; the native drawing catalog owns identity and primary family assignment.

## 3. Required member metadata

Record the canonical tool identity, graphical-object type reference, anchor/coordinate model, marker or glyph capability references, configurable visual properties, supported operations, source/build-independent provenance, and metadata version. Exact property support must be evidenced per tool; do not assume all markers share identical properties.

## 4. Invariants and failure behavior

No marker type, glyph, anchor count, or style property may be inferred from a display name. Unknown platform type/property remains unknown and cannot be advertised as supported. Duplicate family ownership or unresolved taxonomy references block publication.

## 5. Dependency direction

`native drawing catalog + graphical-object taxonomy + approved capability vocabulary → arrow/marker family metadata → availability / suitability / 13-drawing consumers`

This family does not consume target-build availability, drawing lifecycle state, or presentation rendering internals.

## 6. Verification

Verify canonical identity, taxonomy references, per-tool property evidence, anchor-model integrity, family uniqueness, and no market/execution semantics.
