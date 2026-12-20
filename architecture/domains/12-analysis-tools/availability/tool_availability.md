<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0267
FILE_NAME: tool_availability.md
FILE_PATH: architecture/domains/12-analysis-tools/availability/tool_availability.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: availability
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines availability evaluation for a native chart drawing tool or tool capability in the observed MT5 environment.
SCOPE: Tool identity resolution, target-build presence, current-environment accessibility, evidence sufficiency, and available/unavailable/unknown verdict.
OUT_OF_SCOPE: Indicator-only availability, catalog family semantics, suitability scoring, and drawing/indicator lifecycle execution.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Native drawing-tool catalog identity, tool descriptor/capability metadata, target-build inventory, build-compatibility verdicts, 07-terminal environment/build identity, and 06-observation evidence/provenance only.
FORBIDDEN_DEPENDENCIES: Treating catalog membership as proof of current availability, external market feeds, order execution, and direct terminal object mutation.
DEPENDENCY_DIRECTION: Availability determines whether a tool can be used in the observed environment; suitability consumes this verdict and separately decides whether it fits an analysis context.
UPSTREAM_DEPENDENCIES: Native drawing-tool catalog; tool descriptor/capability metadata; target-build inventory; build-compatibility verdict; 07-terminal environment/build identity; 06-observation evidence.
DOWNSTREAM_CONSUMERS: Unsupported/unverified disposition, tool suitability, minimum-sufficient selection, and drawing lifecycle authorization.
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
DATA_OWNERSHIP: This file owns drawing-tool availability verdict semantics. 07-terminal owns environment/build facts; 06-observation owns evidence; catalog owns tool identity; 13-drawing owns managed drawing lifecycle.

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

# Native Drawing Tool Availability Evaluation Contract

## 1. Responsibility

This contract determines whether one identified native MT5 chart drawing tool is usable in the currently observed terminal environment. It owns the availability verdict and its evidence requirements.

It does not own catalog membership, build compatibility rules, target-build inventory, suitability, selection, drawing-object ownership, or chart mutation.

## 2. Scope identity

Each evaluation MUST bind to:
- one stable native drawing-tool identity;
- one terminal installation/environment identity;
- one exact terminal build identity;
- one target-build inventory snapshot;
- one build-compatibility result;
- current-environment evidence and its provenance/freshness;
- catalog and policy versions.

A result scoped to a different environment/build or inventory snapshot MUST NOT be reused.

## 3. Verdict vocabulary

Exactly one verdict is returned:
- `AVAILABLE`: all required identity, build, inventory, environment-accessibility, and evidence predicates are positively established.
- `UNAVAILABLE`: authoritative evidence proves the tool cannot be used in the exact scoped environment/build.
- `UNKNOWN`: any required predicate is missing, incomplete, stale, conflicting, ambiguous, or cannot be evaluated.

The verdict concerns tool accessibility, not permission to perform a particular operation. Safety authorization and human confirmation remain independent prerequisites for state-changing interaction.

## 4. AVAILABLE requirements

Return AVAILABLE only when:
- identity resolves to exactly one approved catalog entry;
- terminal environment and exact build are known;
- target-build inventory is complete for the relevant tool scope;
- the tool is positively evidenced as present/supported in that build;
- build compatibility is COMPATIBLE;
- current-environment evidence establishes accessibility of the tool;
- evidence is valid, applicable, current under its governing freshness policy, and non-conflicting.

Catalog membership or build compatibility alone is insufficient.

## 5. UNAVAILABLE requirements

Return UNAVAILABLE only when authoritative, applicable evidence proves a blocking fact, such as:
- explicit INCOMPATIBLE build verdict;
- complete relevant inventory proving the tool is absent;
- authoritative current-environment evidence proving the tool is inaccessible.

A missing entry in a partial inventory, failed observation, ambiguous name, or absent evidence is not proof of unavailability; those produce UNKNOWN.

## 6. Output contract

The immutable result MUST contain:
- tool identity;
- terminal environment/build references;
- catalog and inventory version references;
- compatibility result reference;
- availability verdict;
- evaluated predicates with PASS/FAIL/NOT_ESTABLISHED;
- evidence references and freshness/applicability outcome;
- reason codes;
- policy version and evaluation timestamp.

It MUST NOT include suitability, selection, action authorization, drawing-object state, or execution results.

## 7. Failure behavior

- Missing or ambiguous identity: UNKNOWN or invalid-input failure.
- Unknown terminal/build: UNKNOWN.
- Partial/unknown inventory: UNKNOWN.
- Missing compatibility verdict: UNKNOWN.
- Stale/conflicting evidence: UNKNOWN.
- Evaluator failure: explicit failure and no positive availability result.
- Consumers must treat missing or invalid availability results as blocked, not as available.

## 8. Consumer and safety rules

Unsupported/unverified disposition consumes the verdict. Only AVAILABLE combined with COMPATIBLE and complete current evidence may become ELIGIBLE_FOR_SUITABILITY.

Even an eligible tool requires separate safety authorization, human confirmation, and interaction verification before any state-changing action. Availability is never an execution permission.

## 9. Dependency direction

`catalog identity + build inventory + compatibility + environment evidence → tool availability → disposition → suitability → selection → drawing lifecycle`

Availability does not depend on suitability, selection, drawing lifecycle, or application orchestration.

## 10. Required verification

Tests must prove AVAILABLE requires all positive predicates; catalog-only and compatibility-only inputs cannot produce AVAILABLE; partial inventory yields UNKNOWN; proven absence/incompatibility yields UNAVAILABLE; stale/conflicting evidence yields UNKNOWN; no failure path emits AVAILABLE; and availability never authorizes mutation.

## 11. Readiness limitation

The terminal/environment, inventory, compatibility, evidence-freshness, and shared error contracts must be typed and cross-tested before this evaluator is implementation-ready.
