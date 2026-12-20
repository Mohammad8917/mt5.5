<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0296
FILE_NAME: parameter_schema.md
FILE_PATH: architecture/domains/12-analysis-tools/parameters/parameter_schema.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: parameters
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the canonical schema describing configurable parameters for an indicator or native chart tool.
SCOPE: Parameter identity, type, default/required status, bounds/options, units, and schema version.
OUT_OF_SCOPE: Parameter dependency evaluation, validation outcomes, and actual user-entered values.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved tool/indicator identity and metadata contracts, and the shared parameter value-type vocabulary only.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, market interpretation, and runtime tool/indicator implementation.
DEPENDENCY_DIRECTION: Parameter and catalog requirements are consumed by tool selection/lifecycle and platform/validation owners through public contracts.
UPSTREAM_DEPENDENCIES: Approved tool/indicator identity and metadata; shared parameter value-type vocabulary.
DOWNSTREAM_CONSUMERS: Parameter dependency constraints, parameter validation, suitability evaluation, and indicator attachment configuration.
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
DATA_OWNERSHIP: 12-analysis-tools owns parameter and catalog semantics; terminal build evidence and chart runtime state remain separately owned.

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

# Tool and Indicator Parameter Schema Contract

## 1. Responsibility

This contract defines the canonical, versioned description of each configurable parameter supported by a specific tool or indicator. It owns parameter definitions and their structural constraints only.

It does not own relationships between parameters, validation of concrete user-supplied values, UI rendering, runtime values, availability, or attachment lifecycle.

## 2. Schema identity and scope

Each parameter schema MUST be bound to:
- one stable tool/indicator identity;
- one schema version;
- one explicitly scoped tool/indicator capability or configuration context.

A schema version is immutable once published. Any incompatible change requires a new schema version and must follow the authoritative compatibility/deprecation policy. The schema version is not a terminal build version or a runtime instance identifier.

## 3. Parameter definition

Each parameter definition MUST provide:

| Field | Requirement |
|---|---|
| parameter_id | Stable within the owning tool/indicator schema; unique in that schema |
| value_type_ref | Reference to an approved parameter value-type definition |
| required | Whether a value must be supplied |
| default | Optional typed default; must be absent when no valid default exists |
| minimum / maximum | Optional inclusive or exclusive numeric bounds, explicitly identified |
| allowed_values | Optional finite allowed-value set for enumerated parameters |
| unit_ref | Optional explicit unit reference; no implicit unit conversion |
| description | Human-readable semantic description |
| mutability_scope | Whether the value is set at configuration time or may change during the instance lifecycle |
| schema_version | Version of the containing schema |

The value-type vocabulary is owned by the shared contract/platform type authority. This document does not invent an exhaustive list of MT5-specific parameter types. An unresolved `value_type_ref` makes the schema invalid for use.

A parameter MUST NOT define its own cross-parameter dependency expression or validation outcome.

## 4. Structural invariants

- Parameter identifiers are unique within the schema.
- Every parameter has exactly one value-type reference.
- Required/default semantics are consistent: a required parameter may have a default only if that default is valid for the declared type and constraints.
- Bounds apply only to compatible ordered types and MUST state inclusivity.
- Allowed values must be type-compatible and unique under the type's canonical equality semantics.
- Units must be explicit where dimensional interpretation matters.
- No implicit coercion, truncation, locale-dependent parsing, or lossy conversion is permitted.
- Unknown fields are rejected unless the schema version explicitly defines an extension mechanism.
- Schema definitions are immutable once published; changes create a new version.

## 5. Inputs and outputs

**Inputs**
- approved tool/indicator identity;
- authoritative metadata declaring which parameters apply;
- approved value-type references;
- proposed parameter-definition changes.

**Outputs**
- immutable parameter schema identified by tool/indicator identity and schema version;
- deterministic lookup of a parameter definition by `parameter_id`;
- schema validation result.

This contract does not accept or store concrete configured values as authoritative runtime state.

## 6. Failure behavior

- Duplicate parameter ID: reject the schema.
- Unknown value type: reject the schema.
- Type-incompatible default/bound/allowed value: reject the schema.
- Contradictory required/default declaration: reject the schema.
- Missing schema version or owner identity: reject the schema.
- Unrecognized field or unsupported extension: reject the schema rather than silently ignore it.
- Schema source unavailable: propagate an explicit schema-unavailable failure; consumers must not silently use a different schema version.

## 7. Dependency boundaries

The schema consumes tool/indicator identity and metadata only to establish applicability. It does not depend on availability, terminal build evidence, parameter validation, suitability, selection, or lifecycle state.

The dependency direction is:

`tool/indicator metadata → parameter schema → parameter constraints → parameter value validation`

The schema is not permitted to list itself as an upstream or allowed dependency. This corrects the previous self-referential dependency declaration.

## 8. Required verification

Tests MUST prove:
- unique parameter IDs;
- exact value-type resolution;
- valid and invalid defaults;
- bound inclusivity semantics;
- allowed-value type/equality correctness;
- explicit unit handling;
- rejection of implicit coercion;
- schema immutability and version changes;
- rejection of unknown schema fields;
- no self-dependency or dependency cycle.

## 9. Readiness limitation

The shared parameter value-type vocabulary and exact tool/indicator metadata fields must be ratified by their owners. Until then, this contract uses opaque type and identity references and cannot be considered implementation-ready.
