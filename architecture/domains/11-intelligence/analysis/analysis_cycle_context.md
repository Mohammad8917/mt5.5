<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0243
FILE_NAME: analysis_cycle_context.md
FILE_PATH: architecture/domains/11-intelligence/analysis/analysis_cycle_context.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 11-intelligence
SUBDOMAIN: analysis
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the identity and immutable input-context metadata for one bounded market-analysis cycle.
SCOPE: Analysis cycle identifier, input observation/snapshot references, selected symbol and timeframe set, rulebook/model version references, start context, and cycle lineage.
OUT_OF_SCOPE: Analysis execution scheduling, market-state interpretation, cycle result scoring, and persistence implementation.
OWNER: 11-intelligence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Canonical analysis-cycle, request/correlation, snapshot/evidence-reference contracts, market-data identity/time contracts, and rulebook version contracts only.
FORBIDDEN_DEPENDENCIES: Acquiring market data, mutating source snapshots, owning rulebook contents, scheduling application workflows, and directly writing persistence stores.
DEPENDENCY_DIRECTION: The context records immutable inputs and versions; 16-application orchestrates execution and invokes its consumer-owned AnalysisPersistencePort; 15 implements the port without owning context meaning.
UPSTREAM_DEPENDENCIES: 03-contracts stable identity/request/trace and snapshot/evidence references; 09-market-data symbol/time context; 10-market-structure rulebook version.
DOWNSTREAM_CONSUMERS: Intelligence analysis outputs, confidence/confluence records, timeframe synthesis, reporting, and the 16-application workflow that persists the context through its public port.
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
DATA_OWNERSHIP: 11 owns analysis-cycle identity and interpretation-context metadata. Source domains own observation snapshots/rulebooks; 16 owns execution scheduling and the public persistence port; 15 owns adapter/durable storage mechanics.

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

# Analysis Cycle Context Contract

## 1. Responsibility

This contract defines the immutable identity and input context for one bounded analysis cycle. It records which request, observations, chart snapshot, symbol/timeframes, analytical requirements, and rule/model versions the cycle uses.

It does not schedule execution, acquire market data, interpret market state, score results, select tools, or persist records.

## 2. Required context fields

Each context MUST contain:
- stable analysis-cycle identity;
- originating analysis-request/correlation reference;
- terminal and chart identity references;
- chart snapshot reference and verification/completeness state;
- market-observation batch/snapshot references;
- symbol and timeframe set from the source market-data context;
- explicit requested analysis outputs/capability requirement references supplied by the originating request;
- rulebook/model version references used by the cycle;
- start timestamp and context schema version;
- optional parent/superseded-cycle references for reassessment lineage.

Tool-capability requirement references are opaque to this domain. 12-analysis-tools owns their interpretation and validation; this context only records the requested set without changing its meaning.

## 3. Immutability and source ownership

- A context is immutable once published.
- Source snapshots and chart state remain owned by their source domains; this context stores references only.
- The context must preserve the exact versions of observations, chart snapshot, rulebooks, and models used.
- Missing or uncertain source information is recorded explicitly; it must not be filled from an unrelated prior cycle.
- A changed input or requirement set creates a new analysis-cycle context.
- A reassessment links to the prior cycle but does not mutate it.

## 4. Preconditions

Before a context is accepted:
- analysis request identity and correlation must resolve;
- chart and terminal identities must be unambiguous;
- all source snapshot references must resolve to the declared scope;
- required symbol/timeframe and requested output/capability references must be explicit;
- every rule/model version used must be identifiable.

If any requirement needed for tool selection is missing or ambiguous, the context remains incomplete and the selector must return INDETERMINATE rather than infer the requirement set.

## 5. Inputs and outputs

Inputs are the application analysis request, chart snapshot/verification, market observation batch, rulebook/model version references, and optional prior-cycle lineage.

Output is one immutable, versioned analysis-cycle context with explicit source references and completeness state.

## 6. Failure behavior

- Missing request/correlation identity: reject context creation.
- Ambiguous chart/terminal identity: context is invalid for downstream tool selection.
- Missing or mismatched observation/chart snapshot: mark incomplete; do not claim verified context.
- Missing requested capability/output set: selection context is INDETERMINATE.
- Unknown rule/model version: reject authoritative analysis use.
- Context persistence failure: do not report the cycle context as durably published.

## 7. Dependency direction

`03-contracts request/correlation + 07-terminal identity + 08-chart snapshot + 09-market observations + rule/model versions → analysis-cycle context → 12-analysis-tools selection and 11-intelligence analysis`

This context is upstream of tool selection and analysis. It MUST NOT depend on selection results, tool availability outcomes, attachment state, or later analysis results.

## 8. Required verification

Tests must prove immutable context creation, exact source-version binding, explicit requested capability recording, missing/ambiguous requirements causing INDETERMINATE selection context, parent-cycle lineage, and no mutation of source snapshots.

## 9. Readiness limitation

The typed analysis-request, chart-snapshot, market-observation, rulebook-version, and capability-reference contracts must be aligned with 03-contracts, 08-chart, 09-market-data, 10-market-structure, 12-analysis-tools, and 16-application before this context is implementation-ready.
