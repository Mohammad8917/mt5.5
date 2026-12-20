<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0405
FILE_NAME: accessibility_and_localization.md
FILE_PATH: architecture/domains/17-presentation/accessibility/accessibility_and_localization.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 17-presentation
SUBDOMAIN: accessibility
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines presentation-layer accessibility and localization requirements for all user-visible MT5.5 content and interactions.
SCOPE: Accessible names and focus semantics, keyboard navigation expectations, contrast/readability constraints, locale-aware formatting at presentation boundaries, translated user-facing strings, and right-to-left layout behavior where supported.
OUT_OF_SCOPE: System locale detection, canonical language/encoding policy, domain data localization, business timezone semantics, and translation vendor/tooling implementation.
OWNER: 17-presentation
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 04-platform locale/accessibility capabilities, 17-presentation view-model contracts, 13-drawing theme-adapted style references where displayed, and approved user-facing content contracts only.
FORBIDDEN_DEPENDENCIES: Changing domain values during formatting, embedding locale detection into domain services, bypassing accessibility requirements, and storing translated text as authoritative business data.
DEPENDENCY_DIRECTION: Presentation consumes locale/accessibility context from platform and renders domain/application values without changing their meaning or persistence representation.
UPSTREAM_DEPENDENCIES: 04-platform locale/accessibility capabilities; 17-presentation view-model contracts; 13-drawing theme-adapted style references where displayed; approved content contracts.
DOWNSTREAM_CONSUMERS: Application shell, input controls, dashboard/panel views, and all user-visible presentation components.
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
DATA_OWNERSHIP: 17-presentation owns user-facing accessibility semantics, localization rendering rules, and translated presentation resources. 04-platform owns environment locale/accessibility detection; domain values remain source-domain owned.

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

# Presentation Accessibility and Localization Policy

## 1. Responsibility

This policy defines accessibility and localization behavior at the user-visible presentation boundary. It does not detect the operating-system locale, change domain values, or own canonical time/storage semantics.

## 2. Accessibility requirements

Every interactive control must expose an accessible name, role, state, and focus behavior. Keyboard navigation must have a predictable order, visible focus, and no keyboard trap. Status must not be conveyed by color alone; labels/icons/text or other non-color cues are required.

Contrast and readable style are resolved through approved presentation/theme tokens and, for chart-drawing references, the 13-drawing theme-adapted style contract. This layer MUST NOT remap timeframe colors or semantic drawing tokens.

## 3. Localization boundary

Locale is a presentation preference. Number, decimal/group separators, date, time, calendar labels, and translated strings are formatted at the presentation boundary. Canonical domain values, prices, timestamps, identifiers, and persisted records remain unchanged.

Right-to-left layout is applied when the selected locale requires it. Text direction, numeric formatting, and chart time-axis direction are separate concerns; RTL layout MUST NOT reverse chronological or numeric meaning.

## 4. Timezone display

Persisted instants remain UTC under 15-persistence. Presentation converts them using an explicit user display-timezone preference. If no preference is configured, the project default display timezone is Asia/Tehran; the user may override it. The selected timezone and locale are presentation settings and MUST NOT alter stored timestamps or market-session semantics.

## 5. Unknown and fallback behavior

Unknown locale/timezone or unavailable translation uses an explicit safe fallback and records the fallback state. It MUST NOT silently change canonical values or imply a different event time. Missing accessible labels or focus semantics blocks acceptance of the affected control.

## 6. Privacy

Do not expose credentials, account identifiers, or unredacted diagnostic/evidence metadata in accessible labels, tooltips, or translated strings. Display only fields approved by the source view-model contract.

## 7. Dependency direction

04 locale/accessibility context + immutable application view values + 13 style references → localized/accessibility presentation → shell/views

This policy does not depend on application/domain implementation.

## 8. Required verification

Test RTL/LTR, locale-specific numeric/date formatting, Asia/Tehran default and user override, UTC source preservation, keyboard-only navigation, screen-reader labels, contrast/non-color cues, and privacy redaction.

