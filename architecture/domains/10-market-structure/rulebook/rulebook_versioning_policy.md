<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0228
FILE_NAME: rulebook_versioning_policy.md
FILE_PATH: architecture/domains/10-market-structure/rulebook/rulebook_versioning_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 10-market-structure
SUBDOMAIN: rulebook
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines version identity, compatibility, approval, and migration rules for the market-structure rulebook.
SCOPE: Rulebook version identifiers, change classification, compatibility, approval requirements, supersession, and reproducibility of historical classifications.
OUT_OF_SCOPE: Individual market-structure rules, application software release versioning, and intelligence analysis/report versioning.
OWNER: 10-market-structure
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 01-foundation ADR/change-control policy, canonical rulebook identity/version contracts, and validation evidence contracts only.
FORBIDDEN_DEPENDENCIES: Changing rule definitions without version increment/approval, rewriting historical classification provenance, and controlling unrelated application/package versions.
DEPENDENCY_DIRECTION: All market-structure rules declare and emit the applicable rulebook version; this policy governs their shared version identity without owning rule content.
UPSTREAM_DEPENDENCIES: 01-foundation architecture/change governance; 03-contracts version identity/compatibility and generic validation-evidence reference contracts.
DOWNSTREAM_CONSUMERS: All 10-market-structure rule files, 11-intelligence analysis-cycle reproducibility, persistence, and validation.
PUBLIC_INTERFACES: MarketStructureRulebookRegistry.resolve(rulebook_id, version, content_revision) → RulebookResolutionResult; validate_release(candidate_ref) → RulebookValidationResult; activate_release(approved_release_ref) → RulebookActivationResult.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Immutable rulebook identity/version/content revision; complete rule and parameter manifest; compatibility declarations; validation evidence; independent approval; activation/effective-use request.
OUTPUTS: Immutable rulebook release reference with semantic version, content digest/reference, approval state, compatibility set, effective-use state, and validation evidence references.
PRECONDITIONS: All rules/parameters are versioned and complete; release content is immutable; schema/dependency/reproducibility checks and independent approval are present before activation.
POSTCONDITIONS: Every classifier can resolve one exact active release; historical outputs retain the exact content revision; new release never rewrites prior classifications.
ERROR_CONTRACT: RULEBOOK_NOT_FOUND; VERSION_UNKNOWN; CONTENT_REVISION_MISMATCH; RELEASE_INCOMPLETE; COMPATIBILITY_REJECTED; APPROVAL_MISSING; ACTIVATION_CONFLICT.
FAILURE_BEHAVIOR: Unknown, missing, unapproved, or incompatible rulebook makes dependent classification unavailable/UNKNOWN; no unversioned fallback.
VALIDATION_RULES: Validate semantic version, immutable content identity, full rule/parameter manifest, compatibility, approval evidence, effective-use state, and historical reference integrity.
DATA_OWNERSHIP: 10-market-structure owns market-structure rulebook versioning and compatibility policy. Individual rule files own their criteria; foundation owns general ADR governance.

INVARIANTS: Approved content is immutable; semantic changes require MAJOR version; uncertain impact is MAJOR; historical reproducibility is mandatory.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Activation is serialized per rulebook identity; resolution reads immutable release metadata.
THREAD_SAFETY: Registry reads are safe concurrently; activation uses atomic versioned state transition.
RESOURCE_MANAGEMENT: Registry owns version metadata/references only; evidence storage remains owned by 15-persistence.
SECURITY_REQUIREMENTS: Only approved and independently validated releases may become active; unauthorized changes to rule parameters are rejected.
PRIVACY_REQUIREMENTS: Rulebook metadata must not contain credentials or personal account data.
LOGGING_POLICY: Record release identity, version, content revision, approval, activation and failure reason; no unreviewed content dumps.
OBSERVABILITY: Expose active release identity, validation state, compatibility failures, and superseded releases.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Immutable-release, semantic-version, compatibility, approval, and historical reproducibility contract tests.
UNIT_TESTS: Version classification, content identity validation, release state transitions.
INTEGRATION_TESTS: 03 version identity, 01 ADR governance, 15 evidence references.
CONTRACT_TESTS: All structure rules require exact active rulebook reference and reject unknown versions.
REGRESSION_TESTS: No mutable approved release; no silent fallback; no historical output rewrite.
NEGATIVE_TESTS: Missing approval, changed content under same revision, incompatible consumer, unknown version.
EDGE_CASE_TESTS: Concurrent activation, superseded release, patch correction with semantic impact, missing validation evidence.
ACCEPTANCE_CRITERIA: No rulebook is usable without complete immutable content, validation, independent approval, and explicit activation.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Release identity/version and resolution outcomes are versioned contracts.
BACKWARD_COMPATIBILITY: Consumers declare accepted versions; incompatible changes require explicit migration.
BREAKING_CHANGE_POLICY: Semantic rule changes require MAJOR version, ADR/change approval, evidence comparison, and independent review.
DEPRECATION_POLICY: Superseded versions remain readable for historical reproducibility and have explicit no-new-use status.
MIGRATION_REQUIREMENTS: Re-evaluation under a new release creates a new classification linked to the prior result; historical outputs remain immutable.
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

# Market-Structure Rulebook Versioning Contract

## 1. Responsibility

This policy owns the identity, immutability, compatibility, approval, and supersession rules for the shared market-structure rulebook. Individual rule files own their predicates and parameters; this policy does not define market behavior.

## 2. Version identity

Every rulebook release MUST have:
- an immutable registered rulebook identity;
- a semantic version in MAJOR.MINOR.PATCH form;
- an immutable content revision/reference;
- an approval state and effective-use status;
- the complete set of rule and parameter definitions included in that release;
- compatibility metadata and validation evidence references.

A semantic version alone is not sufficient if the referenced content can be changed in place. Once approved, the exact rulebook content is immutable.

## 3. Change classification

- MAJOR: a change may alter the meaning, eligibility, thresholds, ordering, or verdict of an existing rule for the same source observations.
- MINOR: a backward-compatible addition of a new optional rule, output dimension, or parameter that does not reinterpret existing classifications under the prior rule set.
- PATCH: a non-semantic correction that does not change any rule predicate, parameter, default, output meaning, or historical classification result.

If impact is uncertain, classify the change as MAJOR until independently demonstrated otherwise. A parameter change that can alter a classification is semantic.

## 4. Approval and activation

A rulebook release is not usable merely because it exists. It must pass:
- completeness and schema validation;
- dependency and parameter validation;
- reproducibility checks against labeled/approved evidence;
- independent review and approval;
- explicit activation/effective-use registration.

No rule may silently fall back to an unversioned default. Missing, unknown, or incompatible rulebook versions make the dependent classification unavailable/UNKNOWN.

## 5. Historical reproducibility

Every classification MUST retain the exact rulebook identity, semantic version, content revision, rule ID/version, parameter set, source observation IDs, and evidence provenance used. A newer release MUST NOT rewrite historical outputs. Re-evaluation creates a new classification linked to the prior result as superseding or comparative evidence.

## 6. Compatibility and migration

Consumers declare the rulebook versions they accept. Incompatible consumers MUST reject the result or report an explicit unsupported-version outcome. Migration requires a new approved release and a documented comparison of affected rules and expected output differences. Silent migration is forbidden.

## 7. Dependency direction

01-foundation change governance + 03-contracts version/identifier contracts → 10-market-structure rulebook identity/policy → individual structure rules → 11-intelligence reproducibility / 18-validation

This policy does not depend on individual rule outputs, preventing a cycle.

## 8. Required verification

Test immutable approved content, semantic version classification, missing/unknown version rejection, historical reproducibility, compatibility rejection, and no silent parameter defaults.

