<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0128
FILE_NAME: frame_freshness_policy.md
FILE_PATH: architecture/domains/06-observation/capture/frame_freshness_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 06-observation
SUBDOMAIN: capture
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines whether a captured frame is recent enough to be admitted for a requested observation operation.
SCOPE: Capture timestamp trust, age thresholds by observation purpose, stale-frame classification, and freshness verdict provenance.
OUT_OF_SCOPE: Duplicate detection, frame corruption validation, image quality, and market-data candle freshness.
OWNER: 06-observation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Captured frame metadata, 04-platform capture timestamps/clock contract, capture request purpose, and evidence provenance only.
FORBIDDEN_DEPENDENCIES: Substituting machine time for source capture time, modifying timestamps, treating unknown time as fresh, and market-data interpretation.
DEPENDENCY_DIRECTION: Evaluates frame capture age independently of content integrity and duplication; downstream observation policies require a fresh verdict where applicable.
UPSTREAM_DEPENDENCIES: 04-platform capture timestamp/clock; capture request purpose; frame provenance metadata.
DOWNSTREAM_CONSUMERS: Frame admission, observation loop, OCR/image processing, and 09-market-data capture provenance.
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
DATA_OWNERSHIP: 06-observation owns visual-frame freshness thresholds and verdict semantics. 04-platform owns capture/clock facts; 09-market-data owns market-observation freshness.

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

# Captured Frame Freshness Policy


## 1. Responsibility

This policy determines whether a captured visual frame is recent enough for a specific observation purpose. It owns frame-age admissibility semantics, not market-data freshness or image integrity.

## 2. Required inputs

The evaluator requires:
- frame identity and source capture timestamp;
- timestamp source/clock trust classification;
- capture request purpose and declared freshness profile;
- evaluation time from the approved clock source;
- freshness-policy version.

Machine receipt time MUST NOT silently replace a missing or untrusted source capture timestamp.

## 3. Freshness outcomes

Return exactly one:
- `FRESH`: source capture time is trusted and the frame age is within the approved threshold for the declared purpose.
- `STALE`: source capture time is trusted and the frame age exceeds that threshold.
- `UNKNOWN`: timestamp is missing/untrusted, clock relation is unresolved, purpose/profile is unknown, or freshness cannot be calculated safely.

Threshold values are purpose-specific policy data and must be approved/versioned. This contract does not invent universal numeric age thresholds.

## 4. Invariants and failure behavior

- UNKNOWN is never treated as FRESH.
- A future timestamp beyond the approved clock-skew tolerance is UNKNOWN or an explicit timestamp-integrity failure; it is not fresh by default.
- Freshness evaluation does not validate frame bytes, visual quality, or duplicate status.
- A stale frame cannot be used for a workflow requiring fresh observation.
- Missing policy profile or clock source produces UNKNOWN.
- Re-evaluation after new evidence creates a new verdict; historical verdicts are immutable.

## 5. Inputs and outputs

Inputs are frame metadata, source timestamp/clock trust, capture purpose, and approved freshness profile.

Output is an immutable freshness verdict with calculated age where valid, policy version, evaluation time, and reason code.

## 6. Dependency direction

`capture metadata + clock facts + purpose-specific policy → frame freshness verdict → observation admission`

This policy does not depend on OCR, market-data interpretation, or tool availability.

## 7. Required verification

Test trusted in-threshold, trusted stale, missing timestamp, untrusted clock, future timestamp, unknown purpose, and policy-version mismatch.
