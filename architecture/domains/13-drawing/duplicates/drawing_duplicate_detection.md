<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0304
FILE_NAME: drawing_duplicate_detection.md
FILE_PATH: architecture/domains/13-drawing/duplicates/drawing_duplicate_detection.md
FILE_VERSION: 0.2.1
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: duplicates
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines criteria for detecting duplicate or materially overlapping managed drawing objects.
SCOPE: Detection and evidence classification of duplicate or materially overlapping managed drawings within an explicitly bounded chart scope.
OUT_OF_SCOPE: Ownership classification; desired/observed reconciliation; duplicate resolution priority; cleanup eligibility; removal authorization or execution.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved chart identity/coordinate, drawing identity, ownership, reconciliation, and evidence contracts only.
FORBIDDEN_DEPENDENCIES: Market-structure detection, order execution, platform input injection internals, and persistence backend implementation.
DEPENDENCY_DIRECTION: Drawing models consume chart coordinates and market-structure references and publish managed drawing metadata through public contracts.
UPSTREAM_DEPENDENCIES: Approved chart coordinate, drawing identity, ownership, and evidence contracts.
DOWNSTREAM_CONSUMERS: Drawing lifecycle, reconciliation, visibility, and presentation consumers.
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
DATA_OWNERSHIP: 13-drawing duplicates owns duplicate/overlap predicates and findings only. Ownership, reconciliation, cleanup eligibility, and removal authorization remain separately owned.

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

## Normative duplicate-detection rules

1. This document exclusively owns duplicate and material-overlap detection predicates and their evidence classification for managed drawings.
2. Detection MUST be scoped to exact chart identity, timeframe/context, and an explicitly declared candidate set. Objects from incompatible scopes MUST NOT be compared as duplicates.
3. Exact managed-identifier equality is an identity collision/duplicate-record condition, not a geometric similarity inference. Geometric overlap and semantic equivalence MUST be reported as separate evidence dimensions.
4. Geometric comparison MUST consume canonical anchor and chart-geometry representations and MUST declare metric, normalization, tolerance source, and uncertainty. This document MUST NOT implement pixel-to-time/price transformation.
5. Semantic equivalence MUST consume source-domain meaning/type references; similar appearance or color alone MUST NOT establish semantic equivalence.
6. Results MUST distinguish exact identity collision, geometrically overlapping, semantically equivalent, non-duplicate, and indeterminate. A high-overlap score MUST NOT silently become a deletion decision.
7. Duplicate resolution priority, retention, cleanup eligibility, and removal authorization belong to their respective lifecycle policies. Detection MUST be read-only.
8. Unknown-ownership objects MUST NOT be adopted into managed duplicate analysis as application-managed objects; ownership classification is consumed from the ownership evidence model.

## Acceptance criteria

- Identity collision and geometric overlap are reported separately.
- Comparison is limited to compatible chart scopes and declared candidate sets.
- Tolerances are sourced from canonical geometry/precision contracts.
- Visual similarity alone cannot prove semantic equivalence or ownership.
- Indeterminate evidence is preserved.
- Detection never deletes, merges, adopts, or mutates objects.
