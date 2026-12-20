<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0279
FILE_NAME: native_drawing_tool_catalog.md
FILE_PATH: architecture/domains/12-analysis-tools/catalog/native_drawing_tool_catalog.md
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
PRIMARY_RESPONSIBILITY: Defines the authoritative inventory schema and membership index for native MT5 drawing tools.
SCOPE: Canonical drawing-tool identifiers, family membership references, catalog inclusion/exclusion, stable identity, and inventory completeness semantics.
OUT_OF_SCOPE: Per-family capability detail, target-build evidence collection, runtime availability, and drawing lifecycle.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Catalog version compatibility, generic stable-identifier representation, shared graphical-object taxonomy, and approved authoritative source/provenance references only.
FORBIDDEN_DEPENDENCIES: Assuming local availability from catalog membership, external tool registries as proof of local support, market interpretation, and drawing mutation.
DEPENDENCY_DIRECTION: Canonical catalog lists tool identities and references family metadata; build inventory/availability evaluate what is actually supported in a target environment.
UPSTREAM_DEPENDENCIES: Catalog version compatibility; generic stable-identifier representation; shared graphical-object taxonomy; approved authoritative source/provenance references.
DOWNSTREAM_CONSUMERS: Canonical tool descriptors, drawing-tool family metadata, target-build inventory, tool availability/compatibility, suitability/selection, drawing lifecycle, and validation.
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
DATA_OWNERSHIP: 12-analysis-tools owns the canonical native drawing tool inventory schema and membership index. Family files own detailed capability metadata; terminal/evidence domains own build facts/proof.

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

# Native MT5 Drawing Tool Catalog Contract

## 1. Responsibility

This contract defines the canonical, versioned membership inventory for native MT5 chart drawing tools. It owns stable drawing-tool identities, canonical naming, family membership, and references to the shared graphical-object taxonomy.

It does not own family-specific capability details, build inventory evidence, compatibility verdicts, current-environment availability, suitability, drawing proposals, or chart-object lifecycle.

## 2. Identity separation

A drawing-tool catalog identity identifies a native tool capability, not a drawing object created by that tool. It MUST NOT be reused as:
- a managed drawing identifier owned by 13-drawing;
- a chart-object runtime identifier;
- a chart or terminal identity;
- a drawing proposal or lifecycle record identifier.

The identity representation follows the shared stable-identifier contract; this catalog owns the meaning and uniqueness scope of drawing-tool identities.

## 3. Catalog entry requirements

Each entry MUST include:
- stable drawing-tool identity;
- canonical name and display label;
- one canonical family identifier;
- one or more shared graphical-object type references, where applicable;
- catalog schema/content version;
- lifecycle status (active, deprecated, or withdrawn);
- authoritative source/provenance references.

The catalog owns the family identifier vocabulary and each tool's family membership. Family files specialize entries with capability metadata; they do not redefine catalog identity or membership.

Capability flags, anchor behavior, configurable properties, build requirements, and runtime availability MUST NOT be duplicated in the catalog entry. Those belong to family/capability metadata and separate evaluation contracts.

## 4. Membership rules

1. Catalog membership means only that the tool identity is recognized by the approved catalog snapshot.
2. Catalog membership does not prove presence in a particular terminal build or current environment.
3. A tool belongs to exactly one primary family in a given catalog version. Secondary tags may be used only if explicitly defined and must not create multiple ownership.
4. Every graphical-object type reference must resolve to the shared taxonomy.
5. Similar display names do not establish identity equivalence.
6. Deprecated entries remain resolvable for historical interpretation but are not newly selectable unless a versioned policy explicitly allows it.
7. Actual supported tool membership for a target build is established separately by the target-build inventory evidence and availability contracts.

## 5. Inputs and outputs

Inputs are approved drawing-tool identity/source references, family identifiers, graphical-object taxonomy references, and catalog change proposals.

Outputs are immutable catalog snapshots, stable identity lookup, family membership lookup, and explicit outcomes `FOUND`, `NOT_FOUND`, `AMBIGUOUS`, or `INVALID_CATALOG`.

The catalog MUST NOT return a build-compatibility, availability, suitability, or selection verdict.

## 6. Failure behavior

Duplicate identities, multiple primary-family assignments, unresolved graphical-object type references, missing provenance, or invalid catalog version invalidate the affected entry or snapshot. Unknown names must not be fuzzy-matched. An incomplete authoritative catalog snapshot cannot be used for completeness claims.

## 7. Dependency direction

`shared graphical-object taxonomy + stable identity + catalog version policy → native drawing catalog → family capability metadata → compatibility/availability → suitability/selection → 13-drawing lifecycle`

The catalog MUST NOT depend on family capability metadata or target-build inventory/evidence. This avoids a cycle because family metadata and build inventory both consume catalog identities.

## 8. Required verification

Tests must prove identity uniqueness, exactly one primary family, taxonomy reference integrity, no capability/availability field duplication, stable identity across display-name changes, historical snapshot lookup, and no inference of local availability from catalog membership.

## 9. Readiness limitation

The stable-identifier, graphical-object taxonomy, source-provenance, and catalog-version contracts must be typed and cross-tested before this catalog is implementation-ready. This specification does not claim that a complete verified list of every native MT5 drawing tool has already been established.
