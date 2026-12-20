<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0054
FILE_NAME: query_envelope.md
FILE_PATH: architecture/domains/03-contracts/messages/query_envelope.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 03-contracts
SUBDOMAIN: messages
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the canonical message schema for a read-only query requesting information from a target component.
SCOPE: Query identity, target reference, correlation/deadline metadata, typed query parameters, and response correlation boundary.
OUT_OF_SCOPE: State-changing command semantics, authorization for protected actions, query handler implementation, and response business meaning.
OWNER: 03-contracts
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Stable identifier, trace context, domain error taxonomy, and generic deadline/correlation contracts only.
FORBIDDEN_DEPENDENCIES: Mutating state through query handlers, embedding transport-specific details, owning source data schemas, and treating queries as commands.
DEPENDENCY_DIRECTION: Callers issue read-only query envelopes; target domains own query execution and returned data semantics; application coordinates composition.
UPSTREAM_DEPENDENCIES: Stable identifier; trace context; domain error taxonomy; runtime deadline contract.
DOWNSTREAM_CONSUMERS: 16-application query orchestration, domain query handlers, operation result contract, and platform messaging adapters.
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
DATA_OWNERSHIP: 03-contracts owns query envelope schema and read-only semantics. Target domains own queried data and handler behavior; application owns orchestration.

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

# Query Envelope Contract


## 1. Responsibility

This contract defines the canonical request envelope for a read-only query. It owns query identity, target reference, typed query-parameter boundary, correlation, and deadline metadata.

It does not mutate state, authorize state-changing operations, implement query handlers, or own the meaning of returned data.

## 2. Required fields

Every query envelope MUST contain:
- `query_id`: stable query identity;
- `query_type`: registered read-only query identifier;
- `target_ref`: stable target reference;
- `parameters_ref`: typed, domain-owned query parameter reference;
- `correlation_ref`: request/trace correlation;
- `requested_at`: UTC timestamp;
- `deadline_at`: optional UTC deadline;
- `schema_version`.

Pagination/cursor metadata may be included only when the query contract defines its semantics and stable ordering.

## 3. Read-only invariants

- A query handler MUST NOT perform state-changing side effects.
- A query type and parameter schema must be registered and version-compatible.
- Query target and parameter references must resolve to the same domain scope.
- A query may return a snapshot/reference, but the queried domain owns data meaning and freshness.
- A query receipt is not a successful query result; completion is reported through the operation-result contract.
- A timeout or unavailable source produces an explicit failure/indeterminate result, not an empty success-shaped payload.

## 4. Failure behavior

Malformed query identity/type/target/parameters, unsupported schema version, or expired deadline rejects the query. A handler failure is represented by a failure report and operation result. An unknown query outcome must not be interpreted as an empty dataset.

## 5. Inputs and outputs

Input is a caller-created query envelope. Output is a terminal operation-result envelope referencing a domain-owned query result payload or failure report.

## 6. Dependency direction

`caller query intent + typed parameters → query envelope → read-only handler → operation result`

This envelope does not depend on command execution, state-changing authorization, or transport implementation.

## 7. Required verification

Tests must prove read-only behavior, query identity/target binding, schema compatibility, deadline handling, explicit empty-versus-unknown distinction, and operation-result correlation.
