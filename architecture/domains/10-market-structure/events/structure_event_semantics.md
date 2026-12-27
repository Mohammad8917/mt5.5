<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0210
FILE_NAME: structure_event_semantics.md
FILE_PATH: architecture/domains/10-market-structure/events/structure_event_semantics.md
FILE_VERSION: 0.2.1
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: events
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the domain meaning and lifecycle semantics of market-structure events emitted by structural classification rules.
SCOPE: Market-structure-specific event vocabulary, subject/reference semantics, ordering, confirmation, supersession, invalidation, and cross-classification relationships.
OUT_OF_SCOPE: Generic event envelope/schema; event transport/subscription; event detection algorithms; intelligence-level interpretation and lifecycle.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 10-market-structure rule outputs and rulebook version; 03-contracts generic event envelope and structure event reference contracts only.
FORBIDDEN_DEPENDENCIES: Implementing event bus transport, changing generic event envelope, redefining detection criteria, and owning application subscription lifecycle.
DEPENDENCY_DIRECTION: Structure rules emit domain events using the generic envelope; this file defines only market-structure-specific event semantics and lifecycle meaning.
UPSTREAM_DEPENDENCIES: break_attempt_detection_rules.md; break_of_structure_rules.md; breakout_false_breakout_classification_rules.md; 10-market-structure classified outputs and rulebook identity; 03-contracts event envelope/versioning contracts.
DOWNSTREAM_CONSUMERS: 07-terminal/08-chart consumers where relevant, 11-intelligence, 16-application event orchestration, and persistence.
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
DATA_OWNERSHIP: 10-market-structure event semantics owns domain event meaning and lifecycle relations only. 03-contracts owns generic envelope/versioning; detection rules own event predicates; 16-application owns subscription orchestration.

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

## Normative structure-event semantics

1. This document exclusively owns the meaning and lifecycle relationships of market-structure event types. It MUST NOT own the detection predicate that emits any event.
2. Every event MUST identify its event type, structural subject/reference, direction where applicable, source event/evidence references, rulebook version, occurrence time, confirmation time where distinct, and lifecycle state.
3. BOS, CHoCH, breakout_attempt, sustained_breakout, failed_breakout, retest, role_reversal, invalidation, and supersession MUST remain distinct semantic event types. Similar timestamps or shared candles MUST NOT collapse them into one event.
4. A single underlying price episode MAY support multiple orthogonal event classifications. Such events MUST retain distinct identities/types while linking to the same source episode or evidence lineage.
5. A later failed-breakout outcome MUST NOT rewrite a previously confirmed BOS event. A later invalidation or reversal MUST be represented as a new event linked to the affected prior event.
6. Event ordering MUST distinguish occurrence, confirmation, observation, and publication times where they differ. Wall-clock arrival order MUST NOT be substituted for market/event order.
7. Confirmation, supersession, invalidation, and correction MUST be explicit lifecycle transitions with source-event references. Events MUST NOT be silently edited or deleted.
8. The generic envelope, schema versioning, transport, and subscriptions remain owned by their respective contract/application/platform domains.
9. Downstream intelligence MAY interpret event significance but MUST NOT change the originating structural event meaning.

## Acceptance criteria

- Every event type has one stable domain meaning and an owning detection rule.
- Distinct classifications from the same price episode remain separately addressable and linked.
- BOS confirmation and breakout outcome are not conflated.
- Occurrence and confirmation times remain distinguishable.
- Supersession/invalidation creates linked lifecycle events rather than rewriting history.
- Generic event envelope and transport are not duplicated here.
