<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0167
FILE_NAME: chart_geometry_contract.md
FILE_PATH: architecture/domains/08-chart/contracts/chart_geometry_contract.md
FILE_VERSION: 0.3.2
FILE_TYPE: Markdown
DOMAIN: 08-chart
SUBDOMAIN: contracts
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: CONTENT_DRAFT_PENDING_INDEPENDENT_REVIEW
PYTHON_COMPATIBILITY: Python 3.12 through the latest stable Python release; verify each supported release.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the public contract and guarantees for chart geometry data exchanged with other domains.
SCOPE: Public semantic contract for chart plot geometry, axis regions, coordinate reference, geometry-generation reference, and geometry validity/uncertainty fields.
OUT_OF_SCOPE: Geometry detection/acquisition algorithm; physical terminal-window metrics; coordinate-transform formulas/calibration; drawing anchor semantics; market interpretation; post-action verdict semantics.
OWNER: 08-chart
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Canonical chart geometry model, chart identity/viewport references, coordinate generation contracts, and evidence provenance only.
FORBIDDEN_DEPENDENCIES: Market interpretation, drawing-object ownership, platform window internals, and chart input workflows.
DEPENDENCY_DIRECTION: 08-chart publishes geometry through this contract; consumers may depend on the contract but not on internal detection or storage models.
UPSTREAM_DEPENDENCIES: Internal chart geometry model and plot-area detection; chart identity/viewport and evidence contracts.
DOWNSTREAM_CONSUMERS: 03-contracts chart snapshot composition, 06-observation/09-market-data extraction, 13-drawing anchors, and chart consumers.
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
DATA_OWNERSHIP: 08-chart chart-geometry contract owns public geometry fields and coordinate semantics only. chart_geometry model owns normalized internal geometry; geometry-generation policy owns generation lifecycle; coordinate domains own transforms.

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

## Normative chart-geometry contract rules

1. This document exclusively owns the public meaning, required fields, units, coordinate reference, generation references, and validity/uncertainty semantics of chart geometry exchanged across domains.
2. Geometry MUST distinguish plot area from surrounding chart regions and identify coordinate origin, axis direction, units, and inclusive/exclusive boundary convention.
3. Geometry MUST reference exact chart identity, viewport identity, and geometry-generation token. Token creation, advancement, and invalidation belong to geometry_generation_invalidation.md; viewport generation belongs to viewport_generation.md.
4. Plot bounds and axis-region boundaries MUST NOT silently mix screen, client-window, plot-local, bar-index, time, or price coordinate spaces.
5. The contract MUST represent unavailable, clipped, occluded, degenerate, stale, or uncertain geometry explicitly; consumers MUST NOT substitute guessed dimensions.
6. Normalized internal geometry representation belongs to chart_geometry.md; plot-area detection belongs to chart_plot_area_detection.md. This contract exposes their approved output and does not repeat either algorithm.
7. Generic coordinate-space transformations belong to coordinate_transform.md; time/price-to-pixel calibration and mapping belong to time_price_coordinate_mapping.md. This contract defines coordinate metadata, not transformation implementation.
8. Drawing anchor count/order/value semantics belong to the drawing anchor contract. This contract supplies chart geometry and coordinate-generation references only.
9. Physical window placement and operating-system display metrics belong to platform/window; 04-platform owns raw frame acquisition primitives; 06-observation owns capture request, provenance, freshness, and pre-processing integrity admission.
10. Changes to units, coordinate origin, boundary rules, or generation-reference semantics MUST be treated as breaking contract changes.

## Acceptance criteria

- Contract tests reject mixed coordinate spaces, missing units/origin, invalid bounds, and generation mismatch.
- Consumers distinguish plot area from axis and non-plot regions.
- Stale, clipped, occluded, and unavailable geometry cannot be represented as valid certainty.
- Detection, internal model, generation lifecycle, and transform algorithms remain separately owned.
- No contract operation performs capture, transformation calibration, or chart mutation.
