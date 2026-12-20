<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0295
FILE_NAME: parameter_dependency_constraints.md
FILE_PATH: architecture/domains/12-analysis-tools/parameters/parameter_dependency_constraints.md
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
PRIMARY_RESPONSIBILITY: Defines constraints and dependency relationships between configurable indicator/tool parameters.
SCOPE: Parameter dependency graph, conditional availability, mutual exclusions, and constraint evaluation semantics.
OUT_OF_SCOPE: Parameter field schema, value validation, and indicator attachment workflow.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: The applicable immutable parameter schema and the shared typed constraint-expression vocabulary only.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, market interpretation, and runtime tool/indicator implementation.
DEPENDENCY_DIRECTION: Parameter and catalog requirements are consumed by tool selection/lifecycle and platform/validation owners through public contracts.
UPSTREAM_DEPENDENCIES: Applicable parameter schema; shared typed constraint-expression vocabulary.
DOWNSTREAM_CONSUMERS: Parameter validation and configuration consumers.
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

# Parameter Dependency and Constraint Contract

## 1. Responsibility

This contract defines relationships and conditional constraints among parameters declared by one parameter schema. It owns the constraint graph and the deterministic evaluation semantics for those relationships.

It does not define parameter fields/types, validate each value against its individual schema type/range, store configured values, or perform indicator attachment.

## 2. Scope and identity

Each constraint set MUST reference exactly one tool/indicator identity and one immutable parameter schema version. Every referenced parameter ID MUST resolve within that schema. Constraints MUST NOT reach into another tool's parameter namespace.

A constraint set has its own version and provenance. Changes to the referenced parameter schema require revalidation of the constraint set; a constraint set cannot silently float to a newer schema.

## 3. Constraint model

Each constraint MUST contain:
- unique constraint identifier within the constraint set;
- referenced parameter IDs;
- a typed predicate from the approved constraint-expression vocabulary;
- explicit applicability conditions;
- severity (`REQUIRED` or `ADVISORY`);
- stable reason code and human-readable explanation;
- constraint-set version and source reference.

The expression vocabulary and type semantics must be defined by an authoritative shared contract. Until that exists, a constraint using an undefined operator or implicit coercion is invalid and cannot be evaluated permissively.

Supported semantic categories include:
- conditional requirement (parameter B is required when condition A holds);
- conditional prohibition (parameter B is forbidden when condition A holds);
- mutual exclusion (at most one member of a declared group may be active);
- implication between declared parameter states;
- required combination of values.

This list describes semantic categories, not an authorization to invent undocumented operator encodings.

## 4. Evaluation inputs and outputs

**Inputs**
- exact parameter schema identity/version;
- candidate parameter values in a typed, lossless representation;
- constraint-set identity/version;
- evaluation context required by explicitly declared applicability conditions.

**Outputs**
- one result per constraint: `PASS`, `FAIL`, `NOT_ESTABLISHED`, or `NOT_APPLICABLE`;
- aggregate constraint outcome: `PASS`, `FAIL`, or `INDETERMINATE`;
- reason codes and references to the affected parameter IDs;
- exact schema and constraint-set versions used.

The evaluator MUST NOT modify input values or parameter schema.

## 5. Evaluation semantics

- A required constraint with a proven violation returns `FAIL`.
- A required constraint whose predicate cannot be evaluated because a required value or applicability fact is missing returns `NOT_ESTABLISHED`.
- `NOT_APPLICABLE` is permitted only when the constraint's applicability condition is positively evaluated as false.
- The aggregate result is `FAIL` if any required constraint fails.
- Otherwise, the aggregate is `INDETERMINATE` if any required constraint is not established.
- The aggregate is `PASS` only when every applicable required constraint passes.
- Advisory constraints are reported separately and MUST NOT be represented as required-pass evidence.
- Missing values are not automatically treated as false, zero, empty, or default.
- Evaluation order MUST NOT affect the result.

## 6. Dependency graph safety

The constraint set is represented as a directed dependency graph where applicable. The evaluator MUST detect cycles in conditional evaluation dependencies before evaluation. A cycle whose semantics are not explicitly defined by the approved expression contract makes the constraint set invalid; no arbitrary iteration or fixed-point guess is allowed.

Mutual exclusion is represented as one group constraint, not as reciprocal directed edges. This prevents a false dependency cycle.

A constraint may reference only parameter IDs in its bound schema. Cross-tool constraints and dependencies on availability, market data, or lifecycle state are forbidden.

## 7. Failure behavior

- Missing parameter schema: explicit invalid-input failure.
- Schema-version mismatch: reject the constraint set for this evaluation.
- Unknown parameter ID: reject the constraint set.
- Unknown operator/type: reject the constraint set.
- Cyclic or ambiguous dependency semantics: reject the constraint set.
- Missing required value: aggregate outcome cannot be PASS.
- Evaluator failure: explicit failure; no default PASS.
- Partial evaluation: preserve per-constraint outcomes and return INDETERMINATE unless a required violation already establishes FAIL.

## 8. Ownership and dependency direction

The parameter schema owns parameter definitions. This contract owns only cross-parameter relationships. Parameter validation consumes both the schema and constraint outcomes and owns the final acceptance/rejection of the concrete configuration.

Permitted flow:

`parameter schema + candidate values → constraint evaluation → parameter validation aggregation`

This document MUST NOT depend on `parameter_validation.md`, suitability, selection, availability, or indicator lifecycle. That prevents reverse dependency and keeps the graph acyclic.

## 9. Required verification

Tests MUST cover:
- every referenced parameter resolves in the bound schema;
- schema-version mismatch rejection;
- conditional requirement and prohibition;
- mutual exclusion;
- missing-value indeterminate behavior;
- required failure precedence over indeterminate;
- advisory constraints cannot satisfy required constraints;
- cycle detection;
- undefined operator rejection;
- deterministic results independent of evaluation order;
- no mutation of input values.

## 10. Readiness limitation

The typed constraint-expression vocabulary and typed parameter-value representation must be ratified by their shared owners. Until then, only the semantic contract is defined; implementation must not invent an operator language.
