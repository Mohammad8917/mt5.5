<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0284
FILE_NAME: shapes_tool_family.md
FILE_PATH: architecture/domains/12-analysis-tools/catalog/shapes_tool_family.md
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
PRIMARY_RESPONSIBILITY: Defines the catalog taxonomy and capability metadata for native geometric shape drawing tools.
SCOPE: Shape tool identities, supported geometry types, fill/border/anchor properties, and family membership references.
OUT_OF_SCOPE: Shared graphical-object base taxonomy, drawing semantic style policy, shape placement/reconciliation, and rendering implementation.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Native drawing catalog identity/schema, graphical-object taxonomy, catalog version policy, and approved drawing capability vocabulary only.
FORBIDDEN_DEPENDENCIES: Market interpretation, external market feeds, order execution, chart-object mutation, and presentation rendering internals.
DEPENDENCY_DIRECTION: Family metadata specializes shared graphical-object categories; 13-drawing owns managed shape instances and their lifecycle.
UPSTREAM_DEPENDENCIES: Native drawing catalog identity/schema; graphical-object taxonomy; catalog version compatibility; approved drawing capability vocabulary.
DOWNSTREAM_CONSUMERS: Tool descriptors, tool availability, suitability/selection, 13-drawing proposal/lifecycle, and presentation rendering through approved contracts.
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
DATA_OWNERSHIP: 12-analysis-tools owns shape-tool taxonomy and native capability metadata. 13-drawing owns managed shape records/lifecycle; 17-presentation owns visual rendering.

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

# Native Geometric Shape Drawing Tool Family Contract


## 1. Responsibility

Defines membership and declarative capability metadata for native geometric shape drawing tools. It does not own shared graphical-object taxonomy, semantic drawing styles, shape placement, reconciliation, or rendering.

## 2. Membership and identity

A member must resolve to one canonical native drawing-tool identity and have evidence that its primary function creates or manipulates a geometric shape. Shape classification is based on native geometry semantics, not on how an object is styled in presentation.

## 3. Required member metadata

Record canonical identity, exact graphical-object type reference, geometry/anchor model, fill and border capability references, supported dimensions/coordinates, configurable properties, supported operations, provenance, and metadata version. A property is declared only when its support is evidenced for that specific tool/type.

## 4. Invariants and failure behavior

This family does not define the meaning or market significance of a shape. It does not claim that every shape supports fill, border, or identical anchors. Unknown properties remain unknown; unresolved object-type references block publication.

## 5. Dependency direction

`native drawing catalog + graphical-object taxonomy + capability vocabulary → shape family metadata → availability / suitability / 13-drawing / presentation consumers`

The family does not depend on managed shape instances or rendering internals.

## 6. Verification

Verify object-type mapping, geometry/anchor semantics, fill/border support, provenance, no rendering ownership, and unique family assignment.
