<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0268
FILE_NAME: unsupported_or_unverified_tool_disposition.md
FILE_PATH: architecture/domains/12-analysis-tools/availability/unsupported_or_unverified_tool_disposition.md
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
PRIMARY_RESPONSIBILITY: Defines the mandatory disposition for a tool proven unsupported or not yet verified in the target environment.
SCOPE: Unsupported/unverified status, quarantine/prohibition from selection, re-verification prerequisites, status provenance, and controlled status promotion.
OUT_OF_SCOPE: Tool discovery, evidence collection, native catalog taxonomy, and selecting substitute tools.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Tool/indicator availability verdicts, build-compatibility verdicts, target-build inventory references, evidence provenance, and stable tool/indicator identity references only.
FORBIDDEN_DEPENDENCIES: Promoting unknown to supported, bypassing evidence requirements, silently substituting tools, external market feeds, and order execution.
DEPENDENCY_DIRECTION: Consumes authoritative availability/compatibility status and prevents unsupported or unknown tools from being selected until new evidence changes disposition.
UPSTREAM_DEPENDENCIES: Tool/indicator availability; native tool build compatibility; target-build inventory; actual build evidence.
DOWNSTREAM_CONSUMERS: Tool/indicator suitability, minimum-sufficient selection, and lifecycle authorization gates.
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
DATA_OWNERSHIP: 12-analysis-tools owns unsupported/unverified tool disposition and promotion rules. Source build facts and evidence remain terminal/evidence owned.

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

# Unsupported and Unverified Tool Disposition Policy

## 1. Purpose and single authority

This policy defines the mandatory eligibility gate applied after availability and build compatibility have been evaluated. It prevents unsupported, unverified, unknown, stale, or ambiguously identified tools and indicators from entering suitability ranking, minimum-sufficient selection, or lifecycle authorization.

This policy owns only the disposition decision. It does not collect evidence, determine availability, define compatibility, score suitability, select substitutes, or execute chart/indicator actions.

The authoritative availability verdict remains owned by the availability contract. This policy MUST NOT create a competing availability state or rewrite the source verdict.

## 2. Inputs

A disposition evaluation MUST receive:
- stable tool/indicator identity and source classification;
- availability result, including verdict, scope, version, reasons, and evidence references;
- build-compatibility result for the exact target build;
- target-build inventory reference and completeness state;
- terminal environment/build references;
- evidence freshness/applicability information;
- policy version.

All references MUST resolve to the same subject and the same terminal environment/build scope. Mismatched or unverifiable references invalidate the evaluation.

## 3. Disposition outcomes

The policy returns one of the following outcomes:

- `ELIGIBLE_FOR_SUITABILITY`: all required identity, availability, compatibility, evidence, and scope predicates are positively established.
- `BLOCKED_UNSUPPORTED`: authoritative evidence establishes that the subject is unsupported or incompatible in the specified environment/build.
- `BLOCKED_UNVERIFIED`: required proof is missing, incomplete, stale, conflicting, ambiguous, or cannot be evaluated.
- `BLOCKED_INVALID_INPUT`: identity, scope, or required contract references are malformed or inconsistent.

Only `ELIGIBLE_FOR_SUITABILITY` may be passed to suitability evaluation. This outcome is not a selection decision, attachment authorization, or permission to mutate MT5.

## 4. Mandatory decision table

| Availability | Build compatibility | Identity/evidence/scope | Disposition |
|---|---|---|---|
| AVAILABLE | COMPATIBLE | All valid and current | ELIGIBLE_FOR_SUITABILITY |
| UNAVAILABLE | Any | Valid authoritative result | BLOCKED_UNSUPPORTED |
| UNKNOWN | Any | Any | BLOCKED_UNVERIFIED |
| Any | INCOMPATIBLE | Valid authoritative result | BLOCKED_UNSUPPORTED |
| AVAILABLE | UNKNOWN / missing | Any | BLOCKED_UNVERIFIED |
| AVAILABLE | COMPATIBLE | Missing, stale, conflicting, or mismatched | BLOCKED_UNVERIFIED |
| Missing / invalid | Any | Any | BLOCKED_INVALID_INPUT |
| Any | Any | Identity ambiguous | BLOCKED_INVALID_INPUT |

A missing result is never equivalent to a positive result. No default, fallback, cached guess, catalog membership, or prior successful evaluation may produce `ELIGIBLE_FOR_SUITABILITY` without revalidating its scope and freshness.

## 5. Enforcement invariants

1. Every candidate MUST pass this policy before suitability scoring or minimum-set optimization.
2. Suitability and selection MUST reject any candidate without a valid `ELIGIBLE_FOR_SUITABILITY` result.
3. The selection algorithm MUST NOT filter blocked candidates out silently if doing so would conceal that the requested capability is unavailable. It must preserve a blocked reason in the decision report.
4. A blocked candidate MUST NOT be substituted automatically with a different tool unless a separate, explicit selection policy authorizes the substitute and evaluates it through this same gate.
5. The policy MUST NOT promote UNKNOWN to AVAILABLE, or UNAVAILABLE to AVAILABLE.
6. Re-verification creates a new evaluation result; it does not mutate historical evidence or rewrite an earlier disposition.
7. Eligibility is scoped to the exact identity, environment, build, inventory, evidence set, and policy version. A change to any of these requires re-evaluation.
8. No lifecycle workflow may treat suitability approval as a replacement for this gate.
9. Failure to evaluate this policy is a blocked outcome, never a permissive outcome.

## 6. Output contract

The immutable disposition result MUST contain:
- subject identity and source kind;
- terminal environment and exact build references;
- availability result reference and verdict;
- compatibility result reference and verdict;
- inventory and evidence references;
- disposition outcome;
- reason codes and decisive predicates;
- policy version and evaluation time;
- validity/freshness determination.

The result MUST be traceable to its inputs. It MUST NOT contain a suitability score, selection rank, runtime instance state, or execution command.

## 7. Failure behavior

- Missing availability or compatibility result: `BLOCKED_UNVERIFIED`.
- Availability or compatibility evaluation error: `BLOCKED_UNVERIFIED`, with the originating error reference retained.
- Mismatched subject/build/environment references: `BLOCKED_INVALID_INPUT`.
- Stale or conflicting evidence: `BLOCKED_UNVERIFIED`.
- Unknown policy version: `BLOCKED_INVALID_INPUT`.
- Internal policy evaluator failure: no eligible result may be emitted; the caller must stop the protected workflow and record an explicit failure.
- If the result cannot be persisted or propagated reliably, the caller MUST NOT continue to suitability, selection, or lifecycle authorization.

The exact cross-domain error envelope is delegated to 03-contracts. Until it is defined, failures must remain distinguishable from every eligible result and must not be encoded as a success-shaped empty object.

## 8. Re-verification and promotion

A blocked candidate may be reconsidered only after new authoritative evidence or a corrected identity/build scope is supplied. Re-verification MUST:
1. retain the prior blocked result for auditability;
2. collect or reference new evidence under its owning domain;
3. rerun build compatibility and availability;
4. rerun this disposition policy;
5. publish a new immutable result linked to the prior evaluation.

There is no manual override in this policy. Any future exception mechanism would require a separately approved safety contract and MUST NOT weaken the default-deny invariant.

## 9. Dependency direction

Permitted flow:

`catalog + build identity + inventory + evidence → compatibility/availability → disposition → suitability → minimum-sufficient selection → lifecycle gate`

This policy is upstream of suitability and selection. It MUST NOT depend on their results. Availability and compatibility remain independent authorities; this policy composes their verdicts without redefining them.

## 10. Required verification

Acceptance requires tests proving:
- AVAILABLE + COMPATIBLE + complete valid evidence is the only route to eligibility;
- UNKNOWN is blocked for both indicators and drawing tools;
- UNAVAILABLE and INCOMPATIBLE are blocked;
- missing or malformed results are blocked;
- stale, conflicting, incomplete, or mismatched evidence is blocked;
- no suitability or selection path can bypass disposition;
- blocked reasons survive into the selection report;
- no automatic substitution bypasses the gate;
- re-verification produces a new traceable result and preserves the previous result;
- evaluator or persistence failure stops the protected workflow.

## 11. Readiness limitation

This policy can define the required decision behavior, but it cannot be claimed fully enforceable until suitability, selection, indicator attachment, drawing lifecycle, and application orchestration expose typed inputs that require and validate this disposition result. Those consumer contracts are mandatory follow-up work; this policy alone does not prove system-wide enforcement.
