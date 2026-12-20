<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0286
FILE_NAME: volume_indicators_family.md
FILE_PATH: architecture/domains/12-analysis-tools/catalog/volume_indicators_family.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: catalog
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the catalog taxonomy and capability metadata for native volume-related indicators.
SCOPE: Volume indicator family membership, identity metadata, volume-source requirements, output characteristics, and availability references.
OUT_OF_SCOPE: Tick-versus-real volume semantics, volume profile/VWAP capability disposition, and market-analysis interpretation.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved native indicator catalog identity/schema, approved indicator capability vocabulary, and tick/real-volume semantic contract only.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, market interpretation, and indicator attachment implementation.
DEPENDENCY_DIRECTION: Indicator family metadata is consumed by availability, suitability, selection, and lifecycle services.
UPSTREAM_DEPENDENCIES: Approved native indicator catalog identity/schema; catalog version compatibility; approved indicator capability vocabulary; tick/real-volume semantic contract.
DOWNSTREAM_CONSUMERS: Indicator availability, suitability, selection, and lifecycle consumers.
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
DATA_OWNERSHIP: 12-analysis-tools owns indicator family taxonomy/capability metadata; runtime indicator state and market observations remain separately owned.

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

# Native Volume Indicator Family Contract


## 1. Responsibility

This contract defines membership and metadata for native indicators whose declared inputs or outputs are volume-related. It does not own the semantics of observed volume values, volume acquisition, VWAP verification, or market interpretation.

## 2. Membership rule

Membership requires authoritative indicator metadata identifying a volume-related input or output. The family must record whether the indicator consumes tick volume, real traded volume, another explicitly defined volume metric, or whether the metric kind is not established.

The family MUST NOT assume that an indicator named “volume” consumes real traded volume.

## 3. Member metadata

Each member records canonical indicator identity, family evidence, input metric-kind reference, output representation, parameter-schema reference where applicable, capability-profile reference, source provenance, and metadata version.

Metric-kind references must resolve to the tick/real-volume semantic contract. Unknown metric kind remains unknown and blocks claims requiring a known metric.

## 4. Invariants and failure behavior

Tick volume and real traded volume remain distinct. A member cannot be classified as real-volume-dependent without evidence. Missing metric semantics are not inferred from a label. Conflicting or ambiguous source claims block authoritative use.

## 5. Dependency direction

`native indicator catalog + indicator semantic metadata + tick/real-volume semantic contract → volume indicator family metadata → volume/VWAP verification and suitability consumers`

This family does not depend on availability verdicts, volume/VWAP disposition outcomes, or market analysis conclusions.

## 6. Verification

Verify source-backed membership, explicit metric-kind mapping, provenance, parameter/capability references, no tick/real substitution, and no duplicate family ownership.
