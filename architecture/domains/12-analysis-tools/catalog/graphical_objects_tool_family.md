<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0278
FILE_NAME: graphical_objects_tool_family.md
FILE_PATH: architecture/domains/12-analysis-tools/catalog/graphical_objects_tool_family.md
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
PRIMARY_RESPONSIBILITY: Defines the shared taxonomy and common capability metadata for native MT5 graphical object types.
SCOPE: Graphical object categories, common object-level properties, identity class references, and relationships between graphical object families.
OUT_OF_SCOPE: Authoritative native tool inventory, family-specific capabilities, object reconciliation, and chart rendering.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved platform graphical-object type vocabulary and generic stable-identifier representation only.
FORBIDDEN_DEPENDENCIES: Market interpretation, external market feeds, order execution, chart-object mutation, and platform rendering internals.
DEPENDENCY_DIRECTION: Provides base graphical-object classification consumed by the native drawing catalog and specific family metadata; it is independent of those consumers.
UPSTREAM_DEPENDENCIES: Approved platform graphical-object type vocabulary; generic stable-identifier representation.
DOWNSTREAM_CONSUMERS: Native drawing tool catalog; arrows/markers, shapes, line, channel, Fibonacci, Gann, pitchfork, Elliott and other drawing family metadata.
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
DATA_OWNERSHIP: 12-analysis-tools owns shared graphical-object taxonomy and common capability metadata. Specific family files own their family-specific properties; 13-drawing owns managed instances.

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

# Shared Graphical Object Taxonomy Contract

## 1. Responsibility

Despite the historical filename, this document owns the shared taxonomy and common semantic classification of native MT5 graphical object types. It is the base vocabulary consumed by the native drawing-tool catalog and family metadata.

It does not own drawing-tool catalog membership, family-specific capabilities, managed drawing identities, ownership evidence, drawing reconciliation, chart rendering, or object mutation.

## 2. Taxonomy purpose

The taxonomy classifies the kind of graphical object represented by a platform object type, independently of which drawing tool can create or manipulate it. A drawing tool may produce one or more object types; multiple tools may share an object type.

The taxonomy MUST distinguish:
- object type identity;
- semantic category;
- geometry/anchor model class;
- common property groups;
- source/provenance for the platform type declaration.

The exact native platform type names and values must be established from approved MT5/platform evidence. This document does not invent an exhaustive platform object enumeration.

## 3. Common semantic property groups

The taxonomy may classify common properties under these groups:
- geometry and anchor coordinates;
- line/border style;
- fill/background style;
- text/label content and formatting;
- marker/symbol appearance;
- visibility and selection state;
- object-level interaction capabilities.

A property group is a semantic classification only. The taxonomy MUST NOT claim that every object type supports every property. Exact supported properties are declared by family/capability metadata and verified against the target build.

## 4. Taxonomy entry requirements

Each taxonomy entry MUST contain:
- stable object-type identity/reference;
- exact native platform type name/value as sourced from approved platform evidence;
- one primary semantic category;
- geometry/anchor model reference where applicable;
- applicable common property-group references;
- source/provenance reference;
- taxonomy version.

Unknown platform types may be retained as unclassified observations for review, but MUST NOT be promoted to an approved taxonomy entry without authoritative source evidence.

## 5. Inputs and outputs

Inputs are approved native platform object-type definitions and source/provenance references.

Outputs are an immutable, versioned object-type taxonomy and deterministic lookup by platform type identity.

The taxonomy MUST NOT publish tool availability, tool suitability, drawing ownership, or lifecycle state.

## 6. Failure behavior

Duplicate object-type identity, conflicting platform name/value mapping, missing provenance, invalid taxonomy version, or unresolved category semantics invalidates the entry. Fuzzy name matching is forbidden.

## 7. Dependency direction

`approved platform object-type vocabulary → shared graphical-object taxonomy → native drawing catalog and family metadata`

The taxonomy MUST NOT depend on native drawing catalog membership, family metadata, target-build inventory, availability, 13-drawing, or 17-presentation. This makes it a stable base vocabulary and removes the previous catalog/taxonomy dependency cycle.

## 8. Required verification

Tests must prove unique object-type identity, exact platform type mapping, valid category resolution, property-group references, no unsupported property inference, immutable taxonomy versions, and absence of dependencies on drawing lifecycle or rendering implementation.

## 9. Readiness limitation

The authoritative native platform object-type source and its version must be identified before enumerating concrete MT5 object types. Until then, only the taxonomy contract is defined; the concrete membership list remains unverified.
