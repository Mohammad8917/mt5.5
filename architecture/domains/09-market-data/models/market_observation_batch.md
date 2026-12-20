<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0197
FILE_NAME: market_observation_batch.md
FILE_PATH: architecture/domains/09-market-data/models/market_observation_batch.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 09-market-data
SUBDOMAIN: models
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the aggregate batch model for a coherent set of visible market observations captured from one chart context.
SCOPE: Batch identity, shared symbol/chart/timeframe context, observation membership/order, capture interval, and batch-level provenance references.
OUT_OF_SCOPE: Individual candle/price schemas, extraction mechanics, completeness/freshness verdict computation, and persistence schema.
OWNER: 09-market-data
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Observed candle/price models, chart snapshot/viewport references, evidence/provenance references, and canonical identifier contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, market interpretation, trading APIs, chart rendering/state mutation, and direct persistence backend access.
DEPENDENCY_DIRECTION: Batch composes immutable normalized observations from one capture context; independent quality evaluators consume the batch and emit separate verdicts; persistence stores the batch through its repository port.
UPSTREAM_DEPENDENCIES: Observed candle and price-level models; chart snapshot/viewport; evidence/provenance references; canonical identifiers.
DOWNSTREAM_CONSUMERS: 10-market-structure, 11-intelligence, 15-persistence repositories, and validation consumers.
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
DATA_OWNERSHIP: 09-market-data owns batch identity, membership, ordering, and shared capture context. Individual observation records remain defined by their models; quality verdicts are separately owned by their evaluators; 15-persistence owns durable storage.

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

# Market Observation Batch Contract

## 1. Responsibility

This contract defines one immutable aggregate of mutually compatible visible market observations captured from one chart context. It owns batch identity, membership, ordering, and shared source context; it does not own individual candle/price fields or quality verdicts.

## 2. Required fields

A batch MUST contain:
- batch identity and schema version;
- terminal-generation and chart-snapshot references;
- chart identity, symbol identity, and timeframe references;
- viewport generation and visible-range references;
- source frame/evidence and observation-provenance references;
- capture observation interval and clock/source status;
- ordered membership references to observed candle and observed price records;
- batch composition status and explicit completeness reasons;
- extraction method/version references.

All members MUST belong to the same chart identity, symbol, timeframe, terminal generation, chart snapshot, and viewport generation unless an explicitly versioned multi-context batch type is introduced. This contract defines only the single-context batch.

## 3. Membership and ordering

- Membership contains references to immutable observation records; it does not copy their fields.
- Candle ordering follows resolved chart time, not array insertion order or pixel assumptions.
- If time resolution is UNKNOWN, the affected member remains explicitly unordered/ambiguous and the batch cannot claim fully ordered completeness.
- Duplicate observations MUST remain distinguishable until a separate deduplication policy establishes equivalence.
- A batch MUST NOT include values sourced from outside its captured viewport.
- Missing candles or labels are represented as missing coverage, never synthesized.

## 4. Composition status

Composition status is limited to:
- COMPLETE: all members required by the declared visible scope are present and mutually consistent.
- PARTIAL: some visible-scope members are missing or clipped, with reasons recorded.
- INCONSISTENT: members conflict in chart/symbol/timeframe/generation or source context.
- UNKNOWN: required context cannot be established.

This status is not a freshness, confidence, or analytical-quality verdict. Quality evaluators consume the batch and emit separate versioned verdict records. The batch MUST NOT depend on those verdicts.

## 5. Inputs and outputs

Inputs are normalized observed candle/price records, chart snapshot/viewport references, symbol/timeframe context, and shared provenance references.

Output is an immutable batch record and batch reference.

## 6. Failure behavior

Mixed chart generations, symbol/timeframe mismatch, missing required source references, or conflicting chart snapshots prevent COMPLETE. The composer MUST NOT select an arbitrary winner or silently discard conflicting members.

## 7. Dependency direction

observed candle/price records + chart snapshot/viewport + source provenance → market observation batch → independent freshness/completeness/uncertainty evaluators → downstream consumers

The batch does not import quality verdict schemas, market-structure rules, or persistence backend details.

## 8. Required verification

Test cross-generation rejection, mixed symbol/timeframe rejection, duplicate preservation, partial viewport edges, unknown time ordering, no synthetic members, and independence from quality verdict schemas.

