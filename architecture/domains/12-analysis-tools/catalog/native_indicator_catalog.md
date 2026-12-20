<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0280
FILE_NAME: native_indicator_catalog.md
FILE_PATH: architecture/domains/12-analysis-tools/catalog/native_indicator_catalog.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 12-analysis-tools
SUBDOMAIN: catalog
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the authoritative inventory schema and membership index for native MT5 indicators.
SCOPE: Canonical indicator identifiers, family membership references, catalog inclusion/exclusion, stable identity, and inventory completeness semantics.
OUT_OF_SCOPE: Per-family indicator semantics, target-build evidence collection, runtime availability, indicator calculation, and attachment lifecycle.
OWNER: 12-analysis-tools
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Catalog version compatibility, indicator family metadata, generic stable-identifier representation, and approved authoritative source/provenance references only.
FORBIDDEN_DEPENDENCIES: Assuming local availability from catalog membership, external indicator registries as proof of local support, market interpretation, and indicator runtime mutation.
DEPENDENCY_DIRECTION: Canonical catalog lists indicator identities and family references; build inventory/availability evaluate what is actually supported in the target environment.
UPSTREAM_DEPENDENCIES: Catalog version compatibility; indicator family metadata; generic stable-identifier representation; approved authoritative source/provenance references.
DOWNSTREAM_CONSUMERS: Indicator availability/compatibility, suitability/selection, lifecycle management, and validation.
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
DATA_OWNERSHIP: 12-analysis-tools owns the canonical native indicator inventory schema and membership index. Family files own detailed indicator metadata; terminal/evidence domains own build facts/proof.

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

# Native Indicator Catalog Specification

## 1. Purpose and authority

This document defines the canonical, versioned membership catalogue for native MetaTrader 5 indicators. It is the authoritative source for whether an indicator identity is part of the project's supported native-indicator vocabulary. It is **not** evidence that the indicator is installed, loadable, compatible with a particular terminal build, currently attached, or calculating successfully.

The catalog owns membership and canonical catalog identity only. It does not own terminal facts, evidence artifacts, compatibility verdicts, runtime instances, parameter values, or market interpretation.

## 2. Terms and distinct identities

- **Catalog entry**: a versioned record describing one native indicator known to this catalogue.
- **Indicator identity**: the stable, domain-defined identity of the indicator concept. Its representation must conform to the generic stable-identifier contract; this catalogue owns its meaning and uniqueness scope.
- **Family reference**: a reference to the single authoritative family definition that supplies family-specific semantics. Family membership must not duplicate the family definition.
- **Terminal build identity**: an opaque reference owned by 07-terminal. This catalogue must not parse or redefine it.
- **Build inventory observation**: evidence-backed observation of a capability in a particular terminal build. It is not catalog membership.

A catalog identity MUST NOT be reused as an identifier for an installed file, loaded indicator, chart attachment, or runtime instance. Those are different entities and require their own owner-defined identities.

## 3. Catalog entry requirements

Each published entry MUST contain, at minimum:

| Field | Meaning | Authority |
|---|---|---|
| indicator_id | Stable identity of the indicator concept | 12-analysis-tools |
| canonical_name | Canonical human-readable MT5 indicator name | 12-analysis-tools, sourced from approved evidence |
| family_ref | Reference to one authoritative indicator family | Family catalog |
| source_kind | Native platform indicator classification | 12-analysis-tools |
| catalog_version | Version of the catalog schema/content snapshot | Catalog version policy |
| lifecycle_status | Whether the entry is active, deprecated, or withdrawn from new use | Catalog governance |
| provenance_refs | References to the evidence supporting the entry | Evidence owner retains evidence |

Optional descriptive fields MAY be added only when their semantics and owner are defined. Build-specific presence, loadability, supported parameters, runtime state, and suitability MUST NOT be stored as authoritative catalog facts.

An entry with missing required identity, family reference, or provenance is invalid and MUST NOT be treated as a verified catalog entry.

## 4. Membership and completeness rules

1. Catalog membership means only that the indicator is represented in the approved catalog snapshot.
2. Absence from the catalog means the identity is not recognized by that snapshot; it does not prove that the terminal cannot provide it.
3. Presence in the catalog MUST NOT be used as proof of local installation, build compatibility, availability, or runtime success.
4. The catalog snapshot MUST identify its schema/content version and be reproducibly addressable.
5. Every entry MUST resolve to exactly one authoritative family reference. Duplicate entries for the same indicator identity are prohibited.
6. Renaming a display label MUST NOT silently change the stable indicator identity.
7. Removal or deprecation MUST preserve historical references needed to interpret previously recorded analysis/evidence; the detailed migration/deprecation mechanics belong to the catalog version compatibility policy.

## 5. Inputs and outputs

**Inputs**
- Approved indicator identity and family metadata.
- Approved catalog change proposal and provenance references.
- Current catalog version and compatibility policy.

**Outputs**
- An immutable catalog snapshot identified by catalog version.
- Catalog-entry lookup by stable indicator identity.
- Explicit lookup outcomes: `FOUND`, `NOT_FOUND`, `AMBIGUOUS`, or `INVALID_CATALOG`.

The catalog MUST NOT return an availability or suitability verdict.

## 6. Failure behavior

- Missing or malformed catalog version: return `INVALID_CATALOG`; no fallback to an unversioned catalog.
- Duplicate stable identity: reject the snapshot as invalid.
- Missing family reference or provenance: reject the affected entry; if catalog completeness cannot be established, reject the snapshot for authoritative use.
- Unknown identity: return `NOT_FOUND`; do not infer support from a display-name similarity.
- Multiple matches: return `AMBIGUOUS`; do not choose one heuristically.
- Unavailable catalog source: propagate an explicit catalog-unavailable failure; consumers MUST NOT substitute a stale snapshot unless its version and freshness are explicitly accepted by the consuming contract.

## 7. Dependency and ownership boundaries

The catalog may consume the generic stable-identifier representation contract but must not depend on a domain-specific runtime instance or availability implementation. The catalog is upstream of availability and suitability. Availability MUST evaluate the catalog identity against build and environment evidence; it MUST NOT write back a local availability result into catalog membership.

The catalog MUST NOT depend on selection, suitability, indicator lifecycle, chart mutation, market-structure interpretation, or application orchestration. This preserves an acyclic direction:

`catalog identity → build inventory / compatibility → availability → suitability → set selection → lifecycle request`

The lifecycle state machine may retain the catalog identity as a reference, but it does not own or modify the catalog entry.

## 8. Validation and acceptance

A catalog snapshot is valid only when:
- its schema/content version is explicit and supported;
- every entry has a unique stable identity;
- every family reference resolves exactly once;
- required provenance references are present;
- no runtime/build/availability facts are represented as catalog membership;
- deprecated/withdrawn entries remain historically interpretable;
- no entry uses a runtime-instance identifier as its catalog identity.

Required tests: duplicate identity rejection; unresolved family rejection; missing provenance rejection; unknown lookup; ambiguous lookup; stable identity across display-name changes; catalog membership not implying availability; and historical lookup across supported catalog versions.

## 9. Explicit non-goals

This specification does not define the complete list of native indicators, claim that every terminal build exposes every listed indicator, define calculation algorithms, or authorize attachment. Those claims require separately owned evidence and contracts.

## 10. Open cross-domain dependencies

The exact typed shape of evidence references and the terminal-build identity is delegated to their authoritative contracts. Until those contracts are fully specified, this document treats them as opaque references and does not invent their internal fields. The catalog may not be marked implementation-ready until those references are contract-testable.
