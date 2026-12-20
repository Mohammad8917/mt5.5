<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0208
FILE_NAME: market_structure_conflict_handling.md
FILE_PATH: architecture/domains/10-market-structure/conflicts/market_structure_conflict_handling.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: conflicts
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_TYPED_CONTRACT_AND_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines how contradictory or competing market-structure classifications are represented and dispositioned without forcing unsupported consensus.
SCOPE: Conflict categories, source/timeframe scope, precedence constraints, evidence comparison, unresolved verdicts, and traceable conflict outcomes.
OUT_OF_SCOPE: Individual signal detection, intelligence-level multi-timeframe interpretation, and trading decision logic.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Outputs from 10-market-structure swing, break, trend, level, pattern, and zone rules; rulebook versions; and canonical structure evidence contracts only.
FORBIDDEN_DEPENDENCIES: Rewriting source observations, hiding conflicting classifications, forcing a winner without rule-based evidence, external data, and order execution.
DEPENDENCY_DIRECTION: Consumes independently produced structure classifications and records their consistency or conflict; it does not change the underlying rule outputs.
UPSTREAM_DEPENDENCIES: 10-market-structure rule outputs and version identities; 09-market-data observation provenance; structure evidence freshness policy.
DOWNSTREAM_CONSUMERS: Structure event semantics, 11-intelligence alternatives/confluence/confidence, and validation.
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
DATA_OWNERSHIP: 10-market-structure owns structural conflict classification and disposition records. Each detection rule owns its original output; intelligence owns higher-level interpretation.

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

## Normative specification — structural classification conflicts

### Ownership boundary
This policy records and dispositions conflicts between independently produced market-structure classifications. It MUST NOT alter, recompute, suppress, or silently select the source rule outputs. Each source rule remains authoritative for its own predicate.

### Comparison identity
Before comparing two outputs, the conflict evaluator must establish whether they refer to the same underlying subject and episode. Comparison context includes instrument/symbol identity, timeframe, qualified reference ID where applicable, episode correlation key, observation window, source-evidence lineage, and rulebook version. Outputs that differ in timeframe, reference, or episode MUST NOT be treated as direct contradictions merely because their labels differ.

### Coexistence versus contradiction
The following pairs are not inherently contradictory and MUST remain distinct:
- BOS versus generic breakout: structural swing-break semantics versus level-break outcome.
- Sweep candidate versus failed breakout: a reclaim-based reference interaction versus the later outcome of a break attempt.
- Touch versus rejection: geometric interaction versus post-interaction response.
- Retest candidate versus breakout outcome: subsequent revisit evidence versus break-attempt disposition.

A conflict exists only when two outputs make mutually exclusive claims about the same predicate, same subject/reference, same episode, compatible observation window, and compatible rulebook context. Different classifier labels alone do not prove conflict.

### Disposition rules
The evaluator MUST preserve every original classification and its source rule/version; compare evidence completeness, freshness, provenance, candle finality, and rulebook compatibility; distinguish coexisting, conflicting, unresolved, and not_comparable; identify the exact conflicting predicate and evidence references; abstain from choosing a winner unless an explicit, versioned rulebook precedence rule applies to that exact conflict type; and never use confidence scores as an undocumented override or force consensus by majority vote.

If evidence quality differs, the evaluator may mark one result as stale, provisional, or inadmissible only when the corresponding source policy supports that status. It MUST NOT rewrite the original result. If no approved precedence rule resolves the conflict, preserve it as unresolved for 11-intelligence to report.

### Output lineage
A conflict record must retain both classification IDs, both source-rule IDs and versions, subject/reference/episode identity, comparison window, evidence references, freshness/provenance verdicts, conflict category, disposition, and any applied precedence rule/version. The canonical typed schema remains owned by 03-contracts.

### Acceptance scenarios
- BOS and generic breakout for the same episode are not automatically a conflict.
- Sweep candidate and failed breakout may coexist when both independent predicates pass.
- Opposite verdicts for the same predicate and same episode are unresolved unless an approved precedence rule applies.
- Different timeframes or different reference IDs are not direct conflicts.
- Missing lineage or incompatible rulebook versions yields not_comparable/unresolved.
- No source classification is silently deleted or rewritten.
