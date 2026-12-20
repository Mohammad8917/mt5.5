<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0304
FILE_NAME: drawing_duplicate_detection.md
FILE_PATH: architecture/domains/13-drawing/duplicates/drawing_duplicate_detection.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: duplicates
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines criteria for detecting duplicate or materially overlapping managed drawing objects.
SCOPE: Duplicate identity signals, geometric overlap thresholds, semantic equivalence, and duplicate verdict evidence.
OUT_OF_SCOPE: Drawing ownership classification, drawing cleanup authorization, and drawing state reconciliation.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 06-observation visual evidence, 08-chart chart snapshot/geometry, and 13-drawing managed identity/ownership/anchor/style contracts only.
FORBIDDEN_DEPENDENCIES: Market-structure detection, order execution, platform input injection internals, and persistence backend implementation.
DEPENDENCY_DIRECTION: Detects possible duplicate/overlapping drawing records and emits evidence-only findings consumed by reconciliation and cleanup review.
UPSTREAM_DEPENDENCIES: 06-observation visual evidence; 08-chart chart snapshot/geometry; 13-drawing managed identity, ownership, anchors, and style.
DOWNSTREAM_CONSUMERS: 13-drawing reconciliation/cleanup review; 05-interaction only after a separately approved proposal; 15-persistence; 18-validation.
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
DATA_OWNERSHIP: 13-drawing owns duplicate-detection findings, comparison outcomes, and the evidence/reason records defined by this contract; managed identity, anchors, styles, ownership evidence, and chart geometry remain owned by their respective source contracts.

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

# Drawing Duplicate Detection Contract

## 1. Responsibility

This contract identifies possible duplicate or materially overlapping drawing objects from current chart evidence. It does not determine ownership, merge records, or authorize cleanup.

## 2. Required inputs

Inputs are a complete/fresh chart snapshot, observed drawing candidates, managed drawing identities/anchors/styles, ownership evidence, and a versioned duplicate-detection profile.

## 3. Duplicate classes

The evaluator may report:
- EXACT_ID_DUPLICATE: the same managed identity appears more than once.
- GEOMETRIC_DUPLICATE_CANDIDATE: distinct identities have equivalent type/anchors within an explicit tolerance.
- SEMANTIC_OVERLAP_CANDIDATE: drawings materially overlap under a declared drawing-type-specific comparison.
- NOT_DUPLICATE: evidence proves no configured duplicate condition.
- UNKNOWN: observation coverage, ownership, geometry, or comparison policy is insufficient.

All geometric tolerances, semantic equivalence rules, and comparison parameters must be explicit and versioned. No universal pixel/price/time threshold is invented here.

## 4. Safety boundary

A duplicate finding is evidence only. It MUST NOT merge identities, update, hide, or remove any object. UNKNOWN/CONFLICTED ownership remains protected. Any cleanup requires a separate removal proposal, ownership proof, 14-safety gate, and 05-interaction authorization.

## 5. Output

The result retains both candidate IDs, chart snapshot/generation, comparison dimensions, threshold/profile version, evidence references, outcome, and reason codes.

## 6. Failure behavior

Stale/cropped viewport, ambiguous object identity, unknown ownership, missing comparison profile, or incompatible drawing types yields UNKNOWN. Visual similarity alone is not ownership proof.

## 7. Dependency direction

06/08 visual/chart evidence + 13 managed identity/ownership/anchors/styles → duplicate finding → reconciliation/cleanup review

## 8. Required verification

Test exact ID duplicates, near-overlap candidates, unrelated drawings, cropped viewport, unknown ownership, and no mutation from duplicate findings.

