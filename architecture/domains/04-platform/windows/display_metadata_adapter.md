<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0101
FILE_NAME: display_metadata_adapter.md
FILE_PATH: architecture/domains/04-platform/windows/display_metadata_adapter.md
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
PRIMARY_RESPONSIBILITY: Defines the Windows adapter contract for acquiring monitor/display topology and metadata.
SCOPE: Monitor enumeration, stable display identity, resolution, DPI/scaling, orientation, bounds, and display-change notifications.
OUT_OF_SCOPE: Chart plot-area geometry, chart coordinate mapping, screenshot acquisition, and presentation layout decisions.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Windows OS/display APIs, platform display metadata contract, and platform resource lifecycle only.
FORBIDDEN_DEPENDENCIES: Market-data interpretation, chart state ownership, OCR, input dispatch, and direct presentation toolkit dependencies.
DEPENDENCY_DIRECTION: Adapter exposes raw display facts through a platform-neutral contract; 08-chart and 06-observation consume them without depending on Windows APIs.
UPSTREAM_DEPENDENCIES: Windows OS support policy; platform-neutral display metadata contract; platform resource lifecycle.
DOWNSTREAM_CONSUMERS: 08-chart geometry/coordinate mapping, 06-observation capture validation, 17-presentation display adaptation.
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
DATA_OWNERSHIP: 04-platform owns Windows display metadata acquisition and adapter behavior. 08-chart owns chart geometry; 17-presentation owns layout/rendering.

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

# Windows Display Metadata Adapter Contract

## 1. Responsibility and boundary

This adapter acquires raw Windows monitor/display topology and metadata through approved OS capabilities. It does not interpret chart geometry, capture pixels, dispatch input, or choose presentation layout.

## 2. Display identity and snapshot

Each display snapshot records:
- stable display/device identity where the OS provides one;
- adapter-local generation and observation timestamp;
- physical pixel bounds and desktop-coordinate bounds;
- resolution, orientation, DPI/scaling metadata, and primary-display status;
- connection/availability state and source confidence.

If the OS cannot provide a stable identity, the adapter reports an explicitly scoped ephemeral identity; it MUST NOT fabricate a persistent hardware identity.

## 3. Coordinate and DPI semantics

Physical pixel coordinates and logical/DPI-scaled coordinates are distinct fields. The adapter MUST identify the coordinate space and scaling context for every reported rectangle.

Consumers MUST NOT combine coordinates from different spaces or generations without an explicit transform. The adapter does not transform chart coordinates; 08-chart owns chart geometry and 06-observation owns capture-region semantics.

## 4. Topology changes and freshness

Display attach/detach, resolution/orientation change, scaling change, and primary-display change increment the topology generation and invalidate prior coordinate assumptions.

Snapshots carry monotonic observation age and source timestamp as available. Unknown/stale topology MUST NOT be used for precise input or capture targeting.

## 5. Failure behavior

Permission denial, no active display, API failure, inconsistent geometry, or unavailable DPI metadata produces explicit UNAVAILABLE/UNKNOWN fields and reason codes. The adapter MUST NOT return fabricated zero-sized or guessed geometry as valid.

## 6. Resource and privacy boundary

Native display handles/resources follow platform resource lifecycle and are released deterministically. Diagnostics record device IDs only when necessary and MUST NOT expose unrelated user/display content.

## 7. Dependency direction

Windows display APIs + Windows support policy + platform resource lifecycle → raw display metadata contract → 08-chart, 06-observation, and 17-presentation consumers.

Consumers do not depend on Windows API types.

## 8. Required verification

Test multi-monitor topology, attach/detach, DPI scaling, mixed-DPI displays, orientation change, stale generation, unknown identity, coordinate-space separation, and resource cleanup.
