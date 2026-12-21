<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0006
FILE_NAME: change_control_policy.md
FILE_PATH: architecture/domains/01-foundation/governance/change_control_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 01-foundation
SUBDOMAIN: governance
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the controlled lifecycle for proposing, assessing, reviewing, approving, implementing, and recording architecture-affecting changes.
SCOPE: Change classification, impact assessment, required reviews, approval evidence, implementation authorization, and traceability.
OUT_OF_SCOPE: ADR template/content rules, release execution, branch administration, and domain-specific implementation procedures.
OWNER: 01-foundation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: ADR policy, ownership declarations, risk/quality policies, and repository governance authority only.
FORBIDDEN_DEPENDENCIES: Unreviewed ownership changes, bypassed approvals, undocumented breaking changes, and treating merged code as approval evidence.
DEPENDENCY_DIRECTION: Change proposals are assessed against policy and ownership before implementation; ADR records capture decisions and domain owners implement approved changes.
UPSTREAM_DEPENDENCIES: ADR policy; ownership policy; quality/risk policy; repository governance rules.
DOWNSTREAM_CONSUMERS: All domain change proposals, architecture decisions, PR governance, and validation.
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
DATA_OWNERSHIP: 01-foundation owns cross-project change-control policy. Domain owners implement approved changes; repository administrators enforce branch controls.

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
# Architecture and Engineering Change Control Policy

## 1. Purpose and boundary

This policy defines the controlled lifecycle for architecture-affecting and engineering-governed changes. It owns change classification, impact assessment, required review evidence, approval binding, and change traceability. It does not define ADR content, appoint general project governance authorities, administer repository branches, or implement domain changes. Architecture ADR approval authority is determined exclusively by the repository-owner designation and delegation rules in the 01-foundation Architecture Decision Record Policy.

## 2. Change classification

Before modification, classify the proposed change by all applicable dimensions:
- documentation-only clarification with no normative behavior change;
- architecture, ownership, dependency, or domain-boundary change;
- public contract, schema, identifier, or compatibility change;
- persistence, migration, retention, or evidence-integrity change;
- safety, security, privacy, authorization, or prohibited-action boundary change;
- runtime/platform support or packaging/release change;
- defect correction or operational policy change.

A change MUST NOT be classified as documentation-only merely because its implementation is expressed in Markdown. Normative changes to contracts or policy require the corresponding review.

## 3. Required impact assessment

The proposal MUST identify:
- repository, target branch, baseline commit SHA, and exact changed-file scope;
- accountable file/domain owners and affected consumers;
- current and proposed responsibility boundaries;
- allowed/forbidden dependencies and any dependency-graph impact;
- contract, schema, compatibility, migration, and deprecation effects;
- safety, privacy, security, evidence, and operational risks;
- required tests, independent review, and verification evidence;
- rollback/recovery considerations and unresolved decisions.

If the baseline changes during review, the assessment and approvals MUST be revalidated against the new baseline.

## 4. Controlled change lifecycle

The minimum lifecycle is:
1. PROPOSED: exact scope and rationale are recorded.
2. IMPACT_ASSESSED: ownership, consumers, dependencies, compatibility, and risk are evaluated.
3. REVIEWED: required domain and independent reviews are recorded.
4. APPROVED: each required approval is verifiable and bound to the exact change scope/baseline.
5. IMPLEMENTED: only the approved scope is changed.
6. VERIFIED: required checks and evidence are complete against the resulting commit.
7. CLOSED: records, decisions, evidence, and residual risks are linked.

A change MUST NOT advance by inference. Missing evidence, unresolved ownership, stale baseline, or unverified approval leaves it BLOCKED/PENDING.

## 5. Approval authority

Approval authority MUST come from an applicable, approved governance record or repository governance control. For architecture ADRs, the applicable authority is the repository owner or a valid delegate under the 01-foundation Architecture Decision Record Policy. The change record MUST identify the authority, its scope, and verifiable approval evidence. Repository permissions alone do not grant architecture decision authority.

If no applicable authority is designated, or the authority's scope cannot be verified, approval is BLOCKED. The proposal author cannot substitute their own assertion for the required approval. A commit, merge, branch name, or successful check is not approval evidence.

Architecture decisions consume the ADR lifecycle defined by the ADR policy. Risk/debt acceptance consumes the applicable quality and risk policies. Neither this policy nor an implementation team may waive non-waivable safety, privacy, security, or legal constraints.

## 6. Change integrity and scope control

Approval binds the exact proposal, baseline, affected files/contracts, and stated consequences. Any material scope expansion, ownership change, new dependency, contract change, or baseline drift requires renewed impact assessment and approval before proceeding.

Unrelated cleanup MUST NOT be bundled into a narrowly scoped correction when it obscures review or increases risk. Existing ownership boundaries and accepted decisions remain authoritative until explicitly superseded through their governance process.

## 7. Verification and closure

Verification evidence MUST identify the resulting commit SHA, commands/checks actually executed, outcomes, environment, and any limitations. Not-run checks MUST be reported as NOT_RUN; they MUST NOT be represented as passing.

Closure requires:
- approved scope matches the implemented diff;
- required independent/domain reviews are recorded;
- contract and compatibility impacts are resolved;
- required tests/evidence are complete or explicitly BLOCKED;
- ADR/debt records are linked where applicable;
- residual risks have accountable owners and bounded disposition.

## 8. Required verification

Test missing authority, self-approval, stale baseline, scope expansion, ownership conflict, unreviewed contract changes, unverified checks, and attempted use of merge status as approval.
