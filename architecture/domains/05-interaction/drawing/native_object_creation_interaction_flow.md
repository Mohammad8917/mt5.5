<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0110
FILE_NAME: native_object_creation_interaction_flow.md
FILE_PATH: architecture/domains/05-interaction/drawing/native_object_creation_interaction_flow.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 05-interaction
SUBDOMAIN: drawing
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the user-input sequence for initiating creation of a native chart object using an already approved drawing proposal and tool.
SCOPE: Tool activation handoff, chart target selection, anchor placement input, completion/cancellation, and verification handoff.
OUT_OF_SCOPE: Drawing proposal semantics, anchor calculation, tool catalog/availability, style policy, and managed object lifecycle.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 12-analysis-tools native drawing-tool identity/availability, 13-drawing creation proposal/anchors/postcondition evidence, 08-chart coordinate mapping, 07-terminal verified target binding, and 05-interaction target/focus/allowlist/authorization/timing/postcondition contracts.
FORBIDDEN_DEPENDENCIES: Inventing drawing geometry, selecting unsupported tools, creating unapproved objects, direct object API mutation, and bypassing human confirmation.
DEPENDENCY_DIRECTION: Interaction executes the approved proposal through permitted UI input; 13-drawing owns intended object semantics and verifies/reconciles the resulting object.
UPSTREAM_DEPENDENCIES: 12-analysis-tools native drawing-tool metadata/availability; 13-drawing creation proposal/anchors/postcondition evidence; 08-chart coordinate mapping; 07-terminal target binding; 05 target selection/focus/allowlists/authorization/timing; 14-safety authorization.
DOWNSTREAM_CONSUMERS: 13-drawing post-action verification/reconciliation and 16-application drawing proposal workflow.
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
DATA_OWNERSHIP: 05-interaction owns native object creation input sequencing. 12-analysis-tools owns tool metadata; 13-drawing owns managed drawing meaning/lifecycle; 08-chart owns coordinates.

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

# Native Drawing Creation Interaction Flow

## 1. Responsibility

This flow performs the approved UI input sequence to create one native chart object from an immutable 13-drawing creation proposal. It does not choose drawing semantics, calculate anchors, or mutate chart objects through APIs.

## 2. Preconditions

Before dispatch, the workflow MUST verify:
- proposal state is PROPOSED and not expired/superseded;
- exact terminal generation, chart identity, symbol, and timeframe match;
- the drawing type exists in 12-analysis-tools native drawing catalog;
- tool availability for the actual terminal build is AVAILABLE, not UNKNOWN;
- every semantic anchor is resolved and mapped through current 08-chart geometry;
- target window is uniquely selected and FOCUSED;
- action is present in the mouse/keyboard allowlists;
- 14-safety authorization and any required human confirmation are valid;
- the 03 authorized-action exchange binds exact proposal, target, payload, and generation.

## 3. Ordered input sequence

1. Revalidate target window and chart generation.
2. Activate only the approved native drawing tool through a registered, build-compatible input mapping.
3. Place each required anchor in the exact order/cardinality declared by the drawing type.
4. Revalidate focus, authorization expiry, and geometry before each event.
5. Finalize the object using the registered completion action.
6. Stop immediately on focus loss, target change, cancellation, timeout, or partial/unknown dispatch.
7. Capture fresh post-action evidence and invoke the 13-drawing postcondition/reconciliation contracts.

All coordinates are derived from semantic time/price anchors through the current 08-chart mapping. No screen coordinate from an earlier viewport may be reused.

## 4. Completion semantics

Input dispatch acceptance is not creation success. The flow reports:
- DISPATCHED_AWAITING_VERIFICATION;
- VERIFIED_CREATED only after 13-drawing postcondition evidence is VERIFIED;
- NOT_VERIFIED or UNKNOWN when evidence fails/is insufficient;
- CANCELLED/FAILED when preconditions or dispatch fail.

## 5. Failure behavior

Unsupported/UNKNOWN tool availability, ambiguous anchors, target mismatch, missing grant, or stale mapping blocks dispatch. After PARTIAL/UNKNOWN dispatch, no blind replay is permitted; use the drawing post-action recovery flow.

## 6. Dependency direction

13 creation proposal + 12 native tool availability + 08 mapping + 07 target + 14 authorization + 05 allowlists → UI input sequence → 06 evidence → 13 postcondition/reconciliation

The flow does not depend on 13 drawing execution or object APIs.

## 7. Required verification

Test tool unavailable/unknown, wrong build, anchor order, stale coordinates, focus loss between anchors, expired authorization, partial dispatch, and verified object creation.

