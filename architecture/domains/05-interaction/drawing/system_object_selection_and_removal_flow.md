<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0111
FILE_NAME: system_object_selection_and_removal_flow.md
FILE_PATH: architecture/domains/05-interaction/drawing/system_object_selection_and_removal_flow.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 05-interaction
SUBDOMAIN: drawing
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the user-input sequence for selecting a positively identified project-managed drawing object and requesting its removal.
SCOPE: Managed-object identity binding, selection input, pre-removal ownership/authorization handoff, removal input, and post-action verification handoff.
OUT_OF_SCOPE: Ownership determination, safe-removal policy, object identity schema, unknown-object handling, and actual reconciliation decision.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 13-drawing managed identity/ownership/removal proposal/safe-removal gate/postcondition contracts, 08-chart chart identity/coordinates, 05 target/focus/allowlist/authorization/expiry/timing/postcondition contracts, and 14-safety protection/authorization only.
FORBIDDEN_DEPENDENCIES: Selecting/deleting user-owned or unknown objects, inferring ownership from appearance alone, direct object APIs, and bypassing confirmation.
DEPENDENCY_DIRECTION: Interaction targets only a positively identified managed object and delegates deletion eligibility to 13-drawing/14-safety before permitted UI input.
UPSTREAM_DEPENDENCIES: 13-drawing identity/ownership evidence/removal proposal/safe-removal gate/postcondition; 14-safety user/unknown-object protection and authorization; 08-chart chart state/coordinates; 05 target/focus/allowlist/authorization/expiry/timing.
DOWNSTREAM_CONSUMERS: 13-drawing removal proposal/reconciliation and 16-application drawing workflow.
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
DATA_OWNERSHIP: 05-interaction owns selection/removal input sequence. 13-drawing owns managed-object identity and removal eligibility; 14-safety owns non-mutation protection.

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

# System-Managed Drawing Selection and Removal Flow

## 1. Responsibility

This flow selects and removes one exact positively identified system-managed drawing through the MT5 UI after the independent 13-drawing removal gate and 14-safety authorization pass. It does not determine ownership or cleanup eligibility.

## 2. Mandatory preconditions

- A current immutable removal proposal identifies the exact managed drawing ID/revision and chart generation.
- Ownership evidence is SYSTEM_MANAGED_VERIFIED and uniquely correlated to the visible object.
- The 13-drawing safe-system-removal gate returns PASS.
- 14-safety authorization and any required human confirmation are valid for this exact removal.
- Target window/chart is verified, selected, focused, and current.
- The object-selection mapping is registered and the target coordinates are derived from fresh chart geometry.

USER_OWNED_VERIFIED, UNKNOWN, CONFLICTED, stale, duplicate, or ambiguous objects MUST NOT be selected for removal.

## 3. Ordered removal sequence

1. Revalidate target window, chart generation, proposal revision, ownership, gate PASS, and authorization.
2. Select the exact object using its positively verified visual correlation; do not select by approximate proximity or title alone.
3. Revalidate selection identity and current ownership before invoking the registered remove action.
4. Dispatch only the authorized removal action through the 04-platform input adapter.
5. Capture fresh evidence with complete coverage of the relevant chart scope.
6. Ask 13-drawing postcondition/reconciliation to verify that the exact object is absent and no unrelated/user/unknown object was affected.

## 4. Completion semantics

Only a VERIFIED removal postcondition yields VERIFIED_REMOVED. Dispatch acceptance alone yields DISPATCHED_AWAITING_VERIFICATION. Cropped/incomplete evidence, ambiguous selection, or uncertain absence yields UNKNOWN.

## 5. Failure behavior

Any failed precondition, focus loss, expired grant, ownership mismatch, partial/unknown dispatch, or incomplete capture stops the flow. No repeated delete action is permitted without fresh reconciliation and a new authorization.

## 6. Dependency direction

13 removal proposal + ownership proof + safe-removal PASS + 14 grant + 05 target/focus → UI selection/removal → 06 evidence → 13 removal postcondition

This flow never mutates user-owned or unknown objects.

## 7. Required verification

Test user-owned/unknown/duplicate rejection, exact object selection, stale proposal, expired grant, cropped viewport, partial dispatch, and verified absence without collateral removal.

