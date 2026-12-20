<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0330
FILE_NAME: drawing_revalidation_policy.md
FILE_PATH: architecture/domains/13-drawing/validity/drawing_revalidation_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: validity
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines when and how a previously invalidated, stale, or uncertain managed drawing may be revalidated for continued use.
SCOPE: Revalidation prerequisites, required fresh evidence, recovery from indeterminate state, and revalidation verdict.
OUT_OF_SCOPE: Initial invalidation triggers, drawing expiry classification, and chart object mutation.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 13-drawing managed identity/ownership evidence/validity state model, 06-observation visual evidence, 08-chart chart state, 09-market-data freshness, and 10-market-structure source-reference status only.
FORBIDDEN_DEPENDENCIES: Market-analysis detection implementation, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Determines whether a stale/unknown drawing revision can be revalidated using fresh source evidence; it does not perform chart mutation.
UPSTREAM_DEPENDENCIES: 13-drawing managed identity, ownership evidence, and validity state model; 06-observation visual evidence; 08-chart chart state; 09-market-data freshness; 10-market-structure source-reference status.
DOWNSTREAM_CONSUMERS: 13-drawing lifecycle/reconciliation; 05-interaction only when a separate update proposal is required; 15-persistence; 18-validation.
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
DATA_OWNERSHIP: 13-drawing owns revalidation eligibility/verdict semantics and the new immutable validity-record reference produced by this policy; prior validity records, ownership evidence, chart state, and source evidence remain owned by their respective source contracts.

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

# Drawing Revalidation Policy

## 1. Responsibility

This policy decides whether a STALE or UNKNOWN drawing revision can be revalidated for current use using new admissible evidence. It does not repair or mutate the chart object.

## 2. Eligible states

Only STALE or UNKNOWN revisions may enter revalidation. INVALIDATED and EXPIRED are terminal for that revision; a renewed drawing requires a new proposal/revision with new source justification. SUPERSEDED revisions are not reactivated.

## 3. Required inputs

Inputs are exact managed drawing ID/revision, prior validity record, fresh 06-observation evidence, current 08-chart chart identity/generation, 09-market-data freshness/completeness where applicable, 10-market-structure source-reference status, ownership evidence, and approved revalidation policy version.

## 4. Revalidation predicates

Revalidation may pass only when:
- ownership remains SYSTEM_MANAGED_VERIFIED for the exact object;
- chart/terminal generation and semantic anchors are compatible;
- source references remain valid under their owning domain;
- new evidence is fresh, complete enough for the declared drawing use, and provenance-linked;
- the drawing's anchors/style/type still match the approved proposal/revision;
- no invalidation or expiry trigger has occurred.

A screenshot alone cannot revalidate a structurally invalidated source reference.

## 5. Outcomes

Return REVALIDATED, NOT_REVALIDATED, or UNKNOWN. REVALIDATED creates a new immutable validity record/revision reference; it does not rewrite the prior STALE/UNKNOWN record.

## 6. Failure behavior

Unknown ownership, stale evidence, chart-generation mismatch, invalid source structure, missing policy, or unresolved anchors prevents REVALIDATED. The policy MUST NOT silently restore a drawing to VALID.

## 7. Dependency direction

prior validity + fresh visual/chart/source evidence + ownership → revalidation verdict → 13 lifecycle/reconciliation consumers

This policy does not depend on interaction postcondition or chart mutation.

## 8. Required verification

Test stale-to-revalidated, unknown-to-revalidated with positive evidence, invalidated/expired terminal states, ownership loss, source invalidation, chart-generation change, and immutable history.

