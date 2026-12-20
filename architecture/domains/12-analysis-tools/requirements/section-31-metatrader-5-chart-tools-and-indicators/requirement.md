<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0298
FILE_NAME: requirement.md
FILE_PATH: architecture/domains/12-analysis-tools/requirements/section-31-metatrader-5-chart-tools-and-indicators/requirement.md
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
PRIMARY_RESPONSIBILITY: Defines normative requirements for the coverage, verification, and safe use of MT5 chart tools and indicators.
SCOPE: Required tool/indicator catalog coverage, build-specific availability evidence, parameter safety, and lifecycle verification.
OUT_OF_SCOPE: Native tool family metadata details, individual suitability decisions, and runtime implementation.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Catalog/version, compatibility/availability/disposition, capability metadata, parameter schema/constraints/validation, lifecycle verification, terminal/build identity, and evidence provenance contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, market interpretation, and runtime tool/indicator implementation.
DEPENDENCY_DIRECTION: Parameter and catalog requirements are consumed by tool selection/lifecycle and platform/validation owners through public contracts.
UPSTREAM_DEPENDENCIES: Native catalogs/versioning; capability metadata; build compatibility/availability/disposition; parameter contracts; lifecycle verification; terminal/evidence contracts.
DOWNSTREAM_CONSUMERS: Tool selection, indicator lifecycle, chart/drawing, and validation consumers.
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


# MT5 Chart Tools and Indicators — Normative Requirements

## 1. Purpose

The system MUST maintain an evidence-backed, versioned catalogue of native MT5 chart tools and indicators, evaluate build/environment support independently from catalog membership, and expose only verified capabilities to suitability and lifecycle workflows.

## 2. Normative requirements

### Catalog and identity
- Every native tool/indicator MUST have one stable catalog identity and one authoritative family assignment per catalog version.
- Catalog identity MUST be distinct from terminal build identity, runtime instance identity, and managed drawing identity.
- Every catalog/family claim MUST retain source provenance.
- Catalog membership MUST NOT be interpreted as local installation or availability.

### Build and environment verification
- Every availability result MUST be scoped to an exact terminal environment and build.
- Compatibility, target-build inventory, and current-environment availability MUST remain separate facts.
- Availability MUST use AVAILABLE, UNAVAILABLE, or UNKNOWN.
- AVAILABLE requires positive, complete, current, identity-matched evidence for all required predicates.
- UNKNOWN MUST result when evidence is missing, incomplete, stale, conflicting, ambiguous, or out of scope.
- Absence may be asserted only from authoritative evidence complete for the relevant declared scope.

### Capability metadata
- Declarative capability metadata MUST be separate from compatibility and availability verdicts.
- Every enforceable capability claim MUST resolve to an approved vocabulary and provenance reference.
- Tool/indicator metadata MUST NOT duplicate parameter schema fields or runtime state.

### Parameter safety
- Each configurable tool/indicator MUST reference an immutable, versioned parameter schema.
- Cross-parameter constraints MUST be evaluated independently from per-value validation.
- Concrete configuration MUST be ACCEPTED before suitability or attachment can consume it.
- Unknown type, schema, constraint, or validation state MUST NOT be treated as valid.

### Lifecycle and interaction
- Attachment MUST require a current eligible disposition, accepted configuration, exact chart/environment identity, and the required safety authorization/human confirmation.
- An interaction command or click MUST NOT be treated as proof of successful attachment/removal.
- ACTIVE and DETACHED states MUST require identity-matched postcondition evidence.
- Visibility MUST remain distinct from attachment state; HIDDEN MUST NOT mean DETACHED.
- Runtime state changes MUST be recorded with immutable evidence lineage.

### Domain boundaries
- 12-analysis-tools owns catalog/tool metadata, availability/suitability, parameter semantics, and indicator lifecycle contracts.
- 07-terminal owns terminal/build facts.
- 06-observation owns captured evidence artifacts and provenance.
- 08-chart-state owns chart identity/geometry.
- 13-drawing owns managed drawing records and drawing-object lifecycle.
- 14-safety owns authorization/prohibited-action policy.
- 16-application coordinates workflows and does not duplicate domain decisions.

## 3. Prohibited behavior

The system MUST NOT:
- infer support from catalog membership or product/version labels;
- convert UNKNOWN to AVAILABLE;
- treat tick volume as real traded volume;
- use stale evidence as current proof;
- silently substitute an unverified tool;
- bypass disposition, parameter validation, or safety authorization;
- report a successful state change without postcondition evidence;
- allow selection and runtime lifecycle to form a dependency cycle;
- use tool availability as permission to execute a state-changing action.

## 4. Acceptance criteria

The requirements are accepted only when tests prove:
1. catalog identity is unique and stable across display-name changes;
2. build compatibility and environment availability are independently evaluated;
3. incomplete inventory yields UNKNOWN rather than UNAVAILABLE;
4. every missing/stale/conflicting evidence path fails closed;
5. suitability and selection reject candidates without ELIGIBLE_FOR_SUITABILITY;
6. parameter schema, dependency constraints, and value validation agree on exact versions;
7. invalid/indeterminate configuration cannot enter selection or attachment;
8. attachment/removal success requires identity-matched postcondition evidence;
9. hidden instances remain attached;
10. no selection-to-lifecycle-to-same-selection cycle exists;
11. domain boundaries are respected through public typed contracts.

## 5. Verification evidence

Each acceptance result MUST link to the exact contract version, test case, test run, and source evidence. A specification statement alone is not proof of implementation. Until automated contract and integration tests exist and pass, this requirement remains architecturally specified but unverified at runtime.
