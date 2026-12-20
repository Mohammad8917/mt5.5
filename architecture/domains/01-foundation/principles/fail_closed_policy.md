<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0010
FILE_NAME: fail_closed_policy.md
FILE_PATH: architecture/domains/01-foundation/principles/fail_closed_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 01-foundation
SUBDOMAIN: principles
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the cross-project default-deny rule when required identity, authorization, safety, freshness, or validation cannot be established.
SCOPE: Fail-closed decision rule, ambiguity/unknown handling, protected-operation denial, and safe-stop expectations.
OUT_OF_SCOPE: Detailed authorization grant schema, human-confirmation workflow, error reporting, and domain-specific recovery algorithms.
OWNER: 01-foundation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Engineering invariants and foundation architecture constitution only.
FORBIDDEN_DEPENDENCIES: Treating unknown as allow, silently bypassing failed checks, and converting absence of evidence into permission.
DEPENDENCY_DIRECTION: Consumers deny protected operations unless every required authoritative predicate is positively satisfied; 14-safety owns detailed policy and each domain enforces it.
UPSTREAM_DEPENDENCIES: Engineering invariants; foundation architecture constitution.
DOWNSTREAM_CONSUMERS: All protected workflows, 05-interaction, 07-terminal, 14-safety, and validation.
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
DATA_OWNERSHIP: 01-foundation owns the global fail-closed principle. 14-safety owns detailed authorization policy; interaction/terminal own enforcement.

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

# Global Fail-Closed Policy

## 1. Responsibility

This policy defines the cross-project default-deny rule when required identity, authorization, safety, freshness, target, or validation state cannot be established. It does not define detailed grant schemas or domain recovery algorithms.

## 2. Decision rule

A protected operation may proceed only when every required predicate is positively VERIFIED for the exact operation, actor, target, payload, and time window.

- Any explicit failed predicate yields DENY.
- Missing, stale, ambiguous, contradictory, or unverified evidence yields UNKNOWN/BLOCKED.
- UNKNOWN, BLOCKED, timeout, or missing result MUST NOT be converted to ALLOW.
- Absence of a detected problem is not proof of safety.

## 3. No fallback permission

No fallback target, stale authorization, cached success, implicit default, retry, or alternate input path may bypass a failed predicate. A retry is a new operation requiring fresh state and authorization.

## 4. Safe stop

On uncertainty, stop remaining state-changing input, preserve evidence, report a typed failure, and require re-observation/reconciliation before any new operation. Recovery must not erase the original failure.

## 5. MT5.5 non-waivable restrictions

Order-related actions (buy, sell, close, modify, new order, and one-click order execution) are prohibited regardless of authorization, confirmation, or runtime profile. No downstream policy may grant an exception.

Permitted state-changing UI actions still require the 14-safety authorization and human-confirmation rules for the exact action/target/payload.

## 6. Dependency direction

01 global default-deny principle → 14-safety detailed authorization, 05 interaction enforcement, 07 terminal readiness, and all protected workflows

The principle does not depend on the detailed policies or runtime readiness it constrains.

## 7. Required verification

Test missing identity, stale evidence, authorization mismatch, timeout, unknown target, retry denial, safe stop, and unconditional order-action prohibition.

