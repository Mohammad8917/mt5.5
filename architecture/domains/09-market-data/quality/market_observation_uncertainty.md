<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0204
FILE_NAME: market_observation_uncertainty.md
FILE_PATH: architecture/domains/09-market-data/quality/market_observation_uncertainty.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 09-market-data
SUBDOMAIN: quality
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines uncertainty representation and propagation for extracted visible market observations.
SCOPE: Uncertainty sources from OCR ambiguity, pixel/axis mapping, partial visibility, precision conflicts, and timestamp ambiguity; uncertainty labels and propagation rules.
OUT_OF_SCOPE: OCR engine confidence internals, completeness measurement, freshness classification, and intelligence-level analytical confidence.
OWNER: 09-market-data
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Raw candle/axis extraction candidates, OCR/visual evidence, image-quality verdicts, coordinate mapping results, and price/time resolution verdicts only.
FORBIDDEN_DEPENDENCIES: Converting OCR confidence directly into market-analysis confidence, suppressing ambiguity, fabricating exact values from uncertain pixels, and external market data substitution.
DEPENDENCY_DIRECTION: Evaluates raw extraction and resolution evidence to produce field-level uncertainty records; normalized observation models reference these records without feeding them back.
UPSTREAM_DEPENDENCIES: 06-observation OCR/visual evidence and image quality; raw visible candle/axis extraction; price/time resolution; capture provenance.
DOWNSTREAM_CONSUMERS: Observation batch, market-data consumers, 10-market-structure evidence acceptance, and 11-intelligence confidence/abstention.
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
DATA_OWNERSHIP: 09-market-data owns source-level uncertainty semantics and verdicts. 06-observation owns raw OCR/capture evidence; 11-intelligence owns confidence in interpretations, not extraction certainty.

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

# Market Observation Uncertainty Contract

## 1. Responsibility

This contract represents uncertainty introduced while extracting and resolving visible market observations. It owns source-level uncertainty, not analytical confidence in a market interpretation.

## 2. Required inputs

Inputs are raw candle/axis extraction candidates, source OCR/visual evidence, image-quality verdicts, coordinate mapping results, price/time resolution outcomes, and provenance references.

The evaluator MUST NOT use an already-normalized observation model as its authoritative input when that model itself references the uncertainty verdict. This keeps dependency direction one-way.

## 3. Uncertainty dimensions

Uncertainty is recorded per field and source, not collapsed into one unsupported global confidence score. Relevant dimensions include:
- recognition ambiguity (OCR/token ambiguity or unreadable glyph);
- visual ambiguity (occlusion, cursor/overlay interference, low image quality);
- coordinate mapping uncertainty (stale geometry, unknown scale, imprecise pixel mapping);
- price precision uncertainty (conflict or unresolved precision);
- time interpretation uncertainty (timezone, locale, DST, or chronology ambiguity);
- viewport completeness (clipped/partial source region).

Each dimension has an explicit status and reason. A numeric score may be introduced only by a separately approved calibration contract backed by labeled evidence; this contract does not invent score thresholds.

## 4. Outcomes and propagation

A field uncertainty record MUST distinguish:
- RESOLVED: required source evidence is unambiguous under the applicable resolution contract.
- ELEVATED: value is readable but has a documented limitation that downstream policy may accept or reject.
- UNKNOWN: uncertainty cannot be characterized reliably.
- INVALID: source evidence is corrupted or contradictory.

Uncertainty propagates with its source field. A downstream consumer MUST NOT convert UNKNOWN/INVALID into RESOLVED without new evidence and a new provenance record.

## 5. Inputs and outputs

Input is raw extraction/resolution evidence and its provenance.

Output is an immutable field-level uncertainty record with dimension statuses, source references, policy version, and reason codes.

## 6. Failure behavior

Missing evidence, inconsistent resolution results, or evaluator failure produces UNKNOWN. OCR engine confidence alone MUST NOT be interpreted as probability that a market value is correct.

## 7. Dependency direction

raw extraction + OCR/image evidence + coordinate/price/time resolution → uncertainty record → observed candle/price models → 10-market-structure / 11-intelligence

11-intelligence owns analytical confidence; this contract supplies only uncertainty about source observation.

## 8. Required verification

Test OCR ambiguity, occlusion, coordinate uncertainty, precision conflict, timezone ambiguity, corrupted source, field-level propagation, and prohibition on uncalibrated numeric confidence.

