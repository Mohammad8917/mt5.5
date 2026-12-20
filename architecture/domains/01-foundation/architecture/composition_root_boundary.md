<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0001
FILE_NAME: composition_root_boundary.md
FILE_PATH: architecture/domains/01-foundation/architecture/composition_root_boundary.md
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
PRIMARY_RESPONSIBILITY: Defines the single authoritative composition-root boundary where application dependencies and platform/domain adapters are assembled.
SCOPE: Composition-root location, allowed construction/binding responsibilities, startup assembly order, and prohibition on business logic in composition.
OUT_OF_SCOPE: Domain use-case logic, concrete service behavior, dependency-injection framework selection, and runtime lifecycle policy.
OWNER: 01-foundation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved public ports/contracts, platform adapter interfaces, and domain ownership declarations only.
FORBIDDEN_DEPENDENCIES: Domain-private implementation imports outside approved assembly, business decisions, hidden service locators, and multiple competing composition roots.
DEPENDENCY_DIRECTION: Composition root is the outermost assembly point; all services depend inward on public interfaces and never on the composition root.
UPSTREAM_DEPENDENCIES: Public domain/application ports; platform adapter contracts; domain ownership map.
DOWNSTREAM_CONSUMERS: 16-application runtime bootstrap/composition root and all application entrypoints.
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
DATA_OWNERSHIP: 01-foundation owns the normative composition-root boundary. 16-application owns the concrete composition implementation; domains own their services.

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

# Composition Root Boundary

## 1. Responsibility

This policy defines where concrete application dependencies are assembled. It does not define domain use cases, dependency-injection framework choice, or platform lifecycle behavior.

## 2. Single composition root

16-application owns the composition root for runtime domain services and platform adapters. It resolves approved public ports, constructs implementations, and supplies explicit dependencies at startup.

No domain module may import the composition root, locate services through a global service locator, or instantiate private implementations owned by another domain.

## 3. Dependency injection

Dependencies are explicit constructor/factory inputs typed against public contracts. Composition must be deterministic and versioned. Test composition may substitute approved test adapters without changing domain contracts.

The composition root does not contain business rules, analysis algorithms, safety decisions, or persistence semantics.

## 4. Presentation separation

17-presentation consumes the public application presentation/read interfaces. It may compose views and view models but cannot create or access private domain services. UI events return through typed 03 command/query envelopes and 16-application.

## 5. Platform separation

04-platform owns native OS adapters. 16-application selects and wires approved adapters; domain logic does not call Windows/MT5 APIs directly.

## 6. Failure behavior

Missing required adapter, duplicate binding, incompatible contract version, or unresolved dependency prevents application readiness. No fallback to a private implementation or service locator is permitted.

## 7. Dependency direction

domain public ports + 04 platform adapter contracts → 16 composition root → runtime services; 17 presentation consumes public application interfaces

The composition root is always an outer consumer, never an upstream dependency.

## 8. Required verification

Test single composition root, explicit dependency binding, missing/duplicate adapter, incompatible version, test substitution, and absence of domain imports from 16/17.

