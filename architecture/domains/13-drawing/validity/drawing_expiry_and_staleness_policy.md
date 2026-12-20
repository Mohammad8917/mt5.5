<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0328
FILE_NAME: drawing_expiry_and_staleness_policy.md
FILE_PATH: architecture/domains/13-drawing/validity/drawing_expiry_and_staleness_policy.md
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
PRIMARY_RESPONSIBILITY: Defines when a managed drawing becomes expired or stale based on time, market context, or invalidated reference evidence.
SCOPE: Expiry triggers, staleness thresholds, stale-state classification, and review/cleanup eligibility.
OUT_OF_SCOPE: Structural invalidation triggers, revalidation procedure, and safe removal authorization.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 13-drawing managed identity/validity state model, 04-platform monotonic clock, 09-market-data freshness, and 10-market-structure timeframe/source context only.
FORBIDDEN_DEPENDENCIES: Market-analysis detection implementation, order execution, direct chart mutation, and persistence backend internals.
DEPENDENCY_DIRECTION: Evaluates explicit age/context expiry and staleness conditions and emits a validity trigger; it does not define state vocabulary or perform cleanup.
UPSTREAM_DEPENDENCIES: 13-drawing managed identity/validity state model; 04-platform monotonic clock; 09-market-data freshness; 10-market-structure timeframe/source context.
DOWNSTREAM_CONSUMERS: 13-drawing lifecycle/cleanup/revalidation workflows; 15-persistence; 18-validation.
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
DATA_OWNERSHIP: 13-drawing owns only age/context-based expiry and staleness policy predicates, their profile/version references, and the resulting STALE/EXPIRED/UNKNOWN classification evidence. The canonical validity-state vocabulary and transition rules are owned by drawing_validity_state_model.md; structural invalidation triggers by drawing_invalidation_trigger_policy.md; revalidation and cleanup decisions by their respective policies; clock, market-data, market-structure, and chart evidence remain owned by their source domains.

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

# Drawing Expiry and Staleness Policy

## 1. Responsibility

This policy determines whether a managed drawing is stale or expired because of elapsed age or a declared context/freshness condition. Structural invalidation triggers are owned by the separate invalidation-trigger policy.

## 2. Required inputs

Inputs are managed drawing ID/revision, creation/last-validation evidence timestamps, 04-platform monotonic elapsed-age evidence within the same runtime, 09-market-data freshness verdicts where the drawing depends on market observations, timeframe/source context, and an approved expiry profile.

## 3. Staleness versus expiry

- STALE means the drawing's evidence is too old or its source freshness/context cannot currently satisfy the declared use profile. Revalidation may restore current use if the source remains valid.
- EXPIRED means an explicit expiry condition or maximum validity period defined by the drawing type/policy has been reached. Expiry is terminal for that revision.
- UNKNOWN means age, clock relation, source freshness, or policy cannot be established.

A stale capture or clock-domain mismatch MUST NOT be converted into EXPIRED. A structural break/invalidation is not an age-based expiry.

## 4. Threshold ownership

Maximum age, timeframe-relative age, and expiry conditions MUST be explicit versioned policy parameters per drawing type/use. This file defines no universal time limit. Missing or unapproved thresholds yield UNKNOWN; no default duration is invented.

## 5. Clock rules

Elapsed age uses the 04-platform monotonic clock within the same runtime/clock domain. Persisted monotonic readings MUST NOT be compared across restart or machines. Cross-runtime age evaluation requires trusted wall-clock timestamps with explicit source/trust status; if trust is unknown, the result is UNKNOWN.

## 6. Outputs and failure behavior

Output is STALE, EXPIRED, or UNKNOWN with drawing/revision ID, policy version, measured age where valid, source freshness references, and reason codes. STALE alone does not authorize removal. EXPIRED becomes cleanup-eligible only through the separate cleanup policy and ownership/removal gates.

## 7. Dependency direction

drawing identity + approved age profile + 04 monotonic age + 09 freshness → expiry/staleness trigger → 13 lifecycle/cleanup consumers

This policy does not depend on cleanup execution or interaction workflows.

## 8. Required verification

Test fresh/stale/expired/unknown, missing profile, monotonic clock-domain mismatch, process restart, market-data freshness UNKNOWN, and no cleanup from STALE alone.

