<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0409
FILE_NAME: presentation_state_projection.md
FILE_PATH: architecture/domains/17-presentation/state/presentation_state_projection.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 17-presentation
SUBDOMAIN: state
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines projection of authoritative application read states into presentation-owned UI state without mutating source state.
SCOPE: Mapping application lifecycle, readiness, capability, analysis, and operation outcomes into display states; deriving loading/error/empty/stale indicators; and preserving source freshness and uncertainty.
OUT_OF_SCOPE: Authoritative application/domain state machines, business decision logic, persistence, polling/scheduling mechanics, and visual widget rendering.
OWNER: 17-presentation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 16-application read-model/status contracts, 11-intelligence result references, 12-analysis-tools capability status, 17-presentation view-model contracts, and 04-platform clock/locale abstractions only.
FORBIDDEN_DEPENDENCIES: Writing back to domain state, inventing readiness or analysis facts, suppressing uncertainty, changing source timestamps, and owning background data acquisition.
DEPENDENCY_DIRECTION: Presentation state is a one-way projection from application/domain read contracts; user actions return through typed application requests, never by mutating projected state.
UPSTREAM_DEPENDENCIES: 16 application status/read models; 11 analysis result references; 12 capability status; 17 view-model contracts; 04 clock/locale abstractions.
DOWNSTREAM_CONSUMERS: Dashboard/panel views, application shell, and presentation controls.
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
DATA_OWNERSHIP: 17-presentation owns derived UI state and projection rules. Source application/domain states and timestamps remain owned by their authoritative producers.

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

# Presentation State Projection Contract

## 1. Responsibility

This contract maps authoritative application/domain read states into presentation-owned UI states. It does not own the source state machine, poll for data, or mutate application/domain state.

## 2. Projection states

Every projection preserves the source state and may expose one presentation status:
- LOADING: source request is active and no current result is available.
- READY: source result is current and verified under its owner contract.
- EMPTY: source completed successfully with no applicable records.
- STALE: a prior result exists but freshness requirements are not met.
- BLOCKED: an explicit prerequisite or policy prevents the requested operation.
- ERROR: source returned a known failure.
- UNKNOWN: source state/evidence cannot be established.

READY MUST NOT be inferred from absence of an error. UNKNOWN and STALE MUST remain visible.

## 3. Freshness and time

Projection preserves source timestamps, freshness verdicts, schema versions, and evidence references. Display formatting uses 04-platform locale/time capabilities and the 17 accessibility/localization policy; it does not rewrite UTC or market event time.

## 4. No feedback mutation

A projected state is read-only. User actions are translated into new typed application requests through the input-translation contract. No UI control may mutate the projection as if it were authoritative domain state.

## 5. Failure behavior

Missing source, incompatible schema, stale status, or unknown operation outcome remains BLOCKED/STALE/UNKNOWN as appropriate. The projection MUST NOT suppress uncertainty or invent a completed result.

## 6. Dependency direction

16 application read models + 11 analysis/12 capability references + 04 clock/locale → presentation state projection → view models/views

The source application/domain states do not depend on presentation projection.

## 7. Required verification

Test all projection states, unknown propagation, stale timestamps, no false READY, read-only behavior, and no UI-to-domain feedback mutation.

