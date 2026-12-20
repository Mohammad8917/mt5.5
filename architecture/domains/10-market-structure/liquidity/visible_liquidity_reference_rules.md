<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0223
FILE_NAME: visible_liquidity_reference_rules.md
FILE_PATH: architecture/domains/10-market-structure/liquidity/visible_liquidity_reference_rules.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: liquidity
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_TYPED_CONTRACT_AND_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines which visible chart structures may be treated as candidate liquidity reference pools.
SCOPE: Eligible reference structures such as confirmed swing extremes and qualified equal highs/lows, clustering criteria, evidence sufficiency, and visibility constraints.
OUT_OF_SCOPE: Liquidity sweep detection, hidden order-book liquidity, broker depth, and external market liquidity estimation.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data visible candle/price observations and precision, confirmed swing outputs, and qualified support/resistance levels from strength assessment only.
FORBIDDEN_DEPENDENCIES: External market data feeds, hidden order-book or DOM claims, order execution, and chart UI implementation.
DEPENDENCY_DIRECTION: Produces candidate visible liquidity references consumed by sweep-candidate rules; it does not classify subsequent price interaction with those references.
UPSTREAM_DEPENDENCIES: 09-market-data visible candle/price and precision contracts; confirmed swing classification; support/resistance candidate generation and strength/qualification; rulebook version.
DOWNSTREAM_CONSUMERS: Liquidity sweep candidate rules, structure conflict handling, 11-intelligence confluence and reporting.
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
DATA_OWNERSHIP: 10-market-structure owns visible liquidity-reference eligibility and candidate semantics. Source price observations and precision remain 09-market-data owned; hidden liquidity is out of scope.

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

## Normative specification — visible liquidity reference eligibility

### Ownership boundary
This specification owns only the eligibility and identity of a visible liquidity reference candidate. It does not detect a sweep, determine whether a later break is sustained, measure actual market liquidity, or infer resting orders. A reference is a chart-derived analytical construct, not evidence that orders are actually resting there.

### Eligible source structures
1. A single reference may originate from a confirmed swing high or confirmed swing low. A provisional swing candidate MUST NOT be promoted to a qualified liquidity reference.
2. An equal-high or equal-low cluster MUST contain at least two distinct confirmed swing observations. Repeated readings of the same swing, duplicated screenshots, or multiple observations of one underlying pivot MUST NOT count as independent members.
3. Each member MUST retain its source swing identity, timeframe, source-observation identity, and confirmation status.
4. The reference MUST be wholly supported by evidence visible in the permitted chart viewport. The system MUST NOT infer unseen members, hidden history, DOM depth, broker liquidity, or off-screen extrema.
5. The reference interval/band MUST be derived from its member prices and the versioned tolerance policy. A point level and a clustered band MUST remain distinguishable in the output.

### Tolerance and clustering
- Price tolerance MUST be expressed in canonical price units and derived from the symbol's authoritative precision plus an explicitly versioned rulebook parameter.
- The implementation MUST NOT hard-code a universal pip, point, percentage, or ATR threshold in this file.
- A cluster is eligible only when every included member satisfies the same declared clustering rule and the resulting band is reproducible from the retained members and rulebook version.
- Chaining is prohibited: a new member MUST be compared against the cluster's declared anchor/band rule, not admitted merely because it is close to any one previously admitted member.
- If precision, timeframe alignment, member identity, or tolerance parameters are unavailable or contradictory, the result MUST be ambiguous or insufficient_evidence, never qualified by guess.

### Required semantic output
A reference candidate must identify: reference ID; reference kind (confirmed_swing, equal_high_cluster, or equal_low_cluster); direction/side; lower and upper bounds; member swing IDs; timeframe; source evidence IDs; visible-viewport provenance; precision basis; rulebook version; freshness state; and qualification state (qualified, ambiguous, rejected, or stale).
The canonical machine-readable schema and stable identifier format remain owned by 03-contracts; this document defines the required meaning, not a competing schema.

### State and invalidation
A reference candidate MUST NOT be consumed as qualified until all eligibility conditions pass. Loss of required provenance, stale evidence, a superseded member, or a rulebook incompatibility MUST make the reference unavailable for new downstream classification. This does not silently rewrite historical classifications; historical outputs retain their original reference and rulebook lineage.

### Acceptance scenarios
- One confirmed swing can produce one swing reference, but not an equal-high/low cluster.
- Two distinct confirmed swings within the configured tolerance can produce a cluster if all provenance and viewport requirements pass.
- Two unconfirmed swing candidates cannot produce a qualified reference.
- Duplicate observations of one swing cannot satisfy the two-member minimum.
- A cluster that depends on an unseen/off-viewport member is rejected.
- Missing precision, stale evidence, or missing rulebook parameters produces an explicit non-qualified state.
- Replaying the same members with the same rulebook version produces the same bounds and qualification result.
