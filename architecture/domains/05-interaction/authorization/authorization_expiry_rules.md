<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0107
FILE_NAME: authorization_expiry_rules.md
FILE_PATH: architecture/domains/05-interaction/authorization/authorization_expiry_rules.md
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
PRIMARY_RESPONSIBILITY: Defines how interaction workflows detect and reject expired, revoked, or stale authorization grants before input dispatch.
SCOPE: Grant expiry timestamp validation, revocation/freshness checks, action/target/generation mismatch rejection, and reauthorization handoff.
OUT_OF_SCOPE: Setting normative authorization lifetimes, defining grant scope, deciding whether an action is permitted, and audit persistence.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 14-safety authorization grant/expiry/revocation contracts, terminal generation/target binding, action identity, and platform monotonic-clock contract only.
FORBIDDEN_DEPENDENCIES: Extending grant lifetime, overriding safety expiry, reusing grants across targets/actions/generations, and dispatching input directly.
DEPENDENCY_DIRECTION: Interaction validates a received grant against the authoritative safety contract and rejects any expired/unknown grant; 14-safety defines grant validity.
UPSTREAM_DEPENDENCIES: 14-safety authorization grant and revocation/expiry contract; 07-terminal target/generation binding; 04-platform monotonic clock.
DOWNSTREAM_CONSUMERS: Action authorization flow and all protected interaction workflows.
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
DATA_OWNERSHIP: 05-interaction owns pre-dispatch expiry enforcement and reauthorization handoff. 14-safety owns normative expiry/revocation policy and grant semantics.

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

# Authorization Expiry Enforcement Contract

## 1. Responsibility

This contract defines how interaction workflows validate grant expiry, revocation, and exact-scope validity immediately before dispatch and throughout a bounded input sequence. It does not set the normative lifetime or issue/extend grants.

## 2. Required inputs

Inputs are the immutable 14-safety authorization grant/decision reference, 03-contracts authorized-action exchange, actor/action/target/payload identity, target generation, revocation/status evidence, 04-platform monotonic deadline/clock-domain reference, and one-use state where applicable.

## 3. Validation checkpoints

A grant MUST be validated:
- when received from 14-safety;
- immediately before the first native input event;
- before every subsequent event when the action is a multi-event sequence;
- after any interruption, focus/session change, or cancellation boundary;
- before any retry or continuation.

The grant must still be GRANTED, unexpired, unrevoked, unused where one-use applies, and bound to the exact actor/action/target/generation/payload.

## 4. Expiry semantics

- 14-safety owns the authoritative grant lifetime and expiry timestamp.
- 05-interaction uses the 04-platform monotonic clock to enforce a local bounded deadline derived from the grant's validity; wall-clock changes MUST NOT extend that local deadline.
- The local monotonic deadline is not persisted or compared across runtime/clock-domain replacement.
- Unknown clock relation, missing expiry, revocation uncertainty, or target-generation mismatch is non-permissive.
- 05-interaction MUST NOT extend, refresh, or reinterpret a grant. Reauthorization requires a new request to 14-safety.

## 5. Outcomes

Return one of VALID, EXPIRED, REVOKED, SCOPE_MISMATCH, TARGET_STALE, CLOCK_UNKNOWN, or INDETERMINATE. Only VALID may satisfy the pre-dispatch expiry gate.

## 6. Failure behavior

Expiry/revocation lookup failure, missing grant, monotonic-clock failure, or ambiguous scope blocks dispatch. A previously valid grant does not remain valid by assumption.

## 7. Dependency direction

14-safety grant + 03 authorized-action exchange + 07 target generation + 04 monotonic clock → 05 expiry validation → action authorization/dispatch workflows

This contract does not depend on the action-authorization flow that consumes its result.

## 8. Required verification

Test expiry before dispatch, expiry between events, revocation, one-use reuse, target-generation change, wall-clock adjustment, clock-domain replacement, and fail-closed behavior on unknown status.

