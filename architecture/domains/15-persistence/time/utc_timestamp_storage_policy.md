<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0372
FILE_NAME: utc_timestamp_storage_policy.md
FILE_PATH: architecture/domains/15-persistence/time/utc_timestamp_storage_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 15-persistence
SUBDOMAIN: time
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the canonical representation and persistence rules for timestamps stored in durable records.
SCOPE: UTC normalization, precision, timezone offset preservation requirements, clock-source provenance, and timestamp consistency.
OUT_OF_SCOPE: Local timezone display, monotonic deadline calculation, and time-axis OCR interpretation.
OWNER: 15-persistence
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 04-platform clock/deadline and clock-source contracts plus 03-contracts trace/provenance references only.
FORBIDDEN_DEPENDENCIES: Local-time presentation, market-session interpretation, OCR time-axis extraction, and wall-clock acquisition implementation.
DEPENDENCY_DIRECTION: 15-persistence owns canonical durable timestamp representation. Platform owns clock acquisition; source domains supply event-time meaning; presentation converts UTC to user-selected local time without changing stored values.
UPSTREAM_DEPENDENCIES: 04-platform clock-source contract; 03-contracts trace/provenance references.
DOWNSTREAM_CONSUMERS: All 15-persistence record/storage/repository models; 06-observation/09-market-data/10-market-structure/11-intelligence timestamp consumers; 18-validation.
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
DATA_OWNERSHIP: 15-persistence owns timestamp serialization, normalization, precision, and storage consistency rules. Source domains own event-time semantics; platform owns clock-source acquisition.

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

# UTC Timestamp Storage Policy

## 1. Responsibility

This policy defines durable timestamp representation and provenance. It does not acquire clocks, interpret market sessions, or format user-local display time.

## 2. Canonical representation

Every persisted instant MUST be timezone-aware and normalized to UTC. The serialized representation uses an explicit UTC designator and declared precision. Naive/local timestamps MUST NOT be persisted as if they were UTC.

Where relevant, retain separately:
- event/occurred time;
- observed/captured time;
- persisted/committed time;
- source clock identity/type;
- source timezone/offset and conversion provenance when the original source was local;
- precision and uncertainty/status.

These timestamps are not interchangeable. The owning domain defines which one is semantically authoritative.

## 3. Clock-source semantics

Platform clock acquisition and monotonic deadline semantics are owned by 04-platform. Market/chart event time and visual time-axis interpretation are owned by their source domains. Persistence stores the supplied value and its source/trust status; it does not fabricate a missing time.

Monotonic counters are process/clock-domain scoped and MUST NOT be persisted or compared as UTC instants. They may be stored as diagnostic metadata only with clock-domain identity and without implying cross-restart comparability.

## 4. Unknown and invalid time

Unknown, ambiguous, or untrusted source time is represented explicitly with a non-VALID status and reason. No local timezone default, DST assumption, or guessed offset is applied during storage.

## 5. Precision and immutability

Stored precision must preserve the source contract's precision without silent truncation/rounding. Timestamp corrections create a new record/version with provenance; the original persisted timestamp is immutable.

## 6. Dependency direction

04 clock-source semantics + 03 provenance context → UTC timestamp storage policy → persistence models/repositories

This policy does not depend on the record models that consume it.

## 7. Required verification

Test UTC normalization, offset provenance, DST ambiguity, naive-time rejection, precision preservation, unknown source time, and monotonic-versus-wall-clock separation.

