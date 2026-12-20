<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0332
FILE_NAME: drawing_postcondition_evidence.md
FILE_PATH: architecture/domains/13-drawing/verification/drawing_postcondition_evidence.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: verification
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines evidence required to verify that a drawing create/update/remove operation achieved its declared postconditions.
SCOPE: Expected-versus-observed object evidence, identity binding, geometry/style verification, and verified/failed/unknown outcome.
OUT_OF_SCOPE: Interaction sequencing, screen capture adapter, and drawing state reconciliation algorithm.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 06-observation captured visual evidence, 08-chart chart-state verification, and 13-drawing proposal/identity/anchor/style/ownership contracts only.
FORBIDDEN_DEPENDENCIES: Market-analysis detection implementation, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Produces the drawing-operation Postcondition Evidence record from fresh chart evidence and owned expectations; 05-interaction and 13-drawing Reconciliation consume that evidence. Reconciliation does not produce or own Postcondition Evidence.
UPSTREAM_DEPENDENCIES: 06-observation capture/evidence; 08-chart chart-state verification; 13-drawing managed identity, proposal, anchors, style, and ownership.
DOWNSTREAM_CONSUMERS: 05-interaction common postcondition workflow; 13-drawing reconciliation/lifecycle; 15-persistence; 18-validation.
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
DATA_OWNERSHIP: 13-drawing Postcondition Evidence owns the drawing-operation postcondition verdicts, evidence-binding requirements, and evidence record defined by this contract. Reconciliation is a downstream consumer only and does not produce or own Postcondition Evidence; 06-observation owns captured visual evidence and provenance, 08-chart owns chart-state facts, and proposal/identity/anchor/style contracts own their respective expected values.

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

# Drawing Postcondition Evidence Contract

## 1. Responsibility

This contract defines drawing-specific evidence required to prove a create, update, or removal operation's expected chart-object postcondition. It does not dispatch input or acquire screenshots.

## 2. Required evidence

A verification record MUST bind:
- exact action/proposal ID and operation type;
- managed drawing logical ID and expected revision;
- exact chart identity and terminal/chart generation;
- pre-action and post-action chart snapshots;
- 06-observation frame/evidence references and freshness/integrity results;
- ownership evidence and native-object correlation where applicable;
- expected drawing type, anchor roles/values, style token, visibility, and relevant attributes;
- observed post-action values and comparison method/version.

## 3. Operation-specific postconditions

- CREATE: exactly one matching system-managed object is observed with the proposed identity, drawing type, anchors, style, and target chart.
- UPDATE: the same managed logical identity is observed at the expected new revision/attributes; no unrelated object changed.
- REMOVE: the exact previously verified system-managed object is absent from a complete, fresh relevant chart scope, and no user/unknown object was affected.

A dispatch result alone cannot satisfy any postcondition.

## 4. Verdicts

Return VERIFIED, NOT_VERIFIED, or UNKNOWN. UNKNOWN is mandatory when evidence is stale, cropped, ambiguous, duplicated, mismatched, or unable to prove ownership/identity.

## 5. Failure behavior

Missing capture, incomplete viewport, object correlation ambiguity, wrong chart generation, or uncertain ownership prevents VERIFIED. The workflow MUST reconcile current state before retrying a possibly state-changing operation.

## 6. Dependency direction

proposal + 06 visual evidence + 08 chart-state verification + 13 ownership/anchor/style expectations → Postcondition Evidence (produced and owned by this contract) → 05-interaction common postcondition / 13-drawing Reconciliation (consumer only).

Reconciliation consumes the resulting evidence to inform its own comparison and classification; it does not create, revise, or own the Postcondition Evidence record. This contract does not depend on Reconciliation or on 05 interaction workflow implementation.

## 7. Required verification

Test create/update/remove success, partial/unknown dispatch, cropped viewport, duplicate object, wrong generation, unknown ownership, and no success inference from input dispatch.

