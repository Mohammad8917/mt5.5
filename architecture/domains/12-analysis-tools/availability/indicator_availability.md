<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0264
FILE_NAME: indicator_availability.md
FILE_PATH: architecture/domains/12-analysis-tools/availability/indicator_availability.md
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
PRIMARY_RESPONSIBILITY: Defines availability evaluation for a specific native or custom indicator in the observed MT5 environment.
SCOPE: Indicator identity resolution, presence/loadability evidence, target-build compatibility, source classification, and available/unavailable/unknown verdict.
OUT_OF_SCOPE: General drawing-tool availability, catalog family taxonomy, suitability scoring, and indicator attach/removal lifecycle.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Native indicator catalog, indicator metadata/family references, generic stable-identifier representation, 07-terminal build/environment identity, 06-observation evidence, target-build inventory, and native tool build-compatibility verdicts.
FORBIDDEN_DEPENDENCIES: External market data feeds, order execution, assuming catalog membership proves availability, and direct indicator implementation internals.
DEPENDENCY_DIRECTION: Availability evaluates one indicator against the target environment; suitability and selection consume the verdict but do not change it.
UPSTREAM_DEPENDENCIES: Native indicator catalog; indicator metadata and family metadata; generic stable-identifier representation; 07-terminal build/environment facts; target-build inventory; build compatibility; 06-observation/evidence references.
DOWNSTREAM_CONSUMERS: Unsupported/unverified disposition, indicator suitability, minimum-sufficient selection, indicator attachment lifecycle, and validation.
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
DATA_OWNERSHIP: 12-analysis-tools owns indicator availability verdict semantics. 07-terminal owns target-build facts; producers own indicator implementation and source files.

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

# Indicator Availability Evaluation Contract

## 1. Purpose and authority

This specification defines one decision only: whether a specifically identified indicator is demonstrably usable in the currently observed MT5 environment for the identified terminal build.

The output is exactly one of:
- `AVAILABLE`
- `UNAVAILABLE`
- `UNKNOWN`

This document owns the meaning and production rules of that verdict. It does not own catalog membership, terminal build facts, evidence artifacts, tool suitability, parameter validation, or attached-instance state.

**Availability is not runtime attachment state.** An indicator may be available but not attached; an attached instance may later fail. Attachment and instance state are governed by the lifecycle contracts.

## 2. Identity and scope

The evaluated subject MUST be identified by a stable indicator reference and source classification. For native indicators, the reference MUST resolve to one entry in the approved native indicator catalog. For custom indicators, the source reference MUST be supplied by its authoritative source owner and be stable enough to identify the exact artifact/version being evaluated.

This contract does not invent a custom-indicator identity schema. If the custom source cannot be identified unambiguously, the result is `UNKNOWN`.

Each evaluation is scoped to:
- one indicator identity and source classification;
- one terminal installation/environment identity from 07-terminal;
- one exact terminal build identity from 07-terminal;
- one target-build inventory snapshot;
- the evidence references and freshness/consistency information used for the decision.

An availability verdict without these scope references is invalid and MUST NOT be consumed as positive availability.

## 3. Required inputs

The evaluator MUST receive:
1. stable indicator identity and source kind;
2. terminal environment identity;
3. exact target terminal build identity;
4. target-build inventory reference and its completeness status;
5. build-compatibility verdict for the indicator/build pair;
6. evidence references proving presence and loadability in the observed environment;
7. evidence timestamps/version references sufficient for the consumer to determine freshness and applicability.

All identifiers and evidence references remain opaque outside their owning contracts. This specification does not redefine their internal representation.

## 4. Verdict semantics

### 4.1 AVAILABLE

Return `AVAILABLE` only if all required predicates are positively established:
- the indicator identity is unambiguous and valid;
- the exact terminal environment and build are identified;
- the target-build inventory is complete for the relevant capability scope;
- the indicator is positively observed or otherwise proven present in that exact environment;
- compatibility with that exact build is positively established;
- required evidence is valid, applicable, non-conflicting, and accepted as fresh by the governing freshness policy;
- no required check is missing or unresolved.

A catalog entry alone, a family listing, a generic MT5 feature list, or evidence from another terminal/build MUST NOT satisfy these predicates.

### 4.2 UNAVAILABLE

Return `UNAVAILABLE` only when authoritative, applicable evidence positively establishes that the identified indicator cannot be used in the identified environment/build. Examples include an explicit incompatible-build verdict or a complete, authoritative inventory/evidence result proving absence where the inventory contract guarantees that absence is meaningful.

A missing record in an incomplete inventory is not proof of absence and MUST NOT produce `UNAVAILABLE`.

### 4.3 UNKNOWN

Return `UNKNOWN` whenever the evaluator cannot prove either AVAILABLE or UNAVAILABLE. This includes:
- missing or ambiguous identity;
- unknown terminal/build identity;
- incomplete or unavailable inventory;
- missing, stale, conflicting, or out-of-scope evidence;
- unresolved compatibility;
- a failed observation whose meaning does not prove actual absence;
- any required predicate that cannot be evaluated.

Unknown is a first-class result, not an exception to be silently converted into success or absence.

## 5. Output contract

Every evaluation MUST return an immutable result containing:
- indicator identity reference;
- source kind;
- terminal environment reference;
- exact terminal build reference;
- inventory snapshot reference;
- verdict (`AVAILABLE`, `UNAVAILABLE`, `UNKNOWN`);
- evaluated predicates with explicit `PASS`, `FAIL`, or `NOT_ESTABLISHED` outcomes;
- evidence references supporting each decisive predicate;
- evaluation time and evidence freshness/applicability outcome;
- reason codes explaining the verdict;
- evaluator/specification version.

The result MUST be reproducible from its referenced inputs. It MUST NOT contain a suitability score, selection rank, parameter value, or instance lifecycle state.

## 6. Failure and error behavior

- Invalid input identity: return a typed invalid-input failure; no lookup by fuzzy display name.
- Missing build/environment identity: verdict is `UNKNOWN`, with a reason code identifying the missing scope.
- Inventory unavailable/incomplete: `UNKNOWN`.
- Compatibility missing or unresolved: `UNKNOWN`.
- Evidence stale, conflicting, or untrusted: `UNKNOWN`.
- Evaluator failure: return an explicit evaluation failure and no positive availability result. Consumers MUST treat absence of a valid result as non-available for protected selection/attachment paths.
- Partial evidence: retain the partial evidence references and reasons, but never upgrade to `AVAILABLE`.

The exact shared error envelope is delegated to the 03-contracts error contract; until that contract exists, implementations MUST preserve a distinguishable failure outcome and MUST NOT encode failure as `AVAILABLE`.

## 7. Freshness and conflict handling

This contract does not invent a universal time-to-live. Evidence freshness MUST be evaluated against the source-specific freshness policy and the exact environment/build scope. If no applicable freshness policy exists, freshness is not established and the verdict is `UNKNOWN`.

If two authoritative sources conflict, the evaluator MUST NOT choose the more favorable result. It returns `UNKNOWN`, records both references, and requires re-observation or an authoritative resolution.

A verdict MUST be invalidated for reuse when its terminal environment or build scope changes, when its evidence is superseded, or when the relevant inventory/compatibility snapshot is no longer applicable.

## 8. Consumer rules and fail-closed boundary

- Unsupported/unverified disposition consumes this verdict and maps every value other than `AVAILABLE` to a prohibited disposition.
- Suitability and minimum-sufficient selection MUST consume the disposition result, not infer availability from catalog membership or metadata.
- Indicator attachment MUST re-check that the availability result is valid for the same environment/build and is still fresh at the point the attachment workflow authorizes the operation.
- No consumer may upgrade `UNKNOWN` or `UNAVAILABLE` to `AVAILABLE`.
- A consumer that cannot validate the verdict's identity, scope, version, or evidence references MUST treat it as `UNKNOWN`.

## 9. Ownership and dependency direction

07-terminal owns terminal/environment/build facts. 06-observation and evidence owners own captured evidence and provenance. 12-analysis-tools owns the evaluation semantics and verdict. The catalog owns native indicator membership. Lifecycle owns attached instance state.

Permitted flow:

`catalog/source identity + terminal/build facts + inventory + evidence → compatibility/availability → disposition → suitability → minimum-sufficient selection → lifecycle authorization`

Availability MUST NOT depend on suitability, selection, or lifecycle state. Those are downstream consumers. This rule prevents a dependency cycle.

## 10. Verification and acceptance criteria

Required tests include:
- positive evidence for exact build/environment produces AVAILABLE;
- catalog-only membership never produces AVAILABLE;
- evidence from a different build/environment never produces AVAILABLE;
- incomplete inventory produces UNKNOWN;
- missing build identity produces UNKNOWN;
- stale or conflicting evidence produces UNKNOWN;
- authoritative incompatibility produces UNAVAILABLE;
- absence from incomplete inventory produces UNKNOWN, not UNAVAILABLE;
- evaluator exception never produces AVAILABLE;
- downstream consumer rejects UNKNOWN and invalid/stale verdict;
- verdict cannot be reused after environment/build scope changes;
- native/custom source ambiguity produces UNKNOWN.

The contract is not implementation-ready until the 07-terminal, inventory, evidence-reference, and shared error-envelope contracts expose testable typed fields.
