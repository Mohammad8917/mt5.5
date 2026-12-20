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
DATA_OWNERSHIP: 09-market-data owns completeness criteria and verdicts for normalized market observations. 08-chart owns expected viewport scope; 06-observation owns captured frame evidence.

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

