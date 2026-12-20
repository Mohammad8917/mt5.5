<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0120
FILE_NAME: interaction_failure_recovery.md
FILE_PATH: architecture/domains/05-interaction/recovery/interaction_failure_recovery.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 05-interaction
SUBDOMAIN: recovery
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the common interaction-layer recovery sequence when a user-interface input operation fails or leaves its outcome uncertain.
SCOPE: Failure classification handoff, immediate stop/cancel, fresh-state observation, bounded retry eligibility, and escalation to application/operator.
OUT_OF_SCOPE: Domain-specific recovery algorithms, platform resource/process recovery, chart adjustment recovery policy, and safety policy ownership.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 14-safety fail-closed authorization, 07-terminal target binding/readiness, 06-observation fresh capture, 08-chart state verification, and 05 interaction timing/cancellation/postcondition contracts only.
FORBIDDEN_DEPENDENCIES: Blind repeated input, retrying after target-generation change, assuming success without evidence, direct process restart, and bypassing safety denial.
DEPENDENCY_DIRECTION: Interaction recovery stops uncertain sequences and coordinates re-observation; application orchestrates broader recovery and source domains decide their own state validity.
UPSTREAM_DEPENDENCIES: 14-safety fail-closed gate; 07-terminal target binding/readiness; 06-observation capture freshness/integrity; 08-chart state verification; 05 timing/cancellation/postcondition contracts.
DOWNSTREAM_CONSUMERS: All interaction workflows and 16-application operational/recovery orchestration.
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
DATA_OWNERSHIP: 05-interaction owns common recovery sequencing for failed input. 08-chart owns chart-specific adjustment recovery; 07-terminal owns terminal recovery eligibility; 14-safety owns denial policy.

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

# Interaction Failure Recovery Contract

## 1. Responsibility

This contract defines the common interaction-layer response to failed, partial, or uncertain UI input. It stops unsafe continuation and coordinates re-observation; domain-specific recovery decisions remain with their owning domains.

## 2. Recovery triggers

Enter recovery on any of:
- native dispatch FAILED, PARTIAL, or UNKNOWN;
- target/window/chart generation mismatch;
- focus loss, desktop-session lock/disconnect, or target disappearance;
- authorization expiry/revocation;
- monotonic deadline expiry or cancellation;
- postcondition NOT_VERIFIED/UNKNOWN;
- capture/evidence integrity or freshness failure.

## 3. Immediate response

1. Stop all remaining input events.
2. Cancel the active sequence and invalidate any continuation token.
3. Do not replay or repeat the action.
4. Retain action/proposal ID, exact target/generation, authorization reference, event index, dispatch result, and failure reason.
5. Request fresh 06-observation evidence and revalidate the 07-terminal target.
6. Invoke the owning domain's state verification (08-chart, 13-drawing, or other relevant owner).
7. Return a recovery outcome to 16-application/operator orchestration.

## 4. Recovery outcomes

Return one:
- REOBSERVATION_REQUIRED;
- STATE_RECONCILED_NO_CHANGE;
- STATE_RECONCILED_APPLIED;
- MANUAL_REVIEW_REQUIRED;
- TARGET_UNAVAILABLE;
- UNKNOWN.

This common contract does not decide whether a domain-specific action should be retried. A new action may be considered only after the owning domain proves the prior effect and a new proposal/authorization is obtained.

## 5. Retry restrictions

No automatic retry after PARTIAL/UNKNOWN. A retry is eligible for consideration only if fresh evidence proves the prior action did not take effect, the exact target/generation remains valid, the original action intent is still applicable, and a new authorization is obtained. A changed target or payload requires a new action intent.

## 6. Failure behavior

If capture, target verification, or source-domain reconciliation fails, return UNKNOWN/MANUAL_REVIEW_REQUIRED. No fallback target, process restart, or safety bypass is permitted.

## 7. Dependency direction

failed dispatch + 06 fresh evidence + 07 target verification + owning-domain state check → common recovery outcome → 16 application/operator orchestration

## 8. Required verification

Test every failure trigger, immediate cancellation, partial dispatch, no replay, fresh evidence, target-generation change, and manual escalation on UNKNOWN.

