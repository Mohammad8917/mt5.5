<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0316
FILE_NAME: safe_system_drawing_removal_gate.md
FILE_PATH: architecture/domains/13-drawing/lifecycle/safe_system_drawing_removal_gate.md
FILE_VERSION: 0.2.1
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: lifecycle
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the mandatory safety gate that must pass before any system-managed drawing is removed from the chart.
SCOPE: Mandatory authorization decision gate that permits or denies removal of a verified application-managed drawing.
OUT_OF_SCOPE: Invalidity/expiry detection; removal proposal schema; native deletion execution; audit storage; post-removal verification.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved drawing identity, ownership evidence, validity, revision lineage, authorization, and interaction contracts only.
FORBIDDEN_DEPENDENCIES: Market-analysis algorithms, order execution, direct terminal input implementation, and unverified ownership assumptions.
DEPENDENCY_DIRECTION: Drawing lifecycle policy consumes ownership/validity/authorization contracts and publishes proposals to interaction workflows.
UPSTREAM_DEPENDENCIES: Approved drawing identity, ownership, validity, revision, and safety authorization contracts.
DOWNSTREAM_CONSUMERS: Interaction workflows, drawing reconciliation, audit history, and presentation consumers.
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
DATA_OWNERSHIP: Safe-removal gate owns removal authorization only. Ownership classification, cleanup eligibility, proposal schema, execution, and postcondition evidence remain separately owned.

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

## Normative safe-removal gate rules

1. This document exclusively owns the permit/deny decision for application-originated removal of a managed drawing.
2. The gate MUST require verified application ownership, exact logical/native target binding, exact chart identity, current revision match, current observed-state evidence, an authorized removal reason, and required caller/authority approval.
3. Unknown, stale, conflicting, or unavailable ownership evidence MUST deny removal. Unknown-ownership immutability remains an independent mandatory prohibition.
4. The gate MUST recheck target identity, revision, chart generation, and relevant state immediately before execution to prevent time-of-check/time-of-use races.
5. A changed target, changed revision, chart switch, stale snapshot, missing authorization, or unresolved conflict MUST deny or defer the operation; best-effort deletion is forbidden.
6. Human confirmation requirements, when required by central authorization policy, MUST be satisfied before permit. This document consumes the policy result and MUST NOT invent role/permission definitions.
7. Permit is scoped to one target, one operation, one revision, and a bounded validity window. It MUST NOT be reused for another object or stale revision.
8. This gate MUST NOT execute deletion, decide cleanup eligibility, or claim postcondition success.

## Acceptance criteria

- Unknown ownership and stale/conflicting target state always deny removal.
- TOCTOU recheck is mandatory immediately before execution.
- Authorization is target/revision/operation scoped and non-reusable.
- Denial reason is explicit and auditable.
- A permit does not execute deletion or prove removal.
