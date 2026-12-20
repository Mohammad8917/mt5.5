<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0200
FILE_NAME: price_precision_resolution.md
FILE_PATH: architecture/domains/09-market-data/precision/price_precision_resolution.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 09-market-data
SUBDOMAIN: precision
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines how the decimal precision and normalized numeric representation of observed prices are resolved from approved visible evidence and symbol context.
SCOPE: Precision source precedence, visible axis-label consistency, symbol precision context, decimal normalization, conflicting evidence, and unresolved precision outcomes.
OUT_OF_SCOPE: Price-axis OCR extraction, broker contract specification retrieval, price-level inference, and market analysis.
OWNER: 09-market-data
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Raw visible price-axis observations, visible chart axis/scale metadata, and source evidence/provenance only.
FORBIDDEN_DEPENDENCIES: External market data feeds, undocumented broker APIs, guessing precision from symbol name alone, changing raw observations, and trading APIs.
DEPENDENCY_DIRECTION: Consumes raw visible axis labels and scale metadata to produce a precision verdict; normalized candle/price models consume this verdict and do not feed it back.
UPSTREAM_DEPENDENCIES: Visible price-axis observation; 08-chart price-axis/scale metadata; 06-observation evidence and provenance.
DOWNSTREAM_CONSUMERS: Observed candle/price-level normalization, support/resistance and other market-structure rules, and validation.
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
DATA_OWNERSHIP: 09-market-data owns price precision resolution rules and verdicts. 08-chart owns axis/scale state; 06-observation owns raw visual evidence; source observations remain immutable.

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

# Price Precision Resolution Contract

## 1. Responsibility

This contract resolves the decimal precision needed to interpret visible chart price observations. It owns precision verdicts, not raw labels, symbol identity, or normalized candle values.

## 2. Required inputs

Inputs are:
- raw visible price-axis label observations from this domain's extraction contract;
- chart price-axis/scale mode and geometry references from 08-chart;
- source frame/region/provenance references;
- an optional symbol precision fact only when that fact is itself visibly observed and independently source-linked.

The symbol name alone MUST NOT be used to guess decimal precision. External broker/specification APIs and market feeds are prohibited inputs.

## 3. Resolution rules

A precision verdict MUST state the evidence basis and one outcome:
- RESOLVED: sufficient visible evidence establishes one unambiguous decimal representation.
- CONFLICT: visible labels or approved visible metadata disagree.
- UNKNOWN: evidence is insufficient, ambiguous, stale, or unavailable.

A RESOLVED result includes the canonical decimal scale/precision and references to every source label/scale fact used. The resolver MUST NOT round or rewrite the raw source text. If labels are rendered with differing trailing-zero conventions, the resolver may establish a common scale only when the visible scale semantics prove that interpretation; otherwise it returns UNKNOWN.

## 4. Inputs and outputs

Input is a coherent set of visible raw price labels, chart scale metadata, and source evidence.

Output is an immutable precision verdict with precision representation, evidence references, method/version, and reason codes.

## 5. Failure behavior

Conflicting labels, ambiguous decimal separators, unreadable labels, mixed axis scales, stale geometry, or missing evidence produces CONFLICT/UNKNOWN. No typical-symbol heuristic may convert UNKNOWN into RESOLVED.

## 6. Dependency direction

raw visible price labels + chart scale evidence → price precision resolution → observed price/candle models

The resolver does not depend on observed candle models, preventing a cycle.

## 7. Required verification

Test consistent labels, conflicting scales, locale separators, trailing zeros, unreadable labels, stale axis generation, and rejection of symbol-name-only precision.

