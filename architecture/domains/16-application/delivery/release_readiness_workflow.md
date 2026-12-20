<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0374
FILE_NAME: release_readiness_workflow.md
FILE_PATH: architecture/domains/16-application/delivery/release_readiness_workflow.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 16-application
SUBDOMAIN: delivery
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the application-level aggregation and decision workflow that determines whether a release candidate is ready to proceed to release approval.
SCOPE: Collects verified readiness verdicts from required quality, security, compatibility, packaging, and operational gates; classifies blockers; records gate outcomes; and produces one readiness decision with traceable reasons.
OUT_OF_SCOPE: CI job definitions, build/package creation, signing and publishing mechanics, domain-specific quality/security criteria, and final human release authorization.
OWNER: 16-application
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved release-readiness requirement, validation result, security review, compatibility, package artifact, and application release-governance contracts only.
FORBIDDEN_DEPENDENCIES: Direct mutation of CI systems, implementation of build/sign/publish steps, bypass of failed gates, market-analysis logic, and concrete repository/database internals.
DEPENDENCY_DIRECTION: This workflow consumes authoritative gate results and aggregates them; it cannot redefine the criteria owned by CI, validation, security, packaging, or domain owners, and it cannot itself authorize a release.
UPSTREAM_DEPENDENCIES: Section 09 CI/packaging/release requirements; 18-validation gate results; 14-safety security and claim-evidence requirements; approved compatibility and artifact contracts.
DOWNSTREAM_CONSUMERS: Release governance and operator-facing readiness reporting; no build or deployment component may treat a readiness result as release authorization.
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
DATA_OWNERSHIP: 16-application owns readiness aggregation, blocker classification, and the derived readiness verdict. Gate owners retain their criteria and evidence; the authorized release approver owns the final release decision.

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


# Release Readiness Workflow Contract

## 1. Responsibility

This workflow evaluates whether one immutable release candidate has satisfied the approved readiness requirements and may be submitted for separate release approval. It owns aggregation, blocker classification, and the readiness record only.

It does not define quality criteria, run CI, build or modify packages, sign artifacts, publish releases, or grant final release authorization.

## 2. Candidate identity and required inputs

The workflow MUST receive a candidate identity that binds repository, immutable source commit/tree, candidate version, build identity, package artifact reference, package manifest reference, target platform/architecture, and artifact-integrity result.

It also requires:
- the approved version of the 16-application CI/packaging/release requirements;
- the required-gate registry and current 18-validation aggregate result;
- per-target compatibility results from the owning platform/runtime validators;
- package manifest and install/upgrade/uninstall validation results as applicable;
- security/privacy review results and applicable 14-safety policy versions;
- signing/attestation verification results when required by approved policy;
- release notes/known-limitations reference;
- all exception records and their approval/expiry status;
- provenance and evidence references for every submitted result.

A missing candidate identity, incomplete required-gate registry, or absent policy version makes evaluation BLOCKED.

## 3. Candidate binding and freshness

Every input result MUST identify the same candidate baseline and exact artifact identity, or explicitly declare an approved target-specific relationship to it.

The workflow MUST reject:
- a gate result for another commit/tree or candidate version;
- an artifact whose digest/manifest does not match the candidate record;
- a result produced before a relevant source, configuration, policy, dependency, or artifact change;
- a compatibility result for a different platform/architecture;
- an expired, unapproved, or out-of-scope exception;
- a signature/attestation result for different artifact bytes.

If the candidate artifact is rebuilt, repackaged, re-signed, or otherwise changed after validation, it is a new candidate and readiness must be evaluated again.

## 4. Aggregation procedure

1. Resolve the candidate identity and applicable release requirement/policy versions.
2. Resolve the complete mandatory and triggered-conditional gate set.
3. Verify that every result is authoritative, current, and bound to the candidate.
4. Verify package manifest, artifact integrity, provenance, and required signing/attestation evidence.
5. Verify target-specific compatibility and installation lifecycle evidence for every claimed target.
6. Verify security/privacy review and non-waivable safety constraints.
7. Validate every exception against 01-foundation policy and 18-validation enforcement; an exception never converts a prohibited condition into a pass.
8. Aggregate the results without changing the meaning of any upstream verdict.
9. Record all blockers, failed gates, unknowns, exceptions, and evidence references.

The workflow MUST NOT infer a missing gate, silently mark a target unsupported as NOT_APPLICABLE, or downgrade a mandatory requirement to conditional.

## 5. Readiness outcomes

Return exactly one:
- READY_FOR_APPROVAL: every mandatory and triggered-conditional requirement is PASS for the exact candidate, all evidence is current, and no non-waivable blocker exists.
- NOT_READY: valid evidence demonstrates that one or more mandatory requirements are not satisfied.
- BLOCKED: required criteria, results, approvals, evidence, or target decisions are missing.
- UNKNOWN: candidate identity, evidence integrity, result freshness, or upstream status cannot be established.

Only READY_FOR_APPROVAL may be submitted to the separately authorized release approver. It is not approval, authorization to publish, or permission to deploy.

## 6. Output record

The immutable readiness record MUST bind:
- repository, candidate version, source commit/tree, build identity, and artifact/manifest identities;
- target platform/architecture set and per-target results;
- release requirement and policy versions;
- complete required-gate list and each gate result/reference;
- evidence/provenance/integrity references;
- exception references and validation status;
- aggregate readiness outcome;
- blocker and limitation list with stable reason references;
- evaluator/workflow version and evaluation timestamp.

A later evaluation creates a new record linked to the prior record; it does not overwrite historical readiness decisions.

## 7. Failure behavior

- Missing or incomplete gate registry: BLOCKED.
- Failed mandatory gate: NOT_READY.
- Missing/stale/unknown gate or evidence: BLOCKED or UNKNOWN, never READY_FOR_APPROVAL.
- Candidate/artifact mismatch: NOT_READY or BLOCKED pending a new candidate evaluation.
- Invalid/expired exception: BLOCKED; non-waivable violations remain NOT_READY.
- Package or signature verification failure: NOT_READY.
- Evaluator failure: emit a typed failure result where possible; never default to ready.

## 8. Authority and dependency direction

16-application consumes authoritative results; it does not own the underlying criteria or evidence. 18-validation owns quality-gate evaluation. 04-platform owns platform/package installation boundaries. 14-safety owns safety/security constraints. 15-persistence owns evidence integrity/storage mechanics. The final release approver is defined by separate approved governance and is not invented by this workflow.

Dependency direction:

16-application CI/package/release requirements + 18-validation verdicts + platform/security/package/evidence results → readiness record → separate release approval.

No upstream domain or validator depends on this workflow.

## 9. Required verification

Tests must cover all-pass candidate, one failed mandatory gate, missing gate, triggered conditional gate, stale baseline, artifact mutation after validation, manifest/digest mismatch, missing target evidence, expired/invalid exception, non-waivable safety violation, evaluator uncertainty, and proof that READY_FOR_APPROVAL cannot itself publish or authorize a release.
