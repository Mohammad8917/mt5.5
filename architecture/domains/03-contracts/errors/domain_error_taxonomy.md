<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0044
FILE_NAME: domain_error_taxonomy.md
FILE_PATH: architecture/domains/03-contracts/errors/domain_error_taxonomy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 03-contracts
SUBDOMAIN: errors
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the stable cross-domain taxonomy and semantic classification of errors exposed at public boundaries.
SCOPE: Canonical error codes/categories, severity meaning, retryability classification semantics, safe diagnostic context rules, and stability guarantees.
OUT_OF_SCOPE: Error occurrence detection, domain-specific recovery algorithms, failure report serialization, and log transport.
OWNER: 03-contracts
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Stable identifier contract and 14-safety diagnostic redaction requirements only.
FORBIDDEN_DEPENDENCIES: Domain-private error details as public codes, transport/vendor exceptions as canonical errors, sensitive payload disclosure, and implementation-specific stack traces in public contracts.
DEPENDENCY_DIRECTION: Domain owners map internal failures into this taxonomy; failure reports serialize instances; platform/application decide recovery using explicit retryability semantics.
UPSTREAM_DEPENDENCIES: Stable identifiers; 14-safety redaction policy.
DOWNSTREAM_CONSUMERS: All domain public APIs, operation result/failure report contracts, application recovery, observability and validation.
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
DATA_OWNERSHIP: 03-contracts owns canonical cross-domain error identifiers and meanings. Each source domain owns internal failure detection; 14-safety owns redaction policy.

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

# Cross-Domain Error Taxonomy Contract

## 1. Responsibility

This contract defines the stable semantic taxonomy used when domains expose failures across public boundaries. It owns canonical error categories, severity meaning, retryability semantics, and error-code stability.

It does not detect failures, serialize failure reports, execute recovery, or transport logs.

## 2. Canonical error descriptor

Every public error descriptor MUST contain:
- `error_code`: stable registered code owned by the originating domain and governed by this taxonomy;
- `category`: one canonical category from this contract;
- `severity`: one severity level;
- `retryability`: one retryability classification;
- `public_message_key`: stable non-sensitive message identifier or safe public message;
- `safe_context`: bounded, explicitly allowlisted diagnostic fields only;
- `correlation_ref`: optional stable correlation/trace reference;
- `taxonomy_version`.

The taxonomy defines semantics; the failure-report contract defines how one occurrence is serialized.

## 3. Canonical categories

The initial category vocabulary is:
- `INVALID_INPUT`: required input is malformed, missing, or semantically invalid.
- `NOT_FOUND`: the requested identity does not resolve in the authoritative scope.
- `CONFLICT`: a revision, uniqueness, concurrency, or state precondition conflicts with current authoritative state.
- `PERMISSION_DENIED`: policy or authorization explicitly denies the operation.
- `UNAVAILABLE`: an authoritative dependency/resource is not currently available.
- `TIMEOUT`: an operation exceeded its declared time boundary and its outcome may require reconciliation.
- `INTEGRITY_FAILURE`: evidence, persistence, or content integrity is positively invalid.
- `RESOURCE_EXHAUSTED`: an explicit resource limit prevents the operation.
- `DEPENDENCY_FAILURE`: a required upstream operation failed or returned an invalid result.
- `CANCELLED`: the operation was explicitly cancelled before successful completion.
- `INTERNAL_FAILURE`: an unexpected failure occurred without a more specific safe public category.
- `UNKNOWN`: the failure category cannot be established safely.

A domain-specific code MUST map to exactly one category. New categories require a versioned taxonomy change; consumers must not silently map unknown categories to INTERNAL_FAILURE or success.

## 4. Severity semantics

- `INFO`: expected non-error condition or diagnostic event.
- `WARNING`: operation is degraded or blocked without established system corruption.
- `ERROR`: operation failed or a required invariant was not satisfied.
- `CRITICAL`: a safety, integrity, or system-wide invariant may be compromised and protected workflows must stop.

Severity does not determine retryability or authorization.

## 5. Retryability semantics

- `NOT_RETRYABLE`: repeating the same operation without changing inputs/state is prohibited or cannot resolve the cause.
- `RETRYABLE_IF_IDEMPOTENT`: retry is permitted only when the operation contract guarantees idempotency and the same request identity is reused.
- `RETRYABLE_AFTER_RECONCILIATION`: the caller must first re-observe/reconcile authoritative state before issuing a new operation.
- `RETRYABLE_AFTER_CONDITION`: retry is permitted only after a specified external condition has changed and is revalidated.

Retryability is advisory contract data, not an instruction to retry automatically. Application/platform recovery policy remains authoritative.

## 6. Error-code registration and stability

Each code MUST be namespaced to its owning domain and have one immutable meaning. A code's category and severity semantics MUST NOT be silently changed. New codes are additive. Deprecated codes remain resolvable for historical reports and MUST NOT be reassigned to a different meaning.

A breaking taxonomy change requires an explicit versioned migration and consumer compatibility decision. This contract owns error-code compatibility; no nonexistent Foundation compatibility policy is assumed.

## 7. Safe diagnostic context

Public error context MUST be bounded and allowlisted. It may contain stable entity references, stage names, safe reason codes, and non-sensitive correlation references. It MUST NOT contain credentials, secrets, raw personal data, unbounded payloads, private stack traces, or unredacted vendor exception strings.

14-safety owns the detailed redaction policy. A source domain must redact before publishing a public error.

## 8. Inputs and outputs

Inputs are source-domain failure classifications and the safe context permitted by 14-safety.

Outputs are a validated public error descriptor and taxonomy lookup/validation outcome. This taxonomy does not serialize the occurrence report; the failure-report contract consumes the descriptor.

## 9. Failure behavior

Unknown code, unknown category, invalid severity/retryability, unregistered namespace, or unsafe diagnostic context invalidates the public descriptor. If safe classification cannot be established, use the registered UNKNOWN category with minimal safe context; never fabricate a more specific code.

## 10. Dependency direction

`source-domain failure → canonical error descriptor → failure report / operation result → application recovery`

The taxonomy MUST NOT depend on failure-report serialization or operation-result envelopes. This prevents a contract cycle.

## 11. Required verification

Tests must prove code registration, immutable code meaning, category mapping, severity semantics, retryability constraints, unknown-category handling, safe-context redaction, and compatibility of historical error descriptors.
