<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0123
FILE_NAME: target_window_selection.md
FILE_PATH: architecture/domains/05-interaction/window/target_window_selection.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 05-interaction
SUBDOMAIN: window
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines selection of the concrete window target associated with an already verified MT5 terminal binding before interaction.
SCOPE: Binding-to-window reference resolution, target uniqueness, stale/ambiguous rejection, and selected target handoff.
OUT_OF_SCOPE: OS window enumeration, terminal identity verification, focus activation, and window geometry acquisition.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 07-terminal verified terminal target binding and 04-platform process/window identity and inspection contracts only.
FORBIDDEN_DEPENDENCIES: Selecting an unverified terminal, guessing among ambiguous windows, direct OS window APIs, and input dispatch.
DEPENDENCY_DIRECTION: Interaction resolves the platform window reference from a verified terminal binding; platform performs inspection and focus operations.
UPSTREAM_DEPENDENCIES: 07-terminal verified target binding/window association; 04-platform window identity and inspection contracts.
DOWNSTREAM_CONSUMERS: Window focus policy, all interaction workflows, and post-action capture targeting.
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
DATA_OWNERSHIP: 05-interaction owns workflow-level target-window selection. 07-terminal owns terminal-to-window binding; 04-platform owns native window identity/inspection.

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

# Target Window Selection Contract

## 1. Responsibility

This contract resolves exactly one native window reference for an already verified MT5 terminal target. It does not discover operating-system windows, verify terminal installation identity, activate focus, or dispatch input.

## 2. Required inputs

Inputs are a verified 07-terminal target-binding reference, its exact process-incarnation reference, 04-platform window observations, desktop-session state, and observation freshness/provenance.

The terminal binding must be VERIFIED and must identify the intended terminal generation. A process ID or window title alone is not sufficient.

## 3. Selection rules

- Candidate windows must be associated with the exact process incarnation in the verified terminal binding.
- A window reference must identify one exact HWND/window incarnation, not a reusable handle alone.
- The selected window must satisfy the binding's declared window role/association evidence.
- If exactly one candidate satisfies all predicates, it may be selected.
- If no candidate satisfies the predicates, return NOT_FOUND or UNAVAILABLE.
- If multiple candidates satisfy them and the binding does not distinguish one, return AMBIGUOUS. The selector MUST NOT choose by enumeration order, title similarity, largest dimensions, or last-focused status.
- A title may be corroborating metadata but MUST NOT be the sole identity proof.

## 4. Output

The selection record retains terminal-binding ID/generation, process-incarnation reference, exact platform window reference, observation timestamp/freshness, selection evidence, and one outcome: SELECTED, NOT_FOUND, AMBIGUOUS, STALE, or UNAVAILABLE.

Selection does not imply focus or authorization.

## 5. Failure behavior

Stale process/window references, process mismatch, unknown desktop session, ambiguous candidates, or unverified terminal binding block selection. No fallback to another terminal/window is permitted.

## 6. Dependency direction

07-terminal verified binding + 04-platform process/window observations → 05-interaction selected target → window-focus policy / interaction workflows

Target selection does not depend on focus policy; focus policy consumes its output.

## 7. Required verification

Test exact process/window incarnation binding, reused HWND, multiple matching windows, title-only mismatch, stale observations, missing terminal verification, and no arbitrary fallback.

