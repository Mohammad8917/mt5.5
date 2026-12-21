<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0250
FILE_NAME: level_four_analysis_report.md
FILE_PATH: architecture/domains/11-intelligence/reporting/level_four_analysis_report.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 11-intelligence
SUBDOMAIN: reporting
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_TYPED_CONTRACT_AND_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the semantic content model and evidence requirements of a Level Four market-analysis report.
SCOPE: Required report sections, per-timeframe findings, market-state and structure references, confluence/conflicts, confidence limitations, uncertainty, abstention, and traceability to source evidence.
OUT_OF_SCOPE: Analysis workflow sequencing, market-structure algorithms, report rendering/layout, chart drawing, and trading recommendation.
OWNER: 11-intelligence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved analysis-cycle, descriptive market-state, structure, evidence/confluence, confidence, timeframe synthesis, and abstention contracts only.
FORBIDDEN_DEPENDENCIES: Direct chart/terminal access, inventing unsupported conclusions, hiding contradictory/missing evidence, rendering toolkit dependencies, and order/trade execution.
DEPENDENCY_DIRECTION: Intelligence defines report meaning and required content; application orchestrates report production and presentation renders it without changing semantic content.
UPSTREAM_DEPENDENCIES: Intelligence analysis, confidence, evidence, timeframe, and abstention models; 10-market-structure classification outputs; 03-contracts report/evidence references.
DOWNSTREAM_CONSUMERS: 16-application Level Four workflow and its consumer-owned AnalysisPersistencePort; 17-presentation report rendering.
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
DATA_OWNERSHIP: 11 owns Level Four report semantic schema and content requirements. 16 owns workflow sequencing and its public persistence port; 17 owns rendering; source domains own original facts; 15 owns adapter/storage mechanics.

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

## Normative specification — evidence-safe market-structure reporting

### Ownership boundary
This report specification owns the semantic presentation of analysis findings and their evidence limitations. It does not recalculate market-structure predicates, change source classifications, resolve domain conflicts, access the terminal/chart, or produce trade instructions.

### Required distinction in report language
The report MUST preserve the source classification state and use language that does not overstate it:
- candidate MUST be reported as a candidate, never as confirmed structure;
- pending MUST disclose that the required observation window is incomplete;
- ambiguous and indeterminate MUST remain unresolved, not be converted into a directional conclusion;
- confirmed may be reported only when the owning rule explicitly emitted that state;
- stale, unavailable, or out-of-viewport evidence MUST be disclosed as unavailable for current inference.

A liquidity sweep candidate MUST be described as a visible price interaction with a qualified chart reference. It MUST NOT be described as proof of actual liquidity consumption, hidden resting orders, institutional activity, or broker order-book state.

A generic breakout and BOS MUST be reported as separate concepts. A sweep candidate and failed breakout may coexist as distinct classifications when each owning rule independently supports it. The report MUST NOT force one label to replace the other.

### Evidence and traceability
Each reported finding must include, or link to, its classification identity, source rule and rulebook version, symbol/instrument, timeframe, qualified reference identity where relevant, source observation/evidence IDs, observation window, candle-finality status, freshness/provenance, and conflict disposition. The report must distinguish direct observations from derived classifications and higher-level interpretation.

### Confidence and abstention
Confidence language must be bounded by evidence quality and the approved calibration policy. The report MUST NOT invent numeric probabilities or imply calibrated certainty when calibration prerequisites are absent. When required evidence is missing, stale, contradictory, or outside the visible viewport, the report must state the limitation and abstain from the unsupported conclusion.

### Acceptance scenarios
- Candidate sweep appears explicitly as candidate with reference and evidence lineage.
- Penetration without reclaim is not reported as a confirmed sweep.
- BOS and generic breakout appear as separate findings.
- Coexisting sweep and failed-breakout classifications are both retained with their shared episode reference.
- Conflicts without approved precedence are shown as unresolved.
- No report asserts hidden liquidity, institutional orders, or trading recommendations from chart-visible evidence alone.
