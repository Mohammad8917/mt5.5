<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0288
FILE_NAME: indicator_instance_state_machine.md
FILE_PATH: architecture/domains/12-analysis-tools/lifecycle/indicator_instance_state_machine.md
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
PRIMARY_RESPONSIBILITY: Defines the state machine for one indicator instance from selection/attachment through active, failed, detached, and retired states.
SCOPE: Instance identity, lifecycle states, legal transitions, and state consistency invariants.
OUT_OF_SCOPE: Indicator attachment workflow, visibility preferences, and indicator calculation internals.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Stable indicator and instance identity references, approved availability/disposition result, accepted parameter configuration, chart identity/state references, and interaction/postcondition evidence contracts only.
FORBIDDEN_DEPENDENCIES: Indicator calculation implementation, market-analysis rules, order execution, and direct ownership of chart subwindow layout.
DEPENDENCY_DIRECTION: Lifecycle workflows request state transitions; this state machine validates legal transitions and publishes immutable instance-state revisions. Selection precedes lifecycle and MUST NOT depend on the resulting state in the same decision cycle.
UPSTREAM_DEPENDENCIES: Approved indicator catalog, availability, parameter, and chart interaction contracts.
DOWNSTREAM_CONSUMERS: Indicator attachment/removal workflows, application orchestration, chart-state consumers, and persistence/audit consumers. Suitability and selection are not consumers of mutable instance state in the same selection cycle.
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

# Indicator Instance State Machine Contract

## 1. Responsibility

This contract defines the identity, states, legal transitions, and invariants for one indicator attachment instance. It is the authoritative owner of the lifecycle state semantics for that instance.

It does not define the attachment interaction sequence, parameter schema, indicator calculation, visibility preference, chart layout, or terminal UI adapter. The attachment workflow requests transitions; the state machine validates and records them.

## 2. Identity separation

The following identities are distinct and MUST NOT be substituted for one another:
- `indicator_id`: identifies the indicator concept in the catalog/source domain;
- `instance_id`: identifies one particular attachment instance;
- `chart_ref`: identifies the chart on which the instance is intended to exist;
- `terminal_environment_ref`: identifies the MT5 environment;
- `configuration_ref`: identifies the accepted immutable parameter configuration.

An instance identity is unique for one attachment lifecycle and is never reused for a later attachment, even if the same indicator is attached again to the same chart. The exact serialized identifier format is governed by the shared stable-identifier contract; the domain owns its meaning and uniqueness scope.

## 3. State vocabulary

Each instance MUST be in exactly one of these states:

| State | Meaning |
|---|---|
| REQUESTED | A validated attach request has been accepted for lifecycle processing; no attached instance is yet proven. |
| ATTACHING | The attach workflow has initiated the platform interaction; attachment is not yet confirmed. |
| ACTIVE | Post-attach evidence confirms the intended indicator instance is present on the intended chart/environment and its identity/configuration match. |
| ATTACH_FAILED | Authoritative evidence confirms the attach operation failed and no active instance was created by that attempt. |
| ATTACHMENT_UNVERIFIED | An attach attempt occurred, but available evidence cannot establish whether the intended instance became active. |
| DETACHING | A removal request has been accepted and removal interaction is in progress; absence is not yet confirmed. |
| DETACHED | Post-removal evidence confirms that this exact instance is absent from the intended chart/environment. |
| REMOVAL_UNVERIFIED | Removal was attempted, but evidence cannot establish whether this exact instance remains. |
| RETIRED | The lifecycle record is closed after a verified detached state; the record remains available for audit and is not reusable. |
| STATE_UNKNOWN | Current state cannot be established because required observation is unavailable, stale, conflicting, or mismatched. |

A hidden or non-visible indicator remains an instance in its existing lifecycle state. Visibility is an independent attribute governed by the visibility lifecycle policy; hiding does not mean detached.

## 4. Legal transitions

Permitted transitions are:

- `REQUESTED → ATTACHING`
- `ATTACHING → ACTIVE` only with successful post-attach evidence
- `ATTACHING → ATTACH_FAILED` only with authoritative failure evidence and proof that no instance was created
- `ATTACHING → ATTACHMENT_UNVERIFIED` when the outcome cannot be proven
- `ATTACHMENT_UNVERIFIED → ACTIVE` only after a fresh, identity-matched observation proves presence
- `ATTACHMENT_UNVERIFIED → ATTACH_FAILED` only after authoritative evidence proves no instance exists and the attempt failed
- `ACTIVE → DETACHING` after an authorized removal request
- `DETACHING → DETACHED` only with post-removal evidence proving this exact instance is absent
- `DETACHING → REMOVAL_UNVERIFIED` when removal outcome cannot be established
- `REMOVAL_UNVERIFIED → DETACHED` only after fresh evidence proves absence
- `REMOVAL_UNVERIFIED → ACTIVE` only after fresh evidence proves the same instance remains active
- `DETACHED → RETIRED` after the lifecycle record is closed
- `STATE_UNKNOWN → ACTIVE` only with fresh, positive, identity-matched evidence
- `STATE_UNKNOWN → DETACHED` only with fresh, positive evidence that the exact instance is absent
- `STATE_UNKNOWN → ATTACHMENT_UNVERIFIED` only when an identified pending attach attempt remains unresolved
- `STATE_UNKNOWN → REMOVAL_UNVERIFIED` only when an identified pending removal attempt remains unresolved

Any observation that cannot establish a legal transition moves the recorded knowledge state to `STATE_UNKNOWN` or retains the prior state with an explicit stale/unknown observation marker; it MUST NOT fabricate a successful transition.

No transition may skip postcondition verification. Direct transitions from REQUESTED to ACTIVE, ATTACHING to DETACHED, or ATTACH_FAILED to ACTIVE are forbidden.

## 5. Transition evidence

Every transition MUST record:
- instance identity and previous revision;
- requested transition and resulting state;
- event/command identity;
- chart and terminal-environment references;
- indicator identity and configuration reference;
- observation/evidence references used to justify the transition;
- transition timestamp;
- actor/workflow identity;
- state-machine specification version;
- reason code and any failure reference.

A transition to ACTIVE requires positive, fresh, identity-matched post-attach evidence. A transition to DETACHED requires positive evidence that the same instance is absent. A click, keystroke, command dispatch, timeout, or lack of visible response alone is not proof of either state.

## 6. State invariants

- Exactly one current state exists per instance revision.
- State transitions are append-only and revisioned; historical revisions are not overwritten.
- The same instance ID cannot identify two indicator identities, charts, environments, or configurations.
- An instance ID is never reused after ATTACH_FAILED, DETACHED, or RETIRED.
- ACTIVE requires successful postcondition evidence.
- DETACHED requires successful post-removal evidence.
- ATTACHMENT_UNVERIFIED and REMOVAL_UNVERIFIED are not success states.
- STATE_UNKNOWN is never interpreted as ACTIVE or DETACHED.
- STATE_UNKNOWN may be resolved only by fresh evidence supporting a legal transition; elapsed time, missing UI elements, or a retry command alone cannot resolve it.
- A hidden instance remains attached unless removal is independently verified.
- A state transition cannot alter catalog metadata or parameter schema.
- The state machine cannot authorize an attach/remove operation; authorization is owned by the relevant safety and interaction contracts.

## 7. Inputs and outputs

**Inputs**
- validated lifecycle request from the attachment/removal workflow;
- stable indicator, instance, chart, environment, and configuration references;
- current instance-state revision;
- transition evidence and postcondition references;
- applicable authorization/interaction outcome references.

**Outputs**
- accepted or rejected transition decision;
- new immutable instance-state revision when transition is accepted;
- explicit reason/error when transition is rejected or evidence is insufficient;
- audit lineage linking prior revision and evidence.

A rejected transition MUST leave the last confirmed state intact and record the rejection. An uncertain observation MUST NOT be represented as a successful state change.

## 8. Concurrency and idempotency

Transitions MUST use compare-and-swap or an equivalent revision precondition so two concurrent workflows cannot silently overwrite one another. A transition command MUST be idempotently identifiable; duplicate delivery of the same command must not create duplicate state revisions or duplicate instance identities.

A stale revision causes a conflict result and requires re-observation/reconciliation. The state machine MUST NOT resolve concurrent conflicting transitions by last-write-wins.

## 9. Failure behavior

- Missing identity or revision: reject transition.
- Evidence identity/scope mismatch: reject transition.
- Stale or conflicting evidence: do not advance to ACTIVE or DETACHED.
- Attach attempt with unknown outcome: ATTACHMENT_UNVERIFIED, not ACTIVE or ATTACH_FAILED.
- Removal attempt with unknown outcome: REMOVAL_UNVERIFIED, not DETACHED.
- Persistence failure: no transition may be reported as committed; caller must stop and reconcile before retrying.
- Illegal transition: reject and preserve prior confirmed state.
- Observation failure: record STATE_UNKNOWN or an explicit unknown-observation marker; never infer absence.

## 10. Dependency direction and cycle prevention

The state machine consumes lifecycle requests and evidence; it publishes state revisions to application, chart-state, and audit consumers. Selection is an upstream planning decision and MUST NOT consume the state produced by the same selection/attachment cycle.

Permitted flow:

`eligible disposition → suitability → minimum-sufficient selection → attach workflow → instance state machine → verified instance state`

A later analysis cycle may consume a prior instance-state snapshot if its context explicitly references that snapshot. This is a new, versioned analysis input, not a reverse dependency in the original selection cycle.

## 11. Required verification

Tests MUST prove:
- all legal transitions and all forbidden transitions;
- ACTIVE requires positive post-attach evidence;
- DETACHED requires positive post-removal evidence;
- unknown outcomes never become success;
- hidden does not mean detached;
- instance identity is distinct from catalog identity;
- instance ID is not reused;
- stale revision conflicts are rejected;
- duplicate commands are idempotent;
- concurrent transitions cannot overwrite each other;
- persistence failure does not report a committed transition;
- every transition preserves evidence lineage.

## 12. Readiness limitation

The stable-identifier representation, chart identity, terminal-environment identity, evidence-reference, authorization, interaction-result, and persistence contracts must be typed and cross-tested by their owning domains. This specification defines state semantics but does not claim that the lifecycle is implemented or operational.
