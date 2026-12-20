<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0100
FILE_NAME: desktop_session_constraints.md
FILE_PATH: architecture/domains/04-platform/windows/desktop_session_constraints.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 04-platform
SUBDOMAIN: windows
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the Windows interactive desktop-session conditions and restrictions under which platform UI automation/capture is permitted.
SCOPE: Session lock/disconnect state, interactive desktop availability, integrity level, user-session association, and safe unavailability outcomes.
OUT_OF_SCOPE: Supported Windows OS versions, window identity schema, input synthesis, and application authorization policy.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Windows OS support policy, Windows process/window adapter contracts, and approved desktop-session APIs only.
FORBIDDEN_DEPENDENCIES: Market interpretation, domain business state, bypassing locked/disconnected session restrictions, and direct application workflow implementation.
DEPENDENCY_DIRECTION: Platform reports desktop-session facts and constraints; terminal/interaction/application consumers must stop or defer when the session is unsuitable.
UPSTREAM_DEPENDENCIES: Windows version support policy; Windows process/window adapter contracts; approved OS desktop-session capabilities.
DOWNSTREAM_CONSUMERS: Window/process/input/screen-capture adapters, 07-terminal readiness, 05-interaction focus policy, and 16-application health.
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
DATA_OWNERSHIP: 04-platform owns desktop-session capability facts and platform restrictions. 07-terminal owns terminal readiness; 05-interaction owns safe interaction response.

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

# Windows Interactive Desktop Session Constraints

## 1. Responsibility and boundary

This contract reports whether the current Windows desktop session is suitable for explicitly authorized visual observation or interaction. It does not authorize an action, identify a trading target, or decide application workflow readiness.

## 2. Required session facts

A session assessment MUST bind:
- operating-system session identity and generation;
- interactive user/session association;
- session connection and lock state;
- active desktop/input desktop availability;
- process integrity/elevation relationship where relevant;
- target process/window session association;
- observation time and evidence freshness.

A session result is valid only for the exact session generation and assessment interval. Logoff, lock/unlock, reconnect, desktop switch, or user/session change invalidates prior suitability evidence.

## 3. Session states

The platform reports one explicit state:
- AVAILABLE: interactive session is connected, unlocked, and the required desktop is accessible;
- LOCKED: session is locked or secure desktop prevents normal interaction;
- DISCONNECTED: interactive session is disconnected or no longer attached;
- NON_INTERACTIVE: service/session context has no permitted interactive desktop;
- UNSUPPORTED: OS/session mode is outside the approved support matrix;
- UNKNOWN: required facts are missing, stale, conflicting, or unverifiable.

Only AVAILABLE may satisfy the platform prerequisite for a visual interaction/capture request. Every other state blocks that request. No attempt may bypass lock screen, secure desktop, session isolation, or operating-system access controls.

## 4. Capture and input separation

A session marked AVAILABLE is only a platform precondition. 05-interaction and 14-safety still independently validate exact target identity, authorization, permitted action, and human confirmation. Session availability MUST NOT be interpreted as consent or authorization.

Capture and input operations must be bound to the same user session and approved desktop context. A mismatch between target process/window session and the assessed session returns BLOCKED/UNKNOWN.

## 5. Reassessment and invalidation

Reassess immediately before a protected interaction or evidence capture when session state may have changed. Invalidate the result after lock, disconnect, reconnect, user switch, desktop switch, or relevant process/window generation change.

The platform MUST NOT reuse an AVAILABLE result beyond its declared freshness boundary or across session generations.

## 6. Failure behavior

Unavailable session APIs, access denied, ambiguous session identity, stale observations, and conflicting session facts produce UNKNOWN or BLOCKED. The operation MUST stop without attempting alternate desktops, privilege escalation, input injection, or policy bypass.

## 7. Dependency direction

Windows OS support + process/window/session capabilities → desktop-session assessment → 05-interaction, 06-observation, 07-terminal, and 16-application consumers.

Consumers cannot depend on UI interaction to establish session suitability.

## 8. Required verification

Test locked/unlocked session, disconnect/reconnect, logoff, user switch, non-interactive service context, secure desktop, target/session mismatch, stale assessment, and proof that AVAILABLE does not grant authorization.
