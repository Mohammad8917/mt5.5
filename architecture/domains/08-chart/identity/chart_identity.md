<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0177
FILE_NAME: chart_identity.md
FILE_PATH: architecture/domains/08-chart/identity/chart_identity.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 08-chart
SUBDOMAIN: identity
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the stable logical identity of a chart instance within an identified MT5 terminal context.
SCOPE: Chart identity attributes, uniqueness scope, association to terminal identity, and identity comparison semantics across observations.
OUT_OF_SCOPE: Evidence used to substantiate an identity claim, symbol/timeframe extraction, and terminal-wide identity.
OWNER: 08-chart
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 07-terminal terminal identity contract, observed symbol/timeframe facts, chart identity evidence, and canonical identity-reference contracts only.
FORBIDDEN_DEPENDENCIES: Owning terminal process/account identity, inferring market data, platform window enumeration internals, and chart navigation state.
DEPENDENCY_DIRECTION: Chart identity is scoped by terminal identity; evidence and observed labels support verification but do not replace the canonical identity model.
UPSTREAM_DEPENDENCIES: 07-terminal terminal identity; symbol/timeframe observation; chart identity evidence; canonical identity references.
DOWNSTREAM_CONSUMERS: Chart geometry, chart state/snapshot, market-data batches, drawing anchors, and analysis consumers.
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
DATA_OWNERSHIP: 08-chart owns logical chart-instance identity and its uniqueness semantics. 07-terminal owns terminal identity; 09-market-data owns normalized market observations.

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

# Chart Identity Contract

## 1. Responsibility

This contract defines the stable logical identity of one chart instance within one identified MT5 terminal context. It owns chart identity meaning, uniqueness scope, and comparison semantics.

It does not own terminal identity, chart settings, symbol/timeframe values, viewport/navigation state, window enumeration, or evidence artifacts.

## 2. Identity model

A chart identity MUST contain:
- stable chart identifier in the registered chart namespace;
- terminal identity and terminal-generation reference;
- identity scope (one chart instance within that terminal generation);
- identity source/reference used to resolve the chart;
- identity schema version.

The chart identifier is opaque. It MUST NOT be generated solely from mutable symbol, timeframe, display title, tab order, window position, or chart contents.

## 3. Mutable attributes are not identity

Symbol and timeframe are observed chart attributes, not stable chart identity. A symbol/timeframe change on the same logical chart does not create a new chart identity unless authoritative terminal evidence establishes that the underlying chart instance was replaced.

Window title, active-tab status, visual layout, zoom, scroll, and viewport are mutable observations and MUST NOT be treated as durable identity keys.

## 4. Uniqueness and lifecycle

- A chart identity is unique within its terminal-generation scope.
- A chart identity MUST NOT be reused for a different chart instance within that scope.
- Terminal restart/generation change requires explicit re-resolution; identity continuity must not be assumed without evidence.
- If the platform source does not expose a durable chart identity, the resolver must use an approved correlation strategy and record its evidence; if ambiguity remains, chart identity is UNKNOWN.
- Multiple candidate charts with indistinguishable evidence produce AMBIGUOUS, not arbitrary selection.

## 5. Inputs and outputs

Inputs are terminal identity/generation, observed chart candidates, chart identity evidence, and symbol/timeframe observations as supporting mutable attributes.

Outputs are a validated chart identity reference and resolution outcome: `RESOLVED`, `NOT_FOUND`, `AMBIGUOUS`, or `UNKNOWN`.

A resolved identity does not assert that chart state, geometry, or viewport is fresh or verified.

## 6. Failure behavior

Missing terminal identity/generation, stale or conflicting identity evidence, ambiguous chart candidates, or untrusted platform identifiers prevent RESOLVED. Consumers MUST NOT substitute symbol/timeframe equality or window title similarity as proof of identity.

## 7. Dependency direction

`07-terminal identity/generation + chart identity evidence → chart identity → chart state / chart snapshot / downstream chart consumers`

Chart identity does not depend on chart state, geometry, navigation, market data, drawing records, or tool availability.

## 8. Required verification

Tests must prove identity stability across symbol/timeframe changes, uniqueness within terminal generation, no reuse, restart re-resolution, ambiguous-candidate handling, and rejection of title/index-only identity.

## 9. Readiness limitation

The terminal-generation, chart identity evidence, and generic stable-identifier contracts must be typed and cross-tested before this identity can be used as an authoritative lifecycle key.
