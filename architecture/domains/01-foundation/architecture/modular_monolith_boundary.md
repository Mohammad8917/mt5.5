<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0004
FILE_NAME: modular_monolith_boundary.md
FILE_PATH: architecture/domains/01-foundation/architecture/modular_monolith_boundary.md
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
PRIMARY_RESPONSIBILITY: Defines the deployment and process boundary of the product as one modular monolith with independently governed internal domains.
SCOPE: Single deployable/process boundary, in-process module collaboration, internal interface constraints, and criteria for any future extraction decision.
OUT_OF_SCOPE: Domain isolation policy, individual module dependencies, packaging/installer implementation, and microservice deployment design.
OWNER: 01-foundation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved domain map, public contracts, platform constraints, and architecture evolution policy only.
FORBIDDEN_DEPENDENCIES: Unapproved service decomposition, cross-domain database coupling, distributed transport assumptions in core contracts, and deployment-specific domain logic.
DEPENDENCY_DIRECTION: Domains remain independently modular inside one deployment; extraction requires a separate ADR and contract/evidence review.
UPSTREAM_DEPENDENCIES: Domain map; public contracts; platform deployment constraints; architecture evolution policy.
DOWNSTREAM_CONSUMERS: All 18 domains, platform packaging, application composition, and future architecture decisions.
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
DATA_OWNERSHIP: 01-foundation owns the modular-monolith deployment boundary. 04-platform owns packaging/runtime mechanics; domains own internal boundaries.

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

# Modular Monolith Boundary

## 1. Responsibility

This policy defines the deployment and module boundary: one coherent application composed of independently owned modules. It does not define per-domain dependencies, packaging implementation, or microservice deployment.

## 2. Deployment model

The default architecture is a modular monolith with explicit domain boundaries and one application composition root. Domain modules remain separately testable and independently versioned at their public-contract boundaries while being deployed as one coordinated product for each supported platform.

No network service, message broker, remote database, or microservice is introduced without an approved ADR proving a concrete requirement and operational benefit.

## 3. Module isolation

Each domain owns its internal packages, state, invariants, and public ports. Cross-domain calls are in-process contract calls unless an approved future architecture decision changes the transport. The transport must not alter contract semantics.

A shared runtime process does not authorize shared mutable state or private imports.

## 4. Platform evolution

Windows/MT5-specific capabilities remain behind 04-platform and 07-terminal contracts. Future platform targets such as Android require their own platform adapter and compatibility evidence; they do not justify leaking platform checks into domain logic.

## 5. Extraction criteria

A domain may be extracted into a separate process/service only after an ADR defines ownership, network failure semantics, identity/authentication, version compatibility, observability, deployment/rollback, data consistency, and measurable operational need.

## 6. Failure behavior

If a proposed distributed boundary lacks those contracts/evidence, the architecture remains modular-monolith and the extraction proposal is BLOCKED.

## 7. Required verification

Test module boundaries, independent domain tests, no hidden network dependencies, single composition root, and no platform leakage into domain policy.

