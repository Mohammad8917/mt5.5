<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0407
FILE_NAME: presentation_view_models.md
FILE_PATH: architecture/domains/17-presentation/models/presentation_view_models.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 17-presentation
SUBDOMAIN: models
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines presentation-specific view-model shapes that expose approved application read data to user-interface components.
SCOPE: Display-oriented field projection, presentation state labels, formatted display values, loading/error/empty states, and separation of view data from domain entities.
OUT_OF_SCOPE: Authoritative domain schemas, application workflow state ownership, business calculations, persistence models, and UI widget/layout implementation.
OWNER: 17-presentation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03-contracts canonical result/reference contracts, 11-intelligence analysis read contracts, 12-analysis-tools capability metadata, 13-drawing display references, 15-persistence UTC timestamp references, and 16-application public read models only.
FORBIDDEN_DEPENDENCIES: Mutating domain entities, duplicating business rules, persisting view models as authoritative records, and exposing secrets or unredacted diagnostic payloads.
DEPENDENCY_DIRECTION: View models are derived at the presentation boundary from application-facing read contracts; domain/application models must not depend on presentation view models.
UPSTREAM_DEPENDENCIES: 03 canonical result/reference contracts; 11 analysis read contracts; 12 capability metadata; 13 drawing display references; 15 UTC timestamp policy; 16 application public read models.
DOWNSTREAM_CONSUMERS: Dashboard/panel views, application shell, and presentation controls.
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
DATA_OWNERSHIP: 17-presentation owns view-model shapes and display-only projections. Application/domain owners retain authoritative state and semantic records.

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

# Presentation View-Model Contract

## 1. Responsibility

This contract defines immutable display-oriented projections consumed by presentation components. It does not own authoritative business records, application workflow state, or domain calculations.

## 2. View-model rules

A view model:
- contains only fields required by a specific view/panel;
- references source record IDs and source version/freshness;
- distinguishes loading, ready, empty, stale, error, blocked, and unknown states;
- carries explicit display-ready labels/formatting metadata without changing canonical values;
- omits secrets and fields not approved for display;
- is immutable for the lifetime of one projection version.

A view model MUST NOT become a persistence schema or a source of truth.

## 3. Domain separation

Analysis summaries are projections of 11-intelligence results. Capability status is a projection of 12-analysis-tools metadata. Drawing/timeframe legend information references 13-drawing logical style/group identities; it MUST NOT calculate market structures, change chart objects, or reassign palette tokens.

Timestamps retain their UTC/source references from 15-persistence and are formatted by the accessibility/localization boundary.

## 4. Versioning

Every view-model schema has an explicit version. Additive fields may be compatible when optional and safely defaulted for display; semantic changes require a version change and compatibility review. Unknown source fields are not silently reinterpreted.

## 5. Failure behavior

Missing source reference, stale/unknown source state, or incompatible schema remains visible as STALE/UNKNOWN/ERROR. The view model MUST NOT fabricate a READY result or hide source uncertainty.

## 6. Dependency direction

03/11/12/13/15 canonical read references + 16 application read models → immutable view models → state projection and views

Source domains and application services do not depend on presentation view models.

## 7. Required verification

Test immutability, source-version binding, stale/unknown propagation, privacy minimization, schema compatibility, and no business logic in projections.

