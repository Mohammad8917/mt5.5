<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0402
FILE_NAME: level_four_analysis_workflow.md
FILE_PATH: architecture/domains/16-application/workflows/level_four_analysis_workflow.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 16-application
SUBDOMAIN: workflows
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the application-level sequence and coordination of the approved multi-domain Level-4 chart-analysis workflow.
SCOPE: Analysis request lifecycle, ordered invocation of observation, chart context, market-structure, analysis-tool suitability, and intelligence reporting capabilities, provenance propagation, partial-result handling, and final report handoff.
OUT_OF_SCOPE: Market-structure rule definitions, indicator selection algorithms, analysis scoring, report schema/content ownership, trading recommendations, and drawing execution.
OWNER: 16-application
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 06-observation, 08-chart, 10-market-structure, 11-intelligence, and 12-analysis-tools public contracts; 16-owned AnalysisPersistencePort and EvidenceSubmissionPort; 03 generic repository/evidence contracts; canonical analysis/evidence contracts; 14-safety product boundaries only.
FORBIDDEN_DEPENDENCIES: Implementing analysis algorithms, fabricating missing observations, bypassing uncertainty/quality gates, issuing buy/sell instructions, order execution, and direct chart mutation.
DEPENDENCY_DIRECTION: 16 sequences independently owned analysis capabilities and invokes its own AnalysisPersistencePort/EvidenceSubmissionPort; 15 implements those ports only; 11 and other source domains retain exclusive ownership of payload schemas and output semantics.
UPSTREAM_DEPENDENCIES: Observation/chart snapshot contracts; 10-market-structure outputs; 12-analysis-tools suitability outputs; 11-intelligence analysis/report schemas; 16-owned AnalysisPersistencePort and EvidenceSubmissionPort; 03 generic rules; 14-safety restrictions.
DOWNSTREAM_CONSUMERS: Analyze-chart use case, report presentation, and separately gated drawing-proposal use case.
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
DATA_OWNERSHIP: 16 owns Level-4 sequencing, correlation, partial-result orchestration, and its persistence ports. Analysis rules/results/report semantics remain owned by 10-market-structure, 12-analysis-tools, and 11-intelligence respectively; 15 owns adapter/storage mechanics.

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

# Level-Four Analysis Workflow Contract


## 1. Responsibility

This workflow coordinates the ordered execution of the approved Level-Four chart-analysis use case. It owns sequencing, correlation, provenance propagation, partial-result handling, and final report handoff only.

It does not own observation extraction, chart-state interpretation, market-structure rules, tool suitability/selection algorithms, intelligence scoring, report semantics, drawing mutation, or trading decisions.

## 2. Required request context

The workflow requires:
- a stable analysis-request identity and correlation reference;
- an explicit analysis scope and requested output set;
- explicit required analysis/tool capability references where tool selection is needed;
- terminal/chart identity and user-authorized observation scope;
- applicable rulebook/model versions or an explicit version-resolution policy;
- product/safety policy version.

The workflow MUST NOT infer a required tool set from a market conclusion that has not yet been produced. Required capabilities are declared by the request/context before selection.

## 3. Ordered stages

1. **Validate request** — resolve request identity, scope, requested outputs, and policy constraints.
2. **Observe** — invoke 06-observation through public contracts; require valid frame integrity, freshness, and provenance for any observation used.
3. **Resolve chart context** — obtain 08-chart identity, aggregate state, snapshot, and verification result. A chart snapshot not verified for the requested purpose is not promoted to complete context.
4. **Normalize market observations** — consume 09-market-data batches bound to the same chart/terminal/time context.
5. **Evaluate market structure** — invoke 10-market-structure using the approved observation/context references and rulebook version.
6. **Create analysis-cycle context** — publish the immutable 11-intelligence cycle context containing exact source snapshots, symbol/timeframes, rulebook/model versions, and the explicit required capability/output references.
7. **Evaluate tool eligibility and selection** — invoke 12-analysis-tools availability/disposition/suitability/minimum-sufficient selection. The selector receives the same versioned analysis context and may return SELECTED, INSUFFICIENT_COVERAGE, INDETERMINATE, or AMBIGUOUS_MINIMUM_SET.
8. **Perform intelligence analysis** — invoke 11-intelligence analysis using only accepted source references and any valid tool-selection result permitted by the analysis request.
9. **Persist accepted analysis/evidence** — submit the 11-owned schema-versioned analysis envelope through the 16-owned AnalysisPersistencePort and evidence bundles through the 16-owned EvidenceSubmissionPort; 15-persistence implements both ports. Require the declared commit/integrity outcomes before claiming durable completion.
10. **Assemble report** — pass domain-owned result references, persistence commit references, and completeness/uncertainty metadata to the report contract and presentation use case.

Each stage MUST use public typed contracts. The workflow MUST preserve the exact source/version references across handoffs.

## 4. Selection and lifecycle separation

The selection result is a planning input. This workflow MUST NOT attach indicators, mutate chart objects, or execute terminal state-changing actions. Any later attachment/drawing workflow is a separate use case with its own 14-safety authorization, human confirmation, fail-closed gate, interaction, and postcondition verification.

The workflow MUST NOT consume the runtime instance state produced by an attachment operation in the same selection cycle. A later analysis cycle may consume a persisted, versioned state snapshot as a new input.

## 5. Partial-result semantics

The workflow returns one aggregate outcome:
- `COMPLETE`: every required stage completed with valid, sufficiently fresh, consistent inputs and required outputs.
- `PARTIAL`: at least one optional/non-critical stage is unavailable and the request policy explicitly permits a partial report; all omissions are listed.
- `BLOCKED`: a required stage was rejected, failed, or could not establish a safety/quality prerequisite.
- `INDETERMINATE`: the outcome of a required stage or source state cannot be established.

A PARTIAL or INDETERMINATE report MUST NOT be labeled a complete Level-Four analysis. Missing observations, unavailable tools, unknown selection, and conflicting evidence must remain visible; the workflow cannot fabricate substitutes.

If tool selection is required and returns anything other than SELECTED, the workflow must not claim tool-supported analysis was completed. It may continue only independent analysis stages explicitly permitted by request policy and must preserve the blocked selection outcome.

## 6. Inputs and outputs

Inputs are the analysis request, observation/evidence references, chart snapshot/verification, market observation batch, market-structure outputs, analysis-cycle context, tool-selection result, rulebook/model versions, 15 persistence commit results, and safety/product policy references.

Output is an immutable workflow result containing:
- request/cycle identity and correlation;
- aggregate outcome;
- ordered stage outcomes;
- domain result references;
- source/evidence and version lineage;
- missing/partial/blocked reason codes;
- final report reference where produced;
- workflow version and timestamps.

The workflow does not embed domain-owned payloads or rewrite their semantics.

## 7. Failure behavior

- Invalid request: reject before invoking domains.
- Required observation/chart verification failure: BLOCKED or INDETERMINATE; no fabricated input.
- Domain operation rejection/failure: preserve operation result and stop dependent stages.
- Unknown operation outcome: stop dependent state-changing work and reconcile.
- Tool selection non-success: do not claim tool-supported analysis.
- Report persistence/publication failure: do not report COMPLETE.
- Cancellation: preserve completed stage references and return explicit CANCELLED/partial outcome according to the operation-result contract.

## 8. Dependency direction

`request → observation/chart/market data → market structure + analysis context → tool selection → intelligence analysis → 16-owned persistence ports → 15 adapters/storage → report handoff`

The application coordinates its consumer-owned public ports. 15-persistence implements those ports and is not a direct workflow dependency. Domain algorithms, payload schemas, and invariants remain exclusively owned by their source domains. No domain may depend on application orchestration or a 15-private adapter.

## 9. Required verification

Tests must prove stage ordering, same-context reference propagation, no tool requirement inference, selection non-success handling, partial/blocked/indeterminate distinction, no chart mutation or attachment in this workflow, no same-cycle lifecycle feedback, and no COMPLETE result when any required stage lacks valid evidence.
