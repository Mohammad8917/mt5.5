<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0114
FILE_NAME: keyboard_action_allowlist.md
FILE_PATH: architecture/domains/05-interaction/input/keyboard_action_allowlist.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 05-interaction
SUBDOMAIN: input
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the explicit keyboard action vocabulary that interaction workflows are permitted to request.
SCOPE: Approved key/action identifiers, parameter constraints, prohibited key classes/combinations, and controlled allowlist change requirements.
OUT_OF_SCOPE: Mouse action permissions, authorization grant policy, input timing, and keyboard injection implementation.
OWNER: 05-interaction
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 14-safety prohibited-action policy, 03-contracts authorized-action/action identity contracts, and 04-platform Windows input dispatch primitive contract only.
FORBIDDEN_DEPENDENCIES: Unlisted key combinations, order/trade shortcuts, direct injection APIs, and treating allowlist membership as authorization.
DEPENDENCY_DIRECTION: Workflows may request only allowlisted keyboard actions and must still obtain action-specific safety authorization; platform performs the injection.
UPSTREAM_DEPENDENCIES: 14-safety prohibited-action policy; 03-contracts authorized-action/action identity; 04-platform input-device adapter.
DOWNSTREAM_CONSUMERS: Navigation, chart adjustment, terminal interaction workflows, and validation.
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
DATA_OWNERSHIP: 05-interaction owns the keyboard action vocabulary and allowlist. 14-safety owns prohibited-action policy; 04-platform owns keyboard injection.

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

# Keyboard Action Allowlist

## 1. Responsibility

This allowlist defines the semantic keyboard action vocabulary that 05-interaction workflows may request. It does not define authorization grants, human confirmation, or native keyboard injection.

## 2. Permitted action classes

The current product scope permits only explicitly registered, tested mappings for:
- symbol navigation;
- timeframe navigation;
- chart zoom in/out;
- chart scrolling/panning;
- chart-object selection and drawing-tool navigation where the active workflow requires it.

An action class is not executable merely because it appears in this list. Each concrete mapping must be registered against supported MT5 build/locale context, bound to an exact target and payload, and pass 14-safety authorization.

## 3. Prohibited action classes

The following are prohibited and MUST NOT be exposed by this allowlist:
- buy, sell, close position, modify position, cancel/close order, place/modify/delete pending order;
- one-click trading, order submission, trade-panel shortcuts, volume/lot-size entry for order placement;
- account funding/withdrawal/transfer or other account-changing operations;
- any unregistered key, key combination, macro, script, or shortcut whose effect is unknown.

No future action can be added by wildcard or undocumented mapping. Order execution remains prohibited regardless of UI state or authorization grant.

## 4. Mapping requirements

Every active keyboard mapping must declare semantic action ID, exact key sequence, supported terminal build/locale, target context, parameter constraints, cancellation behavior, and verification evidence. If a mapping is unknown, untested, or build-incompatible, it is unavailable.

The allowlist MUST NOT hard-code guessed MT5 shortcuts as universal behavior. Build/locale-specific mapping evidence is required before activation.

## 5. Authorization separation

Allowlist membership is necessary but not sufficient. The workflow must obtain an exact-action authorization and any required human confirmation. The platform adapter receives only the resulting authorized-action exchange.

## 6. Failure behavior

Unknown mapping, prohibited action, unsupported build/locale, missing target, or missing authorization is rejected before dispatch. No fallback key sequence is permitted.

## 7. Dependency direction

14-safety prohibited policy + 03 action identity + 04 low-level input capability → 05 keyboard allowlist → interaction workflow → authorized-action exchange → 04 dispatch

## 8. Required verification

Test every active mapping on supported terminal builds/locales, reject unregistered combinations, verify prohibited order shortcuts remain unavailable, and prove allowlist membership alone cannot dispatch input.

