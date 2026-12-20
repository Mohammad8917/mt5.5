<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0410
FILE_NAME: dashboard_and_panels.md
FILE_PATH: architecture/domains/17-presentation/views/dashboard_and_panels.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 17-presentation
SUBDOMAIN: views
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the composition and display responsibilities of the main dashboard and its independently bounded information panels.
SCOPE: Panel inventory, layout/composition, presentation of chart-analysis summaries, terminal/application status, capability availability, and bounded operational indicators through view models.
OUT_OF_SCOPE: Dashboard shell/navigation ownership, view-model schema, status aggregation, analysis computation, terminal observation, and business/action authorization.
OWNER: 17-presentation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 17-presentation view models/state projections/accessibility policy, 16-application operational read models, 11-intelligence analysis summaries, 12-analysis-tools capability status, 08-chart chart snapshot references, and 13-drawing timeframe/style display references only.
FORBIDDEN_DEPENDENCIES: Direct domain queries, direct terminal access, implementing market-analysis algorithms, computing authoritative health states, and executing protected actions from display components.
DEPENDENCY_DIRECTION: Dashboard views consume presentation-owned projections and view models; all user intent is routed through input translation and application use cases.
UPSTREAM_DEPENDENCIES: 17 view models/state projection/accessibility; 16 application operational read models; 11 analysis summaries; 12 capability status; 08 chart snapshot references; 13 drawing timeframe/style display references.
DOWNSTREAM_CONSUMERS: Application shell and user-facing dashboard host.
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
DATA_OWNERSHIP: 17-presentation owns dashboard/panel composition and display behavior only. Application/domain owners retain status, analysis, and capability facts; shell owns navigation.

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

# Dashboard and Panel Presentation Contract

## 1. Responsibility

This contract defines the composition and display behavior of the main dashboard and its bounded information panels. It does not compute analysis, inspect MT5 directly, aggregate authoritative health, or execute protected actions.

## 2. Panel responsibilities

The dashboard may present:
- application/terminal readiness and connection status from 16 application read models;
- analysis summaries and source/freshness references from 11-intelligence;
- native tool/indicator availability from 12-analysis-tools;
- chart snapshot/timeframe context from 08-chart;
- drawing/timeframe legend and style references from 13-drawing;
- persistence/evidence health only through approved application read models.

Each panel consumes a dedicated view model and preserves its source status/version. Panels MUST NOT query domain-private services.

## 3. Chart and drawing display boundary

A chart preview or timeframe legend is display-only. The dashboard may display the logical source timeframe and approved style/color reference, but it MUST NOT create, update, hide, or remove MT5 chart objects. Native drawing lifecycle remains owned by 13-drawing and execution by 05-interaction.

Timeframe colors are not semantic analysis colors. The dashboard MUST preserve the 13-drawing mapping and use text/shape labels so meaning is not conveyed by color alone.

## 4. Interaction boundary

Panel controls emit typed presentation events. 17 input translation converts them to 03 command/query envelopes and submits them to 16 application. A display click is not authorization or human confirmation for a protected action.

## 5. Failure and uncertainty

Missing/stale/unknown source data is shown as such. A panel must not display a prior result as current without its freshness state. One panel failure must not corrupt unrelated panels or the shell.

## 6. Dependency direction

16/11/12/08/13 read references → 17 view models/state projection → dashboard/panels

Dashboard views do not depend on domain implementations.

## 7. Required verification

Test source status propagation, stale chart snapshot, timeframe legend stability, color-independent labels, no native chart mutation, panel isolation, and protected-action input separation.

