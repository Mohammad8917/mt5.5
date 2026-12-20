<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0154
FILE_NAME: terminal_build_metadata.md
FILE_PATH: architecture/domains/07-terminal/metadata/terminal_build_metadata.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 07-terminal
SUBDOMAIN: metadata
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the normalized metadata record describing the version/build of a specific MT5 terminal installation or running instance.
SCOPE: Product version, build number/channel where observed, source attribute, observation timestamp, normalization, and unresolved-field state.
OUT_OF_SCOPE: Version-string parsing policy, target-build tool inventory, update installation, and stable terminal identity.
OWNER: 07-terminal
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Terminal identity/snapshot, 04-platform executable metadata observation, and terminal version normalization contract only.
FORBIDDEN_DEPENDENCIES: External build registries as proof of local state, installing updates, market-analysis, and tool capability disposition.
DEPENDENCY_DIRECTION: Stores normalized terminal build facts; 12-analysis-tools evaluates tool compatibility using these facts but does not own them.
UPSTREAM_DEPENDENCIES: Terminal identity and snapshot; 04-platform executable/file metadata observations; terminal version/locale resolution.
DOWNSTREAM_CONSUMERS: 12-analysis-tools target-build inventory and compatibility, terminal verification, application diagnostics, and validation.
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
DATA_OWNERSHIP: 07-terminal owns normalized terminal build metadata. 04-platform owns raw executable/file observations; 12-analysis-tools owns tool-to-build compatibility.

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

# Terminal Build Metadata Contract

## 1. Responsibility

This contract defines the normalized facts describing the product version/build of one specific MT5 terminal installation or running instance. It owns terminal build metadata and uncertainty semantics.

It does not own terminal identity, executable discovery, version-string parsing implementation, tool compatibility, tool inventory, or update installation.

## 2. Identity binding

Every build metadata record MUST bind to exactly one terminal identity/generation reference and identify whether the facts describe an installed executable or a running process. Installed-file facts and running-instance facts MUST NOT be conflated.

## 3. Required metadata

The record MUST include:
- terminal identity/generation reference;
- source kind (`INSTALLED_EXECUTABLE` or `RUNNING_INSTANCE`);
- product name/vendor where observed;
- normalized product version where established;
- build number/channel where observed;
- source observation reference and timestamp;
- raw source-attribute reference/value as permitted by 04-platform;
- normalization-policy version;
- per-field resolution state (`RESOLVED`, `MISSING`, `AMBIGUOUS`, or `UNTRUSTED`);
- metadata schema version.

Raw executable/file metadata remains owned by 04-platform. This record stores normalized facts and source references.

## 4. Normalization and authority

- Build facts MUST originate from the exact terminal installation/process being described.
- External build registries or product marketing pages MUST NOT be used as proof of the local build.
- A normalized value must retain its source reference and normalization policy version.
- Raw version text and normalized version are distinct; normalization must be reproducible.
- Unknown fields remain explicitly unknown; no guessed build number or release channel is allowed.
- A running process may not be assumed to match an installed executable if the terminal generation/process binding is unresolved.

## 5. Inputs and outputs

Inputs are terminal identity/generation, platform-observed executable/process attributes, source timestamps, and version-normalization policy.

Output is an immutable terminal-build metadata record and deterministic lookup by terminal generation/source kind.

## 6. Failure behavior

Missing terminal identity, ambiguous process-to-installation binding, untrusted source attributes, or failed normalization produces an explicit unresolved field or invalid record. Consumers requiring an exact build MUST fail closed if the build number/version cannot be resolved.

## 7. Dependency direction

`terminal identity + 04-platform executable/process observations + normalization policy → terminal build metadata → 12-analysis-tools compatibility/inventory consumers`

12-analysis-tools consumes this record but does not mutate or redefine terminal build facts.

## 8. Required verification

Tests must prove installed-versus-running distinction, terminal-generation binding, raw/normalized source traceability, unknown field preservation, normalization reproducibility, rejection of external registry proof, and no inferred build number.

## 9. Readiness limitation

The terminal identity/generation, platform metadata observation, and version-normalization contracts must be typed and cross-tested before this metadata is implementation-ready.
