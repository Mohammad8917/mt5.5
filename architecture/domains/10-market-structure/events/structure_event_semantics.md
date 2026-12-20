<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0210
FILE_NAME: structure_event_semantics.md
FILE_PATH: architecture/domains/10-market-structure/events/structure_event_semantics.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: events
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_TYPED_CONTRACT_AND_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the domain meaning and lifecycle semantics of market-structure events emitted by structural classification rules.
SCOPE: Event types and meaning, structural subject/reference, event ordering, confirmation/supersession/invalidation semantics, and links to rulebook version.
OUT_OF_SCOPE: Generic event envelope/schema, event transport/subscription, event detection algorithms, and intelligence-level analysis lifecycle.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03-contracts generic event envelope/identifier contracts and 10-market-structure rulebook identity only.
FORBIDDEN_DEPENDENCIES: Implementing event bus transport, changing generic event envelope, redefining detection criteria, and owning application subscription lifecycle.
DEPENDENCY_DIRECTION: This file defines the domain event vocabulary and lifecycle semantics; individual structure rules consume it when emitting events and retain ownership of their detection predicates.
UPSTREAM_DEPENDENCIES: 03-contracts generic event envelope/identifier contracts; 10-market-structure rulebook identity.
DOWNSTREAM_CONSUMERS: All 10-market-structure rules that emit events; 11-intelligence; 16-application orchestration; 15-persistence; 18-validation.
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
DATA_OWNERSHIP: 10-market-structure owns domain event vocabulary/lifecycle semantics. Individual rules own detection outputs; 03-contracts owns generic envelope; 16-application owns subscriptions; platform owns transport.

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

## Normative specification — market-structure event semantics

### Ownership boundary
This file defines the meaning, identity relationships, and lifecycle of market-structure domain events. It does not define detection predicates, generic event-envelope fields, event transport, persistence, or application subscriptions. 03-contracts owns the canonical envelope and typed schema; individual structure rule files own their classification predicates.

### Event subject and correlation
Every event must identify its domain classification type and retain references to the source classification, subject/reference, timeframe, evidence lineage, and rulebook version. Events describing the same visible interaction episode should share a correlation key when the source evidence establishes that relationship. A correlation key is not a replacement for a unique event ID and must not merge distinct classifier outputs.

A sweep candidate, generic breakout outcome, BOS, touch, reaction, and retest are separate event meanings. They may be related through shared subject/episode references but MUST NOT be collapsed into one generic signal event.

### Lifecycle semantics
Lifecycle states are semantically distinct:
- candidate: a rule's provisional predicate is present but its required confirmation window is incomplete;
- confirmed: the owning rule's full confirmation criteria have passed;
- rejected: the owning rule's predicate has been evaluated and failed;
- indeterminate: admissible evidence cannot support either confirmation or rejection;
- superseded: a later version/result replaces the current active interpretation without deleting history;
- invalidated: the owning invalidation policy has established that a previously valid structural object is no longer valid.

Not every event type supports every lifecycle state. The owning rule must declare allowed transitions. A consumer MUST NOT promote a candidate to confirmed or invent an invalidation transition.

### Ordering and reproducibility
Event ordering is based on source observation time and explicit causal references, not arrival order alone. Late-arriving evidence may cause a new superseding event but MUST NOT mutate an immutable historical event. Every classification must preserve the rulebook version and evidence IDs needed to reproduce its decision.

### Acceptance scenarios
- Candidate sweep and confirmed breakout remain separate event types even when correlated.
- A candidate cannot become confirmed without the owning rule's required evidence.
- Supersession preserves the prior event and its provenance.
- Out-of-order delivery does not redefine causal ordering.
- Consumers cannot infer hidden liquidity, trade intent, or a trading instruction from an event label.
