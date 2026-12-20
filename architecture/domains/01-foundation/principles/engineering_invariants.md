<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0009
FILE_NAME: engineering_invariants.md
FILE_PATH: architecture/domains/01-foundation/principles/engineering_invariants.md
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
PRIMARY_RESPONSIBILITY: Defines the authoritative set of non-negotiable cross-project engineering invariants that every domain and lifecycle must preserve.
SCOPE: Project-wide invariants, applicability, precedence over local design choices, and requirement that domain contracts may strengthen but never weaken them.
OUT_OF_SCOPE: Specific fail-closed rules, no-silent-failure details, domain algorithms, and enforcement mechanisms.
OWNER: 01-foundation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved architecture constitution and ratified ADRs only.
FORBIDDEN_DEPENDENCIES: Contradictory local rules, implicit exceptions, and weakening an invariant through domain-specific interpretation.
DEPENDENCY_DIRECTION: All domain rules and implementations conform to this invariant set; specialized policies refine but cannot override it.
UPSTREAM_DEPENDENCIES: Architecture constitution; ratified ADRs; governance decisions.
DOWNSTREAM_CONSUMERS: All 18 domains, quality/security policies, architecture validation, and change-control review.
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
DATA_OWNERSHIP: 01-foundation owns authoritative cross-project engineering invariants. Domain owners implement them; 18-validation verifies conformance.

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

# Cross-Project Engineering Invariants

## 1. Responsibility

This document defines non-negotiable engineering invariants for MT5.5. Specialized policies may strengthen these invariants but may not weaken or override them.

## 2. Architecture and ownership

- Every file has exactly one primary responsibility and one accountable owner.
- Every capability, canonical data concept, and contract has one exclusive owner.
- Cross-domain collaboration uses public, versioned contracts.
- The file-level dependency graph is acyclic.
- Inner domains never depend on application, presentation, or validation implementations.
- No shared mutable state or private cross-domain imports.

## 3. Type and contract safety

- Inputs, outputs, preconditions, postconditions, errors, and compatibility behavior are explicit.
- Unknown, missing, stale, ambiguous, or unverified values remain distinguishable.
- No implicit coercion, fabricated default, silent fallback, or success inferred from dispatch.
- Persisted records and accepted evidence are immutable; correction creates a new version with lineage.

## 4. Fail-closed and failure visibility

Protected operations are denied unless every required identity, authorization, freshness, target, and safety predicate is positively verified. UNKNOWN is never ALLOW. Every operation returns an explicit result; failures remain observable and traceable.

## 5. MT5.5 operating boundary

MT5 interaction is visual/UI-mediated through approved platform adapters. Direct MT5 Python API use, MQL5 bridge use, and external market-data injection are prohibited unless a new approved ADR explicitly changes this invariant.

The system is an analysis/observation/drawing assistant, not an automated order executor:
- automated order execution remains disabled;
- human confirmation is required for permitted state-changing UI actions;
- buy, sell, close, modify, new-order, and one-click order actions are prohibited;
- no authorization grant may override the prohibited-order policy.

## 6. Evidence and privacy

Every engineering or operational claim must be supported by evidence appropriate to that claim. Evidence requires source identity, provenance, freshness, integrity, and independent review where required. Sensitive account/credential data is minimized and redacted.

## 7. Runtime compatibility

The supported Python range begins at 3.13 and extends through the latest stable supported release under 01/04 policy. Python 3.12 is unsupported. Runtime support claims require exact-version verification evidence.

## 8. Change control

Architecture, security, safety, contract, and compatibility changes require accountable ownership, impact analysis, and approved ADR/change control. No unresolved assumption may be presented as a verified fact.

## 9. Required verification

18-validation must verify ownership, dependency acyclicity, contract completeness, fail-closed behavior, MT5 order prohibition, privacy/evidence controls, and Python support policy.

