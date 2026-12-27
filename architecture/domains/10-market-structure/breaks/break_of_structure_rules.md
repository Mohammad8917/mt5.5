<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0205
FILE_NAME: break_of_structure_rules.md
FILE_PATH: architecture/domains/10-market-structure/breaks/break_of_structure_rules.md
FILE_VERSION: 0.2.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: breaks
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the criteria for classifying a confirmed break of a previously established market-structure swing level.
SCOPE: Reference swing eligibility, structural level selection, break direction, close/acceptance evidence, confirmation requirements, and BOS classification output.
OUT_OF_SCOPE: Change-of-character meaning, false-breakout outcome classification, swing detection, and trade-entry decisions.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data normalized candle/price observations, 10-market-structure confirmed swing/level outputs, structure evidence freshness, and rulebook version contracts only.
FORBIDDEN_DEPENDENCIES: Raw screen/OCR access, external market feeds, indicator attachment, order execution, position sizing, and chart drawing implementation.
DEPENDENCY_DIRECTION: Consumes confirmed swing/level and normalized price evidence; publishes a BOS classification without changing the source swing or level.
UPSTREAM_DEPENDENCIES: 09-market-data candle/price observation contracts; swing candidate/confirmation and major/minor classification; support/resistance level contracts; rulebook version.
DOWNSTREAM_CONSUMERS: Change-of-character, trend-state classification/transition, structure event semantics, and 11-intelligence interpretation.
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
DATA_OWNERSHIP: 10-market-structure owns BOS criteria and classification results. 09-market-data owns source observations; swing/level subdomains own their reference structures.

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

## Normative BOS rules

1. A BOS reference MUST be a confirmed, eligible structural swing. A provisional candidate MUST NOT be used as a break reference.
2. A BOS event MUST be evaluated from a completed candle and validated price observations. An intrabar wick or a currently forming candle alone MUST NOT establish a confirmed BOS.
3. The rule MUST identify the exact reference swing, its level, direction, confirmation time, and the candle evidence used to classify the break.
4. A bullish or bearish BOS MUST satisfy the direction-specific close/acceptance criterion defined by the approved, versioned structural rule. The rule MUST explicitly define how equality with the reference level, wick-only excursions, and gap-through observations are classified; none may be silently treated as a confirmed break.
5. Each eligible reference swing may produce at most one BOS event. Repeated closes beyond the same reference MUST NOT create duplicate events. A newly eligible swing changes the reference only under the approved structural-selection rule.
6. The event MUST preserve the reference swing identity and source-candle lineage. The break candle time and the time at which the event becomes confirmed MUST remain distinguishable.
7. If the required candle, reference swing, or continuity evidence is missing, stale, or contradictory, the result MUST be indeterminate or rejected with an explicit reason; it MUST NOT be promoted to confirmed BOS.
8. BOS classification MUST remain separate from CHoCH classification, false-breakout outcome classification, and trade-entry decisions, which are owned by their respective rules.

## Required outputs

A BOS result MUST expose its classification status, direction, reference swing identity, reference price, qualifying candle identity/time/close, confirmation time, rule version, and evidence-quality or rejection reasons.

## Acceptance criteria

- An unconfirmed swing cannot trigger BOS.
- A wick-only excursion that closes back at or inside the reference level does not qualify as BOS.
- A close exactly equal to the reference level does not qualify.
- Repeated qualifying closes against one reference swing do not produce duplicate BOS events.
- Missing or invalid reference evidence cannot yield a confirmed event.
- Tests cover bullish and bearish breaks, equality, wick-only excursions, forming candles, stale/gapped data, reference replacement, and duplicate prevention.

