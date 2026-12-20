<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0331
FILE_NAME: drawing_validity_state_model.md
FILE_PATH: architecture/domains/13-drawing/validity/drawing_validity_state_model.md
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
PRIMARY_RESPONSIBILITY: Defines the canonical validity state vocabulary and transitions for a managed drawing.
SCOPE: Validity states, transition rules, state invariants, and relation to expiry/invalidation/revalidation.
OUT_OF_SCOPE: Validity trigger detection, monitoring schedule, and cleanup execution.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 13-drawing managed drawing identity and 03-contracts stable identifier/state-reference semantics only.
FORBIDDEN_DEPENDENCIES: Market-analysis detection implementation, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Defines the canonical validity state vocabulary and legal state transitions; trigger/expiry/revalidation policies produce transitions using this model.
UPSTREAM_DEPENDENCIES: 13-drawing managed drawing identity; 03-contracts stable identifier/state-reference semantics.
DOWNSTREAM_CONSUMERS: 13-drawing invalidation/expiry/staleness/revalidation/cleanup/reconciliation policies; 05-interaction; 15-persistence; 18-validation.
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
DATA_OWNERSHIP: 13-drawing owns the canonical validity-state vocabulary, legal transition rules, and immutable validity-record semantics defined by this model; chart state and source evidence remain owned by their respective source domains.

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

# Drawing Validity State Model

## 1. Responsibility

This model defines the canonical validity states and transition semantics for one managed drawing revision. It does not detect triggers, calculate expiry thresholds, or perform revalidation.

## 2. State vocabulary

A drawing revision has exactly one current validity state:
- VALID: all required source/chart references remain admissible.
- STALE: evidence age or context freshness exceeds the declared profile; revalidation is required before use.
- INVALIDATED: an owning source/structure rule has positively invalidated a required reference.
- EXPIRED: an explicit expiry policy has elapsed or its declared condition has occurred.
- UNKNOWN: required state/evidence cannot be established.
- SUPERSEDED: a newer accepted revision or replacement has taken over current use.

## 3. Transition rules

- A new accepted drawing revision begins VALID only after creation postcondition verification.
- VALID may transition to STALE, INVALIDATED, EXPIRED, UNKNOWN, or SUPERSEDED through a versioned trigger/policy result.
- STALE or UNKNOWN may return to VALID only through the separate revalidation policy with fresh admissible evidence and a new immutable validity record.
- INVALIDATED and EXPIRED are terminal for that revision. Any renewed drawing must be a new revision/proposal with new source evidence; the old record is not rewritten.
- SUPERSEDED is terminal for current use but remains historically queryable.
- No state may be changed by timeout, absence of an error, or inferred market behavior without a policy verdict.

## 4. Output and lineage

A validity record binds managed drawing ID, revision ID, prior validity record, new state, trigger/policy reference, source evidence, chart generation, effective observation boundary, and reason codes.

## 5. Failure behavior

Missing trigger evidence, policy version, revision identity, or source lineage yields UNKNOWN. UNKNOWN is non-permissive for mutation and display-as-current decisions.

## 6. Dependency direction

managed drawing identity + state-reference semantics → validity state model → invalidation/expiry/revalidation policies and lifecycle consumers

The state model does not depend on the policies that produce its transitions.

## 7. Required verification

Test every legal transition, illegal transition rejection, terminal invalidated/expired states, stale/unknown revalidation, supersession, and immutable history.

