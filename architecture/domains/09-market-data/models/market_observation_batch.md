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
DEPENDENCY_DIRECTION: Batch composes immutable normalized observations from one capture context; independent quality evaluators consume the batch and emit separate verdicts; 16-application coordinates durable submission through its ObservationPersistencePort, implemented by a 15-persistence adapter.
UPSTREAM_DEPENDENCIES: Observed candle and price-level models; chart snapshot/viewport; evidence/provenance references; canonical identifiers.
DOWNSTREAM_CONSUMERS: 10-market-structure, 11-intelligence, 16-application persistence workflow, and validation consumers. 15-persistence implements the adapter only.
PUBLIC_INTERFACES: MarketObservationBatch.compose(context, member_refs) → BatchCompositionResult; MarketObservationBatch.validate(batch) → BatchStructuralValidationResult.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Immutable chart snapshot/viewport references; terminal-generation, symbol, timeframe identities; evidence/provenance references; ordered observed-candle and observed-price member references; extraction method/version; capture interval.
OUTPUTS: Immutable single-context batch with stable batch identity, schema version, member references/order, shared context, composition status, and explicit completeness reasons.
PRECONDITIONS: All members and context references are valid; every member is traceable to one admissible visible capture; batch scope is one chart/symbol/timeframe/terminal generation/viewport generation.
POSTCONDITIONS: No member values are copied or synthesized; membership is immutable; mixed contexts are rejected or marked INCONSISTENT; quality verdicts remain external.
ERROR_CONTRACT: INVALID_MEMBER_REFERENCE; CONTEXT_MISMATCH; DUPLICATE_MEMBER; INVALID_ORDERING; SOURCE_NOT_ADMISSIBLE; INCOMPLETE_CONTEXT; SCHEMA_VERSION_UNSUPPORTED.
FAILURE_BEHAVIOR: Return explicit REJECTED/INCONSISTENT/UNKNOWN composition result; never repair missing members or merge incompatible capture contexts.
VALIDATION_RULES: Validate all context identities, evidence provenance, member schema versions, viewport generation, ordering resolution, uniqueness semantics, and visible-source admissibility.
DATA_OWNERSHIP: 09-market-data owns batch identity, membership, ordering, and shared capture context. Individual observation records remain defined by their models; quality verdicts are separately owned by their evaluators; 16 owns the consumer-owned persistence port; 15 owns adapter/durable storage mechanics.

INVARIANTS: One batch represents one coherent visible capture context; no hidden/external values; no embedded quality verdict; immutable membership.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Composition is deterministic from immutable inputs; concurrent composition must not mutate shared member records.
THREAD_SAFETY: Immutable batch values may be read concurrently; no mutable global batch registry is implied.
RESOURCE_MANAGEMENT: Batch owns references only; source image/frame resources remain owned by 06-observation; durable batch storage is implemented by the 15 adapter behind the 16-owned public port.
SECURITY_REQUIREMENTS: Reject untrusted/external source references; preserve provenance chain and exact viewport boundary.
PRIVACY_REQUIREMENTS: Do not duplicate account/credential/window-private metadata into batch fields.
LOGGING_POLICY: Log batch identity and reason codes; avoid logging raw market values or screenshot contents.
OBSERVABILITY: Expose composition status, member counts, missing coverage reasons, and schema version.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Contract tests for single-context composition, immutability, provenance, and explicit partial/unknown outcomes.
UNIT_TESTS: Identity matching, membership validation, deterministic ordering, status derivation.
INTEGRATION_TESTS: Composition from 06-observation evidence and 08-chart snapshot/viewport.
CONTRACT_TESTS: 10-market-structure and 11-intelligence consume immutable batch refs without depending on persistence.
REGRESSION_TESTS: No external market-data injection; no quality verdict embedded in batch; no cross-viewport member mixing.
NEGATIVE_TESTS: Mixed symbol/timeframe/generation, missing provenance, inadmissible source, hidden member, fabricated candle.
EDGE_CASE_TESTS: Partial viewport edges, unknown chronology, duplicate observations, forming candle.
ACCEPTANCE_CRITERIA: A batch is COMPLETE only when all declared visible-scope members are present and coherent; all other cases remain explicit.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Batch identity, membership semantics, and composition outcomes are versioned public contracts.
BACKWARD_COMPATIBILITY: Changes to member identity or context semantics require explicit schema-version compatibility.
BREAKING_CHANGE_POLICY: Breaking batch changes require owner approval, ADR, migration policy, and consumer contract tests.
DEPRECATION_POLICY: Deprecated member fields require replacement mapping and removal version.
MIGRATION_REQUIREMENTS: Historical batches retain original schema/context references; migration creates a new version with lineage.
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

