<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0289
FILE_NAME: indicator_removal_verification.md
FILE_PATH: architecture/domains/12-analysis-tools/lifecycle/indicator_removal_verification.md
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
PRIMARY_RESPONSIBILITY: Defines verification requirements for confirming that a requested indicator removal actually occurred.
SCOPE: Removal target identity, expected post-removal evidence, residual-instance detection, and verified/unverified outcome.
OUT_OF_SCOPE: Indicator removal interaction sequence, instance lifecycle state machine, and chart UI adapter implementation.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Indicator instance identity/state revision, chart/environment identity, 06-observation evidence and provenance, and interaction-result contracts only.
FORBIDDEN_DEPENDENCIES: Indicator calculation implementation, market-analysis rules, order execution, and direct ownership of chart subwindow layout.
DEPENDENCY_DIRECTION: Removal workflow produces an interaction result; this contract verifies the postcondition and publishes evidence to the indicator instance state machine. It does not execute removal or own lifecycle transitions.
UPSTREAM_DEPENDENCIES: Indicator instance state machine; chart/environment identity; interaction result; 06-observation evidence/provenance.
DOWNSTREAM_CONSUMERS: Indicator instance state machine, application orchestration, and audit/persistence consumers. Selection is not a consumer in the same decision cycle.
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
DATA_OWNERSHIP: This file owns removal postcondition verification semantics. The instance state machine owns lifecycle state; 06-observation owns evidence artifacts; interaction owns action results.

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

# Indicator Removal Postcondition Verification Contract


## 1. Responsibility

This contract verifies whether a requested removal actually removed the exact indicator instance from the intended chart/environment. It owns removal postcondition evidence and the verification outcome only.

It does not initiate removal, authorize interaction, mutate instance state, or decide whether other instances of the same indicator should remain.

## 2. Required inputs

The verifier requires the exact instance identity, indicator identity, chart/environment references, prior instance-state revision, removal interaction result, and fresh post-removal observation/evidence references. All references must describe the same instance and scope.

## 3. Verification outcomes

Return exactly one:
- `VERIFIED_REMOVED`: positive evidence establishes that this exact instance is absent from the intended chart/environment.
- `STILL_PRESENT`: positive evidence establishes that this exact instance remains.
- `UNKNOWN`: evidence is missing, stale, conflicting, ambiguous, or cannot distinguish this instance from another instance of the same indicator.

The absence of a matching visible label is not sufficient unless the observation contract proves that the relevant chart surface was completely and correctly examined.

## 4. Identity and residual-instance rules

Verification is by instance identity and associated chart/environment scope, not by indicator display name alone. If another instance of the same indicator remains, that does not prove the target instance remains. Conversely, seeing one instance with the same name does not prove the target instance remains unless identity can be matched.

If the platform does not expose a stable runtime instance identity, the verifier must use the approved interaction/evidence correlation contract. If exact correlation is impossible, the outcome is UNKNOWN.

## 5. Output and failure behavior

Output an immutable verification record containing target instance identity, prior state revision, interaction result reference, evidence references, outcome, reason codes, and verification time.

Missing or mismatched identity, stale evidence, incomplete chart observation, or ambiguous same-name instances produce UNKNOWN. Evidence proving the target remains produces STILL_PRESENT. Only VERIFIED_REMOVED may support a DETACHED transition in the state machine. Timeout, click success, or missing screenshot must never produce VERIFIED_REMOVED.

## 6. Dependency direction

`removal interaction result + exact instance identity + post-removal observation → removal verification → instance state machine`

This verifier does not call removal actions and does not update the state machine directly; it publishes evidence for the owning state-transition workflow.

## 7. Required verification

Test exact target absent, exact target still present, same-name different instance remains, ambiguous instance correlation, stale/incomplete evidence, failed interaction, and proof that only VERIFIED_REMOVED supports DETACHED.
