<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0293
FILE_NAME: native_tool_capability_metadata.md
FILE_PATH: architecture/domains/12-analysis-tools/metadata/native_tool_capability_metadata.md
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
PRIMARY_RESPONSIBILITY: Defines normalized capability metadata for a native MT5 chart tool, including supported operations and configurable features.
SCOPE: Tool capability flags, supported object types/actions, parameter support, build constraints, and evidence references.
OUT_OF_SCOPE: Tool availability verdict, suitability scoring, and drawing action execution.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Canonical tool descriptor, catalog identity, approved capability vocabulary, parameter schema references, declarative platform requirement vocabulary, and provenance contracts only.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, market interpretation, and runtime drawing/indicator implementation.
DEPENDENCY_DIRECTION: Capability declarations are consumed by build-compatibility, availability, suitability, and lifecycle workflows; they do not consume verdicts or runtime outcomes.
UPSTREAM_DEPENDENCIES: Canonical tool descriptor; catalog identity; approved capability vocabulary; parameter schema; declarative platform requirement vocabulary; provenance.
DOWNSTREAM_CONSUMERS: Build compatibility, availability, suitability, and lifecycle consumers.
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

# Native Tool Capability Metadata Contract

## 1. Responsibility

This contract defines the declarative capability profile for one native MT5 chart tool. It owns what operations and capability categories the tool claims to support, together with the evidence and schema references for those declarations.

It does not determine whether the capability exists in a particular terminal build, whether the current environment can access it, whether it is suitable for a task, or whether an action has executed successfully.

## 2. Capability profile scope

Each profile MUST be bound to:
- one stable native tool identity;
- one profile schema/version;
- one approved capability vocabulary version;
- provenance references for each enforceable capability declaration.

A profile may declare:
- supported operation categories;
- supported chart-object/tool families;
- supported object attributes or configurable features;
- input/output capability references;
- parameter schema references;
- declarative platform prerequisites or feature requirements.

The profile MUST NOT publish a build-specific compatibility verdict or a current-session availability verdict.

## 3. Declarative claims versus evaluated facts

| Data | Meaning | Owner |
|---|---|---|
| Declared capability | What the tool specification says it can do | This capability profile |
| Platform/build prerequisite | Declared requirement for compatibility evaluation | This profile, using approved vocabulary |
| Compatibility verdict | Whether the declared requirement matches a specific terminal build | native_tool_build_compatibility |
| Presence/loadability | Whether the capability is observed in the target environment | availability contracts |
| Task suitability | Whether the capability fits a specific analysis context | suitability decision rules |
| Actual action result | Whether an authorized interaction achieved its postcondition | interaction/evidence owners |

Consumers MUST preserve this distinction. A declared capability is not proof of local support.

## 4. Capability declaration invariants

- Every capability claim resolves to the approved capability vocabulary.
- Every claim has provenance or an authoritative source reference.
- Unsupported or unknown capability terms are rejected, not silently mapped to a similar term.
- A profile is immutable for a given version.
- Parameter definitions are referenced by exact schema identity/version; they are not duplicated here.
- Build prerequisites are declarative and do not contain a compatibility result.
- Runtime state, current availability, suitability score, and selection rank are forbidden fields.
- Capability claims cannot be inferred solely from display labels or family membership.

## 5. Inputs and outputs

Inputs are canonical tool identity, approved capability vocabulary, applicable parameter schema references, declarative platform requirements, and provenance.

Outputs are an immutable, versioned capability profile and deterministic lookup by tool identity/profile version.

## 6. Failure behavior

Unknown capability vocabulary, missing provenance, unresolved tool identity, duplicate capability declarations with conflicting meaning, or unresolved parameter schema references invalidate the profile. A consumer must not interpret a missing capability as supported.

## 7. Dependency direction

`tool descriptor/catalog identity → capability profile → build compatibility / availability / suitability`

The capability profile must not depend on availability, compatibility verdicts, suitability, selection, parameter validation results, or lifecycle state. These are consumers of declarations, not sources of declarations.

## 8. Required verification

Tests must prove exact capability vocabulary resolution, provenance completeness, parameter schema reference integrity, no runtime verdict fields, no build-specific availability inference, profile version immutability, and deterministic lookup.
