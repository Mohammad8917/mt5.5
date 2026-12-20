<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0337
FILE_NAME: state_changing_action_guard.md
FILE_PATH: architecture/domains/14-safety/execution/state_changing_action_guard.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 14-safety
SUBDOMAIN: execution
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines safety controls that guard any action capable of changing persistent or externally visible application/terminal state.
SCOPE: State-changing action classification, guard prerequisites, policy checks, confirmation binding, and denial conditions.
OUT_OF_SCOPE: Input action allowlists, UI workflow sequencing, and state-changing action implementation.
OWNER: 14-safety
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Canonical action classification, prohibited-action policy, authorization scope, and human-confirmation invariant only.
FORBIDDEN_DEPENDENCIES: Input allowlist implementation, UI workflow sequencing, direct terminal input, and action execution implementation.
DEPENDENCY_DIRECTION: 14-safety owns the normative guard requirements. 05-interaction and 07-terminal enforce them at their respective boundaries; neither may redefine or bypass the guard.
UPSTREAM_DEPENDENCIES: Canonical action contracts and 14-safety prohibited-action, authorization, and confirmation policies.
DOWNSTREAM_CONSUMERS: 05-interaction input workflows, 07-terminal action adapters, 16-application orchestration, and 18-validation.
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
DATA_OWNERSHIP: 14-safety owns guard predicates and denial policy. Interaction/terminal domains own enforcement mechanics; protected target state remains source-domain owned.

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

# State-Changing Action Guard Contract


## 1. Responsibility

This guard defines the mandatory safety predicates for any action that can change persistent or externally visible application/terminal state. It produces a guard decision; it does not execute the action.

## 2. Required inputs

The guard requires:
- canonical action identity/type and immutable intent reference;
- target/resource identity and current generation/revision;
- prohibited-action classification result;
- authorization decision/grant reference;
- human-confirmation reference when required;
- current readiness/freshness evidence;
- state precondition and idempotency evidence;
- guard-policy version.

All references must bind to the same action, actor, target, and generation.

## 3. Guard predicates

The guard evaluates:
1. action type is known and not prohibited;
2. target identity is unambiguous and current;
3. action intent and parameters are immutable and fully specified;
4. authorization is GRANTED, current, unrevoked, and exactly scoped;
5. required human confirmation is AFFIRMATIVE and exact-action bound;
6. readiness/freshness evidence is valid for the target;
7. state preconditions and revision are current;
8. duplicate/idempotency constraints are satisfied;
9. no required predicate is missing or unknown.

## 4. Guard outcomes

Return exactly one:
- `GUARD_PASS`: every required predicate is positively satisfied.
- `GUARD_DENY`: a predicate is false, action is prohibited, or required confirmation/authorization is denied.
- `GUARD_INDETERMINATE`: a required predicate cannot be established.

Only GUARD_PASS may be consumed by the fail-closed execution gate. GUARD_INDETERMINATE is never a soft pass.

## 5. Failure behavior

Unknown action, missing target, stale revision, missing/revoked authorization, missing/invalid confirmation, unavailable readiness evidence, or guard evaluation failure prevents GUARD_PASS. The guard must return an explicit denial/indeterminate reason and must not invoke input or terminal operations.

## 6. Dependency direction

`canonical action + prohibited-action policy + authorization scope + human confirmation + readiness evidence → state-changing action guard → fail-closed execution gate → 05-interaction / 07-terminal enforcement`

The guard does not depend on execution results or UI presentation implementation.

## 7. Required verification

Test every predicate independently, unknown-state denial, stale authorization, mismatched action/target, prohibited operation, missing confirmation, duplicate command, guard exception, and proof that GUARD_PASS alone does not dispatch an action.
