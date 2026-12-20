<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0222
FILE_NAME: liquidity_sweep_candidate_rules.md
FILE_PATH: architecture/domains/10-market-structure/liquidity/liquidity_sweep_candidate_rules.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: liquidity
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_TYPED_CONTRACT_AND_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines criteria for identifying candidate liquidity sweeps around visible swing highs/lows or other qualified reference levels.
SCOPE: Sweep candidate conditions, wick/close evidence, reference-level interaction, subsequent rejection evidence, and candidate/ambiguous classification.
OUT_OF_SCOPE: Confirmed breakout/false-breakout verdict, hidden order-flow inference, actual liquidity measurement, and trade entry decisions.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data visible candle/price observations, confirmed swing and qualified level references, level-touch/reaction evidence, and structure freshness only.
FORBIDDEN_DEPENDENCIES: External market feeds, hidden order-book or institutional-flow claims, order execution, position sizing, and chart UI implementation.
DEPENDENCY_DIRECTION: Consumes visible reference pools and price interaction evidence to identify a sweep candidate; final intelligence interpretation and any breakout classification remain separate.
UPSTREAM_DEPENDENCIES: 09-market-data visible candle/price observations; visible liquidity references; confirmed swings and qualified levels; touch/reaction evidence.
DOWNSTREAM_CONSUMERS: Structure conflict handling, 11-intelligence alternative/confluence/confidence models, and Level Four reporting.
PUBLIC_INTERFACES: TBD
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Normative inputs defined below; canonical typed schema remains 03-contracts-owned and pending.
OUTPUTS: Normative semantic output defined below; canonical typed schema remains 03-contracts-owned and pending.
PRECONDITIONS: See normative specification below; executable enforcement pending implementation.
POSTCONDITIONS: See normative specification below; executable enforcement pending implementation.
ERROR_CONTRACT: TBD
FAILURE_BEHAVIOR: TBD
VALIDATION_RULES: See normative specification and acceptance scenarios below; independent validation pending.
DATA_OWNERSHIP: 10-market-structure owns visible liquidity-sweep candidate criteria and classifications. It does not claim access to hidden resting orders or actual institutional liquidity.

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

TEST_REQUIREMENTS: Acceptance scenarios below are specification-level; executable test IDs and implementation tests remain pending.
UNIT_TESTS: TBD
INTEGRATION_TESTS: TBD
CONTRACT_TESTS: TBD
REGRESSION_TESTS: TBD
NEGATIVE_TESTS: TBD
EDGE_CASE_TESTS: TBD
ACCEPTANCE_CRITERIA: See normative acceptance scenarios below; independent acceptance review pending.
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

## Normative specification — liquidity sweep candidate

### Ownership boundary
This file owns the classification of a price interaction as a candidate sweep of an already qualified visible liquidity reference. It does not own reference discovery/clustering, generic touch geometry, generic reaction/rejection, sustained breakout classification, actual liquidity measurement, or trading decisions.

### Required inputs and preconditions
A sweep assessment requires a qualified visible liquidity reference, its stable ID and bounds, canonical touch evidence, subsequent visible price observations, confirmed source swing lineage where applicable, timeframe, candle finality, freshness/provenance, and rulebook version. Provisional swing candidates and unqualified reference pools MUST NOT be used.

### Sweep-specific predicate
A candidate sweep requires all of the following:
1. Price is observed to penetrate beyond the outer boundary of the qualified reference in the direction that would run the reference (above a high-side reference or below a low-side reference).
2. A subsequent admissible observation establishes a reclaim/return to the reference's pre-penetration side or into the configured reclaim region.
3. Penetration and reclaim belong to the same traceable interaction episode and are ordered in time.
4. The observations satisfy the active rulebook's tolerance, candle-finality, and observation-window requirements.

A penetration without reclaim is penetration_only, not a sweep candidate. A reclaim without proven penetration is not a sweep. A reclaim observed only on an open candle is provisional and MUST NOT be finalized. If the configured observation window is incomplete, the state remains pending; if evidence is stale or contradictory, it is ambiguous or unavailable.

Generic touch and rejection are consumed as upstream evidence. This file MUST NOT redefine wick/body intersection, touch tolerance, or rejection magnitude. Rejection evidence may strengthen or qualify the sweep assessment only through its separately identified reaction output; it is not silently recomputed here.

### Required states
The result MUST distinguish penetration_only, sweep_candidate, pending, ambiguous, rejected, and unavailable. It MUST NOT emit a confirmed-breakout or false-breakout verdict. A candidate sweep is a chart-visible classification and does not prove hidden orders, institutional activity, or actual liquidity consumption.

### Identity and lineage
The result must retain reference ID, interaction/episode correlation key, penetration observation ID, reclaim observation ID, touch evidence ID, reaction evidence ID if available, direction, timeframe, freshness, provenance, and rulebook version. The correlation key is for linking classifiers to the same visible episode; canonical event IDs and wire schemas remain 03-contracts/structure-event semantics responsibilities.

### Acceptance scenarios
- Penetration followed by valid reclaim: sweep_candidate.
- Penetration without reclaim: penetration_only/pending, never sweep_candidate.
- Reclaim without penetration: not a sweep.
- Open-candle-only reclaim: provisional/pending.
- Unqualified reference or unconfirmed swing source: reject/abstain.
- Generic touch/rejection criteria are consumed, not duplicated.
- No output claims hidden liquidity or institutional orders.
