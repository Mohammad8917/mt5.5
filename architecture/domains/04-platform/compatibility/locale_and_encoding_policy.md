<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0076
FILE_NAME: locale_and_encoding_policy.md
FILE_PATH: architecture/domains/04-platform/compatibility/locale_and_encoding_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 04-platform
SUBDOMAIN: compatibility
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines platform-wide locale, character encoding, normalization, and decoding behavior for text crossing operating-system boundaries.
SCOPE: Internal encoding baseline, explicit decoding, invalid-byte handling, Unicode normalization, locale detection exposure, and deterministic text conversion.
OUT_OF_SCOPE: OCR language selection, translated UI content, market-specific number/date interpretation, and presentation formatting.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Python runtime compatibility, operating-system locale/encoding APIs, and platform-neutral text contracts only.
FORBIDDEN_DEPENDENCIES: Domain-specific parsing rules, changing machine locale, implicit locale-dependent serialization, and presentation translation resources.
DEPENDENCY_DIRECTION: Platform exposes normalized locale/encoding facts and deterministic text primitives; consumers apply domain-specific parsing or display rules at their own boundaries.
UPSTREAM_DEPENDENCIES: Python runtime compatibility; Windows locale/encoding capability; platform-neutral text contracts.
DOWNSTREAM_CONSUMERS: 06-observation OCR language policy, 07-terminal version normalization, 09-market-data numeric/time parsing, and 17-presentation localization.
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
DATA_OWNERSHIP: 04-platform owns OS locale/encoding detection and platform text conversion guarantees. 06-observation owns OCR language selection; 09-market-data owns market numeric/time interpretation.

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

# Platform Locale and Text Encoding Policy

## 1. Responsibility and boundary

This policy defines deterministic text encoding/decoding and exposure of operating-system locale facts at platform boundaries. It does not own OCR language choice, market-number interpretation, translated UI resources, or presentation formatting.

## 2. Canonical encoding

UTF-8 is the canonical encoding for project-authored text files, interchange payloads, logs, manifests, and serialized text unless an external format explicitly specifies another encoding.

Every external byte-to-text boundary MUST declare or reliably identify its encoding. The platform MUST NOT infer an encoding from the current user locale when the source format defines one.

Windows filesystem paths and native text APIs MUST use Unicode-capable interfaces. Narrow/ANSI code-page conversion is prohibited for canonical paths, identifiers, configuration, and evidence metadata.

## 3. Decoding and invalid data

Decoding MUST be explicit and deterministic. Invalid byte sequences return a typed decoding failure with source identity and byte-position context where safe.

Replacement-character decoding MAY be used only for non-authoritative diagnostic display when the original bytes are preserved and the result is clearly marked lossy. It MUST NOT be used for identifiers, paths, configuration keys, evidence metadata, contract fields, or data that will be re-serialized as authoritative content.

No malformed input may be silently dropped, normalized into a different identifier, or accepted as a valid path.

## 4. Unicode normalization and identity

The platform preserves original text unless a consuming contract explicitly requires a normalization form. Any normalization is performed at that declared boundary, with the normalization form and version known to the consumer.

Normalization MUST NOT collapse distinct stable identifiers, alter evidence bytes, or change broker/terminal/source values. Case folding and filesystem path comparison follow the semantics of the target filesystem/API and MUST NOT be generalized to domain identifiers.

## 5. Locale exposure and separation

The platform may expose detected system/user locale as an immutable fact with source and detection status. It MUST NOT change the operating-system locale or use locale as an implicit serialization setting.

Domain parsing remains domain-owned: 09-market-data defines market numeric/time interpretation; 06-observation defines OCR language selection; 07-terminal defines terminal text normalization. 17-presentation owns translated strings and localized display formatting.

Canonical numeric values, timestamps, prices, identifiers, and persisted records remain locale-independent.

## 6. Failure behavior

Unknown encoding, conflicting format declarations, invalid byte sequences in authoritative data, or unavailable locale facts remain explicit UNKNOWN/ERROR states. The platform MUST NOT silently guess a code page or substitute a different locale.

## 7. Dependency direction

Python runtime + OS locale/Unicode capabilities + platform-neutral text contracts → deterministic platform text boundary → domain parsers and presentation localization.

Consumers do not change the machine locale or make platform text behavior depend on domain interpretation.

## 8. Required verification

Test UTF-8 round trips, explicit legacy-format decoding, malformed byte rejection, lossy display isolation, Unicode normalization boundaries, non-ASCII Windows paths, locale changes, and locale-independent serialization.
