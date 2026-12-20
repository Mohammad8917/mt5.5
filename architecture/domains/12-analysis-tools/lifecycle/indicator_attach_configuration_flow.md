<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0287
FILE_NAME: indicator_attach_configuration_flow.md
FILE_PATH: architecture/domains/12-analysis-tools/lifecycle/indicator_attach_configuration_flow.md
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
PRIMARY_RESPONSIBILITY: Defines the lifecycle workflow for attaching a native/custom indicator to a chart with a validated configuration.
SCOPE: Attach request, indicator availability check, parameter validation handoff, attach result, and post-attach verification.
OUT_OF_SCOPE: Indicator catalog taxonomy, parameter schema ownership, and indicator calculation implementation.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Minimum-sufficient selection result, current eligible disposition, approved indicator identity/metadata, accepted parameter configuration, chart identity/state, indicator instance state machine, safety authorization, interaction, and postcondition-evidence contracts only.
FORBIDDEN_DEPENDENCIES: Indicator calculation implementation, market-analysis rules, order execution, and direct ownership of chart subwindow layout.
DEPENDENCY_DIRECTION: Indicator lifecycle workflows consume catalog/configuration/chart/input contracts and publish instance state to application consumers.
UPSTREAM_DEPENDENCIES: Minimum-sufficient selection result; current disposition/availability; approved indicator identity/metadata; accepted parameter configuration; chart state; indicator instance state machine; safety authorization and interaction contracts.
DOWNSTREAM_CONSUMERS: Indicator instance state machine, application orchestration, chart-state and audit consumers. Selection is an upstream planning input, never a downstream consumer of this workflow.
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
DATA_OWNERSHIP: 12-analysis-tools owns indicator lifecycle semantics; chart layout and platform input remain separately owned.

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

# Indicator Attachment and Configuration Workflow

## 1. Responsibility

This workflow coordinates one requested indicator attachment using already-defined identity, eligibility, parameter, safety, interaction, and verification contracts. It owns the order and handoff of the attachment process.

It does not own catalog membership, availability verdict semantics, parameter definitions, parameter validation rules, instance state semantics, chart layout, or the platform interaction adapter.

## 2. Required inputs

The workflow requires:
- a minimum-sufficient selection result containing the candidate to be attached;
- stable indicator identity and approved metadata reference;
- a current `ELIGIBLE_FOR_SUITABILITY` disposition scoped to the same terminal environment/build;
- an accepted parameter-configuration reference bound to the exact schema version;
- chart and terminal-environment identity references;
- the applicable safety authorization and human-confirmation result;
- interaction and postcondition-verification contract references.

A selection result is a planning result only. It is not permission to attach. The workflow MUST revalidate disposition freshness/scope and obtain the required safety authorization immediately before any state-changing interaction.

## 3. Ordered workflow

1. **Resolve request** — validate the selection result, candidate identity, chart reference, and environment reference.
2. **Revalidate eligibility** — require a current eligible disposition for the exact indicator/environment/build. Any missing, blocked, stale, or mismatched result stops the workflow.
3. **Resolve configuration** — load the accepted immutable parameter configuration and verify its schema version and tool identity.
4. **Validate chart target** — require an unambiguous chart identity and a current chart-state reference.
5. **Authorize interaction** — obtain the authorization and human-confirmation evidence required by 14-safety and 05-interaction. Selection or suitability MUST NOT substitute for authorization.
6. **Create lifecycle request** — allocate a new instance identity and submit a REQUESTED transition to the indicator instance state machine.
7. **Initiate interaction** — only the authorized interaction adapter may perform the permitted MT5 user-interface operation. The workflow itself does not directly manipulate terminal internals.
8. **Record in-progress result** — submit the ATTACHING transition with the interaction command/result reference.
9. **Verify postcondition** — obtain fresh, identity-matched evidence that the intended indicator instance is present on the intended chart/environment and matches the accepted configuration.
10. **Publish final lifecycle transition** — ACTIVE only with positive postcondition evidence; ATTACH_FAILED only with authoritative failure and proof no instance was created; otherwise ATTACHMENT_UNVERIFIED.
11. **Return workflow result** — publish the instance identity, final verified/unknown state, evidence lineage, and any failure reason to application/audit consumers.

No step may be skipped. A click or command dispatch is not proof of attachment.

## 4. Preconditions and stop conditions

The workflow MUST stop before interaction if:
- identity is missing or ambiguous;
- disposition is not current and eligible;
- required parameters are not ACCEPTED;
- chart/environment references do not match;
- authorization or human confirmation is absent, denied, expired, or mismatched;
- interaction capability is unavailable or unverified;
- required evidence cannot be captured or associated with the instance.

On any stop condition, no attach interaction may occur. The workflow returns a typed blocked/failure outcome with the reason and source references.

## 5. Output contract

The workflow returns:
- workflow/request identity;
- selection-result reference;
- indicator and instance identities;
- chart/environment/build references;
- disposition and parameter-validation references;
- authorization and interaction references;
- postcondition evidence reference;
- final lifecycle state or explicit blocked/unknown outcome;
- timestamps and workflow specification version.

The output MUST NOT claim ACTIVE unless the state machine has accepted the evidence-backed ACTIVE transition.

## 6. Failure behavior

- Eligibility revalidation fails: stop before interaction.
- Parameter configuration invalid or stale: stop before interaction.
- Safety authorization denied or unavailable: stop before interaction.
- Interaction fails with authoritative proof no instance exists: ATTACH_FAILED.
- Interaction result is ambiguous or postcondition evidence is unavailable: ATTACHMENT_UNVERIFIED.
- State-machine transition rejected: do not claim state change; preserve prior confirmed state and surface conflict.
- Persistence/audit write fails: stop the workflow and reconcile before retry; do not report success.
- Duplicate workflow command: use idempotency identity and do not create a second instance.

No failure may be silently converted into success or trigger automatic substitution of another indicator.

## 7. Dependency direction and cycle prevention

The selection result is an upstream planning input. The workflow consumes it and publishes a lifecycle result to application/chart/audit consumers. It does not publish runtime state back into the selection operation that produced the request.

Permitted flow:

`eligibility → suitability → minimum-sufficient selection → attachment workflow → instance state machine → verified lifecycle result`

A later analysis cycle may consume a persisted instance-state snapshot as a new, explicitly versioned input. It cannot retroactively influence the earlier selection result.

## 8. Required verification

Tests MUST cover:
- selection result without fresh eligible disposition stops before interaction;
- stale/mismatched environment/build stops before interaction;
- invalid parameter configuration stops before interaction;
- missing/denied/expired authorization stops before interaction;
- command dispatch alone never yields ACTIVE;
- positive identity-matched postcondition yields ACTIVE;
- ambiguous postcondition yields ATTACHMENT_UNVERIFIED;
- authoritative failure yields ATTACH_FAILED only when absence is proven;
- state-machine rejection and persistence failure never report success;
- duplicate command does not create duplicate instances;
- no dependency path from instance state back into the same selection cycle.

## 9. Readiness limitation

This workflow requires typed contracts from 03-contracts, 05-interaction, 06-observation, 07-terminal, 08-chart-state, 12-analysis-tools, and 14-safety. The exact cross-domain fields and error envelope must be contract-tested before implementation. This specification defines orchestration, not a working MT5 attachment implementation.
