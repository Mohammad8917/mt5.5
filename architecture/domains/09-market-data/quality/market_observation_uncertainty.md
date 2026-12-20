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
PUBLIC_INTERFACES: MarketObservationUncertainty.evaluate(raw_candidate_ref, visual_evidence_ref, image_quality_ref, coordinate_result_ref, precision_result_ref, time_result_ref, provenance_ref, policy_version) → FieldUncertaintyResultSet.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: Raw extraction candidates; 06 OCR/visual evidence and image-quality verdicts; coordinate mapping results; price/time resolution results; exact source provenance; uncertainty policy version.
OUTPUTS: Immutable per-field uncertainty records with dimension statuses, reason codes, evidence references, and policy version; no uncalibrated aggregate score.
PRECONDITIONS: All evidence references are valid and refer to the same source frame/viewport context; evaluator consumes raw candidates, not normalized records that already reference its output.
POSTCONDITIONS: Each field retains explicit RESOLVED/UNCERTAIN/UNKNOWN/INVALID state; uncertainty is not converted into analytical confidence; output has no dependency back into evaluator inputs.
ERROR_CONTRACT: EVIDENCE_MISSING; SOURCE_CONTEXT_MISMATCH; QUALITY_VERDICT_UNKNOWN; COORDINATE_MAPPING_UNKNOWN; PRECISION_CONFLICT; TIME_AMBIGUOUS; POLICY_UNSUPPORTED.
FAILURE_BEHAVIOR: Return explicit UNKNOWN/INVALID uncertainty records with reasons; never suppress ambiguity or invent a numeric confidence score.
VALIDATION_RULES: Validate per-field lineage, source context, dimension applicability, evidence identity, and policy version; numeric scores require a separately approved calibration contract.
DATA_OWNERSHIP: 09-market-data owns source-level uncertainty semantics and verdicts. 06-observation owns raw OCR/capture evidence; 11-intelligence owns confidence in interpretations, not extraction certainty.

INVARIANTS: Uncertainty evaluation is one-way from raw evidence to uncertainty records; OCR confidence is not market-analysis confidence.
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Evaluation is deterministic from immutable evidence and policy inputs.
THREAD_SAFETY: Read-only evaluator is safe for concurrent use.
RESOURCE_MANAGEMENT: Uses evidence references; source image buffers remain owned by 06-observation.
SECURITY_REQUIREMENTS: Do not accept external feed values as uncertainty evidence or let downstream consumers override UNKNOWN.
PRIVACY_REQUIREMENTS: Do not duplicate unrelated desktop pixels or personal data into uncertainty records.
LOGGING_POLICY: Log dimension/reason codes and opaque evidence references; omit raw OCR/image payloads.
OBSERVABILITY: Expose counts by uncertainty dimension and status without aggregating into unsupported confidence.
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: Contract tests for uncertainty dimensions, one-way dependency, and preservation of ambiguous values.
UNIT_TESTS: Dimension classification, per-field propagation, unknown and invalid states.
INTEGRATION_TESTS: 06 evidence/quality and precision/time resolver integration.
CONTRACT_TESTS: Observation models reference uncertainty records without feeding them back into evaluation.
REGRESSION_TESTS: No global score without calibration; no OCR-confidence-to-analysis-confidence conversion.
NEGATIVE_TESTS: Missing evidence, context mismatch, ambiguous label forced to resolved, external value substitution.
EDGE_CASE_TESTS: Mixed uncertainty dimensions, partially occluded glyphs, precision conflict, DST ambiguity.
ACCEPTANCE_CRITERIA: Every unresolved field preserves explicit uncertainty and provenance; no fabricated certainty or unapproved numeric score.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: Dimension/status vocabulary is versioned.
BACKWARD_COMPATIBILITY: New uncertainty dimensions are additive only under explicit schema compatibility rules.
BREAKING_CHANGE_POLICY: Status meaning changes require ADR and consumer migration.
DEPRECATION_POLICY: Deprecated dimensions require replacement mapping and review.
MIGRATION_REQUIREMENTS: Historical uncertainty records remain immutable; reevaluation creates a new version.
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

