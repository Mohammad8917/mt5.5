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
PUBLIC_INTERFACES: Normative durable timestamp representation and validation rules defined in sections 2–5; no callable API is specified by this policy.
INTERNAL_INTERFACES: Not applicable; this file is a normative storage policy, not an implementation module.
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Source-owned timestamp values and their semantic kind (event/occurred, observed/captured, or persisted/committed); source clock identity/type and trust status; original timezone/offset and conversion provenance when applicable; declared precision and uncertainty/status. Optional source values remain explicitly absent/unknown.
OUTPUTS: For a valid instant, a timezone-aware UTC-normalized persisted representation retaining declared precision and applicable source provenance. For unknown, ambiguous, or untrusted time, an explicit non-VALID status and reason; no fabricated instant.
PRECONDITIONS: The source timestamp and its semantic kind are identified; any supplied source timezone/offset, clock identity, trust status, and precision metadata are preserved as supplied. A local/naive value without sufficient conversion provenance is not eligible for VALID UTC persistence.
POSTCONDITIONS: A VALID persisted instant is timezone-aware, normalized to UTC, explicitly serialized with UTC designator, and retains source precision/provenance. Non-VALID inputs remain distinguishable from valid instants. Persisted original values are immutable; corrections create a provenance-linked new version.
ERROR_CONTRACT: Invalid or insufficiently specified timestamp input maps to the 03-contracts INVALID_INPUT category; unavailable authoritative clock/source metadata maps to UNAVAILABLE or UNKNOWN as established by the source; detected persistence corruption maps to INTEGRITY_FAILURE. Occurrence details use the 03 failure-report contract and terminal outcomes use the 03 operation-result contract; this policy defines no new public error codes.
FAILURE_BEHAVIOR: Reject malformed or unconvertible values as VALID; retain ambiguous, unknown, or untrusted values with explicit non-VALID status/reason. Never apply a default timezone, guessed DST offset, guessed precision, or substitute recording time. If persistence outcome is uncertain, report INDETERMINATE and require reconciliation.
VALIDATION_RULES: Verify timezone awareness before UTC normalization; validate explicit UTC serialization; preserve source precision without truncation/rounding; retain distinct timestamp semantics; validate source clock/trust and applicable offset-conversion provenance; reject naive/local timestamps represented as UTC; reject monotonic counters as UTC instants; require explicit non-VALID status for unknown/ambiguous/untrusted source time.
DATA_OWNERSHIP: 15-persistence owns timestamp serialization, normalization, precision, and storage consistency rules. Source domains own event-time semantics; platform owns clock-source acquisition.

INVARIANTS: Event, observation, capture, and persistence times are not interchangeable; valid instants are timezone-aware UTC; source precision is not silently changed; unknown/ambiguous/untrusted time is never fabricated; monotonic values are never treated as UTC or cross-restart comparable; original persisted timestamps are immutable and corrections are versioned with provenance.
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

TEST_REQUIREMENTS: Verify UTC normalization, offset/conversion provenance, DST ambiguity handling, naive-time rejection, precision preservation, explicit unknown/untrusted states, timestamp-kind separation, and monotonic-versus-wall-clock separation.
UNIT_TESTS: UTC normalization; timezone-aware validation; naive/local rejection; precision preservation; explicit non-VALID status/reason; timestamp-kind distinction; monotonic value rejection as UTC.
INTEGRATION_TESTS: TBD
CONTRACT_TESTS: Verify the persisted representation and status semantics against source timestamp metadata, including offset provenance, unknown/ambiguous inputs, and immutable correction/version behavior.
REGRESSION_TESTS: TBD
NEGATIVE_TESTS: Naive timestamp claimed as UTC; missing/guessed offset; ambiguous DST value marked VALID; precision truncation; monotonic counter treated as UTC; unknown source time replaced with current time.
EDGE_CASE_TESTS: DST fold/gap ambiguity, non-hour offsets, precision boundary values, absent optional source times, clock trust loss, and process restart with monotonic metadata.
ACCEPTANCE_CRITERIA: No persisted VALID instant is naive or non-UTC; source precision and applicable conversion provenance are retained; unknown/ambiguous/untrusted values remain explicitly non-VALID; monotonic values are never represented as UTC; corrections do not mutate historical timestamps.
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

