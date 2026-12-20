<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0069
FILE_NAME: operation_result_contract.md
FILE_PATH: architecture/domains/03-contracts/results/operation_result_contract.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 03-contracts
SUBDOMAIN: results
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the common public result envelope returned by an operation that completed, was rejected, or failed.
SCOPE: Operation identity, outcome status, typed result reference, failure reference, correlation, and completion metadata.
OUT_OF_SCOPE: Operation execution logic, acceptance verdict semantics, detailed failure report schema, and domain-specific result calculation.
OWNER: 03-contracts
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Stable identifier, domain error taxonomy, failure report contract, and command/query envelopes only.
FORBIDDEN_DEPENDENCIES: Embedding domain-private payload schemas, conflating failure with acceptance verdict, and treating command receipt as successful completion.
DEPENDENCY_DIRECTION: Operation owners produce typed outcomes; application coordinates results and domain payloads remain source-owned.
UPSTREAM_DEPENDENCIES: Stable identifier; domain error taxonomy; failure report contract; command/query envelope.
DOWNSTREAM_CONSUMERS: All application use cases, interaction workflows, persistence repositories, and validation.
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
DATA_OWNERSHIP: 03-contracts owns common operation-result envelope. Domain owners own payload meaning; failure report owns failure detail; validation owns acceptance verdict.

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

# Operation Result Contract

## 1. Responsibility

This contract defines the common terminal outcome envelope for one operation. It owns operation identity, terminal status, result/failure references, correlation, and completion metadata.

It does not execute the operation, define domain payloads, serialize failure details, or define an acceptance verdict.

## 2. Terminal outcome vocabulary

Every completed operation MUST return exactly one status:
- `SUCCEEDED`: the operation completed and its postconditions are established by the owning domain.
- `REJECTED`: the operation was not performed because a precondition, policy, authorization, or input check denied it.
- `FAILED`: the operation was attempted but did not complete successfully; the failure is established.
- `CANCELLED`: the operation was explicitly cancelled and the cancellation outcome is established.
- `INDETERMINATE`: the operation's final effect cannot be established; reconciliation is required before retry or dependent action.

Receipt of a command or acceptance into a queue is not a terminal operation result. Asynchronous/in-progress state belongs to the command/event lifecycle contract.

## 3. Canonical result fields

Every result MUST contain:
- `operation_id`: stable identifier for this operation;
- `status`: one terminal outcome;
- `result_ref`: opaque reference to the domain-owned result payload, when successful;
- `failure_ref`: opaque reference to a failure report, when rejected/failed/cancelled/indeterminate;
- `correlation_ref`: optional request/trace correlation reference;
- `started_at`: UTC timestamp when execution began, when applicable;
- `completed_at`: UTC timestamp when the terminal outcome was established;
- `result_schema_version`.

The domain result payload is never embedded in this generic envelope.

## 4. Status-to-reference invariants

- SUCCEEDED requires exactly one valid result_ref and no failure_ref.
- REJECTED, FAILED, CANCELLED, and INDETERMINATE require a failure_ref and MUST NOT expose a successful result_ref.
- INDETERMINATE MUST explicitly require reconciliation before a retry or dependent state-changing operation.
- A partial diagnostic artifact may be referenced from the failure report's safe context/cause references, but it MUST NOT be presented as a successful result.
- Missing result/failure reference for the corresponding status invalidates the envelope.
- The envelope MUST NOT use an empty payload or null status to signal success.

## 5. Preconditions and validation

The operation owner supplies the terminal status only after applying its own domain postconditions. SUCCEEDED is valid only when the domain's success evidence is established. If the operation may have changed external state but verification is incomplete, status MUST be INDETERMINATE, not FAILED or SUCCEEDED.

The operation ID and correlation reference must satisfy the stable-identifier contract. Failure references must resolve to the failure-report contract.

## 6. Failure behavior

Malformed identity, invalid status/reference combination, missing failure report, missing success result reference, or inconsistent timestamps invalidates the envelope. A consumer receiving an invalid envelope MUST treat the operation outcome as unknown and stop dependent protected workflows.

## 7. Dependency direction

`operation execution → domain-owned result payload or failure report → operation result envelope → application/use-case consumers`

The failure-report contract does not depend on this envelope. This contract references a failure report but does not embed or own its schema.

## 8. Required verification

Tests must prove each status/reference combination, no command-receipt-as-success, indeterminate reconciliation requirement, domain-payload opacity, invalid-reference rejection, and that uncertain external effects never produce SUCCEEDED.

## 9. Readiness limitation

The command/query envelope, failure-report schema, stable-identifier representation, and typed domain result references must be contract-tested together before this envelope is implementation-ready.
