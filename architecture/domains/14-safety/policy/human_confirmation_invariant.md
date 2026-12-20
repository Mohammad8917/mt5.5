<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0346
FILE_NAME: human_confirmation_invariant.md
FILE_PATH: architecture/domains/14-safety/policy/human_confirmation_invariant.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 14-safety
SUBDOMAIN: policy
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the invariant requiring explicit human confirmation for each action class designated as confirmation-gated.
SCOPE: Confirmation-required action classification, exact-action binding, affirmative human decision, and prohibition on inferred/implicit approval.
OUT_OF_SCOPE: Interaction confirmation presentation flow, authorization expiry, and input dispatch implementation.
OWNER: 14-safety
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Foundational safety invariants and 14-safety action classification/prohibited-action policy only.
FORBIDDEN_DEPENDENCIES: Confirmation UI implementation, input dispatch, market-analysis decisions, and authorization audit storage implementation.
DEPENDENCY_DIRECTION: This file owns the normative confirmation invariant. 05-interaction owns the user-facing confirmation workflow; application orchestration consumes both without redefining the invariant.
UPSTREAM_DEPENDENCIES: Foundational safety invariants; 14-safety action classification/prohibited-action policy.
DOWNSTREAM_CONSUMERS: 05-interaction confirmation workflows, 16-application orchestration, 07-terminal action adapters, and 18-validation.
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
DATA_OWNERSHIP: 14-safety owns the confirmation invariant. Interaction owns presentation and collection of the human decision; audit storage owns persisted records.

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

# Human Confirmation Invariant


## 1. Responsibility

This invariant defines the conditions under which an action class requires explicit affirmative human confirmation. It owns the normative confirmation requirement and exact-action binding, not UI presentation or input dispatch.

## 2. Confirmation record semantics

A confirmation record MUST identify:
- confirmation identity;
- exact action-intent reference and action type;
- exact target/resource and target generation;
- actor identity;
- human-readable action summary and material parameters shown to the person;
- prompt/presentation version;
- presentation timestamp;
- explicit decision (`AFFIRMATIVE`, `DECLINED`, `CANCELLED`, or `NOT_PROVIDED`);
- decision timestamp;
- validity/expiry reference where applicable.

The interaction domain owns presentation and collection; 14-safety owns the validity rules.

## 3. Normative invariant

- Confirmation is affirmative only when the person explicitly approves the exact action after seeing its target and material parameters.
- Silence, timeout, dismissal, navigation away, preselected controls, prior approval, inferred intent, or a generic “continue” signal is not confirmation.
- Confirmation is bound to one exact action intent, actor, target, and generation.
- Any change to action, target, material parameter, or scope invalidates the confirmation and requires a new presentation/decision.
- Confirmation does not replace authorization and cannot override a prohibited-action rule.
- Every action class designated confirmation-gated requires a new confirmation for each action; confirmation is not reusable across operations.
- If the system cannot prove which action was presented and approved, confirmation is invalid.

## 4. Inputs and outputs

Inputs are the immutable action intent, target, actor, confirmation-required classification, and user decision from the interaction workflow.

Output is a validated confirmation reference with explicit decision and exact-action binding. Only AFFIRMATIVE may satisfy the confirmation predicate.

## 5. Failure behavior

Missing, declined, cancelled, timed-out, stale, mismatched, or unverifiable confirmation is non-affirmative and blocks the protected action. UI/presentation failure must not default to approval.

## 6. Dependency direction

`action classification + exact action intent → interaction presentation/decision → confirmation reference → authorization/guard consumers`

This invariant does not depend on UI framework or terminal input implementation.

## 7. Required verification

Test affirmative exact-action confirmation, decline, cancel, timeout, no response, preselected UI state, changed target/parameters, reused confirmation, and confirmation without authorization.
