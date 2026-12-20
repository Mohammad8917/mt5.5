<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0211
FILE_NAME: structure_evidence_freshness_policy.md
FILE_PATH: architecture/domains/10-market-structure/evidence/structure_evidence_freshness_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: evidence
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines freshness and temporal validity requirements for evidence supporting a market-structure classification.
SCOPE: Evidence age relative to timeframe, source continuity, observation-generation alignment, closed/in-progress candle constraints, freshness states, and stale evidence rejection.
OUT_OF_SCOPE: Raw observation freshness measurement, evidence storage/retention, structural invalidation logic, and analysis reassessment scheduling.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data observation timestamps/freshness verdicts, 06-observation evidence provenance, timeframe contracts, and 10-market-structure rulebook/version references only.
FORBIDDEN_DEPENDENCIES: Acquiring market data, recalculating source freshness, modifying evidence records, treating unknown freshness as fresh, and scheduling application workflows.
DEPENDENCY_DIRECTION: Consumes source-owned observation freshness/provenance and constrains whether structure rules may use evidence; invalidation rules decide structural state changes separately.
UPSTREAM_DEPENDENCIES: 06-observation evidence provenance; 09-market-data freshness/timestamp contracts; timeframe identity; market-structure rulebook.
DOWNSTREAM_CONSUMERS: All structure detection/validation rules, structure invalidation, conflict handling, and 11-intelligence consumers.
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
DATA_OWNERSHIP: 10-market-structure owns the freshness acceptance policy for structural evidence. 06-observation and 09-market-data own capture/source timestamps and raw freshness facts; persistence owns durable storage.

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

# Structure Evidence Freshness Policy

## 1. Responsibility

This policy determines whether source observations are temporally admissible for a market-structure classification. It owns structure-specific evidence acceptance, not raw capture freshness or market-data freshness measurement.

## 2. Required inputs

Inputs are:
- 09-market-data batch/observation references and freshness verdict;
- 06-observation source provenance and capture lineage;
- symbol/timeframe and chart-generation context;
- candle finality and completeness state;
- the structure rule's declared evidence window and freshness profile;
- exact rulebook version.

## 3. Freshness outcomes

Return exactly one:
- ACCEPTABLE: source freshness is established and meets the owning rule's declared profile.
- STALE: source freshness is established and exceeds the profile.
- INCOMPLETE: required evidence window/coverage is not complete.
- UNKNOWN: source time, provenance, timeframe, or freshness cannot be established.
- INCOMPATIBLE: evidence context or rulebook version does not match the consuming rule.

This policy defines no universal time threshold. Each rulebook profile must explicitly define the maximum admissible age and any timeframe-relative requirements.

## 4. Invariants

- UNKNOWN is never ACCEPTABLE.
- A fresh frame does not imply a complete observation batch.
- A fresh market-data batch does not imply that a structural confirmation window is complete.
- Confirmed structure rules requiring closed candles MUST reject forming-candle-only evidence.
- The evaluator does not change timestamps or fetch replacement observations.
- Historical freshness verdicts remain immutable.

## 5. Inputs and outputs

Input is source-owned freshness/provenance plus the consuming rule's declared profile and evidence window.

Output is an immutable structure-evidence freshness verdict with age/profile where valid, source references, rulebook version, and reason codes.

## 6. Failure behavior

Missing profile, stale source, incomplete viewport, unresolved time, or incompatible rulebook prevents ACCEPTABLE. The evaluator MUST NOT treat UNKNOWN as fresh or complete.

## 7. Dependency direction

06-observation provenance + 09-market-data freshness/completeness + rule-specific evidence profile → structure evidence freshness verdict → 10-market-structure classifiers

This policy does not acquire data, schedule analysis, or own invalidation transitions.

## 8. Required verification

Test accepted/stale/incomplete/unknown/incompatible outcomes, timeframe profile enforcement, closed versus forming candles, missing provenance, and no external-source substitution.

