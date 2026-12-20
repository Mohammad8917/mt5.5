<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0412
FILE_NAME: architecture_rule_enforcement.md
FILE_PATH: architecture/domains/18-validation/architecture/architecture_rule_enforcement.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 18-validation
SUBDOMAIN: architecture
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the validation process for detecting and reporting violations of approved architecture rules and dependency boundaries.
SCOPE: Rule catalogue consumption, source/tree dependency inspection, forbidden dependency detection, ownership-boundary checks, circular-dependency detection, and reproducible violation reports.
OUT_OF_SCOPE: Authoring architecture constitution, assigning domain ownership, refactoring source code, and enforcing runtime safety decisions.
OWNER: 18-validation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved architecture constitution and ADRs, domain/file ownership declarations, dependency graph evidence, and validation reporting contracts only.
FORBIDDEN_DEPENDENCIES: Changing architecture rules during evaluation, suppressing violations without approved disposition, importing application runtime behavior, and modifying source files automatically.
DEPENDENCY_DIRECTION: Validation reads normative architecture decisions and repository structure; rule owners approve changes while validation independently reports conformance.
UPSTREAM_DEPENDENCIES: 01-foundation architecture constitution and ADRs; all domain ownership/dependency declarations; repository tree and static dependency evidence.
DOWNSTREAM_CONSUMERS: Architecture review, quality gate enforcement, and domain owners receiving violation reports.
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
DATA_OWNERSHIP: 18-validation owns architecture conformance evaluation results and violation evidence. Architecture policy and domain ownership remain owned by foundation/governance and domain owners.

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

# Architecture Rule Enforcement

## 1. Responsibility

This contract defines independent inspection and reporting of violations against approved architecture rules and dependency boundaries. It does not author rules, assign ownership, or automatically refactor source files.

## 2. Required inputs

Inputs are the approved 01-foundation constitution/ADR versions, repository identity and baseline SHA, complete tree inventory, file ownership/responsibility declarations, allowed/forbidden dependency declarations, and reproducible static dependency evidence.

A truncated/incomplete tree or unresolved baseline prevents a PASS.

## 3. Mandatory checks

The evaluator checks:
- every file has one accountable owner and exactly one primary responsibility;
- declared allowed/forbidden dependencies match observed references;
- dependency direction is respected;
- no forbidden cross-domain or private implementation dependency exists;
- no dependency cycle exists at the declared architectural granularity;
- public contracts are consumed through their approved boundary;
- no duplicated ownership of capabilities/data/contracts exists;
- required Python/platform compatibility declarations agree with approved ADRs;
- no unapproved source mutation occurred during validation.

Results must identify exact file paths, line/reference evidence where available, rule/ADR ID, baseline SHA, and violation severity.

## 4. Outcomes

Return PASS, FAIL, BLOCKED, or UNKNOWN. PASS requires a complete repository snapshot and zero unresolved mandatory violations. BLOCKED applies to missing ownership declarations, incomplete tree data, or unavailable static evidence. UNKNOWN is non-permissive.

## 5. Independence and non-mutation

The evaluator is read-only. It MUST NOT change architecture rules, rewrite headers, suppress violations, create branches, or modify source files. A violation can be closed only by the owning domain/governance authority and a new validation run.

## 6. Dependency direction

01 constitution/ADRs + domain ownership/dependency declarations + repository tree/static evidence → architecture verdict → quality gate/governance

Architecture rules are upstream; validation does not own them.

## 7. Required verification

Test forbidden dependency, allowed dependency, cycle detection, duplicate ownership, missing owner, incomplete tree, stale baseline, and read-only behavior.

