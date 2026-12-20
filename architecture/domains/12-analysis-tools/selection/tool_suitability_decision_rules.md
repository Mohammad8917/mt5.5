<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0301
FILE_NAME: tool_suitability_decision_rules.md
FILE_PATH: architecture/domains/12-analysis-tools/selection/tool_suitability_decision_rules.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: selection
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines decision rules for evaluating whether a verified tool is suitable for a specific analysis context.
SCOPE: Context-to-capability matching, suitability constraints, disqualifiers, and decision rationale.
OUT_OF_SCOPE: Tool availability verification, catalog taxonomy, and final minimum-set optimization.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Eligible disposition result, approved catalog identity, capability metadata, parameter schema/constraints/validation, authoritative versioned analysis-context contract, and normalized suitability assessment model only.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, position sizing, trade recommendations, and unverified tool capabilities.
DEPENDENCY_DIRECTION: Suitability and selection consume verified tool metadata and analysis context and publish selection decisions to application/analysis consumers.
UPSTREAM_DEPENDENCIES: Unsupported/unverified disposition; approved catalog identity; capability metadata; parameter schema, constraints and validation; authoritative analysis-context contract; normalized suitability assessment model.
DOWNSTREAM_CONSUMERS: Normalized suitability assessment model and minimum-sufficient selection.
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
DATA_OWNERSHIP: 12-analysis-tools owns tool suitability/selection semantics; market context and chart state remain source-domain owned.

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

# Per-Tool Suitability Decision Rules

## 1. Responsibility

This document defines how one candidate tool is evaluated against one explicit analysis task/context and how the normalized suitability assessment is derived. It owns per-candidate decision predicates and disqualifiers only.

It does not own the assessment record schema/outcome vocabulary (see `suitability/tool_suitability.md`), candidate availability/disposition, market-context interpretation, or optimization across multiple candidates (see `minimum_sufficient_tool_selection.md`).

## 2. Required inputs and preconditions

For each candidate, the evaluator requires:
- stable tool/indicator identity and catalog reference;
- a valid `ELIGIBLE_FOR_SUITABILITY` disposition for the exact target environment/build;
- approved capability metadata and its version;
- the explicit analysis task and versioned analysis-context reference;
- parameter schema and dependency-constraint references;
- validation outcomes for all required concrete parameter values;
- source/evidence references required by the context and capability metadata;
- the active decision-rules version.

If any mandatory input is absent, invalid, stale, ambiguous, or out of scope, the evaluator MUST return `INDETERMINATE` or an explicit typed input/evaluation failure. It MUST NOT assume the missing predicate passes.

## 3. Evaluation sequence

The evaluator MUST apply the following sequence for each candidate:

1. **Identity gate** — resolve exactly one candidate identity and its approved catalog/metadata references.
2. **Eligibility gate** — require `ELIGIBLE_FOR_SUITABILITY`; any blocked or missing disposition rejects the candidate before suitability evaluation.
3. **Task requirement extraction** — consume explicit requirements from the authoritative analysis context. Do not invent a task or infer hidden intent.
4. **Capability match** — verify that every capability required for this candidate's proposed role is explicitly declared by its approved metadata.
5. **Parameter gate** — resolve schema, evaluate dependency constraints, and require successful validation of all applicable values.
6. **Input/evidence gate** — verify that the required observation/context inputs exist and satisfy the applicable provenance/freshness policies.
7. **Hard-constraint evaluation** — apply all explicit disqualifiers and prohibitions.
8. **Assessment publication** — emit the normalized assessment record with per-dimension outcomes, reasons, source references, and the active rules version.

The evaluator MUST NOT skip an earlier gate because a later capability appears useful.

## 4. Decision semantics

- `SUITABLE` is permitted only when all mandatory gates and dimensions pass.
- `UNSUITABLE` is required when authoritative evidence establishes a hard disqualifier, such as unsupported capability, invalid required parameter, prohibited source, or explicit context/tool incompatibility.
- `INDETERMINATE` is required when a mandatory predicate cannot be established, including missing context, unresolved metadata, incomplete evidence, stale input, unknown disposition, or ambiguous tool identity.

Unknown is not a weak pass. A candidate with an indeterminate assessment MUST NOT enter the selected set.

No numeric score, heuristic similarity, family membership, popularity, or previous successful use may override a hard disqualifier or missing mandatory evidence.

## 5. Capability and context matching

A tool may be assessed only for capabilities explicitly declared in its approved metadata. The evaluator MUST map each task requirement to:
- the required capability;
- the metadata field/reference that establishes support;
- the input/evidence required to exercise that capability;
- any parameter or build constraints;
- the reason the capability is necessary for the task.

A capability not represented in authoritative metadata is `NOT_ESTABLISHED`, not implicitly supported. If the analysis context does not express a required capability clearly enough to evaluate, the result is `INDETERMINATE`.

This document does not define BOS/CHoCH, market-structure interpretation, indicator formulas, or other market-analysis semantics. Those remain owned by the relevant analysis domains.

## 6. Parameter handling

The evaluator consumes, but does not redefine:
- parameter field definitions from `parameter_schema.md`;
- cross-parameter conditions from `parameter_dependency_constraints.md`;
- concrete-value validation results from `parameter_validation.md`.

A required parameter with no value, unresolved dependency, invalid value, or unavailable required option makes the candidate unsuitable when the failure is authoritative; if the reason cannot be established, the result is indeterminate. No parameter default may be silently substituted unless the parameter schema explicitly marks it as a valid default and the lifecycle request explicitly accepts that default.

## 7. Forbidden candidates

The following MUST NOT receive a `SUITABLE` outcome:
- candidates without a current eligible disposition;
- candidates whose identity or source is ambiguous;
- candidates with unknown/incompatible build status;
- candidates with unsupported or unverified required capabilities;
- candidates whose required parameters are invalid or unresolved;
- candidates whose required evidence is stale, conflicting, or missing;
- candidates whose proposed use violates explicit context or safety constraints.

## 8. Output and errors

Output is one normalized suitability assessment record as defined by `suitability/tool_suitability.md`. This evaluator MUST NOT add selection-set membership, ranking, attachment state, or execution authorization to that record.

Invalid references produce a typed invalid-input failure. Missing evidence produces an indeterminate assessment only if the assessment can be safely and faithfully represented; otherwise it produces an explicit evaluation failure. No failure path may publish `SUITABLE`.

## 9. Dependency direction and non-circularity

This evaluator consumes eligibility, metadata, parameters, and analysis context. It publishes one assessment per candidate. It does not consume its own output, the minimum-set selection result, application orchestration, drawing lifecycle state, or a future indicator instance state.

Permitted flow:

`availability/compatibility → disposition → per-candidate suitability rules → assessment model → minimum-set selection`

The assessment model is a result contract, not an upstream decision source. The minimum-set selector consumes assessments but cannot feed back into the per-candidate evaluation.

## 10. Required verification

Tests MUST cover:
- blocked/missing disposition cannot pass;
- exact capability match passes only when every required predicate passes;
- unsupported capability is rejected;
- missing/ambiguous context yields indeterminate;
- invalid parameter is rejected;
- unresolved parameter dependency cannot pass;
- stale/conflicting evidence cannot pass;
- hard disqualifier cannot be overridden by a score;
- output contains reasons and provenance;
- evaluator failure never emits a suitable result;
- assessment is reproducible for identical versioned inputs.

## 11. Readiness limitation

The analysis-context and shared error contracts must be made typed by their owning domains before implementation. This document deliberately treats their identifiers as opaque and does not invent their schema. Cross-domain contract tests are required before the domain can be approved.
