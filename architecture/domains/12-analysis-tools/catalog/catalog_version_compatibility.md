<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0272
FILE_NAME: catalog_version_compatibility.md
FILE_PATH: architecture/domains/12-analysis-tools/catalog/catalog_version_compatibility.md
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
PRIMARY_RESPONSIBILITY: Defines versioning, compatibility, and migration rules for the native tool/indicator catalog schema and its published entries.
SCOPE: Catalog schema/version identifiers, compatibility classes, catalog migration requirements, entry deprecation, and reproducible historical catalog references.
OUT_OF_SCOPE: Compatibility of a specific tool with an MT5 build, target-build inventory capture, and market-analysis selection.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Catalog identity/schema contracts, approved change-control/ADR governance, and target-build identity references only.
FORBIDDEN_DEPENDENCIES: Changing catalog entries without version control, rewriting historical catalog identity, conflating schema version with terminal build version, and external market data.
DEPENDENCY_DIRECTION: Catalog producers version catalog structure and entries; availability/suitability consumers resolve a compatible catalog version before using metadata.
UPSTREAM_DEPENDENCIES: Native drawing/indicator catalog schema and identity contracts; approved change-control/ADR governance; 07-terminal target build identity.
DOWNSTREAM_CONSUMERS: Native drawing/indicator catalogs, family metadata, tool descriptors, availability/compatibility, and historical validation consumers.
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
DATA_OWNERSHIP: 12-analysis-tools owns catalog schema/content versioning, catalog-specific compatibility, migration, and entry deprecation semantics. 07-terminal owns terminal build identity/version; family files own family content.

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

# Native Tool and Indicator Catalog Version Compatibility Policy

## 1. Responsibility

This policy defines version identity, compatibility classification, migration, and deprecation for the native drawing-tool and indicator catalogs owned by 12-analysis-tools.

It is catalog-specific. It does not claim to be a project-wide compatibility/deprecation policy, does not govern event schemas, and does not govern Python runtime compatibility.

## 2. Version separation

The following versions are independent and MUST NOT be conflated:
- catalog schema version: structure and semantics of catalog records;
- catalog content version: membership and descriptive content snapshot;
- tool/indicator metadata version: semantics of an individual descriptor/profile;
- terminal build version: owned by 07-terminal;
- parameter schema version: owned by parameter schema;
- decision-rules/policy version: version of the relevant evaluator.

Every published catalog snapshot MUST identify both schema and content version. Consumers MUST pin or explicitly resolve the versions they consume.

## 3. Compatibility classes

A catalog change is classified as:
- **Compatible additive**: adds optional fields or entries without changing the meaning of existing entries or required consumer behavior.
- **Compatible correction**: corrects a demonstrably erroneous descriptive value without changing stable identity or the contract semantics; provenance and revision history are required.
- **Conditionally compatible**: requires consumer capability/version negotiation or a documented migration before use.
- **Breaking**: removes or changes required fields, changes identity semantics, changes the meaning of existing fields, or invalidates previously valid references.

A change MUST be classified before publication. Unknown compatibility is treated as breaking for consumers that cannot prove compatibility.

## 4. Stable identity and historical reproducibility

- Catalog identity is stable across display-name and descriptive corrections.
- A catalog entry's identity MUST NOT be reassigned to a different tool/indicator.
- Published snapshots are immutable.
- Historical analysis and evidence references must continue to resolve to the exact catalog snapshot/entry version they originally used.
- Deprecation does not erase historical identity or rewrite old references.
- Terminal build identity remains opaque and separately owned by 07-terminal.

## 5. Migration and deprecation

A breaking catalog change requires:
1. a new catalog schema/content version as applicable;
2. a migration description identifying affected entries and consumers;
3. a compatibility window or explicit cutoff decision;
4. a rollback/recovery strategy where migration changes persisted references;
5. contract tests for old and new consumers;
6. an explicit deprecation record for entries being retired.

A deprecated entry remains resolvable for historical interpretation. It MUST NOT be newly selected after its effective deprecation boundary unless an explicit approved compatibility rule permits it. The policy does not invent a time-based grace period; the effective boundary must be specified in the change record.

## 6. Consumer behavior

- Consumers MUST reject unsupported catalog schema versions.
- Consumers MAY consume a newer compatible additive version only when their declared compatibility range explicitly permits it.
- Consumers MUST NOT silently downgrade to an older catalog snapshot when the newer snapshot is invalid or unavailable.
- If version compatibility cannot be established, the consumer returns an explicit incompatible/unknown result and fails closed for selection or lifecycle use.
- Availability and suitability verdicts remain separate and must be recomputed when their referenced catalog inputs change.

## 7. Inputs and outputs

Inputs are proposed catalog schema/content changes, prior immutable versions, affected consumer compatibility declarations, and approved governance decisions.

Outputs are an immutable versioned catalog snapshot, a compatibility classification, migration/deprecation records, and explicit consumer compatibility outcomes.

## 8. Failure behavior

Missing version, missing migration for a breaking change, ambiguous identity migration, unsupported schema version, or missing consumer compatibility declaration prevents publication/use as applicable. A consumer unable to establish compatibility must not infer it from matching field names or display labels.

## 9. Dependency direction

`approved governance + catalog identity/schema → catalog version policy → catalog snapshots → metadata / availability consumers`

This policy MUST NOT depend on target-build availability, suitability, selection, runtime lifecycle, or Python version policy. It consumes terminal build identity only as an opaque reference where catalog snapshots record environment applicability.

## 10. Required verification

Tests must cover compatible additive changes, breaking changes, stable identity across renames, historical snapshot lookup, deprecated entry historical resolution, unsupported schema rejection, consumer-version mismatch, and fail-closed behavior when compatibility is unknown.

## 11. Governance boundary

The repository's current Foundation tree does not contain a standalone project-wide compatibility/deprecation policy matching the previous upstream reference. This catalog policy therefore owns only catalog evolution. Any future project-wide policy must be explicitly established by Foundation governance and referenced by an approved architecture decision; it must not be assumed to exist.
