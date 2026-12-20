<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0297
FILE_NAME: parameter_validation.md
FILE_PATH: architecture/domains/12-analysis-tools/parameters/parameter_validation.md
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
PRIMARY_RESPONSIBILITY: Defines validation rules and outcomes for concrete values supplied to indicator/tool parameters.
SCOPE: Type/range/enum validation, cross-field validation handoff, invalid-value diagnostics, and acceptance/rejection result.
OUT_OF_SCOPE: Parameter schema ownership, dependency graph definition, and parameter UI rendering.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: The exact parameter schema/version, parameter dependency-constraint result, indicator input-source provenance, and shared typed parameter-value/error contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, market interpretation, and runtime tool/indicator implementation.
DEPENDENCY_DIRECTION: Parameter and catalog requirements are consumed by tool selection/lifecycle and platform/validation owners through public contracts.
UPSTREAM_DEPENDENCIES: Exact parameter schema; parameter dependency-constraint evaluation; indicator input-source provenance; shared typed parameter-value and error contracts.
DOWNSTREAM_CONSUMERS: Suitability evaluation and indicator/tool configuration lifecycle consumers.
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

# Concrete Parameter Value Validation Contract

## 1. Responsibility

This contract validates one concrete configuration of parameter values against the exact parameter schema and the corresponding dependency-constraint result. It owns validation outcomes and the accepted/rejected/indeterminate decision for that configuration.

It does not define parameter schemas, define dependency relationships, render configuration UI, select tools, or attach indicators.

## 2. Required inputs

The validator MUST receive:
- tool/indicator identity;
- exact immutable parameter schema reference and version;
- concrete supplied values in a typed, lossless representation;
- explicit indication of omitted values;
- default-application instruction, if defaults are to be used;
- constraint-set reference/version and its evaluation result;
- validation policy version.

The schema and constraint result MUST refer to the same tool/indicator identity and compatible schema version. Any mismatch invalidates the configuration evaluation.

## 3. Validation layers

The validator applies these checks in order:

1. **Schema resolution** — exactly one valid schema/version must resolve.
2. **Value identity** — every supplied parameter ID must exist in the schema; unknown IDs are rejected.
3. **Type validation** — each supplied value must match the declared type without lossy conversion or implicit coercion.
4. **Required/default validation** — every required parameter must have a supplied value or an explicitly authorized schema default.
5. **Individual constraints** — bounds, allowed values, units, and other structural constraints from the schema are applied exactly as declared.
6. **Cross-parameter constraints** — consume the corresponding constraint evaluation result; do not reimplement or silently bypass the constraint graph.
7. **Configuration consistency** — verify all inputs and outputs refer to the same schema, constraint-set, and tool identity.

No later layer can override a failure from an earlier layer.

## 4. Outcomes

Exactly one aggregate outcome is returned:
- `ACCEPTED`: schema and values are valid, every required constraint passes, and all references are consistent.
- `REJECTED`: at least one authoritative validation rule or required constraint fails.
- `INDETERMINATE`: required schema, type, constraint, or evaluation information is missing, stale, ambiguous, or cannot be evaluated.

A configuration with an `INDETERMINATE` result MUST NOT be used for suitability approval, selection, or attachment.

## 5. Defaults and missing values

A default may be applied only when:
- the schema explicitly declares a valid default;
- the caller explicitly requests default application for this configuration;
- the applied default is recorded in the result as a resolved value with provenance.

The validator MUST NOT silently insert defaults. An omitted required value without an authorized default is `REJECTED`. An omitted optional value remains absent unless an explicit configuration policy says otherwise.

Missing data needed to evaluate a rule is not equivalent to a valid empty value, zero, false, or default.

## 6. Type, range, and unit rules

- Type matching follows the approved value-type contract.
- No implicit string-to-number, number-to-integer, boolean-to-number, locale-specific, or lossy conversion is permitted.
- Bounds MUST use the inclusivity semantics defined in the schema.
- Allowed values MUST use the canonical equality semantics of the declared type.
- Unit conversion is permitted only when an explicit, approved conversion contract defines source unit, target unit, precision, and rounding behavior. Otherwise, a unit mismatch is rejected.
- Unknown schema fields or unsupported value types cause rejection or indeterminate evaluation as appropriate; they are never ignored.

## 7. Constraint-result aggregation

- A required constraint result of `FAIL` makes the configuration `REJECTED`.
- A required constraint result of `NOT_ESTABLISHED` makes the configuration `INDETERMINATE`, unless another required rule already establishes rejection.
- A required constraint result of `PASS` is accepted only for the exact constraint-set and schema versions supplied.
- Missing constraint evaluation for a schema that declares constraints makes the configuration `INDETERMINATE`.
- Advisory constraint results are reported separately and do not satisfy required constraints.

The validator consumes the constraint result; it does not own the graph, operators, or graph evaluation.

## 8. Output contract

The immutable validation result MUST contain:
- validation identifier;
- tool/indicator identity;
- parameter schema identity/version;
- constraint-set identity/version and evaluation reference;
- outcome (`ACCEPTED`, `REJECTED`, `INDETERMINATE`);
- per-parameter outcomes and reason codes;
- explicit record of defaults applied and their source;
- normalized values only when outcome is `ACCEPTED`;
- rejected/indeterminate field references without unsafe coercion;
- validation policy version and evaluation time.

A non-accepted result MUST NOT expose a configuration as ready for use. A normalized accepted configuration is immutable and bound to its schema version.

## 9. Failure behavior

- Missing or invalid schema: `INDETERMINATE` or explicit schema-resolution failure.
- Unknown parameter ID: `REJECTED`.
- Type mismatch or out-of-range value: `REJECTED`.
- Missing required value without authorized default: `REJECTED`.
- Missing constraint result where constraints exist: `INDETERMINATE`.
- Constraint failure: `REJECTED`.
- Constraint result mismatch/staleness: `INDETERMINATE`.
- Validator internal failure: explicit failure; no accepted configuration may be emitted.
- Partial validation: may report field-level diagnostics, but aggregate outcome cannot be ACCEPTED.

## 10. Dependency direction and ownership

The parameter schema owns definitions. The constraint contract owns cross-field relationships and their evaluation. This contract owns validation of concrete values and aggregation of those results. Suitability and lifecycle consume only an accepted configuration reference.

Permitted flow:

`parameter schema + values → constraint evaluation → validation aggregation → suitability / lifecycle configuration`

This validator MUST NOT depend on availability, suitability, selection, chart state, or application orchestration.

## 11. Required verification

Tests MUST cover:
- exact type acceptance and mismatch rejection;
- no implicit or lossy coercion;
- inclusive/exclusive boundaries;
- required and optional omissions;
- explicit default application and provenance;
- unknown parameter IDs;
- allowed-value equality;
- unit mismatch and explicitly authorized conversion;
- constraint PASS/FAIL/NOT_ESTABLISHED aggregation;
- schema/constraint version mismatch;
- validator failure never producing ACCEPTED;
- non-accepted results never exposing a ready-to-use configuration.

## 12. Readiness limitation

The shared typed parameter-value vocabulary, schema contract, constraint-expression vocabulary, and 03-contracts error envelope must be finalized and contract-tested before implementation. This document does not claim that validation is implemented or runtime-enforced.
