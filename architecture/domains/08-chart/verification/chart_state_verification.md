<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0188
FILE_NAME: chart_state_verification.md
FILE_PATH: architecture/domains/08-chart/verification/chart_state_verification.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 08-chart
SUBDOMAIN: verification
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines verification rules for determining whether the current observed chart state is sufficiently complete, fresh, and internally consistent for downstream use.
SCOPE: Required submodel presence, cross-field consistency, evidence freshness, generation matching, mismatch classification, and verified/unverified verdicts.
OUT_OF_SCOPE: Chart state schema, identity detection, capture implementation, and market-data completeness/freshness policies.
OWNER: 08-chart
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Chart identity/state/geometry/viewport contracts, geometry/viewport generation, chart snapshot contract, and 06-observation evidence references only.
FORBIDDEN_DEPENDENCIES: Repairing chart state by guessing, modifying source observations, overriding unknown states, market interpretation, and direct input dispatch.
DEPENDENCY_DIRECTION: Verification evaluates the aggregate chart state and emits a verdict; it does not repair or mutate the constituent models.
UPSTREAM_DEPENDENCIES: Chart state and snapshot; geometry/viewport generation; 06-observation evidence provenance.
DOWNSTREAM_CONSUMERS: Chart snapshot publication, 09-market-data extraction preconditions, 13-drawing anchor validation, and 16-application readiness.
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
DATA_OWNERSHIP: 08-chart owns chart-state verification criteria and verdicts. Source models own their fields; 06-observation owns evidence; consumers enforce the verdict.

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

# Chart State Verification Contract


## 1. Responsibility

This contract evaluates whether an aggregate chart state is sufficiently complete, fresh, and internally consistent for a declared downstream use. It owns the verification verdict, not chart state repair or submodel construction.

## 2. Required inputs

The verifier requires chart identity, aggregate chart-state revision, constituent submodel references, generation references, observation/evidence references, and the declared consumer purpose/freshness requirements.

## 3. Verdict vocabulary

Return exactly one:
- `VERIFIED`: all required submodels are resolved, identity/generation-consistent, and evidence is sufficiently fresh for the declared purpose.
- `UNVERIFIED`: required information/evidence is missing, stale, incomplete, or cannot be evaluated.
- `INCONSISTENT`: authoritative submodels conflict on chart identity, generation, or state.

A verdict is scoped to the exact chart-state revision, evidence set, and consumer purpose. It cannot be reused for a different revision or purpose without reevaluation.

## 4. Verification rules

- Verify chart identity and terminal-generation binding.
- Verify every required submodel reference resolves and belongs to the same chart/generation.
- Verify geometry/viewport generations are compatible.
- Verify required observation evidence and freshness.
- Preserve partial/unknown submodel states; do not infer missing values.
- Do not repair or mutate chart state.
- A state may be VERIFIED for a narrow purpose only if the purpose-specific requirements explicitly permit all omitted submodels.

## 5. Output and failure behavior

Output an immutable verification record containing chart identity, state revision, purpose, verdict, checked predicates, evidence references, policy version, and timestamp.

Missing references or stale evidence produce UNVERIFIED. Conflicting authoritative state produces INCONSISTENT. Verifier failure produces an explicit failure and never VERIFIED.

## 6. Dependency direction

`chart state + submodel generations + observation evidence + consumer purpose → verification verdict → chart snapshot publication / downstream preconditions`

The verifier does not depend on market-data interpretation, drawing logic, or tool suitability.

## 7. Required verification

Tests must cover complete consistent state, partial state, missing evidence, stale evidence, generation mismatch, identity conflict, purpose-specific requirements, and no mutation during verification.
