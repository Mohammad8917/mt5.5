<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0261
FILE_NAME: tick_volume_real_volume_distinction.md
FILE_PATH: architecture/domains/12-analysis-tools/analytics/tick_volume_real_volume_distinction.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: analytics
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the semantic distinction and interpretation limits between tick volume and real traded volume in MT5-visible data.
SCOPE: Metric meaning, availability assumptions, comparability limits, and restrictions on claims derived from tick versus real volume.
OUT_OF_SCOPE: Volume indicator taxonomy, VWAP availability verification, and external/broker volume acquisition.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 09-market-data observed volume fields and provenance, 07-terminal build/account capability facts, and approved indicator output contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, claiming tick volume equals traded volume, order execution, and indicator implementation internals.
DEPENDENCY_DIRECTION: Defines source-metric meaning consumed by tool metadata and analysis; it does not calculate volume or verify an individual tool's presence.
UPSTREAM_DEPENDENCIES: 09-market-data observed volume contracts; 07-terminal target build/account facts; native indicator output metadata.
DOWNSTREAM_CONSUMERS: Volume indicator catalog, VWAP capability verification, tool suitability, and 11-intelligence evidence interpretation.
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
DATA_OWNERSHIP: 12-analysis-tools owns the tool-domain semantic distinction and claim limits. 09-market-data owns observed volume facts; terminal owns build/account capabilities.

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

# Tick Volume and Real Traded Volume Semantic Contract

## 1. Responsibility

This contract defines the semantic distinction and interpretation limits for tick volume and real traded volume in MT5-visible market observations. It owns the meaning of these two metric classes and the claims that may be made from them.

It does not acquire volume, infer missing broker data, verify a particular indicator's availability, or interpret volume as a market recommendation.

## 2. Metric definitions

- **Tick volume** is the count of price/tick updates recorded by the data source for the relevant bar or observation interval.
- **Real traded volume** is a quantity reported by the broker/venue/source as traded volume for the relevant instrument and interval, subject to that source's documented semantics.

These metrics are not interchangeable. Tick volume MUST NOT be relabeled as real traded volume, and real traded volume MUST NOT be inferred from tick count.

## 3. Source and provenance requirements

Every volume value consumed by analysis MUST retain:
- metric kind (`TICK_VOLUME` or `REAL_TRADED_VOLUME`);
- instrument and interval identity from the owning market-data contract;
- source/broker provenance;
- observation timestamp/range;
- source field/reference;
- missing/zero/invalid classification as defined by the market-data source contract.

A value without metric kind and provenance is not authoritative volume evidence.

## 4. Missing and zero semantics

Zero, missing, unavailable, and not-observed are distinct states. A zero value is a valid numeric observation only when the source contract confirms that zero is meaningful. A missing field MUST NOT be converted to zero. A tick-volume value MUST NOT be copied into a real-volume field as a fallback.

If source semantics cannot distinguish a valid zero from an unavailable value, the metric is indeterminate for any analysis requiring that distinction.

## 5. Comparability limits

- Tick volume comparisons are valid only under a declared source/instrument/timeframe context; different brokers or feed-generation methods may produce different tick counts.
- Real-volume comparisons require compatible instrument definitions, venue/source semantics, units, and aggregation intervals.
- A mixed tick-volume/real-volume series MUST NOT be treated as one homogeneous metric.
- Any conversion or normalization requires an explicit, approved contract; this document defines no conversion formula.

## 6. Permitted analytical claims

An analysis may state that it used tick volume only when the source is explicitly tick volume. It may state that it used real traded volume only when the source is explicitly real volume with sufficient provenance. If the metric kind is unknown, the analysis must report volume evidence as unknown and must not make a volume-based claim.

An indicator's name or display label does not prove which metric it consumes. The indicator metadata/input contract and observed source evidence must establish that mapping.

## 7. Inputs and outputs

Inputs are normalized volume fields and provenance references from 09-market-data, plus source semantics where available.

Outputs are a metric-kind classification, semantic validity outcome, and explicit interpretation constraints for downstream analysis.

This contract does not create or alter the underlying volume values.

## 8. Failure behavior

Unknown metric kind, missing provenance, incompatible units, mixed series without explicit separation, or ambiguous zero/missing semantics produces an indeterminate metric classification. Consumers must not substitute tick volume for real volume or vice versa.

## 9. Dependency direction

`09-market-data observed volume + provenance → metric semantic classification → volume/VWAP verification and analysis consumers`

This contract does not depend on tool availability, indicator lifecycle, suitability, selection, or execution.

## 10. Required verification

Tests must prove tick and real-volume fields remain distinct, missing is not zero, zero semantics are source-governed, mixed metric series are rejected absent explicit separation, provenance is retained, and no real-volume claim can be derived from tick counts.
