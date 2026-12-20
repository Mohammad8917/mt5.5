<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0148
FILE_NAME: terminal_identity.md
FILE_PATH: architecture/domains/07-terminal/identity/terminal_identity.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 07-terminal
SUBDOMAIN: identity
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the stable logical identity of an MT5 terminal installation/instance independent of its current process generation.
SCOPE: Canonical terminal identity attributes, uniqueness scope, normalization, and stable identity comparison.
OUT_OF_SCOPE: Broker/server identity, process/window incarnation, discovery ranking, and identity verification procedure.
OWNER: 07-terminal
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Approved installation identity observations, executable/path identity contracts from 04-platform, and terminal snapshot references only.
FORBIDDEN_DEPENDENCIES: Market-analysis, chart/drawing, order execution, direct OS process/window APIs, and broker identity normalization.
DEPENDENCY_DIRECTION: Stable terminal identity remains constant across process generations; process/window and generation records associate transient runtime incarnations to it.
UPSTREAM_DEPENDENCIES: 04-platform approved installation/executable identity observations; terminal discovery candidate contract.
DOWNSTREAM_CONSUMERS: Process/generation/window associations, terminal discovery resolution, identity verification, terminal snapshots, and application targeting.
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
DATA_OWNERSHIP: 07-terminal owns stable logical terminal identity semantics. 04-platform owns raw filesystem/process/window identity primitives; broker/server identities are separate.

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

# Stable Terminal Identity Contract


## 1. Responsibility

This contract defines the stable logical identity of one MT5 terminal installation/instance across process restarts. It owns terminal identity meaning and uniqueness, not broker identity, process incarnation, window identity, or build version.

## 2. Canonical identity

A terminal identity MUST contain:
- stable terminal identity reference;
- installation-scope reference;
- approved executable/installation identity evidence references;
- product-family classification where established;
- identity schema version.

The identifier is opaque and follows 03-contracts stable identifier semantics. The exact executable path or window title MUST NOT be the sole durable identity.

## 3. Separation of identities

- Terminal identity identifies the logical installation/terminal instance.
- Terminal generation identifies one runtime incarnation.
- Process identity identifies an OS process incarnation.
- Window identity identifies a UI window.
- Broker/server identity identifies the connected trading service/account context.
- Build metadata identifies product version/build facts.

These identities MUST NOT be substituted for one another. A broker/server change does not by itself create a new terminal installation identity. A process restart does not by itself create a new terminal identity.

## 4. Uniqueness and stability

A terminal identity is unique within the approved installation identity scope and remains stable across process restarts. If installation location or executable identity changes, continuity must be established through authoritative evidence; otherwise a new identity or UNKNOWN resolution is required.

The identity must not contain credentials, account numbers, passwords, or other secrets.

## 5. Inputs and outputs

Inputs are approved installation/executable identity observations from 04-platform and terminal discovery candidate references.

Output is a stable terminal identity reference and explicit resolution outcome: RESOLVED, NOT_FOUND, AMBIGUOUS, or UNKNOWN.

## 6. Failure behavior

Missing or conflicting installation evidence, path-only identity, ambiguous candidates, or untrusted executable identity prevents RESOLVED. Consumers must not use a window title, broker name, or account label as a substitute.

## 7. Dependency direction

`04-platform installation/executable identity evidence + terminal discovery → stable terminal identity → generation / build / target-binding consumers`

Terminal identity does not depend on process generation, broker identity, chart state, or application workflows.

## 8. Required verification

Test stability across process restarts, distinction from broker/server/process/window/build identity, ambiguous installation candidates, installation relocation, and rejection of secret-bearing identifiers.
