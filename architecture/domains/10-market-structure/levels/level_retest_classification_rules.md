<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0214
FILE_NAME: level_retest_classification_rules.md
FILE_PATH: architecture/domains/10-market-structure/levels/level_retest_classification_rules.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: levels
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_TYPED_CONTRACT_AND_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines classification of a subsequent retest of an established market level after its initial interaction or confirmed break.
SCOPE: Retest eligibility, temporal and price proximity, approach direction, touch/reaction outcome, and confirmed/failed/ambiguous retest classification.
OUT_OF_SCOPE: Initial level touch detection, first reaction assessment, role reversal policy, and trade-entry decisions.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Qualified level identity/history from support/resistance strength assessment, 09-market-data candle/price observations, level-touch and reaction assessment outputs, structure evidence freshness, and rulebook version only.
FORBIDDEN_DEPENDENCIES: Re-detecting the original level, using unverified intrabar data as confirmed retest, external market feeds, and order execution.
DEPENDENCY_DIRECTION: Consumes established level history and new touch/reaction evidence to classify a later retest; it does not own level discovery or the separate role-reversal transition.
UPSTREAM_DEPENDENCIES: Support/resistance candidate generation and strength/qualification; level-touch evidence; level reaction/rejection assessment; 09-market-data candle/price observations.
DOWNSTREAM_CONSUMERS: Support/resistance role reversal, breakout/false-breakout classification, structure conflict handling, and 11-intelligence.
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
DATA_OWNERSHIP: 10-market-structure owns retest classification. Level identity/discovery, raw observations, and role-reversal policy remain separately owned.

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

## Normative specification — retest classification

### Ownership boundary
This file owns only classification of a subsequent revisit to an existing qualified level after a distinct initial interaction or break. It consumes level identity/history, touch evidence, and reaction evidence. It does not own initial touch geometry, generic reaction/rejection, level discovery, role reversal, BOS, or breakout verdicts.

### Retest eligibility
A retest candidate requires the same stable qualified level identity as the initiating interaction; a recorded initiating interaction or qualifying break event; observable separation from the level after that initiating event; a later, distinct touch assessment; and ordered timestamps and compatible timeframe/provenance.
Continuous contact, repeated screenshots of the same candle, or multiple reads of one price event MUST NOT create multiple retests. The separation/re-arm condition and maximum observation window MUST be controlled by the versioned rulebook. If separation cannot be established, classify not_a_distinct_retest or ambiguous.

### Classification
A retest result is one of:
- candidate: a distinct revisit is detected but its response window is incomplete;
- held: the revisit response satisfies the configured hold/acceptance criteria;
- failed: the revisit response satisfies the configured failure criteria;
- ambiguous: evidence is contradictory, incomplete beyond the permitted window, or cannot establish the required relation;
- expired: the rulebook observation window elapsed without sufficient evidence;
- not_a_distinct_retest: the revisit/re-arm preconditions were not met.

The exact hold/failure measurements and time limits MUST be versioned rulebook parameters. A held retest is not a trade signal and does not by itself prove a role reversal.

### Dependency direction
Touch geometry comes only from level_touch_evidence_rules.md; reaction/rejection meaning comes only from level_reaction_rejection_assessment.md. This file may combine their outputs to classify the later revisit but MUST NOT restate their underlying criteria. Breakout classification may consume the retest result, but the retest classifier MUST NOT depend on the breakout verdict.

### Output and lineage
Every result must retain initiating event ID, level ID, subsequent touch ID, reaction ID where available, separation evidence, timeframe, observation window, freshness, provenance, rulebook version, and retest state. The canonical typed schema remains owned by 03-contracts.

### Acceptance scenarios
- A second, distinct revisit after verified separation may become a retest candidate.
- Continuous contact does not create a retest.
- Re-reading the same candle does not create a new retest.
- An incomplete response remains candidate/pending.
- Missing separation, stale evidence, or incompatible level identity cannot produce held.
- A retest result never changes the original level or touch record.
