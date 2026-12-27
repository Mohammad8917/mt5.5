<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0328
FILE_NAME: drawing_expiry_and_staleness_policy.md
FILE_PATH: architecture/domains/13-drawing/validity/drawing_expiry_and_staleness_policy.md
FILE_VERSION: 0.2.1
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: validity
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines when a managed drawing becomes expired or stale based on time, market context, or invalidated reference evidence.
SCOPE: Time- and age-based expiry/staleness trigger criteria for managed drawings and their supporting evidence.
OUT_OF_SCOPE: Structural break/reference invalidation; validity-state vocabulary/transitions; revalidation procedure; cleanup eligibility; removal authorization.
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
DATA_OWNERSHIP: Expiry policy owns age/time-based stale and expiry trigger criteria only. Structural invalidation, state transitions, revalidation, and cleanup are separately owned.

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

## Normative expiry and staleness rules

1. This document exclusively owns time/age-based expiry and staleness trigger criteria. It MUST NOT classify structural breaks or chart-reference invalidation.
2. Every age threshold MUST identify its time basis, start event, applicable drawing/evidence class, configuration source, and policy version.
3. Wall-clock age, market elapsed time, bar count, and session count MUST remain distinct measures; a threshold MUST declare which measure it uses.
4. Missing or unreliable timestamps MUST produce unknown/indeterminate age, not an assumed fresh or expired state.
5. The policy MUST emit typed stale/expired trigger events with evidence and threshold references. The validity state model owns applying state transitions.
6. Expiry MUST NOT imply cleanup eligibility or removal permission. Cleanup and safe-removal policies remain independent gates.
7. Revalidation eligibility and evidence criteria belong to the revalidation policy; expiry policy MUST NOT directly restore validity.

## Acceptance criteria

- Every threshold is versioned and uses an explicit time/count basis.
- Unknown timestamps do not become fresh or expired by default.
- Age-based expiry is distinct from structural invalidation.
- Events carry source evidence and threshold versions.
- Expiry alone cannot authorize cleanup or removal.
