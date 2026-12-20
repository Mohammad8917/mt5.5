<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0078
FILE_NAME: windows_version_support_policy.md
FILE_PATH: architecture/domains/04-platform/compatibility/windows_version_support_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 04-platform
SUBDOMAIN: compatibility
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the Windows operating-system release support boundary and required OS capabilities for the current desktop platform.
SCOPE: Supported Windows release families, minimum API capabilities, unsupported session/environment states, and compatibility evidence requirements.
OUT_OF_SCOPE: Windows installer behavior, per-adapter API implementation, and application deployment orchestration.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Foundation platform support policy, official Windows capability documentation, and approved platform adapter contracts only.
FORBIDDEN_DEPENDENCIES: Assuming unsupported OS behavior, embedding Windows API calls in domain code, and treating future Android support as part of this policy.
DEPENDENCY_DIRECTION: This policy defines the supported OS baseline; individual adapters implement and validate their own required capabilities against it.
UPSTREAM_DEPENDENCIES: Foundation platform strategy; official Windows support/capability evidence; platform-neutral adapter contracts.
DOWNSTREAM_CONSUMERS: All Windows adapters, installer/package requirements, CI compatibility matrix, and validation.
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
DATA_OWNERSHIP: 04-platform owns supported Windows OS baseline and capability requirements. Individual adapter files own adapter-specific behavior.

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

# Windows Operating-System Support Policy

## 1. Responsibility and boundary

This policy owns the explicit Windows OS support baseline and the capability evidence required for supported environments. It does not implement individual adapters, define installer actions, or imply support for an unlisted Windows release.

## 2. Authoritative support matrix

The project MUST maintain a versioned support matrix identifying each supported Windows release/edition, architecture, servicing/support status, and required platform capabilities.

A Windows release may be marked SUPPORTED only when:
- it remains within the project's approved support lifecycle;
- required APIs and security features are available;
- the desktop/session model required by the product is supported;
- all mandatory platform adapter and packaging checks have current evidence;
- no unresolved critical compatibility or security blocker applies.

This policy does not invent a minimum Windows build or declare a release supported without an approved matrix entry and evidence. An absent, expired, or ambiguous entry is UNVERIFIED/UNSUPPORTED, not implicitly supported.

## 3. Capability-based compatibility

Each adapter declares the Windows capabilities it requires and the minimum documented behavior it relies upon. The support matrix maps those requirements to verified OS releases.

Optional capabilities MUST be reported explicitly as AVAILABLE, UNAVAILABLE, or UNKNOWN. A required capability that is unavailable or unknown blocks the dependent operation; no silent downgrade may weaken security, atomicity, identity, focus, or evidence guarantees.

## 4. Lifecycle and support changes

Upstream Windows servicing, end-of-support, security advisories, or API deprecations trigger a compatibility review. Adding or removing a supported release requires impact assessment, approved decision evidence, updated adapter/installer/CI matrices, and migration/support communication where applicable.

A release that reaches the project's defined end-of-support boundary transitions to DEPRECATION_PLANNED and then UNSUPPORTED according to an approved schedule. No runtime support claim may outlive its evidence.

## 5. Environment restrictions

OS version support does not imply every session is suitable for UI interaction. Locked, disconnected, non-interactive, secure-desktop, or otherwise unverifiable sessions are governed separately by the desktop-session contract and may block capture/input even on a supported OS.

## 6. Dependency direction

Foundation platform strategy + official Windows lifecycle/capability evidence → Windows support baseline → adapter, installer, CI, and validation conformance.

Individual adapters consume this policy and do not redefine the supported OS range.

## 7. Required verification

Verify matrix completeness, lifecycle freshness, capability mapping, unsupported/unknown OS rejection, adapter conformance, and that no support claim is made without current evidence.
