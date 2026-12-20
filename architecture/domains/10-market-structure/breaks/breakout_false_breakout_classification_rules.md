<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0206
FILE_NAME: breakout_false_breakout_classification_rules.md
FILE_PATH: architecture/domains/10-market-structure/breaks/breakout_false_breakout_classification_rules.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: breaks
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_TYPED_CONTRACT_AND_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the classification criteria distinguishing a sustained breakout from a failed or false breakout around a qualified reference level.
SCOPE: Break attempt identity, acceptance beyond level, follow-through evidence, rejection/return conditions, observation window, and sustained/failed/indeterminate verdict.
OUT_OF_SCOPE: BOS definition, liquidity sweep candidate generation, support/resistance detection, and trading action selection.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data normalized candle/price observations, qualified level references from strength assessment, confirmed swing references, level reaction/retest evidence, structure evidence freshness, and rulebook version only.
FORBIDDEN_DEPENDENCIES: External market feeds, hidden order-book claims, order execution, position sizing, and chart presentation implementation.
DEPENDENCY_DIRECTION: Consumes an already identified break attempt and classifies its subsequent visible outcome; it does not own initial level discovery or BOS semantics.
UPSTREAM_DEPENDENCIES: 09-market-data candle/price observations; support/resistance candidate generation and strength/qualification; level reaction/rejection and level-retest evidence; structure evidence freshness; rulebook version.
DOWNSTREAM_CONSUMERS: Structure conflict handling, trend transition classification, liquidity sweep interpretation, and 11-intelligence.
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
DATA_OWNERSHIP: 10-market-structure owns breakout-versus-false-breakout classification. Source price evidence and reference-level definitions remain owned by their respective domains.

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

## Normative specification — breakout and false-breakout outcome

### Ownership boundary
This file owns the outcome classification of an identified break attempt around a qualified reference level. It does not own level discovery, touch geometry, generic reaction/rejection, retest classification, liquidity sweep detection, or BOS semantics.

### Break-attempt identity and inputs
A break attempt must reference one qualified level ID, direction, initiating observation ID, timeframe, source provenance, and rulebook version. It consumes normalized visible price observations, canonical touch/crossing evidence, reaction evidence, optional retest evidence, and freshness state. It MUST NOT independently recalculate level bounds or touch geometry.

### Outcome rules
- attempt_observed: price has crossed the configured outer boundary in the declared direction, but the acceptance window is incomplete.
- sustained_breakout: the configured acceptance condition beyond the reference and the required follow-through condition are both satisfied using admissible observations.
- failed_breakout: the configured failure condition is satisfied, including return to the pre-break side within the declared observation window.
- indeterminate: evidence is incomplete, contradictory, stale, or the observation window expires without satisfying either sustained or failed criteria.
- unavailable: required source/reference evidence is invalid or absent.

Acceptance, follow-through, failure, and time-window parameters MUST be explicit, versioned rulebook parameters. No numeric thresholds may be inferred or hard-coded by this file. A retest is optional supporting evidence unless the active rulebook explicitly requires it; the classifier must not reimplement retest criteria.

### Separation from BOS and sweep
A generic breakout is not automatically a BOS. BOS remains the separate classification of a confirmed structural swing break. A sweep candidate is not automatically a failed breakout, and a failed breakout is not automatically a sweep. Both classifiers may describe the same visible episode when their independent predicates are met; their outputs must retain a shared episode correlation key and distinct classification identities.

### Output and lineage
The outcome must preserve break-attempt identity, level ID, direction, initiating and follow-through observation IDs, consumed touch/reaction/retest IDs, observation window, freshness, provenance, and rulebook version. It must not erase or rewrite the source evidence or a parallel sweep classification. Canonical event identity/schema remains governed by 03-contracts and structure event semantics.

### Acceptance scenarios
- Boundary crossing with incomplete acceptance window remains attempt_observed.
- Acceptance and follow-through meeting the rulebook yields sustained_breakout.
- Return to the pre-break side meeting failure criteria yields failed_breakout.
- Stale, contradictory, or insufficient evidence yields indeterminate/unavailable.
- A generic breakout does not create BOS without the BOS rule's confirmed swing predicate.
- A sweep candidate and failed breakout may coexist only as distinct classifications linked to the same episode, not as interchangeable labels.
