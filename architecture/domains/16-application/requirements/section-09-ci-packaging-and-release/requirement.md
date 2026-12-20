<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0392
FILE_NAME: requirement.md
FILE_PATH: architecture/domains/16-application/requirements/section-09-ci-packaging-and-release/requirement.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 16-application
SUBDOMAIN: requirements
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines product requirements for repeatable CI validation, artifact packaging, and controlled release delivery of MT5.5.
SCOPE: Build/test workflow expectations, reproducible artifact identity, package contents and metadata, supported platform compatibility checks, release provenance, signing policy requirements, and gated publication criteria.
OUT_OF_SCOPE: Specific GitHub Actions implementation, platform installer internals, domain test cases, release readiness aggregation, and final human approval authority.
OWNER: 16-application
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved foundation quality/reproducibility policies, 18-validation acceptance contracts, platform/package compatibility contracts, and release provenance/evidence contracts only.
FORBIDDEN_DEPENDENCIES: Disabling or weakening tests to pass, publishing unverified artifacts, embedding secrets in build artifacts, and granting release approval to CI automation.
DEPENDENCY_DIRECTION: This requirement defines acceptance obligations; CI/package owners implement them, validation owns test verdicts, and application release governance aggregates readiness without redefining criteria.
UPSTREAM_DEPENDENCIES: 01-foundation quality and supply-chain policies; 04-platform supported platform/package contracts; 18-validation gates; 14-safety security requirements.
DOWNSTREAM_CONSUMERS: CI configuration, packaging/release engineering, release readiness workflow, and release evidence review.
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
DATA_OWNERSHIP: 16-application owns product-level CI/package/release acceptance requirements. CI implementation, validation criteria, platform packaging mechanics, and final release authorization remain with their designated owners.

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


# CI, Packaging, and Release Requirements

## 1. Responsibility

This requirement defines product-level obligations for repeatable validation, package integrity, compatibility evidence, and controlled release delivery. It does not prescribe a CI vendor, workflow syntax, installer technology, signing algorithm, or release approver identity.

## 2. CI validation requirements

Every release candidate MUST be associated with an immutable source baseline and a reproducible record of the validation environment. CI MUST:

- run the repository-approved required checks without silently skipping, disabling, weakening, or converting failures into success;
- identify the exact source commit/tree, workflow definition version, toolchain versions, dependency lock state, and target platform;
- preserve individual job/check outcomes and evidence references;
- distinguish PASS, FAIL, BLOCKED, CANCELLED, and UNKNOWN;
- fail closed when a required job is missing, skipped without approved applicability, stale, or cannot be attributed to the candidate baseline;
- avoid publishing a release candidate as verified when any mandatory gate is not PASS.

A green aggregate status is valid only when it can be traced to the complete required-gate registry and exact candidate baseline.

## 3. Build and artifact identity

Every candidate artifact MUST be traceable to:
- source repository and immutable commit/tree baseline;
- build workflow and build-tool versions;
- dependency lock/manifest identity;
- target platform and architecture;
- package format and package schema/version;
- build inputs and declared build configuration;
- artifact byte length and integrity metadata;
- provenance/evidence references and build outcome.

The build process MUST NOT embed credentials, tokens, private keys, or unrelated user data. Secrets required by a build must be supplied through an approved secret-management boundary and must not be copied into artifacts or ordinary logs.

Reproducibility claims require evidence that defines the comparison method and the properties expected to be identical. If bit-for-bit reproducibility is not established, the candidate must not be described as bit-for-bit reproducible.

## 4. Packaging requirements

A package MUST have an explicit manifest identifying its contents, versions, target compatibility, required runtime prerequisites, and integrity metadata. Packaging validation MUST detect missing, unexpected, duplicate, or path-escaping entries.

The package must conform to the approved 04-platform installation layout and installer privilege/data-preservation boundaries. Installation, upgrade, rollback, and uninstall behavior must not delete user data outside an explicitly approved persistence/data-lifecycle policy.

Package creation and package validation are separate results. A successful build alone does not establish a valid or installable package.

## 5. Compatibility requirements

A release candidate MUST declare each supported target and provide target-specific evidence for:
- supported Python runtime range, beginning at Python 3.13;
- supported Windows/platform version and architecture;
- MT5 terminal/build compatibility where applicable;
- required external runtime prerequisites;
- installation, startup, upgrade, and recovery behavior on each claimed target.

Unsupported or unverified targets must be reported as such and must not be included in the supported compatibility claim. Compatibility must not be inferred from a successful build on a different target.

## 6. Signing and supply-chain requirements

If artifact signing is required by the approved security/release policy, the candidate must carry verifiable signature metadata and a traceable signer/key identity. The signing algorithm, key custody, trust roots, revocation, and verification procedure must be established by the owning security/supply-chain policy before implementation.

No unsigned artifact may be described as signed or trusted. This requirement does not select or approve a signing algorithm or key-management system.

## 7. Release evidence and publication gates

Before a candidate can be presented as ready for release approval, evidence MUST establish:
- source-to-artifact provenance;
- integrity of the exact package bytes and manifest;
- complete mandatory CI and 18-validation gate results;
- compatibility evidence for every claimed target;
- package/install/upgrade/uninstall validation as applicable;
- security and privacy review results;
- release notes and known limitations tied to the candidate version;
- absence of unresolved non-waivable safety or integrity violations.

Publication must consume the exact candidate artifact that passed validation. Rebuilding or modifying the artifact after validation creates a new candidate requiring renewed integrity and relevant gate evaluation.

CI automation may build, test, sign when authorized, and stage/publish only within separately approved permissions. It MUST NOT make the final human release-approval decision.

## 8. Failure and exception behavior

Missing, stale, mismatched, unverifiable, or contradictory evidence blocks readiness. Failed mandatory checks remain visible and cannot be suppressed by aggregate status.

Any exception must satisfy 01-foundation quality-gate exception policy and 18-validation enforcement. Exceptions cannot waive non-waivable safety, privacy, security, legal, or evidence-integrity constraints. An exception is not release approval.

## 9. Ownership and dependency direction

16-application owns these product-level CI/package/release requirements. 18-validation owns conformance and quality-gate verdicts. 04-platform owns platform and installer boundaries. 14-safety owns security/safety policy. 15-persistence owns evidence storage and integrity mechanics. The separately authorized release approver owns the final release decision.

Dependency direction:

01-foundation quality/evidence policy + domain-owned platform/security contracts + 18-validation results → CI/package evidence → 16-application release-readiness aggregation → separately authorized release approval.

No domain policy depends on this application-level requirement.

## 10. Required verification

Evidence must cover required-check completeness, skipped/failed jobs, baseline mismatch, dependency/toolchain identity, secret leakage, package manifest completeness, path traversal, artifact tampering, unsupported target claims, install/upgrade/uninstall data preservation, signing claims, post-validation artifact mutation, and the prohibition on CI self-approving a release.
