<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0290
FILE_NAME: indicator_visibility_lifecycle.md
FILE_PATH: architecture/domains/12-analysis-tools/lifecycle/indicator_visibility_lifecycle.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: lifecycle
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the lifecycle and state semantics for changing an indicator instance's visible/hidden state.
SCOPE: Visibility states, hide/show transitions, preservation of instance identity/configuration, and visibility verification.
OUT_OF_SCOPE: Indicator attachment/removal, parameter configuration, and chart subwindow layout ownership.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Indicator instance identity/state reference, chart/environment identity, 06-observation evidence/provenance, and interaction-result contracts only.
FORBIDDEN_DEPENDENCIES: Indicator calculation implementation, market-analysis rules, order execution, and direct ownership of chart subwindow layout.
DEPENDENCY_DIRECTION: Visibility workflow changes only the visibility attribute of an existing instance and publishes verified visibility state; it does not change attachment state or selection results.
UPSTREAM_DEPENDENCIES: Indicator instance identity/state; chart/environment identity; interaction result; 06-observation evidence/provenance.
DOWNSTREAM_CONSUMERS: Application orchestration, chart-state, and audit consumers. Selection is not a consumer in the same decision cycle.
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
DATA_OWNERSHIP: This file owns the indicator visibility attribute and its verification semantics. Instance attachment state remains owned by indicator_instance_state_machine; chart layout remains separately owned.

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

# Indicator Visibility Attribute Lifecycle Contract


## 1. Responsibility

This contract defines the visibility attribute of an already identified indicator instance and the verified hide/show transitions. Visibility is orthogonal to attachment state.

It does not attach or remove indicators, change parameters, control chart subwindow layout, or determine whether the indicator is calculating.

## 2. Visibility states

For each instance, visibility is exactly one of:
- `VISIBLE`: fresh evidence confirms the instance is displayed on the intended chart surface.
- `HIDDEN`: fresh evidence confirms the instance is hidden/not displayed while its attachment identity remains valid.
- `VISIBILITY_UNKNOWN`: the current visibility cannot be established.

A visibility command in progress is recorded as a request/interaction phase, not as a verified final state.

## 3. Legal transitions

- VISIBLE → hide requested → HIDDEN only after positive postcondition evidence.
- HIDDEN → show requested → VISIBLE only after positive postcondition evidence.
- Any attempted change with ambiguous postcondition remains VISIBILITY_UNKNOWN or retains the last confirmed state with an explicit stale marker.
- VISIBILITY_UNKNOWN may resolve to VISIBLE or HIDDEN only with fresh, identity-matched evidence.

No visibility transition may change the instance's attachment lifecycle state.

## 4. Required inputs and outputs

Inputs are exact instance identity, instance-state reference, chart/environment identity, current visibility revision, authorized interaction result, and fresh observation/evidence.

Output is an immutable visibility revision with outcome, evidence references, reason, and timestamp. It must remain bound to the same instance and chart.

## 5. Invariants and failure behavior

- HIDDEN does not mean DETACHED, DISABLED, or calculation-stopped.
- VISIBLE does not mean AVAILABLE, SUITABLE, or analytically valid.
- Hide/show does not create a new instance identity or change its parameter configuration.
- A failed or ambiguous interaction cannot update verified visibility.
- Stale instance/chart identity blocks visibility mutation.
- Persistence failure prevents reporting a committed visibility transition.

## 6. Dependency direction

`instance identity/state + chart identity + authorized interaction + observation evidence → visibility revision → application/chart/audit consumers`

The visibility contract does not depend on selection, availability, suitability, or the indicator calculation implementation.

## 7. Required verification

Test verified hide/show, ambiguous postcondition, stale chart/instance identity, visibility unknown recovery, preservation of instance identity/configuration, and the invariant that HIDDEN never implies DETACHED.
