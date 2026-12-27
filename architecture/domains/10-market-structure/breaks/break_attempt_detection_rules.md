<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0333
FILE_NAME: break_attempt_detection_rules.md
FILE_PATH: architecture/domains/10-market-structure/breaks/break_attempt_detection_rules.md
FILE_VERSION: 0.1.0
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
PRIMARY_RESPONSIBILITY: Defines the identity and evidence criteria for detecting an initial directional break attempt across an already qualified reference level.
SCOPE: Reference binding, directional crossing evidence, attempt identity, provisional/confirmed observation state, gap/uncertainty handling, and source-evidence linkage.
OUT_OF_SCOPE: Structural BOS/CHoCH confirmation; sustained/failed breakout outcome; level discovery; touch/reaction/retest/role-reversal semantics; liquidity-sweep interpretation; trade decisions.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data normalized OHLC/price observations, qualified reference-level contracts, symbol precision/tick-size facts, evidence freshness, and rulebook version only.
FORBIDDEN_DEPENDENCIES: Raw screen/OCR access, external market feeds, order execution, position sizing, and chart drawing implementation.
DEPENDENCY_DIRECTION: Consumes qualified reference levels and normalized price observations; emits one canonical break-attempt evidence record for BOS and breakout-outcome consumers.
UPSTREAM_DEPENDENCIES: 09-market-data normalized candle/price observations; support/resistance, confirmed swing, session, or other qualified reference-level outputs; symbol precision/tick-size; evidence freshness.
DOWNSTREAM_CONSUMERS: break_of_structure_rules.md; breakout_false_breakout_classification_rules.md; structure_event_semantics.md.
PUBLIC_INTERFACES: TBD
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Qualified reference identity and price; chart/symbol/timeframe scope; normalized observations; price precision/tick-size; evidence provenance/freshness.
OUTPUTS: Canonical break-attempt identity, direction, reference binding, crossing observation, event status, evidence references, uncertainty/rejection reason, and rule version.
PRECONDITIONS: Reference level is qualified; chart/symbol/timeframe scope is explicit; price observations and precision metadata are admissible.
POSTCONDITIONS: No source level or candle is mutated; each attempt has stable identity and traceable evidence.
ERROR_CONTRACT: Missing reference, invalid precision, stale observations, contradictory price sequence, or unsupported gap semantics produce explicit rejected/indeterminate outcomes.
FAILURE_BEHAVIOR: Fail closed; do not fabricate a crossing, direction, or attempt identity.
VALIDATION_RULES: Enforce reference/chart/symbol/timeframe binding, strict directional crossing semantics, evidence continuity, and duplicate-attempt suppression.
DATA_OWNERSHIP: This document owns initial break-attempt detection and identity only. BOS owns structural confirmation; breakout classification owns subsequent outcome; source observations and reference levels remain source-owned.

INVARIANTS: A break attempt is not a confirmed BOS, sustained breakout, failed breakout, CHoCH, or trade signal.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Attempt records and source references are immutable after publication; corrections are linked events.
CONCURRENCY_SAFETY: Duplicate or concurrent observations of the same crossing MUST resolve to one canonical attempt identity.
THREAD_SAFETY: Define at implementation boundary.
RESOURCE_MANAGEMENT: Define at implementation boundary.
SECURITY_REQUIREMENTS: No external data source or untrusted visual label may establish a reference level.
PRIVACY_REQUIREMENTS: Not applicable beyond central telemetry policies.
LOGGING_POLICY: Record event identity, reference identity, rule version, and evidence references without duplicating raw market payloads.
OBSERVABILITY: Expose provisional, confirmed, rejected, and indeterminate outcomes with reason.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: Deterministic identity and duplicate suppression are mandatory.

TEST_REQUIREMENTS: Must cover strict crossing, equality/contact-only, wick-only excursion, gap-through, stale/missing observations, duplicate suppression, chart/symbol mismatch, and incomplete candles.
UNIT_TESTS: REQUIRED
INTEGRATION_TESTS: REQUIRED
CONTRACT_TESTS: REQUIRED
REGRESSION_TESTS: REQUIRED
NEGATIVE_TESTS: REQUIRED
EDGE_CASE_TESTS: REQUIRED
ACCEPTANCE_CRITERIA: Defined below.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: PENDING
BACKWARD_COMPATIBILITY: PENDING
BREAKING_CHANGE_POLICY: TBD
DEPRECATION_POLICY: TBD
MIGRATION_REQUIREMENTS: TBD
LIFECYCLE_STATUS: SPECIFICATION_PENDING

REQUIREMENT_IDS: TBD
CONTRACT_IDS: TBD
ADR_IDS: TBD
TEST_IDS: TBD
RISK_IDS: TBD
RELATED_FILES: break_of_structure_rules.md; breakout_false_breakout_classification_rules.md; structure_event_semantics.md; level_touch_evidence_rules.md
REFERENCES: NONE
ARCHITECTURE_APPROVAL: PENDING
CODE_REVIEW_STATUS: PENDING
LAST_REVIEWED: NOT_YET_REVIEWED
REVIEWER: PENDING
-->

## Normative break-attempt rules

1. A break attempt MUST be evaluated only against an explicitly qualified reference level with stable identity, exact symbol/chart/timeframe scope, price basis, and precision context.
2. A touch or equality with the reference is not a break attempt. A directional attempt requires admissible price evidence extending strictly beyond the reference according to the symbol's canonical tick/precision rules.
3. The attempt detector MUST distinguish direction and evidence form, including close-through, wick-only excursion, and gap-through. These are evidence attributes, not BOS or sustained-breakout verdicts.
4. The detector MUST preserve the exact observation/candle identity, prior-side context, reference price/identity, observed extreme/close where applicable, occurrence time, observation time, and source freshness/integrity references.
5. Incomplete, forming, stale, discontinuous, contradictory, or missing observations MUST be marked provisional or indeterminate according to the source evidence status. They MUST NOT be promoted to a confirmed attempt without the required admissible observation.
6. Each unique crossing episode against the same reference MUST receive one canonical attempt identity. Repeated samples/candles within the same uninterrupted excursion MUST NOT create duplicate attempts. A new attempt requires a documented reset/return condition defined by the versioned rule.
7. Gap-through observations MUST be preserved as gap evidence and MUST NOT be silently treated as an ordinary continuous crossing. If the prior-side or gap boundary evidence is unavailable, the attempt is indeterminate.
8. The output MUST NOT classify structural significance, continuation, failure, retest, role reversal, liquidity sweep, or trading action. Those are independent downstream classifications.
9. BOS and breakout-outcome consumers MUST reference this same attempt identity and source evidence rather than independently redetecting the initial crossing.
10. A correction or invalidation of the underlying price evidence MUST be represented as a linked correction/invalidation event; an emitted attempt record MUST NOT be silently rewritten.

## Required outputs

Each result MUST include attempt identity, qualified reference identity, chart/symbol/timeframe scope, direction, evidence form, source observation/candle references, occurrence and observation times, attempt state, precision/tick context, rule version, and explicit uncertainty/rejection reason where applicable.

## Acceptance criteria

- Equality or contact-only evidence never creates a break attempt.
- A strict directional excursion beyond the qualified reference creates at most one canonical attempt for one crossing episode.
- Wick-only, close-through, and gap-through remain distinguishable.
- An attempt is never labelled BOS or sustained/failed breakout by this detector.
- Stale, incomplete, contradictory, or scope-mismatched evidence cannot produce a confirmed attempt.
- BOS and breakout-outcome consumers reference the same attempt identity.
- Repeated samples do not produce duplicate attempts.
- Tests cover bullish/bearish direction, equality, wick-only, close-through, gap-through, reset/new attempt, stale data, missing prior-side evidence, and duplicate suppression.
