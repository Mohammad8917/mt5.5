<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0104
FILE_NAME: screen_capture_adapter.md
FILE_PATH: architecture/domains/04-platform/windows/screen_capture_adapter.md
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
PRIMARY_RESPONSIBILITY: Defines the Windows adapter contract for acquiring raw pixel frames from an explicitly identified desktop/window/region target.
SCOPE: Capture source and target binding, pixel payload/format/dimensions, capture timestamp, resource ownership, and native capture failure outcomes.
OUT_OF_SCOPE: OCR, image quality/market interpretation, observation region semantics, evidence provenance policy, and screenshot persistence.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 06-observation capture request/target contracts, 07-terminal verified window binding, Windows display/window adapters, and platform resource lifecycle only.
FORBIDDEN_DEPENDENCIES: Capturing an unverified target, external market-data acquisition, OCR/analysis, direct evidence retention, and terminal input dispatch.
DEPENDENCY_DIRECTION: Adapter returns raw frame bytes and capture metadata; 06-observation validates, interprets, and records provenance through separate contracts.
UPSTREAM_DEPENDENCIES: 06-observation capture request and target validation; 07-terminal verified window binding; Windows display/window metadata; platform resource lifecycle.
DOWNSTREAM_CONSUMERS: 06-observation frame integrity/freshness/quality/OCR pipeline and authorized evidence persistence.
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
DATA_OWNERSHIP: 04-platform owns Windows screen-capture implementation and raw frame acquisition contract. 06-observation owns evidence interpretation/provenance; 15-persistence owns durable storage.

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

# Windows Screen-Capture Adapter Contract

## 1. Responsibility and boundary

This adapter acquires raw pixel frames from an explicitly identified, verified Windows desktop/window/region target. It does not perform OCR, image-quality assessment, market interpretation, provenance decisions, or durable evidence storage.

## 2. Target binding and preconditions

A capture request MUST bind the exact target process/window/session generation and requested region/coordinate space. Target identity must be verified by 07-terminal/approved window contracts and session suitability by the desktop-session contract.

Capture is blocked when the session is locked/disconnected/non-interactive/UNKNOWN, target identity is stale or ambiguous, the region escapes the approved target, or the display topology generation changed without revalidation.

The adapter MUST NOT capture an arbitrary foreground window merely because it is visible.

## 3. Frame result

A successful frame result includes:
- target and session identity/generation references;
- display/topology generation and requested/actual region;
- pixel width/height, pixel format, channel order, stride, and byte length;
- capture observation timestamp and monotonic capture duration;
- capture method/capability identity and result status.

Raw pixel bytes are immutable after publication. The adapter MUST NOT crop, resize, OCR, annotate, compress lossily, or alter pixel values unless the request explicitly names an approved capture transformation contract.

## 4. Resource ownership

Native capture handles, buffers, and session resources are owned and released under the platform resource lifecycle. Buffer lifetime and ownership transfer are explicit; consumers MUST NOT retain a borrowed buffer beyond its declared validity.

## 5. Privacy and scope

Capture is limited to the exact authorized target/region. The adapter MUST NOT widen the region to include unrelated windows or desktop content to recover from a failed target capture. Sensitive content minimization is governed by 14-safety and observation policies.

## 6. Failure behavior

Return explicit outcomes for target unavailable, session blocked, permission denied, unsupported capture mode, stale topology, invalid region, resource exhaustion, partial frame, and UNKNOWN capture result.

Partial/invalid frames are not successful observations. The adapter MUST NOT return stale pixels as a fresh frame or claim capture success after a timeout with unknown completion.

## 7. Dependency direction

06-observation capture request/target contracts + 07-terminal verified window binding + Windows display/window/session adapters + platform resource lifecycle → raw frame acquisition → 06-observation validation/provenance pipeline.

The adapter does not depend on OCR, analysis, evidence retention, or market-data interpretation.

## 8. Required verification

Test exact target binding, session lock/disconnect, stale window generation, mixed-DPI coordinate space, invalid/out-of-target region, unsupported capture mode, partial frame, stale pixel rejection, resource cleanup, and no arbitrary desktop capture.
