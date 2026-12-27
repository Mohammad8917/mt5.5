<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0205
FILE_NAME: break_of_structure_rules.md
FILE_PATH: architecture/domains/10-market-structure/breaks/break_of_structure_rules.md
FILE_VERSION: 0.4.1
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
SCOPE: Structural classification of a completed break against an eligible confirmed swing reference, including BOS confirmation evidence and output.
OUT_OF_SCOPE: Generic breakout-attempt identity; sustained/failed breakout outcome over follow-through; CHoCH meaning; swing detection; trade-entry decisions.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data normalized candle/price observations, canonical break-attempt evidence, 10-market-structure confirmed swing/level outputs, structure evidence freshness, and rulebook version contracts only.
FORBIDDEN_DEPENDENCIES: Raw screen/OCR access, external market feeds, indicator attachment, order execution, position sizing, and chart drawing implementation.
DEPENDENCY_DIRECTION: Consumes the canonical break-attempt record plus confirmed structural swing/level evidence; publishes BOS confirmation without changing the source attempt, swing, or level.
UPSTREAM_DEPENDENCIES: 09-market-data candle/price observation contracts; break_attempt_detection_rules.md; swing candidate/confirmation and major/minor classification; support/resistance level contracts; rulebook version.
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
DATA_OWNERSHIP: 10-market-structure BOS owns structural swing-break confirmation only. Breakout outcome classification owns post-attempt persistence/failure; shared source candles remain 09-market-data owned.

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

## Normative BOS boundary clarification

BOS is a structural-significance classification, not a generic breakout-persistence verdict.

1. This document owns whether a canonical break attempt against an eligible confirmed structural swing satisfies the structural BOS confirmation rule. It MUST NOT decide whether the move later sustains, fails, or returns through the reference.
2. The completed-candle evidence and structural acceptance rule required for BOS remain owned here. A later follow-through/rejection window MUST NOT be folded into BOS confirmation.
3. Breakout/false-breakout classification owns the subsequent outcome of a qualified break attempt. It MAY consume a BOS event as structural context but MUST NOT rewrite, revoke, or duplicate the BOS decision.
4. The same underlying price episode MAY legitimately produce one BOS classification and one independent breakout-outcome classification. They MUST share source-event/subject references and MUST retain distinct event types and meanings.
5. A failed breakout outcome MUST NOT retroactively erase a previously confirmed BOS. It may produce a later structural invalidation or reversal event only under the corresponding canonical rules.
6. If evidence supports a breakout attempt but not BOS, the breakout classifier may still classify its own sustained/failed/indeterminate outcome; this MUST NOT be represented as BOS.

## Acceptance criteria

- BOS is decided from structural reference eligibility and its approved completed-candle confirmation rule only.
- Follow-through and later return/rejection do not alter BOS confirmation.
- A single price episode can carry separate BOS and breakout-outcome events without duplicate identities or semantic conflation.
- Failed breakout outcome cannot silently delete or rewrite a confirmed BOS.
- BOS and breakout-outcome records preserve shared source evidence references and distinct event meanings.
