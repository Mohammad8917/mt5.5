<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0271
FILE_NAME: bill_williams_indicators_family.md
FILE_PATH: architecture/domains/12-analysis-tools/catalog/bill_williams_indicators_family.md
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
PRIMARY_RESPONSIBILITY: Defines the catalog taxonomy and capability metadata for native Bill Williams indicator family members.
SCOPE: Family membership, stable indicator identity, output/scale characteristics, parameter metadata references, and availability linkage.
OUT_OF_SCOPE: Indicator calculation, signal interpretation, attachment lifecycle, and trading decisions.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Native indicator catalog identity/schema, catalog version policy, and approved indicator capability vocabulary only.
FORBIDDEN_DEPENDENCIES: External market feeds, order execution, market interpretation, and runtime indicator implementation internals.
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
DATA_OWNERSHIP: 12-analysis-tools owns Bill Williams family taxonomy and capability metadata. Indicator implementation/runtime state remains separately owned.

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

# Bill Williams Indicator Family Contract


## 1. Responsibility

This family contract defines membership and family-specific metadata for native indicators classified under the Bill Williams family. It does not own the canonical indicator catalog, indicator calculation, signal interpretation, market-state classification, or attachment lifecycle.

## 2. Membership rule

An indicator may be assigned to this family only when an authoritative MT5/platform source or approved catalog evidence identifies it as a Bill Williams family member. Similar naming or a presumed trading methodology is insufficient. Each member must resolve to one canonical indicator identity in the native indicator catalog.

The family owns the classification rationale and family-specific descriptive metadata; the native indicator catalog owns canonical identity and membership index.

## 3. Member metadata

For each member, record:
- canonical indicator identity;
- authoritative family-classification source;
- declared input/output references;
- output scale/representation characteristics where documented;
- parameter-schema reference, if configurable;
- capability-profile reference;
- provenance and metadata version.

Do not encode formulas, signal thresholds, market interpretations, or recommendations.

## 4. Invariants and failure behavior

A member must have exactly one canonical identity and traceable classification evidence. Ambiguous classification remains unassigned pending review. Conflicting family assignments are rejected and resolved by catalog governance; no automatic duplicate membership is allowed.

Missing scale/input semantics remain explicitly unknown and cannot be inferred from display names.

## 5. Dependency direction

`native indicator catalog + approved family source → Bill Williams family metadata → indicator metadata / availability / suitability consumers`

This family does not consume availability, suitability, selection, runtime state, or application workflow results.

## 6. Verification

Verify unique identity, authoritative family evidence, reference integrity, no duplicate ownership with other named families, and absence of calculation/signal semantics in this catalog contract.
