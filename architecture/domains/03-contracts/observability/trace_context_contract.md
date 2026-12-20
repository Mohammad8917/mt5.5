<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0060
FILE_NAME: trace_context_contract.md
FILE_PATH: architecture/domains/03-contracts/observability/trace_context_contract.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 03-contracts
SUBDOMAIN: observability
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the interoperable trace-context schema and causal propagation semantics across component and process boundaries.
SCOPE: Trace/span identity, parent-child relationships, correlation propagation, sampling metadata, and trust/validation constraints.
OUT_OF_SCOPE: Span creation and timing instrumentation, trace storage/export backend, log record schema, and metric measurement semantics.
OWNER: 03-contracts
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Stable identifier, event envelope, command/query correlation, and approved tracing interoperability conventions only.
FORBIDDEN_DEPENDENCIES: Using trace identifiers as authorization credentials, embedding sensitive business payloads, and coupling the contract to a tracing vendor SDK.
DEPENDENCY_DIRECTION: Producers/consumers propagate validated trace context through public boundaries; platform tracing adapters create/export spans without changing causal meaning.
UPSTREAM_DEPENDENCIES: Stable identifier; event envelope; command/query correlation; foundation observability conventions.
DOWNSTREAM_CONSUMERS: All event/message/log/metric/diagnostic contracts, 04-platform tracing adapters, and application observability.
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
DATA_OWNERSHIP: 03-contracts owns trace-context schema and causal propagation semantics. Platform owns instrumentation/export; source domains own operation/event facts.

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

# Trace Context Contract


## 1. Responsibility

This contract defines the interoperable trace context and causal propagation metadata used across component/process boundaries. It owns trace identity and parent/child propagation semantics, not instrumentation, storage, or business correlation.

## 2. Canonical fields

A trace context MUST contain:
- `trace_id`: W3C Trace Context compatible trace identifier;
- `span_id`: identifier for the current operation span;
- `parent_span_id`: optional parent span identifier;
- `trace_flags`: approved trace flag representation;
- `tracestate`: optional bounded vendor-neutral state under the W3C rules;
- `correlation_ref`: optional business/request correlation identifier distinct from trace identity;
- `propagation_version`.

Trace identifiers are not authorization credentials and must never be used as entity IDs.

## 3. Propagation rules

- A child operation preserves the trace identity and references the immediate parent span.
- A new independent operation creates a new trace root unless an explicit causal link is supplied.
- Correlation identity and trace identity remain separate; one request may contain multiple spans and multiple operations may share a correlation reference.
- Only validated W3C-compatible context may be propagated as trusted parent context.
- Invalid/untrusted inbound context must not be used as a parent; the receiver starts a new root trace and records a safe validation diagnostic.
- Sampling flags affect telemetry collection only; they must not change operation behavior or safety decisions.

## 4. Privacy and security

Trace context must not contain credentials, personal data, raw business payloads, account identifiers, or authorization grants. Vendor-specific tracestate is bounded and validated. Trace IDs must not be exposed as secret tokens.

## 5. Inputs and outputs

Inputs are validated inbound trace context, current span identity, optional parent/correlation references, and propagation policy.

Output is a validated immutable trace context for the next boundary. Instrumentation adapters may create/export spans but must preserve the causal meaning.

## 6. Failure behavior

Malformed trace identifiers, invalid parent relationship, oversized/invalid tracestate, or untrusted inbound context cause the inbound context to be rejected as a parent. Business operations may continue with a new root trace only when trace context is non-authoritative; trace failure must never weaken authorization or safety checks.

## 7. Dependency direction

`validated inbound context + current operation identity → trace context → command/query/failure/evidence/application boundaries`

This contract does not depend on trace storage, vendor SDKs, or business payload schemas.

## 8. Required verification

Tests must prove valid parent-child propagation, new root creation for invalid inbound context, correlation/trace distinction, privacy constraints, bounded tracestate, and no effect of sampling on business/safety behavior.
