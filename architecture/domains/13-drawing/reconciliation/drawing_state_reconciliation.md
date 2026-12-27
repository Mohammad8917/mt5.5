<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0320
FILE_NAME: drawing_state_reconciliation.md
FILE_PATH: architecture/domains/13-drawing/reconciliation/drawing_state_reconciliation.md
FILE_VERSION: 0.3.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: reconciliation
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines reconciliation between intended managed drawing state and currently observed chart drawing state.
SCOPE: Domain algorithm for comparing desired managed-drawing state with freshly observed chart state and classifying discrepancies/convergence.
OUT_OF_SCOPE: Public request/result schema; ownership classification policy; chart snapshot acquisition; creation/update/removal proposals; mutation execution; generic interaction completion verdicts.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved chart geometry, drawing identity/ownership, revision, validity, style, visibility, and interaction contracts only.
FORBIDDEN_DEPENDENCIES: Market-analysis algorithms, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Drawing models and policies consume chart/market evidence and publish managed drawing state to interaction/presentation consumers.
UPSTREAM_DEPENDENCIES: Approved chart, drawing identity, ownership, style, validity, and interaction contracts.
DOWNSTREAM_CONSUMERS: Drawing lifecycle, reconciliation, presentation, persistence, and validation consumers.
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
DATA_OWNERSHIP: 13-drawing owns desired/observed comparison semantics and discrepancy decisions. 03-contracts owns the public request/result schema; ownership and lifecycle policies remain separately owned.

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

## Normative reconciliation rules

1. This document owns the comparison algorithm and domain discrepancy decisions only. The public request/result envelope, field names, and serialization contract are exclusively owned by `03-contracts/drawing/drawing_reconciliation_contract.md`.
2. Reconciliation MUST compare intended managed state with a sufficiently fresh observed chart state using the canonical managed-drawing identifier, exact chart identity, and approved revision/signature semantics.
3. Ownership classification MUST be consumed from the ownership evidence model. An observed object without verified application ownership MUST remain outside the set of application-managed objects; this algorithm MUST NOT infer or grant ownership from visual similarity, geometry, style, or labels.
4. The comparison MUST distinguish at least: unchanged, missing, changed, stale, conflicting, and unknown/unverifiable. An absent object MUST NOT be confused with an object whose observation failed or was incomplete.
5. Reconciliation MUST be idempotent: repeating the same comparison against the same desired revision and observed snapshot MUST produce the same discrepancy result and MUST NOT create duplicate objects or side effects.
6. A matching identity with differing approved attributes or revision MUST be reported as changed/conflicting according to the canonical comparison rule; it MUST NOT be silently accepted as unchanged.
7. A registry entry with no corresponding live object MUST be reported as missing/stale bookkeeping evidence. Reconciliation MUST NOT fabricate a live object or claim that the drawing still exists.
8. Desired-state changes MUST be correlated to an explicit revision/signature so stale proposals can be distinguished from current intent. Comparisons across mismatched chart identities or incompatible generations MUST be unknown/conflicting, not converged.
9. Incomplete, stale, or indeterminate chart observations MUST remain explicit. Reconciliation MUST NOT claim convergence when required identity, ownership, revision, or attributes could not be verified.
10. Reconciliation MUST NOT execute create, update, replace, or remove operations. It emits domain findings for lifecycle workflows, which remain subject to their respective proposals, authorization, and safety gates.
11. Generic success/failure/unknown completion semantics for interaction actions are owned by the interaction postcondition contract; this document supplies only reconciliation-specific findings and evidence references.

## Required outputs

The domain result MUST provide the semantic discrepancy findings needed by the canonical request/result contract: chart scope, desired revision/signature reference, observed snapshot reference, per-object identity, discrepancy category, consumed ownership status, and comparison completeness/indeterminacy. It MUST NOT redefine the public envelope or generic interaction verdict vocabulary.

## Acceptance criteria

- Repeating reconciliation over unchanged desired and observed states produces the same unchanged result.
- A missing live object is reported as missing rather than silently recreated or marked present.
- An unknown or user-owned object is never adopted as managed solely by visual similarity.
- A mismatch in identity, chart scope, revision, or approved attributes is reported as a discrepancy or indeterminate result.
- Incomplete observation cannot be reported as successful convergence.
- Reconciliation emits findings only and never performs chart mutation.
- The public request/result shape remains defined in the 03-contracts reconciliation contract.
- Tests cover unchanged, missing, changed, stale, duplicate, unknown-ownership, chart-generation mismatch, and partial-observation cases.
