<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0299
FILE_NAME: requirement.md
FILE_PATH: architecture/domains/12-analysis-tools/requirements/section-34-mt5-tools-and-automatic-selection-acceptance-tests/requirement.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: requirements
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines acceptance requirements and test evidence for automatic selection of MT5 tools based on observed market/chart conditions.
SCOPE: Tool selection acceptance criteria, evidence-driven suitability, minimum-sufficient selection, and test coverage expectations.
OUT_OF_SCOPE: Tool catalog schema, specific market-analysis rules, and drawing execution implementation.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Versioned analysis-context contract, eligible disposition result, capability metadata, parameter schema/constraints/validation, normalized suitability assessment, and minimum-sufficient selection contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, position sizing, trade recommendations, and unverified tool capabilities.
DEPENDENCY_DIRECTION: Suitability and selection consume verified tool metadata and analysis context and publish selection decisions to application/analysis consumers.
UPSTREAM_DEPENDENCIES: Analysis-context contract; availability/disposition; capability metadata; parameter contracts; suitability assessment and decision rules.
DOWNSTREAM_CONSUMERS: Application orchestration and analysis workflows; lifecycle workflows consume the selection result only as a planning input.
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
DATA_OWNERSHIP: 12-analysis-tools owns tool suitability/selection semantics; market context and chart state remain source-domain owned.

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


# Automatic MT5 Tool Selection — Acceptance Contract

## 1. Purpose

This requirement defines the acceptance behavior for selecting tools based on an explicit, versioned analysis context. Selection MUST be evidence-driven, fail-closed, and minimum-sufficient. It MUST NOT execute tools or produce trading recommendations.

## 2. Required selection inputs

Every selection evaluation MUST reference:
- an authoritative analysis task/context and version;
- explicit required capabilities or analysis outputs;
- candidate catalog identities and capability metadata versions;
- current disposition results scoped to the same terminal environment/build;
- one suitability assessment per candidate for the same context/version;
- accepted parameter-configuration references where required;
- selection policy version and explicit tie-break policy, if any.

Missing or mismatched required input makes the result INDETERMINATE. No inferred task requirement or fuzzy tool identity is permitted.

## 3. Mandatory acceptance behavior

- Only candidates with ELIGIBLE_FOR_SUITABILITY and SUITABLE assessment may enter the selectable set.
- UNKNOWN, UNAVAILABLE, incompatible, blocked, stale, or ambiguous candidates MUST never be selected.
- Every required capability from the task context MUST be covered.
- The selected set MUST have minimum cardinality among all valid complete-coverage sets.
- Redundant candidates MUST be removed.
- Optional capabilities MUST NOT inflate the selected set unless the context explicitly requires them.
- Multiple equally minimal sets without an approved tie-break policy MUST return AMBIGUOUS_MINIMUM_SET.
- Insufficient candidate coverage MUST return INSUFFICIENT_COVERAGE; partial candidates MUST NOT be labeled SELECTED.
- Excluded candidates and reasons MUST remain visible in the decision report.
- Selection MUST be deterministic for identical versioned inputs and policy.
- A selection result is a planning output, not attachment permission or action authorization.

## 4. Required outcome vocabulary

The selector MUST distinguish:
- SELECTED;
- INSUFFICIENT_COVERAGE;
- INDETERMINATE;
- AMBIGUOUS_MINIMUM_SET.

No null/empty result may be interpreted as SELECTED.

## 5. Mandatory test scenarios

Acceptance tests MUST include:
1. one eligible/suitable candidate covers all requirements;
2. several candidates are required for full coverage;
3. a smaller valid set exists and redundant candidates are excluded;
4. blocked disposition candidate is never selected;
5. UNKNOWN availability is never selected;
6. stale/mismatched context assessment is rejected;
7. invalid parameter configuration is excluded;
8. missing required capability yields INSUFFICIENT_COVERAGE;
9. equal minimum sets yield AMBIGUOUS_MINIMUM_SET absent tie-break policy;
10. missing context yields INDETERMINATE;
11. partial set is never returned as SELECTED;
12. identical versioned inputs produce the same result;
13. selection does not consume post-attachment instance state from the same workflow;
14. selection result alone cannot authorize an MT5 interaction.

## 6. Failure and safety acceptance

Any selector exception, missing dependency result, persistence failure, or invalid reference MUST prevent a SELECTED result. The application workflow must stop or report a non-success outcome. No fallback to a popular/default/unverified tool is allowed.

## 7. Verification evidence

Each scenario requires a contract test and, where it crosses domains, an integration test using the real typed contracts. Evidence must record the exact context, policy, catalog, metadata, disposition, assessment, and parameter versions. Until test execution evidence exists, these remain acceptance requirements, not proof of runtime behavior.
