<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0012
FILE_NAME: quality_gate_policy.md
FILE_PATH: architecture/domains/01-foundation/quality/quality_gate_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 01-foundation
SUBDOMAIN: quality
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the mandatory quality dimensions and acceptance thresholds that changes must satisfy before engineering acceptance or promotion.
SCOPE: Required quality dimensions, mandatory gate classes, threshold governance, waiver constraints, and criteria ownership.
OUT_OF_SCOPE: CI workflow execution, validator implementation, GitHub branch rules, and quality verdict aggregation mechanics.
OWNER: 01-foundation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Engineering invariants, verification evidence policy, technical-debt policy, and change-control policy only.
FORBIDDEN_DEPENDENCIES: Passing with missing/stale evidence, waiving safety/security gates through ordinary debt acceptance, and implementing CI details here.
DEPENDENCY_DIRECTION: Foundation defines criteria and waiver limits; 18-validation evaluates/aggregates results; repository automation enforces merge/promotion controls.
UPSTREAM_DEPENDENCIES: Engineering invariants; verification evidence policy; technical-debt/change-control policies.
DOWNSTREAM_CONSUMERS: 18-validation quality gate enforcement, CI/package release, and all domain quality owners.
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
DATA_OWNERSHIP: 01-foundation owns normative quality criteria and waiver policy. 18-validation owns gate evaluation mechanics; CI/repository admins own enforcement.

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


# Engineering Quality Gate Policy

## 1. Responsibility and authority

This policy owns the project-wide quality dimensions, mandatory gate classes, acceptance semantics, and non-waivable exception boundaries. It does not execute checks, implement validators, configure repository protections, or issue release approval.

Domain owners define domain-specific criteria within these boundaries. 18-validation evaluates the authoritative criteria and aggregates results. Repository automation enforces the resulting merge/promotion controls.

## 2. Quality dimensions

A change is evaluated against every applicable mandatory dimension:

- architecture: exclusive ownership, single responsibility, declared public dependencies, acyclic dependency graph, and approved architecture decisions;
- contracts: typed inputs/outputs, preconditions, postconditions, stable errors, invariants, and compatibility/deprecation behavior;
- correctness: required unit, integration, contract, regression, negative, and edge-case verification appropriate to the changed behavior;
- safety and security: authorization, human confirmation, prohibited-action boundaries, secure handling of credentials/data, and fail-closed behavior;
- evidence: provenance, integrity, freshness, completeness, reproducibility, and independent review where required;
- persistence and recovery: transaction, atomicity, integrity, retention, and recovery guarantees where the change affects durable state;
- platform and compatibility: supported Python/platform/MT5 target declarations and evidence for each claimed supported target;
- operability: failure visibility, diagnostics, resource lifecycle, and recovery behavior;
- documentation and traceability: requirements, contracts, ADRs, tests, risks, and ownership references remain consistent.

A dimension may be marked NOT_APPLICABLE only by an explicit, recorded scope decision from its accountable criterion owner. Absence of a test, requirement, implementation, or evidence is not proof of non-applicability.

## 3. Gate classes and result semantics

Each criterion is declared as MANDATORY or CONDITIONAL by its accountable owner before evaluation. Conditional criteria become mandatory when their documented trigger applies. A criterion without an owner, objective pass condition, or version is BLOCKED.

Each gate result is bound to the repository, exact commit/tree baseline, criterion and validator versions, evidence references, and evaluation time. Valid outcomes are PASS, FAIL, BLOCKED, UNKNOWN, and NOT_APPLICABLE.

- PASS requires all mandatory assertions to be positively verified by current evidence.
- FAIL means valid evidence demonstrates a mandatory criterion is violated.
- BLOCKED means required implementation, test, decision, input, or evidence is absent or not yet available.
- UNKNOWN means evidence is ambiguous, stale, contradictory, or cannot be trusted.
- NOT_APPLICABLE requires the approved scope decision described above.

Only PASS satisfies a mandatory gate. BLOCKED and UNKNOWN never degrade to PASS.

## 4. Evidence and freshness

Evidence must identify its source, producer, target/baseline, capture or execution context, timestamp, provenance, and integrity status. The evidence must directly support the criterion being evaluated.

A result is invalidated when a relevant source file, contract, dependency, configuration, target, criterion, validator, or evidence artifact changes. Re-evaluation must use the new exact baseline. A prior PASS is not transferable to a different baseline or version without an explicit compatibility rule and fresh evidence.

A screenshot or log proves only the facts observable within its recorded scope. A digest alone proves byte consistency only relative to a trusted expected digest; it does not independently prove authenticity.

## 5. Exception governance

An exception is a temporary, explicit, auditable disposition for a waivable mandatory criterion. It is not a PASS and does not erase the underlying failure or blocker.

An exception record MUST identify the exact criterion/gate, repository and baseline, affected scope, rationale, risk and impact, compensating controls, accountable criterion owner, authorized approval reference, start and expiry/review condition, and closure evidence. It must be scoped and time-bounded. The approval authority must be established by the repository's approved governance policy; this document does not invent a role or grant self-approval authority.

If the authorized approver or governing approval procedure cannot be established, the exception is BLOCKED and cannot satisfy the gate. Expired, broadened, baseline-mismatched, or unsupported exceptions are invalid. Renewal requires a new recorded decision.

No exception may waive or override:
- prohibited MT5 order actions or the prohibition on automated order execution;
- human-confirmation and authorization invariants;
- fail-closed requirements for unknown, missing, stale, or unverifiable state;
- evidence-integrity and provenance requirements;
- applicable privacy, security, or legal obligations.

No exception can grant release, deployment, or trading authorization.

## 6. Ownership and dependency direction

01-foundation owns this normative policy and the project-wide exception boundaries. Domain owners own their criteria and scope decisions. 18-validation owns read-only evaluation and gate aggregation. CI/repository administration owns automation and branch enforcement. 16-application may consume readiness results but cannot redefine criteria or authorize release.

Dependency direction:

01-foundation policy → domain-owned criteria and 18-validation evaluation → 16-application readiness/promotion workflow → separately authorized release decision.

The policy does not depend on validators, CI workflows, application orchestration, or concrete implementations.

## 7. Change control

Changes to mandatory dimensions, gate semantics, or non-waivable boundaries require an approved architecture/change-control decision and impact analysis. A downstream validator cannot weaken this policy. Conflicting or missing policy versions produce BLOCKED.

## 8. Required verification

Conformance evidence must cover: missing mandatory gate; conditional gate trigger; owner-approved NOT_APPLICABLE; stale/baseline-mismatched PASS; missing evidence; unknown/contradictory evidence; expired or unapproved exception; attempted self-approval; attempted waiver of non-waivable safety constraints; and proof that a quality PASS is not release authorization.
