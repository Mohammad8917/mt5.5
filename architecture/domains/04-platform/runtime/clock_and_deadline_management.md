<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0087
FILE_NAME: clock_and_deadline_management.md
FILE_PATH: architecture/domains/04-platform/runtime/clock_and_deadline_management.md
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
PRIMARY_RESPONSIBILITY: Defines platform monotonic clock access and deadline arithmetic guarantees for elapsed-time and timeout correctness.
SCOPE: Monotonic source requirements, clock resolution, deadline representation, elapsed-time calculations, and separation from wall-clock timestamps.
OUT_OF_SCOPE: Operation-specific timeout values, cancellation policy, timestamp serialization, and user-facing time formatting.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Operating-system clock capabilities and Python runtime monotonic clock guarantees only.
FORBIDDEN_DEPENDENCIES: Using wall clock for elapsed deadlines, market-time interpretation, local timezone formatting, and direct application scheduling policy.
DEPENDENCY_DIRECTION: Platform exposes monotonic clock/deadline primitives; timeout and application workflows consume them without owning clock source implementation.
UPSTREAM_DEPENDENCIES: Windows/Python monotonic clock capabilities; platform runtime compatibility.
DOWNSTREAM_CONSUMERS: Timeout/cancellation, watchdog/liveness, worker lifecycle, interaction pacing, and observation freshness timing.
PUBLIC_INTERFACES: PlatformMonotonicClock.read() → MonotonicReading; PlatformDeadline.create(reading, duration) → DeadlineResult; PlatformDeadline.remaining(deadline, reading) → DurationResult; PlatformDeadline.expired(deadline, reading) → ExpirationResult.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Non-negative finite duration; monotonic reading; opaque clock-domain identity; deadline reference.
OUTPUTS: Immutable monotonic reading with opaque domain identity; immutable deadline; non-negative remaining duration; explicit expired/not-expired result.
PRECONDITIONS: Clock source is initialized and available; reading and deadline belong to the same runtime clock domain; duration is finite and non-negative.
POSTCONDITIONS: Returned readings never move backward within one clock domain; deadline is immutable; cross-domain comparisons are rejected.
ERROR_CONTRACT: CLOCK_UNAVAILABLE; INVALID_DURATION; CLOCK_DOMAIN_MISMATCH; INVALID_DEADLINE; ARITHMETIC_RANGE_ERROR.
FAILURE_BEHAVIOR: Return typed failure; never substitute wall-clock time, fabricate a reading, or compare unrelated clock domains.
VALIDATION_RULES: Reject negative, NaN, infinite, or out-of-range durations; reject missing/mismatched domain identity; zero duration is immediately expired.
DATA_OWNERSHIP: 04-platform owns monotonic clock access and deadline arithmetic guarantees. 09-market-data/06-observation own source-event freshness semantics; 15-persistence owns stored timestamps.

INVARIANTS: Monotonic readings are non-decreasing within one domain; wall-clock changes do not affect deadlines; readings are runtime-local and non-durable.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Concurrent reads are permitted only if the underlying platform clock contract guarantees safe concurrent access.
THREAD_SAFETY: Clock reads and immutable deadline evaluation are thread-safe; no mutable shared deadline state.
RESOURCE_MANAGEMENT: No caller-owned native clock handle escapes the adapter; platform-owned handles/resources follow platform resource lifecycle.
SECURITY_REQUIREMENTS: Clock readings and deadlines cannot authorize actions; deadlines are only bounded-time primitives.
PRIVACY_REQUIREMENTS: No user/account/process identity is embedded in clock readings or deadline values.
LOGGING_POLICY: Do not log every clock read; report only typed clock failures and bounded diagnostic metadata.
OBSERVABILITY: Expose clock availability and failure counters without exposing raw platform counters.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Deterministic fake-clock contract tests plus supported-platform monotonicity and wall-clock-adjustment integration tests.
UNIT_TESTS: Duration validation, zero duration, immutable deadline, remaining duration, expiration boundary, arithmetic bounds.
INTEGRATION_TESTS: Monotonic source availability and wall-clock adjustment independence on every supported platform.
CONTRACT_TESTS: Clock-domain mismatch rejection and opaque reading/deadline interoperability.
REGRESSION_TESTS: No wall-clock fallback; no cross-process or post-restart reuse.
NEGATIVE_TESTS: Negative/NaN/infinite duration, unavailable clock, mismatched domain, malformed deadline.
EDGE_CASE_TESTS: Equal consecutive readings, exact deadline boundary, large duration, runtime replacement.
ACCEPTANCE_CRITERIA: All invalid inputs fail explicitly; deadlines are stable against wall-clock changes; no cross-domain comparison succeeds.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: Only operating systems listed as supported by the 04-platform platform support policy; per-platform evidence required.
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Public clock/deadline semantics are versioned; underlying OS counter and units remain opaque.
BACKWARD_COMPATIBILITY: Changes to clock-domain, deadline, or result semantics require a versioned compatibility decision.
BREAKING_CHANGE_POLICY: Breaking public semantics require approved ADR, migration plan, and contract tests.
DEPRECATION_POLICY: Deprecated clock/deadline interfaces require replacement mapping and a published removal version.
MIGRATION_REQUIREMENTS: No migration of monotonic readings across runtime/process restart is permitted.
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

# Monotonic Clock and Deadline Contract

## 1. Responsibility

This contract owns the platform monotonic time source and the arithmetic semantics used for elapsed-time measurement and local deadlines. It does not own civil time, market timestamps, operation-specific timeout values, or scheduling policy.

## 2. Clock domains

Two time domains MUST remain distinct:

- **Monotonic time** is used for elapsed durations, timeout deadlines, retry/backoff delays, freshness age measured within one runtime, and watchdog intervals.
- **Wall-clock time** is used only when an externally meaningful date/time instant is required for audit, display, or cross-system exchange.

Wall-clock adjustments, timezone changes, daylight-saving transitions, and clock synchronization MUST NOT change an already-created monotonic deadline or elapsed-duration result.

## 3. Monotonic source requirements

The platform MUST expose a monotonic clock source with a documented resolution and a non-decreasing contract for the lifetime of the underlying clock domain. The implementation SHOULD use the highest-resolution monotonic facility available through the supported Python runtime and operating system.

The public contract exposes an opaque monotonic reading and duration/deadline operations; consumers MUST NOT depend on the underlying operating-system counter, epoch, or implementation-specific units.

A monotonic reading is process/runtime-local unless the implementation explicitly proves a wider scope. It MUST NOT be serialized as a durable timestamp, compared across machines, or reused after reboot/runtime replacement.

## 4. Deadline semantics

A deadline is a monotonic reading in the same clock domain as the clock that created it. A deadline MUST be immutable after creation.

- Remaining duration is non-negative and reaches zero when the deadline is reached or passed.
- Expiration is determined only by monotonic comparison.
- A deadline MUST be associated with its clock-domain identity; comparing readings from different domains is invalid.
- Negative timeout input is rejected; zero timeout is immediately expired.
- Duration arithmetic MUST detect invalid values and avoid overflow/wraparound assumptions.
- Repeated reads may be equal at the source's resolution; consumers MUST NOT require strictly increasing readings.

## 5. Inputs and outputs

Inputs are a non-negative duration and a monotonic clock-domain reading.

Outputs are an immutable deadline or elapsed duration, plus an explicit outcome for invalid duration, incompatible clock domain, or unavailable clock source.

The contract does not prescribe a universal timeout duration. Each operation owner defines its own bounded timeout and consumes this primitive.

## 6. Failure behavior

If monotonic time cannot be read, deadline creation or evaluation fails closed. Consumers MUST NOT silently substitute wall-clock time. A clock-domain mismatch is an invalid operation, not a best-effort comparison.

## 7. Dependency direction

`OS/Python monotonic capability → 04-platform clock/deadline primitives → timeout, watchdog, worker, observation-freshness and interaction-pacing consumers`

Market-time semantics remain owned by 09-market-data/06-observation; durable timestamp serialization remains owned by 15-persistence.

## 8. Required verification

Verify non-decreasing behavior within the supported clock domain, deadline expiration boundaries, zero/negative duration handling, wall-clock adjustment independence, incompatible-domain rejection, and behavior when the clock source is unavailable.

