<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0159
FILE_NAME: terminal_target_binding.md
FILE_PATH: architecture/domains/07-terminal/verification/terminal_target_binding.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 07-terminal
SUBDOMAIN: verification
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the verified binding between an expected terminal generation and the concrete process/window target authorized for subsequent terminal-scoped operations.
SCOPE: Identity-to-target association, generation binding, binding freshness, revalidation triggers, stale-target rejection, and binding revocation semantics.
OUT_OF_SCOPE: Candidate discovery/ranking, identity verification procedure, OS window focus, and process/window handle implementation.
OWNER: 07-terminal
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Verified terminal identity verdict, terminal generation identity, process/window identity contracts, and 04-platform target reference contracts only.
FORBIDDEN_DEPENDENCIES: Binding an unverified or ambiguous target, reusing bindings across generations, executing focus/input, and direct OS process/window APIs.
DEPENDENCY_DIRECTION: Binding accepts only a successful identity verification and associates its generation with platform target references; 05-interaction separately controls focus and input.
UPSTREAM_DEPENDENCIES: Terminal identity verification; terminal generation; process/window identity; 04-platform target reference contracts.
DOWNSTREAM_CONSUMERS: 05-interaction target selection/focus workflows, 06-observation capture target, and 16-application terminal orchestration.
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
DATA_OWNERSHIP: 07-terminal owns verified terminal-target binding and revocation semantics. 04-platform owns raw process/window handles; 05-interaction owns focus/input execution.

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

# Terminal Target Binding Contract


## 1. Responsibility

This contract defines the verified binding between an expected terminal generation and concrete process/window target references for later terminal-scoped interactions. It owns binding, freshness, and revocation semantics; it does not focus windows or dispatch input.

## 2. Binding record

A binding MUST contain:
- binding identity;
- verified terminal identity reference and MATCH verdict;
- exact terminal generation reference;
- opaque process and window target references from 04-platform;
- target observation/evidence references;
- binding timestamp and freshness policy reference;
- binding status and schema version.

The binding must be scoped to one terminal generation and one target incarnation.

## 3. Binding outcomes

Return exactly one:
- `BOUND`: identity is MATCH, generation is current, and target references are positively correlated.
- `UNBOUND`: authoritative evidence establishes that the target does not belong to the expected terminal generation.
- `UNKNOWN`: correlation, freshness, or identity cannot be established.
- `REVOKED`: a previously valid binding is invalidated by a generation/target change.

Only BOUND may be consumed by 05-interaction target selection.

## 4. Revalidation and revocation

Revalidate when process/window identity changes, generation advances, target evidence becomes stale, terminal identity verification changes, or a binding is explicitly revoked. Never reuse a binding across terminal generations.

This contract does not own window focus or input. 05-interaction must verify focus separately immediately before dispatch.

## 5. Failure behavior

Missing identity MATCH, missing generation, ambiguous process/window correlation, stale target evidence, or target-generation mismatch prevents BOUND. A failed verification cannot be converted into a binding by title matching or handle reuse.

## 6. Dependency direction

`terminal identity MATCH + current generation + 04-platform process/window refs → target binding → 05-interaction / 06-observation consumers`

The binding does not execute focus/input or change terminal identity/generation.

## 7. Required verification

Test identity mismatch, generation mismatch, process restart, window recreation, stale evidence, handle reuse, explicit revocation, and no focus/input dispatch from UNBOUND/UNKNOWN/REVOKED.
