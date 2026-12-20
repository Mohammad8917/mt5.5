<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0187
FILE_NAME: chart_state.md
FILE_PATH: architecture/domains/08-chart/state/chart_state.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 08-chart
SUBDOMAIN: state
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the aggregate internal state model of one chart instance from its independently owned identity, settings, geometry, navigation, and viewport submodels.
SCOPE: Chart state composition, constituent submodel references, cross-submodel consistency, state generation, and unknown/partial state representation.
OUT_OF_SCOPE: Ownership of constituent submodels, terminal-wide state, chart snapshot public contract, and verification procedure.
OWNER: 08-chart
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Chart identity, geometry, axis, display settings, navigation, viewport, and generation contracts only.
FORBIDDEN_DEPENDENCIES: Market interpretation, drawing entity ownership, platform input implementation, terminal-wide identity/state internals, and persistence schema.
DEPENDENCY_DIRECTION: Aggregates chart-owned submodels into a coherent internal state; chart snapshot publishes a verified point-in-time aggregate and terminal owns terminal-wide state.
UPSTREAM_DEPENDENCIES: Chart identity/geometry/settings/navigation/viewport models and generation contracts.
DOWNSTREAM_CONSUMERS: Chart snapshot contract, chart-state verification, 09-market-data extraction, 13-drawing anchors, and application consumers.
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
DATA_OWNERSHIP: 08-chart owns aggregate chart-state composition and consistency semantics. Each submodel remains owned by its defining chart file; 07-terminal owns terminal-wide state.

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

# Aggregate Chart State Contract

## 1. Responsibility

This contract defines the internal aggregate state of one chart instance by composing references to independently owned chart submodels. It owns composition, generation consistency, and aggregate completeness/unknown semantics.

It does not own chart identity, geometry, axis settings, display settings, navigation, viewport, terminal-wide state, or verification procedure.

## 2. Aggregate state fields

Each aggregate chart-state record MUST contain:
- chart identity reference;
- terminal-generation reference;
- aggregate state generation/revision;
- references to the current geometry, axis, display-settings, navigation, and viewport submodels;
- observation/capture reference and timestamp;
- per-submodel resolution state;
- aggregate completeness state;
- schema version.

The aggregate MUST reference the authoritative submodels; it must not copy their fields into a second source of truth.

## 3. Aggregate completeness states

The aggregate state is exactly one of:
- `COMPLETE`: every required submodel is present, identity-matched, generation-consistent, and individually resolved.
- `PARTIAL`: at least one optional/non-critical submodel is missing or unresolved, and the declared consumer policy permits partial use.
- `UNKNOWN`: chart identity or a required submodel/generation cannot be established, or cross-submodel consistency is unresolved.
- `INCONSISTENT`: authoritative submodels positively conflict on chart identity, generation, or mutually exclusive state.

A PARTIAL state MUST enumerate missing/unresolved submodels and cannot be used by a consumer that requires COMPLETE.

## 4. Consistency invariants

- Every submodel reference must belong to the same chart identity and terminal generation.
- All generation references must be mutually compatible under the chart-generation contract.
- The aggregate state does not invent a missing submodel or fill gaps from a prior chart generation.
- Symbol/timeframe are mutable chart attributes and do not replace chart identity.
- A state record is immutable for a given generation/revision; updates produce a new revision.
- Chart-state aggregation does not include market interpretation, drawing ownership, tool availability, or indicator instance state.

## 5. Inputs and outputs

Inputs are chart identity, geometry, axis, display-settings, navigation, viewport, and generation references from their owning chart submodels, plus observation timestamp/evidence references.

Output is an immutable aggregate chart-state record with COMPLETE/PARTIAL/UNKNOWN/INCONSISTENT status and explicit submodel references.

## 6. Failure behavior

- Missing chart identity: UNKNOWN.
- Missing required geometry/viewport state: UNKNOWN or PARTIAL only where consumer policy explicitly permits it.
- Generation mismatch: INCONSISTENT.
- Submodel identity mismatch: INCONSISTENT.
- Stale observation: retain the historical revision but mark it not current; do not silently relabel it COMPLETE.
- Aggregation failure: UNKNOWN with a reason; no guessed state.

## 7. Dependency direction

`chart identity + chart-owned submodels → aggregate chart state → chart snapshot / verification / market-data and drawing consumers`

The aggregate state does not mutate constituent submodels and does not depend on downstream market-data extraction or drawing logic.

## 8. Required verification

Tests must prove same-chart/same-generation composition, mismatch detection, required-submodel completeness, explicit partial state, unknown identity handling, immutable revisions, and no copying/duplication of submodel ownership.

## 9. Readiness limitation

Each constituent submodel schema and the chart-generation contract must be typed and cross-tested before this aggregate can be treated as a verified snapshot.
