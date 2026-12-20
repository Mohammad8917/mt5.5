<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0203
FILE_NAME: market_observation_completeness.md
FILE_PATH: architecture/domains/09-market-data/quality/market_observation_completeness.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 09-market-data
SUBDOMAIN: quality
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines how completeness of a visible market observation set is measured and classified against the expected visible chart scope.
SCOPE: Expected versus observed candles/axis labels, missing intervals, viewport edge truncation, partial candle coverage, and completeness verdict semantics.
OUT_OF_SCOPE: Raw extraction algorithms, uncertainty scoring, freshness classification, and market interpretation.
OWNER: 09-market-data
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Observation batch/candle/price/time models, 08-chart viewport/visible-range contracts, and 06-observation capture evidence only.
FORBIDDEN_DEPENDENCIES: Filling missing values from external feeds, interpolating absent candles as facts, changing source evidence, and market analysis algorithms.
DEPENDENCY_DIRECTION: Consumes the declared visible viewport scope and extracted observations to classify completeness; it never manufactures missing observations.
UPSTREAM_DEPENDENCIES: 08-chart viewport/visible-range; 06-observation capture evidence; visible candle/axis extraction; observation batch model.
DOWNSTREAM_CONSUMERS: 10-market-structure and 11-intelligence consumers, analysis abstention, and application workflow quality gates.
PUBLIC_INTERFACES: MarketObservationCompleteness.evaluate(batch_ref, viewport_ref, timeframe_ref, policy_version) → CompletenessVerdict.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Immutable batch reference; chart snapshot/viewport scope; timeframe identity; visible time-axis resolution; member observations and partial/unknown statuses; completeness policy version.
OUTPUTS: Immutable COMPLETE, PARTIAL, UNKNOWN, or INCONSISTENT verdict with expected/observed coverage, missing intervals/reasons, and evidence references.
PRECONDITIONS: Batch context matches viewport/chart/timeframe; visible range and ordering are resolved sufficiently to define expected scope.
POSTCONDITIONS: No missing observation is synthesized; COMPLETE is emitted only when every expected member in declared visible scope is accounted for.
ERROR_CONTRACT: BATCH_CONTEXT_MISMATCH; VIEWPORT_SCOPE_UNKNOWN; TIMEFRAME_UNKNOWN; MEMBER_GAP; CHRONOLOGY_AMBIGUOUS; MEMBER_INCONSISTENT.
FAILURE_BEHAVIOR: Return PARTIAL/UNKNOWN/INCONSISTENT with reasons; never discard gaps to force COMPLETE.
VALIDATION_RULES: Check viewport generation, timeframe, visible range, expected candle intervals, member visibility/partial state, chronology, and source references.
DATA_OWNERSHIP: 09-market-data owns completeness criteria and verdicts for normalized market observations. 08-chart owns expected viewport scope; 06-observation owns captured frame evidence.

INVARIANTS: Completeness is scoped only to captured viewport; it is independent from freshness, certainty, and market interpretation.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Evaluation is deterministic from immutable batch/scope inputs.
THREAD_SAFETY: Read-only evaluator is safe for concurrent use.
RESOURCE_MANAGEMENT: Evaluator uses references and bounded temporary state; it does not retain source image buffers.
SECURITY_REQUIREMENTS: Completeness cannot authorize use of inadmissible sources or override visible-source policy.
PRIVACY_REQUIREMENTS: Verdicts contain only necessary chart/viewport coverage metadata.
LOGGING_POLICY: Log verdict and missing-coverage reason codes, not raw screenshots or full market values.
OBSERVABILITY: Expose coverage status, expected/observed counts, gap count, and ambiguity reasons.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Property/contract tests for expected visible intervals, gaps, partial edges, and unknown chronology.
UNIT_TESTS: Status derivation, gap detection, partial/forming candle handling.
INTEGRATION_TESTS: Batch, viewport, timeframe, and time-axis resolution consistency.
CONTRACT_TESTS: Downstream analysis gates consume completeness verdict without mutating batch.
REGRESSION_TESTS: No gap suppression or interpolation to COMPLETE.
NEGATIVE_TESTS: Unknown viewport, missing timeframe, mixed batch, unobserved expected candle.
EDGE_CASE_TESTS: Partial first/last candle, forming candle, ambiguous time labels, zoomed viewport.
ACCEPTANCE_CRITERIA: COMPLETE exactly reflects all expected observations in the declared visible scope; uncertainty never yields COMPLETE.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Verdict status and coverage semantics are versioned.
BACKWARD_COMPATIBILITY: Changes to completeness rules require policy version increment and consumer impact review.
BREAKING_CHANGE_POLICY: Breaking status semantics require ADR and downstream contract tests.
DEPRECATION_POLICY: Deprecated completeness fields require replacement mapping.
MIGRATION_REQUIREMENTS: Historical verdicts retain original scope/policy; reevaluation creates a new verdict.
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

# Market Observation Completeness Contract

## 1. Responsibility

This contract measures whether the observed candle/axis records cover the expected visible chart scope. It owns completeness verdicts, not extraction, freshness, or market interpretation.

## 2. Required inputs

Inputs are:
- market-observation batch reference and member observations;
- chart snapshot and viewport-generation references;
- visible time-axis coordinate range and resolved time anchors;
- declared chart timeframe;
- visible candle extraction candidates and their partial/unknown states;
- completeness policy version.

The expected scope is limited to the captured viewport. It MUST NOT be expanded to hidden chart history.

## 3. Completeness outcomes

Return exactly one:
- COMPLETE: all expected observations within the declared visible scope are present and mutually consistent.
- PARTIAL: some expected visible observations are missing, clipped, or unresolved, with explicit gaps/reasons.
- UNKNOWN: expected scope or ordering cannot be established reliably.
- INCONSISTENT: observed members conflict with chart identity, viewport generation, timeframe, or resolved chronology.

## 4. Rules

- A missing expected candle remains missing; it MUST NOT be interpolated or copied from another source.
- Partial candles at viewport edges are explicitly marked and do not count as fully observed candles.
- The forming candle is assessed separately from closed candles.
- If time-axis resolution is ambiguous, completeness cannot be COMPLETE.
- A screenshot/viewport that does not expose the full declared interval cannot be represented as complete for a larger interval.
- Completeness is not a quality score and does not imply freshness or analytical confidence.

## 5. Inputs and outputs

Input is a batch, visible viewport scope, timeframe, and observed member statuses.

Output is an immutable completeness verdict with expected/observed coverage, missing intervals/reasons, policy version, and evidence references.

## 6. Failure behavior

Missing viewport generation, unknown timeframe, ambiguous time anchors, or inconsistent chart context yields UNKNOWN/INCONSISTENT. The evaluator MUST NOT silently drop missing intervals to obtain COMPLETE.

## 7. Dependency direction

market observation batch + viewport/timeframe + resolved visible anchors → completeness verdict → analysis readiness / market-structure consumers

The batch does not depend on completeness verdicts.

## 8. Required verification

Test full coverage, missing middle candle, partial viewport edges, forming candle, ambiguous time labels, mixed timeframe, and no interpolation of missing values.

