<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0052
FILE_NAME: authorized_action_contract.md
FILE_PATH: architecture/domains/03-contracts/interaction/authorized_action_contract.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 03-contracts
SUBDOMAIN: interaction
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the typed contract representing one exact action and target after an authoritative safety authorization grant has been issued.
SCOPE: Action identity, target/generation binding, requested operation, authorization decision reference, permitted scope, expiry, and execution constraints.
OUT_OF_SCOPE: Authorization policy/decision, human confirmation workflow, input allowlist, and terminal input execution.
OWNER: 03-contracts
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Stable identifier, generic resource-reference, action identity, authorization grant/decision, and expiry/clock contracts only.
FORBIDDEN_DEPENDENCIES: Granting permission, broadening authorized scope, changing action after approval, embedding execution implementation, and order-execution capability.
DEPENDENCY_DIRECTION: 14-safety issues the authoritative grant; 05-interaction validates and consumes this contract; platform executes only the permitted normalized input.
UPSTREAM_DEPENDENCIES: 14-safety action classification and authorization decision/grant; stable identifier and generic resource-reference contracts; 04-platform monotonic time.
DOWNSTREAM_CONSUMERS: 05-interaction action authorization/expiry workflows, 04-platform input adapter, and audit result contracts.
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
DATA_OWNERSHIP: 03-contracts owns the typed authorized-action exchange schema. 14-safety owns authorization decision semantics; 05-interaction owns consumption; 04-platform owns input primitives.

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

# Authorized Action Exchange Contract


## 1. Responsibility

This contract defines the immutable typed representation of one exact action after 14-safety has issued an authoritative authorization decision. It owns the exchange schema and exact-action binding, not permission policy or execution.

## 2. Required fields

Every authorized-action record MUST contain:
- action identity and registered action type;
- exact target/resource reference;
- target generation/revision reference where the target is versioned;
- immutable action-intent/payload reference;
- actor/caller identity;
- authorization-decision/grant reference from 14-safety;
- permitted operation/scope reference;
- human-confirmation reference when the action class requires it;
- issue and expiry timestamps;
- idempotency/one-use reference where required;
- contract schema version.

All references are opaque and must resolve through their owning contracts.

## 3. Exact binding invariants

- Authorization applies only to the exact action type, target, target generation, actor, payload/intent, and permitted scope named in the record.
- Any change to action, target, payload, actor, or scope invalidates the authorized-action record and requires a new safety decision.
- Expired, revoked, missing, or mismatched authorization cannot be consumed.
- A human-confirmation reference, when required, must bind to the same exact action intent and target.
- This record does not grant permission; it transports a decision already made by 14-safety.
- Order execution and other explicitly prohibited action classes remain prohibited regardless of this envelope.

## 4. Inputs and outputs

Inputs are the immutable action intent, target identity/generation, actor identity, 14-safety authorization decision, and required human-confirmation reference.

Output is one immutable authorized-action exchange record. Consumers validate the record before dispatch; they cannot broaden its scope.

## 5. Failure behavior

Missing/invalid action identity, target mismatch, payload mismatch, absent required confirmation, expired/revoked grant, or schema mismatch rejects the record. Any uncertainty blocks dispatch. A rejected record cannot be repaired by changing fields in place; a new authorization decision and record are required.

## 6. Dependency direction

`action intent + target + actor → 14-safety authorization decision → authorized-action exchange → 05-interaction / 04-platform consumers`

This contract does not depend on execution results or terminal input implementation.

## 7. Required verification

Test exact target/action binding, payload immutability, target-generation mismatch, expiry, revocation, required confirmation, scope non-broadening, prohibited action rejection, and no dispatch from an invalid record.
