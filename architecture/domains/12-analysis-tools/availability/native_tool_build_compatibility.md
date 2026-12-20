<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0265
FILE_NAME: native_tool_build_compatibility.md
FILE_PATH: architecture/domains/12-analysis-tools/availability/native_tool_build_compatibility.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: availability
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines compatibility rules between native MT5 chart tools/indicators and the explicitly identified terminal build.
SCOPE: Tool/build compatibility matrix semantics, version constraints, known incompatibilities, compatibility verdicts, and evidence requirements.
OUT_OF_SCOPE: Actual target-build inventory capture, per-session availability checks, tool family taxonomy, and selection suitability.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Native tool/indicator catalog identity, native tool capability metadata, indicator metadata, declarative platform requirement vocabulary, 07-terminal build identity/version, catalog version policy, and compatibility evidence only.
FORBIDDEN_DEPENDENCIES: Assuming compatibility without evidence, external market data feeds, order execution, and tool runtime lifecycle implementation.
DEPENDENCY_DIRECTION: Evaluates declared tool/build compatibility independently of current-session availability; availability checks consume the compatibility verdict as one input.
UPSTREAM_DEPENDENCIES: Native tool/indicator catalog identity; native tool capability metadata; indicator metadata; 07-terminal target build identity; catalog version compatibility; verified compatibility evidence.
DOWNSTREAM_CONSUMERS: Tool/indicator availability and unsupported/unverified disposition.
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
DATA_OWNERSHIP: This file owns tool/build compatibility evaluation and verdict semantics. 07-terminal owns build facts; capability metadata owns declared requirements; catalog owns tool identity.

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

# Native Tool and Indicator Build Compatibility Contract

## 1. Responsibility

This contract evaluates whether a declared native tool/indicator requirement set is compatible with one exact MT5 terminal build. It owns build-compatibility predicates and verdict semantics.

It does not capture the target build, construct the observed inventory, determine current-session presence/loadability, evaluate task suitability, or manage runtime instances.

## 2. Required inputs

The evaluator requires:
- stable native tool/indicator identity;
- exact catalog and capability-profile versions;
- declarative platform/build requirements from the capability profile or approved family metadata;
- exact terminal build identity/version from 07-terminal;
- authoritative compatibility evidence applicable to that exact requirement/build pair;
- compatibility-policy version and evaluation time.

A display name, generic MT5 version range, or evidence from a different build is insufficient.

## 3. Verdict vocabulary

Exactly one verdict is returned:
- `COMPATIBLE`: every declared mandatory build requirement is positively satisfied for the exact build.
- `INCOMPATIBLE`: authoritative evidence establishes that at least one mandatory build requirement is not satisfied.
- `UNKNOWN`: the build, requirement, evidence, or compatibility semantics are incomplete, stale, conflicting, or cannot be evaluated.

The verdict concerns build-level compatibility only. It does not assert that the tool is present in the current terminal installation or currently accessible.

## 4. Evaluation rules

- Every mandatory requirement must be evaluated against the exact terminal build identity.
- A missing requirement definition or unknown requirement vocabulary produces UNKNOWN.
- Missing compatibility evidence produces UNKNOWN unless an authoritative contract explicitly permits deterministic evaluation from the versioned build facts.
- One proven mandatory incompatibility is sufficient for INCOMPATIBLE.
- COMPATIBLE requires every mandatory requirement to pass; partial success is insufficient.
- Conflicting evidence produces UNKNOWN until resolved.
- Compatibility results are scoped to exact tool identity, capability-profile version, terminal build identity, and policy version.

## 5. Output contract

The immutable result MUST contain:
- tool/indicator identity;
- catalog and capability-profile version references;
- terminal build identity reference;
- verdict;
- per-requirement PASS/FAIL/NOT_ESTABLISHED results;
- compatibility evidence references;
- reason codes;
- policy version and evaluation timestamp.

It MUST NOT contain current-session availability, suitability, selection rank, or instance state.

## 6. Failure behavior

- Missing or ambiguous tool identity: invalid-input failure.
- Missing terminal build identity: UNKNOWN.
- Missing capability requirement: UNKNOWN.
- Unsupported requirement vocabulary: UNKNOWN or invalid profile, never COMPATIBLE.
- Stale or conflicting compatibility evidence: UNKNOWN.
- Evaluator failure: explicit failure and no positive verdict.
- A failed compatibility evaluation cannot be treated as compatible by availability or selection.

## 7. Relationship to inventory and availability

Build compatibility and observed inventory are independent inputs to availability:
- compatibility answers whether the declared requirements match the exact build;
- inventory answers what was actually observed in that build under a declared examination scope;
- availability answers whether the subject is usable in the currently observed terminal environment.

A COMPATIBLE verdict does not prove presence. An inventory observation does not, by itself, prove every declared requirement is compatible. Availability composes these facts.

## 8. Dependency direction

`catalog/capability requirements + 07-terminal build facts + compatibility evidence → compatibility verdict → availability / disposition`

This contract does not depend on target-build inventory, availability, suitability, selection, or lifecycle state.

## 9. Required verification

Tests must prove exact-build binding, mandatory requirement completeness, UNKNOWN for missing evidence, INCOMPATIBLE for a proven failed requirement, no COMPATIBLE result from partial evidence, conflict handling, stale evidence rejection, and no inference of current availability from compatibility.

## 10. Readiness limitation

The capability requirement vocabulary, terminal build identity, and compatibility evidence schema must be ratified by their owners and contract-tested. Until then, the evaluator must not manufacture compatibility results.
