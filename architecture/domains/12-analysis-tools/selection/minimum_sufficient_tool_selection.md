<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0300
FILE_NAME: minimum_sufficient_tool_selection.md
FILE_PATH: architecture/domains/12-analysis-tools/selection/minimum_sufficient_tool_selection.md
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
PRIMARY_RESPONSIBILITY: Defines the principle and decision rule for selecting the smallest sufficient set of verified tools for a given analysis task.
SCOPE: Minimum sufficient tool set, redundancy avoidance, capability coverage, and selection stopping criteria.
OUT_OF_SCOPE: Individual tool suitability scoring, tool availability evidence, and market-analysis interpretation.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Versioned analysis task/context, eligible disposition results, normalized suitability assessment model/results, capability metadata, and validated parameter references only.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, position sizing, trade recommendations, and unverified tool capabilities.
DEPENDENCY_DIRECTION: Suitability and selection consume verified tool metadata and analysis context and publish selection decisions to application/analysis consumers.
UPSTREAM_DEPENDENCIES: Per-tool suitability decision rules and assessment model/results; disposition results; capability metadata; validated parameter references; authoritative analysis-context contract.
DOWNSTREAM_CONSUMERS: Application orchestration, chart/drawing, and analysis workflows.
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
DATA_OWNERSHIP: This file owns set-level coverage, redundancy, minimality, and selection outcome semantics. Per-tool suitability is owned by decision rules; market context and chart state remain source-domain owned.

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

# Minimum-Sufficient Tool Set Selection Contract

## 1. Responsibility

This contract defines how to choose the smallest sufficient set from candidates that have already passed per-tool suitability evaluation. It owns set-level coverage, redundancy avoidance, minimality, stopping criteria, and the selection result.

It does not evaluate individual tool suitability, determine availability, interpret markets, define tool capabilities, validate parameters, attach tools, or execute chart actions.

## 2. Required inputs

The selector requires:
- one explicit, versioned analysis task/context with a finite set of required capabilities or analysis outputs;
- candidate identities and capability metadata;
- a current `ELIGIBLE_FOR_SUITABILITY` disposition for each candidate;
- one normalized suitability assessment per candidate for the same context/version;
- validated parameter references for candidates whose capabilities require parameters;
- selection-policy version and any explicitly approved tie-break policy.

All candidate, context, disposition, assessment, metadata, and parameter references MUST agree on identity and version. If the task requirements cannot be represented as an explicit finite coverage set, selection is indeterminate and MUST NOT guess.

## 3. Candidate admission

A candidate may enter the optimization set only when:
- its disposition is `ELIGIBLE_FOR_SUITABILITY`;
- its assessment outcome is `SUITABLE`;
- the assessment refers to the same context/version;
- its required capabilities are explicitly declared;
- its required parameter configuration is valid;
- all required evidence and references remain applicable.

Candidates with `UNSUITABLE`, `INDETERMINATE`, missing, stale, or mismatched results MUST be excluded from the selectable set. Their exclusion reason MUST remain visible in the selection report; exclusion must not be silent.

## 4. Selection objective

Let (R) be the explicit set of required task capabilities from the analysis context. Let each admitted candidate (t) declare a set of capabilities (C(t)) that it can validly provide in this context.

The selector MUST find a set (S) such that:

[
R subseteq igcup_{t in S} C(t)
]

and (S) has the minimum cardinality among all admitted sets that satisfy the coverage requirement.

This objective is constrained by all hard compatibility, parameter, evidence, and context requirements. A smaller set is not acceptable if it fails to cover any required capability. A larger set is not acceptable when a smaller fully valid set exists.

The selector MUST NOT introduce an unrequested capability merely to justify adding another tool.

## 5. Redundancy and overlap

A candidate is redundant relative to a proposed set when removing it leaves every required capability covered and all remaining candidates valid. A selected set containing a removable candidate is not minimum-sufficient and MUST be rejected or reduced.

Capability overlap alone does not make a candidate redundant if it provides a distinct required capability or satisfies an explicit context constraint that the remaining candidates do not satisfy.

The selector MUST distinguish:
- duplicate coverage with no additional required value;
- complementary coverage needed to satisfy (R);
- optional capabilities not required by the task.

Optional capabilities MUST NOT increase the selected set unless the analysis context explicitly makes them required.

## 6. Outcomes

The selector returns exactly one outcome:
- `SELECTED`: one uniquely determined minimum-sufficient set covers all required capabilities.
- `INSUFFICIENT_COVERAGE`: no admitted candidate set covers all required capabilities; missing capabilities are reported.
- `INDETERMINATE`: required task, assessment, capability, parameter, or evidence information is missing or unresolved.
- `AMBIGUOUS_MINIMUM_SET`: multiple distinct minimum-cardinality sets satisfy all requirements and no approved tie-break policy selects among them.

The selector MUST NOT resolve ambiguity through random ordering, tool popularity, undocumented preference, or implicit scoring. A tie-break policy must be explicit, versioned, and justified by the task requirements.

## 7. Output contract

The immutable selection result MUST contain:
- selection identifier;
- analysis task/context identity and version;
- selection-policy version;
- selected candidate identities, if outcome is SELECTED;
- each selected candidate's disposition and suitability assessment references;
- required capability set and capability coverage mapping;
- excluded candidate identities and exclusion reason codes;
- redundant candidates identified during minimization;
- missing capability set for INSUFFICIENT_COVERAGE;
- competing minimum sets for AMBIGUOUS_MINIMUM_SET, where safe and bounded;
- evaluation time and provenance references.

A selected set is a recommendation to the downstream workflow for planning only. It is not attachment authorization, chart mutation permission, or a trading recommendation.

## 8. Stopping criteria

Selection stops when:
- every required capability is covered;
- no selected candidate can be removed while preserving full coverage and validity;
- no smaller valid set exists;
- ambiguity has been resolved only by an approved tie-break policy.

If these conditions cannot be established, the selector returns the corresponding non-success outcome. It MUST NOT continue adding tools merely to avoid reporting insufficient coverage.

## 9. Failure behavior

- Missing or invalid context: `INDETERMINATE`.
- Missing/blocked disposition: candidate excluded; if the remaining candidate set cannot be safely evaluated, overall result is `INDETERMINATE`.
- Missing suitability assessment: candidate excluded and reported; never assumed suitable.
- Stale or mismatched assessment: candidate excluded.
- Missing capability metadata: candidate cannot cover that capability.
- Invalid required parameters: candidate excluded.
- Optimization failure: explicit selection failure; no partial set may be labeled `SELECTED`.
- Multiple minimum sets without a tie-break policy: `AMBIGUOUS_MINIMUM_SET`.

A partial set may be returned for diagnostic purposes only, clearly marked non-selected and non-actionable.

## 10. Dependency direction and lifecycle separation

The selector consumes immutable assessments and publishes a set-level result. It MUST NOT consume indicator instance state, attachment outcomes, chart mutation results, or application orchestration state. It MUST NOT call lifecycle operations.

Permitted flow:

`availability/compatibility → disposition → per-tool suitability → minimum-sufficient selection → lifecycle planning/authorization`

Lifecycle outcomes may be reported to a later analysis cycle, but they MUST NOT retroactively alter the inputs or result of the selection that preceded them. A later cycle requires a new context and new selection evaluation.

## 11. Required verification

Tests MUST prove:
- only eligible + suitable candidates enter optimization;
- complete coverage is mandatory;
- minimum cardinality is achieved;
- any removable selected candidate is detected as redundancy;
- optional capabilities do not inflate the selected set;
- blocked/unknown candidates never enter the selected set;
- missing capability produces insufficient coverage;
- missing/stale context or assessment produces indeterminate;
- equal minimum sets produce explicit ambiguity absent tie-break policy;
- partial results are never labeled selected;
- selection does not depend on lifecycle/attachment state;
- identical versioned inputs and policy produce reproducible results.

## 12. Readiness limitation

The selector requires an authoritative typed analysis-context contract, capability metadata schema, disposition contract, and suitability assessment schema. Until all are available and contract-tested, this specification is a normative design contract, not evidence of a working selector.
