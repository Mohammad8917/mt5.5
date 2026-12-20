<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0294
FILE_NAME: tool_metadata.md
FILE_PATH: architecture/domains/12-analysis-tools/metadata/tool_metadata.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: metadata
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the canonical metadata model for a chart tool independent of its target-build availability and runtime use.
SCOPE: Tool identity, family, canonical name/display label, purpose descriptor, stable catalog references, and links to separately owned capability/parameter profiles.
OUT_OF_SCOPE: Actual build availability evidence, tool suitability decisions, and runtime drawing object state.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved native tool/indicator catalog identity and family references, stable-identifier representation, and metadata-version policy only.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, market interpretation, and runtime drawing/indicator implementation.
DEPENDENCY_DIRECTION: Descriptive identity metadata is upstream of capability declarations, availability, suitability, and lifecycle consumers; it does not consume runtime verdicts.
UPSTREAM_DEPENDENCIES: Approved native catalog identity/family references; stable-identifier representation; metadata-version policy.
DOWNSTREAM_CONSUMERS: Family-specific metadata, capability metadata, availability, suitability, and lifecycle consumers.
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
DATA_OWNERSHIP: 12-analysis-tools owns tool/indicator metadata semantics; target terminal facts and runtime instance state remain separately owned.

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

# Canonical Tool Descriptor Metadata Contract

## 1. Responsibility

This document defines the canonical descriptive metadata record for one chart-tool or indicator identity. It owns identity-linked descriptive fields and references to other authoritative records.

It does not own operational capability claims, build compatibility, availability, parameter definitions, parameter values, suitability, or runtime instance state.

## 2. Canonical descriptor fields

Each descriptor MUST include:
- stable tool/indicator identity reference;
- canonical name and display label;
- tool/indicator classification;
- exactly one primary family reference where a family taxonomy applies;
- concise purpose/description;
- metadata schema version;
- lifecycle/deprecation reference;
- provenance references for identity and descriptive claims.

A descriptor MAY include the canonical family identifier from the catalog, but MUST NOT depend on downstream capability profiles, parameter schemas, or family-specific metadata. Consumers resolve those records independently by the stable tool identity and explicit version references.

## 3. Explicit field ownership

| Information | Authoritative owner | Rule for this descriptor |
|---|---|---|
| Identity meaning and catalog membership | Native tool/indicator catalog | Reference only; do not redefine membership |
| Name, display label, family, purpose | This descriptor / family metadata | Own descriptive semantics |
| Supported operations, object types, capability flags | Native tool capability metadata | Reference capability profile; do not copy fields |
| Indicator-specific calculation/input/output semantics | Indicator-specific metadata/family definition | Reference the authoritative indicator record |
| Parameter field definitions | Parameter schema | Reference schema/version only |
| Concrete configured values and their validation | Parameter validation/configuration lifecycle | Never store as canonical metadata |
| Build compatibility and local availability | Availability/compatibility contracts | Never store as descriptor truth |
| Runtime instance state | Indicator instance state machine | Never store here |

If a field could be interpreted as either a descriptive label or a capability guarantee, it MUST be represented as descriptive text here and the enforceable capability claim MUST live in the capability metadata contract.

## 4. Invariants

- One stable identity maps to at most one active canonical descriptor per catalog version.
- Display-name changes do not change stable identity.
- Capability claims are downstream records keyed by this descriptor's stable identity; this descriptor must not point back to them.
- A descriptor's existence does not imply installation, build compatibility, availability, suitability, or active attachment.
- Family-specific semantics are referenced, not duplicated.
- Version changes are explicit and immutable.
- Missing or conflicting identity/provenance prevents authoritative use.

## 5. Inputs and outputs

Inputs are approved catalog identity/family references and proposed descriptive metadata changes.

Outputs are immutable, versioned descriptor records and deterministic lookup results by stable identity. Lookup must distinguish FOUND, NOT_FOUND, AMBIGUOUS, and INVALID_METADATA.

## 6. Failure behavior

Duplicate active descriptors for one identity, unresolved family references, missing identity, invalid version, or conflicting provenance invalidate the descriptor set. Consumers must not infer capabilities from descriptive text or fall back to display-name matching.

## 7. Dependency direction

`catalog identity → descriptive descriptor → capability profile / family metadata / parameter schema → availability and suitability consumers`

This descriptor must not depend on availability, suitability, selection, parameter validation, or runtime lifecycle. Such dependencies would make canonical metadata depend on mutable runtime outcomes.

## 8. Required verification

Tests must prove unique identity mapping, family-reference resolution, display-name stability, no capability-field duplication, no availability inference, version immutability, and deterministic lookup behavior.
