<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0408
FILE_NAME: application_shell.md
FILE_PATH: architecture/domains/17-presentation/shell/application_shell.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 17-presentation
SUBDOMAIN: shell
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the top-level user-interface shell that hosts presentation views and coordinates navigation between them.
SCOPE: Shell composition, navigation regions, route/view selection, shared layout regions, global presentation lifecycle, and routing of presentation-level navigation events.
OUT_OF_SCOPE: Application dependency composition root, domain workflow orchestration, view-specific business logic, input authorization, and operating-system window management.
OWNER: 17-presentation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 16-application entrypoint/public presentation interface, 17-presentation view/navigation contracts, and 04-platform window-host abstraction only.
FORBIDDEN_DEPENDENCIES: Direct domain service access, business workflow execution, terminal control, domain state ownership, and platform-specific window API calls outside approved host abstractions.
DEPENDENCY_DIRECTION: The shell hosts and navigates presentation components while consuming application-facing interfaces; application services never depend on shell internals.
UPSTREAM_DEPENDENCIES: 16-application entrypoint/public presentation interface; 17-presentation view/navigation contracts; 04-platform window-host abstraction.
DOWNSTREAM_CONSUMERS: Dashboard/panel views, presentation state projection, and input translation components.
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
DATA_OWNERSHIP: 17-presentation owns top-level UI shell composition and presentation navigation. Application owns use-case orchestration; platform owns native window hosting.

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

# Application Presentation Shell Contract

## 1. Responsibility

The shell hosts presentation views and coordinates presentation-level navigation. It does not compose domain dependencies, execute business workflows, own application state, or call native window APIs directly.

## 2. Composition

The shell provides stable regions for navigation, active view, global status, and non-domain-specific notifications. It loads views through declared presentation interfaces and consumes the 16-application public entrypoint/presentation interface.

## 3. Navigation

Navigation changes the active presentation view only. It MUST NOT be interpreted as authorization, human confirmation, or a state-changing application command. Requests that affect application state are translated by the separate user-input translation contract and submitted through 16-application.

## 4. Platform boundary

Native window creation, focus, display, and desktop-session behavior are owned by 04-platform. The shell consumes only the approved host abstraction and does not import platform-specific APIs.

## 5. Lifecycle and failure behavior

The shell must handle startup, view-load failure, navigation failure, shutdown, and unavailable application services without fabricating READY state. A failed view remains isolated; other safe shell regions may remain available.

## 6. Dependency direction

04 window host + 16 application entrypoint + 17 view/navigation contracts → application shell → presentation views

Application/domain services do not depend on shell internals.

## 7. Required verification

Test startup/shutdown, navigation, unavailable application service, view-load failure, focus/window abstraction boundary, and no business/authorization logic in the shell.

