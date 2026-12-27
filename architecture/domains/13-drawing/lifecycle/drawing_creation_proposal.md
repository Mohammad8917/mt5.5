<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0309
FILE_NAME: drawing_creation_proposal.md
FILE_PATH: architecture/domains/13-drawing/lifecycle/drawing_creation_proposal.md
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
PRIMARY_RESPONSIBILITY: Defines the proposal model for requesting creation of a new managed drawing object before any chart mutation occurs.
SCOPE: Immutable proposal schema and pre-mutation validation for requesting creation of one managed drawing.
OUT_OF_SCOPE: Native chart creation; identifier generation; ownership classification; reconciliation; postcondition verification.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved chart coordinate, drawing identity/ownership, validity, style, reconciliation, and interaction contracts only.
FORBIDDEN_DEPENDENCIES: Market-analysis algorithms, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Drawing lifecycle consumes chart/market structure references and publishes managed drawing proposals/state to interaction and presentation consumers.
UPSTREAM_DEPENDENCIES: Approved chart, drawing identity, ownership, validity, and interaction contracts.
DOWNSTREAM_CONSUMERS: Interaction workflows, drawing reconciliation, persistence, and presentation consumers.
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
DATA_OWNERSHIP: Creation proposal owns intent and validation only. Identity, anchors, ownership, execution, and verification remain separately owned.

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

## Normative creation-proposal rules

1. This document exclusively owns the semantic content and validation of a proposed creation request before chart mutation.
2. A proposal MUST include request identity, target chart/timeframe scope, drawing type, logical managed-identity allocation reference, ordered anchor references, semantic style reference, source-analysis/evidence references, rationale, and approval state.
3. Proposal validation MUST verify referenced contracts and evidence but MUST NOT generate the managed identifier, calculate chart transforms, infer ownership, or create a native chart object.
4. A proposal MUST be immutable once submitted. Any change to type, anchors, style, target chart, or source evidence creates a new proposal revision linked to the prior proposal.
5. The proposal MUST distinguish draft, ready_for_authorization, rejected, expired, and superseded. Ready status is not execution authorization.
6. Duplicate findings MAY be attached as evidence; this proposal MUST NOT define duplicate predicates or resolve duplicates.
7. Missing/incompatible chart identity, geometry generation, anchors, source evidence, or style references MUST yield rejected or indeterminate.
8. Native creation execution and observable postconditions belong to interaction and verification workflows.

## Acceptance criteria

- No native chart mutation occurs during proposal creation or validation.
- Every proposal traces to chart, source evidence, anchor references, style reference, and requester.
- Ready-to-authorize is not confused with authorized or executed.
- Changes create a new immutable proposal revision.
- Invalid or stale references cannot pass proposal validation.
