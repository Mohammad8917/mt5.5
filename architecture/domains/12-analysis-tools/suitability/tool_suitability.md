<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0302
FILE_NAME: tool_suitability.md
FILE_PATH: architecture/domains/12-analysis-tools/suitability/tool_suitability.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: suitability
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the normalized suitability assessment model for a tool against one analysis context.
SCOPE: Suitability dimensions, evidence references, outcome vocabulary, and assessment provenance.
OUT_OF_SCOPE: Selection algorithm, tool family catalog, and tool execution workflow.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved catalog identity, eligible disposition result, capability metadata, parameter schema/validation outcomes, and versioned analysis-context contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, position sizing, trade recommendations, and unverified tool capabilities.
DEPENDENCY_DIRECTION: Suitability and selection consume verified tool metadata and analysis context and publish selection decisions to application/analysis consumers.
UPSTREAM_DEPENDENCIES: Approved native tool catalog; unsupported/unverified disposition; capability metadata; parameter schema, constraints and validation; authoritative analysis-context contract.
DOWNSTREAM_CONSUMERS: Per-tool suitability decision rules and minimum-sufficient tool selection.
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
DATA_OWNERSHIP: This file owns the normalized assessment result shape and outcome vocabulary. Decision rules own evaluation predicates; minimum-sufficient selection owns set optimization; market context and chart state remain source-domain owned.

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

# Tool Suitability Assessment Model

## 1. Responsibility

This document defines the normalized, immutable assessment record used to express whether one eligible tool fits one specific analysis task/context. It defines the assessment dimensions, result vocabulary, evidence/provenance requirements, and result invariants.

It does not define the evaluation algorithm, thresholds, ranking, minimum-set optimization, availability, compatibility, or execution. Those responsibilities remain in their dedicated contracts.

## 2. Preconditions

An assessment MUST NOT be created unless:
- the candidate has a valid `ELIGIBLE_FOR_SUITABILITY` disposition for the same tool identity and environment/build scope;
- the tool identity and capability metadata resolve unambiguously;
- the analysis-context reference is versioned and authoritative;
- required parameter schema and parameter validation outcomes are available where the tool requires parameters;
- all source references are internally consistent.

If any precondition is not met, the assessment outcome is `INDETERMINATE`; it MUST NOT be interpreted as suitable.

## 3. Assessment outcome vocabulary

Exactly one outcome is required:
- `SUITABLE`: all mandatory suitability predicates defined by the decision-rules contract pass for this context.
- `UNSUITABLE`: at least one authoritative hard disqualifier applies.
- `INDETERMINATE`: required evidence, context, capability, or validation is missing, stale, conflicting, or cannot be evaluated.

The model does not define a numeric score. A score MUST NOT replace hard constraints or turn an indeterminate assessment into a suitable one.

## 4. Normalized assessment dimensions

Each applicable dimension is represented as `PASS`, `FAIL`, `NOT_ESTABLISHED`, or `NOT_APPLICABLE`, with a reason and evidence reference where relevant.

| Dimension | Question | Authority |
|---|---|---|
| task_relevance | Does the capability address an explicit requirement in this analysis context? | Decision rules + analysis context |
| capability_support | Does the tool metadata declare the required operation/capability? | Tool capability metadata |
| build_and_environment_eligibility | Is the candidate eligible for this exact environment/build? | Disposition result |
| parameter_validity | Are required parameter definitions and supplied values valid? | Parameter contracts |
| input_data_compatibility | Are required inputs available from approved observation/context contracts? | Source domains + decision rules |
| evidence_quality | Is the evidence sufficient, applicable, and current? | Evidence owner + decision rules |
| constraint_compliance | Are all mandatory tool/context constraints satisfied? | Decision rules |

A dimension may be marked `NOT_APPLICABLE` only when the decision-rules contract explicitly says the dimension does not apply to that tool/task. It MUST NOT be used as a substitute for missing evidence.

## 5. Assessment record

Every assessment MUST include:
- assessment identifier generated under the owning identity policy;
- tool identity and source classification;
- disposition-result reference;
- analysis-context identifier and version;
- capability-metadata version/reference;
- parameter schema and validation references, when applicable;
- dimension results with reasons and evidence references;
- final outcome;
- decision-rules version;
- evaluation timestamp;
- provenance references sufficient to reproduce the assessment.

The record is immutable. A changed context, tool metadata, disposition, parameter value, or rules version requires a new assessment record.

## 6. Outcome derivation invariants

- Any applicable dimension with `FAIL` caused by an authoritative hard constraint makes the outcome `UNSUITABLE`.
- Any required dimension with `NOT_ESTABLISHED` makes the outcome no better than `INDETERMINATE`.
- `SUITABLE` requires all mandatory dimensions to be `PASS` or explicitly `NOT_APPLICABLE`.
- A disposition other than `ELIGIBLE_FOR_SUITABILITY` forbids creation of a `SUITABLE` assessment.
- No weighted average, score, or majority vote may override a failed mandatory dimension.
- The assessment model MUST NOT infer facts absent from its referenced inputs.

## 7. Errors and failure behavior

Malformed or mismatched references produce an explicit invalid-assessment failure. Missing evidence produces `INDETERMINATE` only when the assessment can still be validly recorded with the missing predicate identified; otherwise it produces an explicit evaluation failure. Neither condition may produce `SUITABLE`.

The shared typed error envelope is owned by 03-contracts and remains a dependency to be completed.

## 8. Dependency direction

The model is consumed by the decision-rules evaluator and by minimum-sufficient selection as an immutable result. It does not depend on either evaluator or selection algorithm. It does not own catalog, availability, disposition, context, or chart state.

Permitted flow:

`eligible candidate + metadata + parameters + analysis context → decision rules → assessment record → minimum-sufficient selection`

## 9. Required verification

Tests MUST prove:
- each outcome is representable without ambiguous nulls;
- a blocked disposition cannot yield SUITABLE;
- missing required evidence yields INDETERMINATE or explicit failure;
- one failed hard constraint cannot be averaged away;
- context/version changes invalidate reuse;
- records preserve the exact rules and source references;
- the model does not include ranking or set-selection fields.

## 10. Readiness limitation

This model defines a stable result vocabulary, not a completed executable interface. Implementation readiness requires the decision-rules, disposition, parameter, analysis-context, and 03-contracts schemas to expose compatible typed references and error behavior.
