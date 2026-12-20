<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0002
FILE_NAME: dependency_direction_rules.md
FILE_PATH: architecture/domains/01-foundation/architecture/dependency_direction_rules.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 01-foundation
SUBDOMAIN: architecture
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the global allowed dependency direction and layer ordering for the modular architecture.
SCOPE: Permitted layer relationships, inward dependency rule, public contract mediation, and prohibited cycles/reversals.
OUT_OF_SCOPE: Per-file dependency lists, concrete imports, and domain-specific interface schemas.
OWNER: 01-foundation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved domain map, canonical public contracts, and foundation architecture constitution only.
FORBIDDEN_DEPENDENCIES: Concrete domain implementation imports across boundaries, circular dependencies, platform leakage into domain core, and UI-to-domain bypasses.
DEPENDENCY_DIRECTION: Dependencies point toward stable inner policy/contracts; outer platform/application/presentation layers implement or consume inner abstractions.
UPSTREAM_DEPENDENCIES: Domain ownership map; public contracts; foundation architecture constitution.
DOWNSTREAM_CONSUMERS: All 18 domains, static architecture validation, and architecture governance.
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
DATA_OWNERSHIP: 01-foundation owns global dependency-direction policy. Each domain owns its local dependency declarations; 18-validation owns conformance checks.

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

# Global Dependency Direction Rules

## 1. Responsibility

This policy defines the global direction and admissibility rules for dependencies among the 18 domains. It does not enumerate every file-level edge or replace each file's explicit dependency declaration.

## 2. Core direction

Dependencies point toward stable policy and public contracts. Implementations and adapters depend inward on contracts; inner policy does not import outer implementation.

The project has these architectural roles:
- 01-foundation: normative engineering/architecture policy; no domain implementation dependencies.
- 03-contracts: stable cross-domain identity, envelope, result, error, evidence, and trace contracts; depends only on foundation policy.
- 04-platform: operating-system/runtime adapters and primitives; depends on foundation and approved public contracts.
- 02-configuration and 14-safety: cross-cutting configuration/safety policies; they may consume foundational/platform/public contracts but must not depend on application or presentation.
- 05–15: bounded domain capabilities and their public contracts; each edge must be explicitly declared by the owning file.
- 16-application: composition/orchestration layer; consumes public domain ports and does not become a dependency of domain logic.
- 17-presentation: outer user-facing layer; consumes application read models and approved domain display references.
- 18-validation: read-only governance/validation layer; inspects policies, contracts, implementation, and evidence but is not imported by runtime domains.

## 3. Cross-domain collaboration

A domain may consume another domain only through an explicitly published public contract owned by the source domain or a neutral contract owner. Private implementation imports, direct shared mutable state, hidden database access, and undocumented callbacks across domains are forbidden.

The persistence layer may implement storage adapters for domain-owned schemas. Domain workflows MUST NOT depend on persistence implementation details. Where a domain needs a repository port, the port belongs to that domain or 03-contracts; 15-persistence implements it. Application orchestration may also call persistence-owned generic ports when no domain-owned port is required.

## 4. Acyclicity

The file-level dependency graph MUST be a directed acyclic graph. Every edge must be traceable to an exact public contract and declared in the consumer file. A dependency cycle is an architecture failure; it cannot be waived by describing it as a runtime-only relationship.

## 5. Composition and presentation

16-application is the only composition root for domain services and platform adapters. 17-presentation may compose views but cannot construct private domain services or bypass 16. No domain imports 16, 17, or 18.

## 6. Enforcement

Every file declares allowed and forbidden dependencies. 18-validation compares declarations with actual references and checks the complete graph. Missing/truncated tree evidence or unresolved edges produce BLOCKED, not PASS.

## 7. Required verification

Test inward dependency direction, public-contract mediation, forbidden private imports, application/presentation isolation, persistence-port ownership, and cycle detection.

