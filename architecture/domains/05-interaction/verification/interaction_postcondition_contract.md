<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0121
FILE_NAME: interaction_postcondition_contract.md
FILE_PATH: architecture/domains/05-interaction/verification/interaction_postcondition_contract.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 05-interaction
SUBDOMAIN: verification
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the common contract for observable postconditions and completion verdicts of interaction actions.
SCOPE: Required postcondition declaration, evidence reference requirements, success/failure/unknown verdict semantics, and no-assumed-success rule.
OUT_OF_SCOPE: Action-specific postcondition definitions, capture acquisition workflow, and domain business-state verification.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Canonical interaction/action contracts, 06-observation evidence references, 07-terminal target binding, and 08-chart state verification contracts only.
FORBIDDEN_DEPENDENCIES: Declaring success without fresh evidence, changing source state, implementing capture, and market-analysis interpretation.
DEPENDENCY_DIRECTION: Action-specific workflows declare their expected outcomes and the verification flow evaluates them against fresh evidence using this common contract.
UPSTREAM_DEPENDENCIES: 03-contracts action identity/result contracts; 06-observation capture/evidence contracts; 07-terminal target binding; 08-chart verification.
DOWNSTREAM_CONSUMERS: All navigation/drawing/focus workflows, 16-application orchestration, and validation.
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
DATA_OWNERSHIP: 05-interaction owns the common interaction postcondition contract. Source domains own their state semantics; 06-observation owns evidence capture.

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

# Interaction Postcondition Contract

## 1. Responsibility

This contract defines the common semantics for deciding whether an interaction action's intended postcondition has been observed. It does not define action-specific business outcomes or acquire screenshots.

## 2. Required inputs

Inputs are:
- exact action-intent and authorized-action references;
- selected target-window and terminal-generation references;
- declared action-specific expected postcondition;
- pre-action state/evidence reference;
- post-action 06-observation frame/evidence reference;
- relevant 07-terminal or 08-chart state verification result;
- capture freshness/integrity and provenance verdicts.

## 3. Verdicts

Return exactly one:
- VERIFIED: fresh, integrity-checked evidence proves the declared postcondition for the exact target/generation.
- NOT_VERIFIED: fresh evidence proves the postcondition did not occur or the target state contradicts it.
- UNKNOWN: evidence is missing, stale, ambiguous, mismatched, or insufficient.
- NOT_APPLICABLE: the action has no observable state-changing postcondition and its contract explicitly declares that fact.

Dispatch acceptance, absence of an error, elapsed delay, or a successful focus request MUST NOT be treated as postcondition proof.

## 4. Evidence binding

The verdict retains action ID, target/generation, pre/post evidence references, verification method/version, capture freshness, and reason codes. Evidence from a different target, chart generation, or action cannot satisfy the postcondition.

## 5. Failure behavior

If post-action capture fails or evidence is stale/ambiguous, the result is UNKNOWN. The workflow MUST NOT retry a potentially state-changing action until the current state has been re-observed and reconciled.

## 6. Dependency direction

action intent + target + pre-state + 06-observation evidence + 07/08 verification → postcondition verdict → 05 workflow / 16-application orchestration

This contract does not depend on action dispatch implementation or market-analysis interpretation.

## 7. Required verification

Test verified success, verified non-occurrence, stale capture, wrong target/generation, missing pre-state, capture failure, and no success inference from dispatch acceptance.

