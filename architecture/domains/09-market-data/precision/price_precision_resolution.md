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
PUBLIC_INTERFACES: PricePrecisionResolver.resolve(raw_axis_observations, chart_scale_ref, provenance_refs, policy_version) → PricePrecisionVerdict.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Immutable raw visible price-axis labels; 08 chart scale/axis metadata; frame/region/provenance references; optional independently visible symbol precision evidence; policy version.
OUTPUTS: Immutable RESOLVED, CONFLICT, or UNKNOWN precision verdict with canonical decimal scale, evidence basis, and source references when resolved.
PRECONDITIONS: Axis labels and scale metadata belong to the same chart snapshot/viewport; source labels are admissible and unmodified.
POSTCONDITIONS: Raw text remains unchanged; precision verdict is bound to exact chart/viewport generation; no precision is inferred from symbol name alone.
ERROR_CONTRACT: AXIS_EVIDENCE_MISSING; SCALE_CONTEXT_MISMATCH; LABEL_CONFLICT; PRECISION_UNSUPPORTED; SOURCE_PROVENANCE_INVALID.
FAILURE_BEHAVIOR: Return CONFLICT/UNKNOWN with evidence; do not guess, round, or query broker/external APIs.
VALIDATION_RULES: Validate raw label syntax, axis identity, scale mode, viewport generation, source provenance, and consistency of decimal scale.
DATA_OWNERSHIP: 09-market-data owns price precision resolution rules and verdicts. 08-chart owns axis/scale state; 06-observation owns raw visual evidence; source observations remain immutable.

INVARIANTS: Precision resolution is independent from normalized candle values; only visible, source-linked evidence may establish precision.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Resolution is deterministic from immutable raw labels and chart context.
THREAD_SAFETY: Read-only resolver is safe for concurrent use.
RESOURCE_MANAGEMENT: Retains references only; raw frames remain owned by 06-observation.
SECURITY_REQUIREMENTS: No broker API or external market-data source may supply precision facts.
PRIVACY_REQUIREMENTS: No unrelated desktop or account data is retained.
LOGGING_POLICY: Log verdict, chart reference, and reason code; preserve raw labels in evidence store, not routine logs.
OBSERVABILITY: Expose resolved/conflict/unknown counts and reason categories.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Property/contract tests for visible-label parsing and scale-context consistency.
UNIT_TESTS: Decimal scale parsing, trailing-zero ambiguity, conflict detection.
INTEGRATION_TESTS: 08 chart scale and visible axis extraction integration.
CONTRACT_TESTS: Observed candle/price models consume only resolved precision references.
REGRESSION_TESTS: No symbol-name guess; no broker/external API; no raw text mutation.
NEGATIVE_TESTS: Missing labels, conflicting scale, stale viewport, invalid raw text.
EDGE_CASE_TESTS: Trailing zeros, fractional tick labels, nonstandard scale, mixed axis labels.
ACCEPTANCE_CRITERIA: RESOLVED requires sufficient visible evidence for exactly one decimal representation; otherwise CONFLICT/UNKNOWN.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Precision verdict and decimal-scale semantics are versioned.
BACKWARD_COMPATIBILITY: Changes to decimal representation require schema-version review.
BREAKING_CHANGE_POLICY: Breaking precision semantics require ADR and consumer migration.
DEPRECATION_POLICY: Deprecated scale fields require replacement mapping.
MIGRATION_REQUIREMENTS: Historical raw labels remain immutable; new resolution creates a new verdict.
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

