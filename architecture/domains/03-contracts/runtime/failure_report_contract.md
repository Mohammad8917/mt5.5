<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0071
FILE_NAME: failure_report_contract.md
FILE_PATH: architecture/domains/03-contracts/runtime/failure_report_contract.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 03-contracts
SUBDOMAIN: runtime
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the stable structured schema for one failure observed at a public runtime or domain boundary.
SCOPE: Failure identity, stage, category/severity, safe context, causal references, retryability reference, and recovery disposition reference.
OUT_OF_SCOPE: Canonical error taxonomy, failure detection, recovery execution, logging transport, and redaction policy.
OWNER: 03-contracts
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Domain error taxonomy, stable identifiers, trace context, and 14-safety redaction policy only.
FORBIDDEN_DEPENDENCIES: Raw secrets/personal data, unbounded stack traces, vendor exceptions as public codes, and recovery implementation.
DEPENDENCY_DIRECTION: Source components detect failures and map canonical errors; this contract structures reports; application/platform decide recovery under policy.
UPSTREAM_DEPENDENCIES: Domain error taxonomy; stable identifier; trace context; 14-safety redaction policy.
DOWNSTREAM_CONSUMERS: Operation result, 04-platform diagnostics, 16-application crash/support workflow, and 15-persistence.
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
DATA_OWNERSHIP: 03-contracts owns failure-report schema. Source domains own failure facts; 14-safety owns redaction; platform owns transport.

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

# Failure Report Contract

## 1. Responsibility

This contract defines the structured, immutable report for one failure observed at a public runtime or domain boundary. It owns failure-occurrence serialization and causal/provenance references.

It does not detect failures, define canonical error meanings, decide retry policy, execute recovery, or transport logs.

## 2. Required fields

Each failure report MUST contain:
- `failure_id`: stable identifier for this failure occurrence;
- `error_code`: registered code from the domain error taxonomy;
- `category`, `severity`, and `retryability`: values consistent with that code's taxonomy descriptor;
- `stage`: bounded public stage identifier where the failure occurred;
- `occurred_at`: UTC timestamp;
- `safe_context`: allowlisted and redacted diagnostic context;
- `cause_refs`: optional references to prior failures or source evidence;
- `trace_context_ref`: optional correlation/trace reference;
- `recovery_disposition_ref`: optional reference to a separately owned recovery decision;
- `report_schema_version`.

An operation reference may be included as an opaque operation identifier. The report MUST NOT embed the operation-result envelope.

## 3. Semantic invariants

- One report describes one failure occurrence.
- Error code/category/severity/retryability must agree with the canonical taxonomy.
- Failure identity is distinct from operation identity and entity identity.
- Causal references are references, not embedded copies of other reports.
- Safe context is bounded, allowlisted, and redacted before publication.
- Historical reports are immutable; corrections create a linked superseding report.
- Retryability does not itself authorize a retry.
- A failure report does not imply that the operation's final outcome is known; the operation-result envelope owns the final operation outcome.

## 4. Inputs and outputs

Inputs are a source-domain failure observation, registered error descriptor, safe diagnostic context, and optional causal/trace references.

Output is one immutable failure report with schema version and stable identity. The report may be referenced by an operation result or application recovery workflow.

## 5. Failure behavior

- Unknown error code or mismatched taxonomy fields: reject report as invalid.
- Unsafe or unredacted context: reject publication and invoke 14-safety redaction handling.
- Missing required failure identity/time/stage: reject report.
- Missing optional trace/cause reference: omit it explicitly; do not fabricate one.
- Failure-report persistence failure: return an explicit reporting failure; do not claim durable audit evidence.

## 6. Dependency direction

`domain error taxonomy + source failure facts + safe context → failure report → operation result / application recovery consumers`

The failure-report contract MUST NOT depend on the operation-result envelope. This keeps the result envelope downstream and prevents a cycle.

## 7. Required verification

Tests must prove taxonomy consistency, stable failure identity, immutable historical records, redaction of unsafe context, optional reference handling, schema-version validation, and no dependency on operation-result serialization.
