<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0106
FILE_NAME: action_authorization_flow.md
FILE_PATH: architecture/domains/05-interaction/authorization/action_authorization_flow.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 05-interaction
SUBDOMAIN: authorization
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the interaction-layer sequence for submitting a requested action to the authoritative safety authorization boundary and handling its verdict.
SCOPE: Action identity binding, authorization request formation, safety verdict receipt, deny/unknown handling, and handoff to permitted input workflow.
OUT_OF_SCOPE: Normative authorization criteria, human confirmation presentation, audit storage, and low-level input dispatch.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 14-safety authorization/prohibited-action contracts, 03-contracts action identity/authorized-action exchange, 05-interaction action allowlists, 05-interaction human-confirmation and authorization-expiry flows, and 07-terminal verified target binding only.
FORBIDDEN_DEPENDENCIES: Implementing or overriding safety policy, treating missing verdict as allow, direct input injection, market analysis, and order execution.
DEPENDENCY_DIRECTION: Interaction validates allowlist/target, obtains required human confirmation, submits the exact action/target to 14-safety, validates grant expiry, and hands the immutable exchange to the workflow; safety policy remains independent.
UPSTREAM_DEPENDENCIES: 14-safety authorization scope/prohibited-action/fail-closed contracts; 03-contracts action identity/authorized-action exchange; terminal target binding; keyboard/mouse allowlists; human-confirmation flow; authorization-expiry rules.
DOWNSTREAM_CONSUMERS: Authorized keyboard/mouse/drawing/navigation workflows and 16-application orchestration.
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
DATA_OWNERSHIP: 05-interaction owns authorization request sequencing and verdict handling. 14-safety exclusively owns authorization policy and grant scope; 15-persistence owns audit storage.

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

# Action Authorization Interaction Flow

## 1. Responsibility

This flow coordinates the interaction-layer request/response sequence with the authoritative 14-safety authorization boundary. It does not define safety policy, issue grants, present confirmation UI itself, or dispatch native input.

## 2. Preconditions

Before requesting authorization, the workflow MUST establish:
- the semantic action is present in the applicable 05 keyboard/mouse/action allowlist;
- the action is not prohibited by 14-safety;
- the exact terminal/window target and generation are verified;
- the action intent and all material parameters are immutable;
- source/target evidence is current;
- required human-confirmation status is known.

An allowlist entry is not permission. A verified target is not permission.

## 3. Authorization sequence

1. Construct an immutable action intent with exact action type, actor, target, target generation, payload/parameters, purpose, and action identity.
2. Ask 14-safety whether the action class requires human confirmation.
3. If confirmation is required, invoke the independent human-confirmation flow and accept only an affirmative response bound to the exact action intent and target. Decline, cancel, timeout, or missing response stops the flow.
4. Submit the exact intent, target, actor, required confirmation reference, and evidence to 14-safety.
5. Handle the authoritative result: GRANTED may proceed; DENIED and INDETERMINATE stop the flow. Missing response is INDETERMINATE.
6. Validate the returned grant against authorization-expiry rules, exact actor/action/target/generation/payload, revocation status, and one-use constraints.
7. Construct the immutable 03-contracts authorized-action exchange. Do not modify the intent after the grant.
8. Hand the exchange to the permitted workflow/04-platform dispatch boundary. This flow itself does not inject input.

## 4. Non-bypassable rules

- No dispatch without an explicit valid GRANTED result.
- No dispatch when confirmation is required but absent/non-affirmative.
- No fallback on DENIED, INDETERMINATE, timeout, or policy-service failure.
- Any target, payload, parameter, actor, or generation change requires a new action intent and new authorization.
- No order-execution action is allowed; authorization cannot override 14-safety prohibitions.

## 5. Outputs

The flow returns either an immutable authorized-action exchange reference or an explicit DENIED/INDETERMINATE/EXPIRED/INVALIDATED outcome with reason codes. It never returns a synthetic grant.

## 6. Dependency direction

allowlist + verified target + human confirmation where required → 14-safety authorization → expiry validation → 03 authorized-action exchange → interaction dispatch workflow

14-safety does not depend on this flow.

## 7. Required verification

Test allowed and prohibited actions, exact target/payload binding, affirmative/declined/cancelled/timeout confirmation, DENIED/INDETERMINATE handling, expired/revoked grants, target change, and no dispatch before authorization.

