<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0281
FILE_NAME: oscillators_family.md
FILE_PATH: architecture/domains/12-analysis-tools/catalog/oscillators_family.md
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
PRIMARY_RESPONSIBILITY: Defines the catalog taxonomy and capability metadata for native oscillator indicators.
SCOPE: Oscillator family membership, stable indicator identity, output/scale characteristics, parameter metadata references, and availability linkage.
OUT_OF_SCOPE: Oscillator interpretation, signal thresholds, market-state classification, and indicator attachment lifecycle.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Native indicator catalog identity/schema, catalog version policy, and approved indicator capability vocabulary only.
FORBIDDEN_DEPENDENCIES: External market feeds, order execution, market interpretation, and indicator runtime implementation internals.
DEPENDENCY_DIRECTION: Family taxonomy specializes the canonical indicator catalog; availability and suitability consume its metadata without redefining family membership.
UPSTREAM_DEPENDENCIES: Native indicator catalog identity/schema; catalog version compatibility; approved indicator capability vocabulary.
DOWNSTREAM_CONSUMERS: Indicator metadata, availability, tool suitability/selection, indicator lifecycle, and application analysis workflows.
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
DATA_OWNERSHIP: 12-analysis-tools owns oscillator family taxonomy and capability metadata. Indicator implementation/runtime state remains separately owned.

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

# Native Oscillator Indicator Family Contract


## 1. Responsibility

This contract defines membership and descriptive capability metadata for native oscillator indicators. It does not define oscillator formulas, thresholds, signal interpretation, overbought/oversold rules, or market-state classification.

## 2. Membership rule

An indicator belongs to this family only when authoritative metadata establishes that its primary output is an oscillator-type measure under a documented scale/representation. A name that sounds oscillatory is not sufficient. The classification rationale and output-scale evidence must be recorded for each member.

## 3. Member metadata

Each member records canonical indicator identity, family evidence, output representation/scale reference, declared inputs, parameter-schema reference where applicable, capability-profile reference, and provenance/version.

Scale semantics must be explicit where documented (for example bounded, centered, or unbounded); the family contract does not impose a universal numerical range or threshold.

## 4. Invariants and failure behavior

Unknown output scale remains unknown. No threshold or trading signal may be inferred from family membership. Ambiguous classification is not assigned. Conflicting family ownership is rejected pending catalog resolution.

## 5. Dependency direction

`native indicator catalog + approved capability vocabulary + authoritative source → oscillator family metadata → indicator metadata / availability / suitability`

The family does not consume market-state conclusions, availability verdicts, suitability scores, or runtime instance state.

## 6. Verification

Verify source-backed membership, scale-reference validity, stable identity, no duplicate named-family ownership, and no market interpretation or threshold encoded in the family catalog.
