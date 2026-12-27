<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0122
FILE_NAME: post_action_capture_verification.md
FILE_PATH: architecture/domains/05-interaction/verification/post_action_capture_verification.md
FILE_VERSION: 0.2.2
FILE_TYPE: Markdown
DOMAIN: 05-interaction
SUBDOMAIN: verification
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the interaction workflow for obtaining fresh visual evidence after an action and evaluating it against the declared postcondition.
SCOPE: Orchestration sequence that requests and correlates admissible post-action evidence with a declared interaction action and its postconditions.
OUT_OF_SCOPE: Capture implementation and evidence storage; common verdict vocabulary; action-specific predicate definitions; chart/drawing state semantics.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Interaction postcondition contract, 06-observation capture/provenance/freshness, 07-terminal target binding, and 08-chart verification interfaces only.
FORBIDDEN_DEPENDENCIES: Reusing pre-action frames as proof, accepting stale/invalid captures, direct screen APIs, and interpreting market semantics.
DEPENDENCY_DIRECTION: Requests fresh evidence through 06-observation and evaluates action-specific observable outcomes; source state owners retain semantic authority.
UPSTREAM_DEPENDENCIES: Interaction postcondition contract; 06-observation capture/evidence/freshness/integrity; 07-terminal target binding; 08-chart state verification.
DOWNSTREAM_CONSUMERS: All interaction workflows, 13-drawing reconciliation handoff, and 16-application workflow results.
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
DATA_OWNERSHIP: 05-interaction owns evidence-request orchestration and correlation only. 06-observation owns capture request/admission and evidence provenance/freshness/integrity; 04-platform owns raw capture; 15-persistence owns durable storage; 14-safety owns retention/privacy; source domains own predicates.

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

## Normative post-action evidence workflow

1. This document owns orchestration and correlation of post-action evidence requests with action identity, target identity, declared postconditions, and evaluation handoff.
2. 06-observation owns capture-request contracts, frame provenance, timestamp/freshness admission, and pre-processing integrity verdicts; 04-platform owns raw frame acquisition primitives; 15-persistence owns durable storage/integrity; 14-safety owns privacy and retention constraints. This workflow MUST request evidence through those canonical boundaries and MUST NOT implement an alternate capture or storage path.
3. Evidence MUST be acquired after the action dispatch boundary and carry a trustworthy temporal relation proving it is post-action. A pre-action frame MUST NOT be relabeled as post-action evidence.
4. The workflow MUST bind each evidence request to exact action/request ID, target ID, chart/window generation where applicable, required region/scope, and declared postcondition set.
5. Evidence admission MUST consume the capture subsystem's integrity/freshness verdict. This workflow MUST NOT redefine freshness thresholds or upgrade rejected/unknown evidence.
6. Acquisition failure, timeout, target loss, generation change, partial coverage, or correlation mismatch MUST remain explicit incomplete/unknown reasons.
7. Admitted evidence references MUST be handed to the relevant domain predicate evaluator, then mapped through the common interaction postcondition contract. This workflow MUST NOT implement domain-specific predicates.
8. Retries MUST distinguish evidence-acquisition retry from repeated action dispatch. Re-dispatch requires the action workflow's own retry/idempotency authorization.
9. An auditable chain MUST link action request, capture request, evidence artifact, domain evaluation, and final common verdict.

## Acceptance criteria

- Evidence is proven post-action and bound to exact target/action.
- Pre-action or stale evidence is never accepted as post-action proof.
- Capture implementation and raw evidence provenance remain delegated to observation.
- Target/generation mismatch and partial capture produce explicit unknown outcomes.
- Retrying capture cannot silently re-dispatch the original action.
- Domain evaluators retain sole ownership of postcondition semantics.
