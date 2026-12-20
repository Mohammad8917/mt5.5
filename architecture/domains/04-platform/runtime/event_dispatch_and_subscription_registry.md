<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0091
FILE_NAME: event_dispatch_and_subscription_registry.md
FILE_PATH: architecture/domains/04-platform/runtime/event_dispatch_and_subscription_registry.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 04-platform
SUBDOMAIN: runtime
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the platform event dispatcher and registry mechanics for routing published events to currently registered subscribers.
SCOPE: Subscription lookup, routing selection, handler registration indexing, dispatch isolation, and registry consistency.
OUT_OF_SCOPE: Generic event schema, application subscription lifecycle ownership, event delivery retry/backpressure policy, and business handler behavior.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03-contracts event envelope and subscription interfaces, platform concurrency policy, bounded queues, and event delivery failure contract only.
FORBIDDEN_DEPENDENCIES: Owning domain event payloads, retaining application subscriber lifetime policy, direct database persistence, and business workflow orchestration.
DEPENDENCY_DIRECTION: Dispatcher routes events to active subscriptions; application owns registration/disposal lifecycle and event producers own payload semantics.
UPSTREAM_DEPENDENCIES: 03-contracts event envelope/subscription interface; bounded queue; concurrency/thread-safety; event delivery failure policy.
DOWNSTREAM_CONSUMERS: 16-application subscription lifecycle, platform event producers/consumers, and observability.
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
DATA_OWNERSHIP: 04-platform owns event routing/dispatch registry mechanics. 16-application owns application subscription registration lifecycle; 03-contracts owns event contract; domains own payloads.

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

# Platform Event Dispatch and Subscription Registry Contract

## 1. Responsibility and boundary

This contract defines registry indexing and routing of published events to active subscription references. It does not own event schema, subscription lifetime policy, delivery retry semantics, or handler business logic.

## 2. Subscription registration reference

The registry stores an opaque subscription reference containing stable subscription ID, generation, declared event/filter key, handler reference, owner, and lifecycle status supplied through the approved application contract.

The registry MUST NOT decide whether a subscription should exist or how long it remains valid. 16-application owns registration/disposal lifecycle and submits explicit register/unregister operations.

## 3. Routing

For each published event, the dispatcher:
1. validates the event envelope/version reference;
2. resolves matching active subscription references using declared routing keys;
3. snapshots the matching registry entries under synchronization;
4. releases registry locks;
5. submits deliveries through the event-delivery contract;
6. records per-subscription dispatch outcomes.

No handler is invoked while holding the registry lock. Registry mutation during dispatch affects subsequent dispatch snapshots and MUST NOT corrupt the current iteration.

## 4. Generation and stale-reference protection

Every subscription registration has a generation. Unregister/re-register creates a new generation. A delayed dispatch result for an old generation MUST NOT mutate or acknowledge the new subscription.

Duplicate registration with the same identity/generation is idempotent only when the declared handler/routing metadata is identical; otherwise return a conflict. Unknown or stale subscription references are rejected.

## 5. Concurrency and failure isolation

Registration, unregistration, and snapshot creation are thread-safe under the platform concurrency policy. One malformed subscription or handler reference MUST NOT corrupt unrelated registry entries.

Registry failure, event schema mismatch, or unavailable routing metadata returns an explicit dispatch failure/UNKNOWN outcome. No matching subscription is distinct from dispatcher failure and is reported as NO_MATCH.

## 6. Ownership boundary

The dispatcher owns routing mechanics only. It does not persist event payloads, change domain state, invoke terminal APIs, or infer business completion. Observability records contain IDs/statuses and avoid sensitive payload contents.

## 7. Dependency direction

03 event envelope/subscription interfaces + bounded queue + concurrency policy + event-delivery contract → dispatch registry → 16-application subscription lifecycle and event consumers.

Application owns subscription lifetime; source domains own event payload meaning.

## 8. Required verification

Test matching/no-match routing, duplicate/conflicting registration, unregister during dispatch, stale generation, concurrent registry mutation, handler isolation, queue overload, and proof that registry locks are not held during handler execution.
