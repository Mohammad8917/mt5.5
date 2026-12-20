<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0007
FILE_NAME: technical_debt_acceptance_policy.md
FILE_PATH: architecture/domains/01-foundation/governance/technical_debt_acceptance_policy.md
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
PRIMARY_RESPONSIBILITY: Defines criteria and approval controls for accepting, tracking, limiting, reviewing, and retiring technical debt.
SCOPE: Debt classification, risk and impact acceptance, accountable owner, expiry/review date, mitigation, and retirement evidence.
OUT_OF_SCOPE: General quality-gate definitions, vulnerability response policy, and implementation of remediation work.
OWNER: 01-foundation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Quality-gate/fail-closed/engineering-invariant policies and the designated risk authority established by approved governance only.
FORBIDDEN_DEPENDENCIES: Ownerless/undated debt, indefinite exceptions, debt acceptance that weakens safety invariants, and treating deferred work as completed.
DEPENDENCY_DIRECTION: Debt is accepted only through an explicit accountable decision with bounded lifetime; owners implement and validate retirement.
UPSTREAM_DEPENDENCIES: Quality-gate policy; fail-closed and engineering invariants; designated risk authority established by approved governance.
DOWNSTREAM_CONSUMERS: All domains, quality gate reviews, architecture governance, and roadmap planning.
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
DATA_OWNERSHIP: 01-foundation owns technical-debt acceptance policy. Domain owners own debt items/remediation; designated authority approves risk acceptance.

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

# Technical Debt Acceptance Policy

## 1. Purpose and boundary

This policy defines how technical debt is identified, risk-assessed, time-bounded, approved, monitored, and retired. It does not define general quality-gate semantics, approve individual debt items, or authorize release, deployment, trading, or prohibited behavior.

Technical debt is an explicitly accepted residual engineering risk, not completed work and not a substitute for meeting mandatory safety, security, privacy, integrity, or legal requirements.

## 2. Debt record requirements

Every proposed debt item MUST have:
- stable debt identifier and concise description;
- affected domain, files/contracts, repository, and baseline SHA;
- accountable owner with responsibility for remediation;
- classification, cause, scope, and affected consumers;
- likelihood/impact assessment and supporting evidence;
- alternatives considered and reason immediate remediation is not selected;
- compensating controls and monitoring signals;
- remediation plan, measurable retirement criteria, and target date;
- review cadence, expiry date, and reapproval condition;
- designated risk-approval authority reference and verifiable approval evidence;
- links to related ADRs, risks, incidents, tests, and changes.

Ownerless, unscoped, unmeasured, or undated debt MUST NOT be accepted.

## 3. Approval authority and decision

A debt item may be ACCEPTED only by an authority explicitly designated for the relevant risk scope in an approved governance record. The approval MUST bind the debt ID/version, exact baseline and scope, assessed risk, compensating controls, owner, expiry/review date, and evidence.

This policy does not appoint or infer the risk authority. If the authority is absent, ambiguous, expired, or outside its approved scope, the debt remains PENDING/BLOCKED. The proposal owner cannot self-approve.

Acceptance is not PASS, does not erase the underlying defect or failed gate, and does not authorize release/deployment. Any quality-gate or release workflow retains its own independent verdict semantics.

## 4. Non-acceptable debt

No debt acceptance or exception may waive or weaken:
- the prohibition on automated order execution and other prohibited actions;
- required human confirmation and explicit authorization invariants;
- fail-closed behavior for unknown, stale, ambiguous, or unverifiable state;
- evidence integrity, provenance, or auditability requirements;
- privacy, security, or applicable legal obligations;
- any other constraint designated non-waivable by the authoritative foundation/safety policy.

A proposal that conflicts with a non-waivable constraint MUST be rejected or blocked, not accepted as debt.

## 5. Time bounds and monitoring

Acceptance is temporary and conditional. Every item has an explicit expiry and review date. At review, the owner MUST provide current evidence, control effectiveness, residual risk, and progress against retirement criteria.

Expired, unreviewed, materially worsened, or control-compromised debt automatically returns to PENDING/BLOCKED disposition until re-evaluated by the designated authority. No indefinite or silently renewed acceptance is permitted.

## 6. Retirement and supersession

Debt is RETIRED only when the remediation is implemented and independently verified against the stated retirement criteria. The record retains the original risk decision, implementation reference, verification evidence, and closure date.

A replacement debt item requires a new record and approval; the prior item is not silently rewritten. Material scope or risk changes require renewed assessment and approval.

## 7. Dependency and policy relationship

This policy consumes the authoritative quality-gate, fail-closed, engineering-invariant, and designated risk-authority requirements. Change control may reference an accepted debt record as impact context, but debt acceptance does not approve the implementation change itself. Implementation changes remain subject to the separate change-control process.

## 8. Required verification

Test missing authority, self-approval, missing owner/expiry, stale baseline, expired acceptance, failed compensating control, non-waivable safety conflict, unverified retirement, and proof that debt acceptance cannot produce PASS or release authorization.
