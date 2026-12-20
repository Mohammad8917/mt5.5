<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0320
FILE_NAME: drawing_state_reconciliation.md
FILE_PATH: architecture/domains/13-drawing/reconciliation/drawing_state_reconciliation.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: reconciliation
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines reconciliation between intended managed drawing state and currently observed chart drawing state.
SCOPE: Desired/observed comparison, discrepancy classification, idempotent convergence outcomes, and reconciliation evidence.
OUT_OF_SCOPE: Drawing reconciliation contract schema, individual drawing creation/update/removal proposals, and chart object mutation.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 06-observation visual evidence, 08-chart chart snapshot/state, 13-drawing identity/ownership/anchors/revision/validity/style contracts, and 13-drawing verification/drawing_postcondition_evidence.md only.
FORBIDDEN_DEPENDENCIES: Market-analysis algorithms, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Consumes drawing Postcondition Evidence together with desired managed drawing state and current chart observations, then emits a distinct reconciliation result; it does not produce or own Postcondition Evidence and does not mutate chart objects.
UPSTREAM_DEPENDENCIES: 06-observation captured visual evidence; 08-chart chart snapshot/state; 13-drawing managed identity, ownership, anchors, revision, validity, and style; 13-drawing verification/drawing_postcondition_evidence.md (Postcondition Evidence input).
DOWNSTREAM_CONSUMERS: 05-interaction create/update/remove workflows; 13-drawing lifecycle; 15-persistence; 17-presentation; 18-validation.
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
DATA_OWNERSHIP: 13-drawing Reconciliation owns reconciliation outcome classification, discrepancy records, and convergence evidence defined by this contract. The verification/drawing_postcondition_evidence.md contract exclusively owns Postcondition Evidence and its postcondition verdict; this file consumes that evidence without redefining or taking ownership of it. Desired drawing attributes, chart state, visual evidence, and ownership facts remain owned by their respective source contracts.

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

# Drawing State Reconciliation Contract

## 1. Responsibility

This contract defines comparison between intended managed drawing state and currently observed chart state. It emits discrepancies and convergence status; it never creates, updates, or removes chart objects.

## 2. Required inputs

Inputs are:
- desired drawing state/proposal and managed logical ID/revision;
- exact chart snapshot, chart identity, and terminal generation;
- current captured visual evidence and provenance;
- Postcondition Evidence record produced by verification/drawing_postcondition_evidence.md, including its operation/proposal binding, verdict, evidence references, and freshness/integrity status;
- current ownership-evidence classification;
- anchor/style/visibility expectations;
- prior reconciliation result where lineage comparison is required.

## 3. Reconciliation outcomes

Return one:
- MATCHED: one uniquely observed object satisfies the desired managed identity/revision and expected attributes.
- MISSING: no matching object is observed in a complete, fresh chart scope.
- DRIFTED: a uniquely identified managed object exists but one or more attributes differ.
- DUPLICATE: multiple observed objects appear to correlate to the same managed identity.
- AMBIGUOUS: evidence cannot uniquely identify the object or compare its state.
- STALE: source evidence or chart generation is stale/incompatible.
- UNKNOWN: observation coverage or ownership cannot be established.

MISSING requires complete visible coverage of the relevant chart scope. Absence from a cropped screenshot is not proof of absence.

## 4. Ownership and mutation separation

Reconciliation MUST preserve USER_OWNED_VERIFIED, UNKNOWN, and CONFLICTED objects without mutation. It may report discrepancies but cannot infer permission to repair them. Any repair requires a separate update/removal proposal and authorization gate.

## 5. Output

The result retains desired revision, observed object correlation, chart snapshot/generation, ownership evidence, compared attributes, outcome, discrepancy list, evidence references, and method/version.

## 6. Failure behavior

Stale evidence, incomplete viewport, multiple matches, unknown ownership, or generation mismatch yields AMBIGUOUS/STALE/UNKNOWN rather than MATCHED or MISSING.

## 7. Dependency direction

desired drawing state + 08 chart state + 06 visual evidence + ownership/revision + Postcondition Evidence (input owned by verification/drawing_postcondition_evidence.md) → reconciliation comparison/classification → Reconciliation result (owned by this contract) → 05 interaction / 13 lifecycle / 15 persistence

Postcondition Evidence is an input fact set, not a Reconciliation output. This contract consumes it and owns only the resulting reconciliation outcome, discrepancy classification, and convergence evidence. Reconciliation does not depend on interaction execution.

## 8. Required verification

Test matched, missing with complete coverage, cropped-scope unknown, drifted attributes, duplicate matches, user-owned preservation, and stale chart generation.

