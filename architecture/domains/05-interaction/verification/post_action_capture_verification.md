<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0122
FILE_NAME: post_action_capture_verification.md
FILE_PATH: architecture/domains/05-interaction/verification/post_action_capture_verification.md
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
PRIMARY_RESPONSIBILITY: Defines the interaction workflow for obtaining fresh visual evidence after an action and evaluating it against the declared postcondition.
SCOPE: Post-action capture request, target/region binding, freshness/integrity admission, evidence correlation, and verified/unverified outcome.
OUT_OF_SCOPE: Screen capture implementation, OCR semantics, common postcondition schema, and business-state reconciliation.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 05 interaction postcondition contract, 06-observation capture/provenance/freshness/integrity, 07-terminal target binding, 08-chart state verification, and 13-drawing postcondition evidence where applicable only.
FORBIDDEN_DEPENDENCIES: Reusing pre-action frames as proof, accepting stale/invalid captures, direct screen APIs, and interpreting market semantics.
DEPENDENCY_DIRECTION: Requests fresh evidence through 06-observation and evaluates action-specific observable outcomes; source state owners retain semantic authority.
UPSTREAM_DEPENDENCIES: 05 interaction postcondition contract; 06-observation capture/evidence/freshness/integrity; 07-terminal target binding; 08-chart state verification; 13-drawing postcondition evidence where applicable.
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
DATA_OWNERSHIP: 05-interaction owns post-action verification sequencing and correlation. 06-observation owns capture/evidence; 08-chart/13-drawing own domain-specific state verification.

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

# Post-Action Capture and Verification Workflow

## 1. Responsibility

This workflow obtains and correlates fresh visual evidence after an interaction and submits it to the relevant state owner for postcondition evaluation. It does not implement screen capture or own market/chart/drawing semantics.

## 2. Required inputs

Inputs are exact action/proposal ID, dispatch completion boundary, selected target/window and terminal generation, declared postcondition, pre-action evidence reference, required capture region/coverage, and owning-domain verification contract.

## 3. Capture protocol

1. Confirm the input sequence has terminated or been cancelled.
2. Revalidate exact target/window/terminal generation through 07-terminal.
3. Request a new capture through 06-observation with a capture boundary after the dispatch result.
4. Validate capture provenance, integrity, freshness, and required region coverage.
5. Reject any frame captured before the action or from a different target/generation.
6. Correlate the fresh evidence with the exact action and pre-action state.
7. Submit the evidence to 08-chart, 13-drawing, or the appropriate owning domain.
8. Apply the common 05 interaction postcondition verdict semantics.

## 4. Verification outcomes

Return VERIFIED, NOT_VERIFIED, or UNKNOWN with evidence references and reason codes. VERIFIED requires positive evidence from the owning domain; a fresh screenshot alone is not automatically proof.

## 5. Failure behavior

Capture failure, stale/invalid evidence, wrong target, incomplete region coverage, or unavailable domain verifier yields UNKNOWN. The workflow MUST NOT reuse pre-action frames or infer success from dispatch acceptance.

## 6. Dependency direction

interaction result + 07 target + 06 fresh capture + owning-domain verifier → postcondition verdict → interaction workflow / 16 application

This workflow does not depend on the actions it verifies.

## 7. Required verification

Test post-action capture boundary, stale pre-action frame rejection, target mismatch, incomplete viewport, evidence integrity failure, owning-domain UNKNOWN, and dispatch-success-not-equal-postcondition.

