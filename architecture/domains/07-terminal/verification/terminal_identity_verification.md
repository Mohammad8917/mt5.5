<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0158
FILE_NAME: terminal_identity_verification.md
FILE_PATH: architecture/domains/07-terminal/verification/terminal_identity_verification.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 07-terminal
SUBDOMAIN: verification
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DRAFTED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: NORMATIVE_SPECIFICATION_DRAFTED_PENDING_CROSS_DOMAIN_REVIEW
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the verification procedure and verdict for determining whether observed terminal attributes match the expected stable terminal identity.
SCOPE: Evidence source selection, expected-versus-observed comparison, match/mismatch/indeterminate verdicts, conflict handling, and verification provenance.
OUT_OF_SCOPE: Canonical identity schema, candidate discovery/ranking, target binding lifecycle, and platform process/window adapter implementation.
OWNER: 07-terminal
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Stable terminal identity, broker/server/build metadata, process/window identity observations, terminal snapshot, and 06-observation evidence references only.
FORBIDDEN_DEPENDENCIES: Silently accepting ambiguous identity, modifying identity facts to force a match, direct OS APIs, market-analysis, and trading operations.
DEPENDENCY_DIRECTION: Verification evaluates evidence against the expected identity and emits a verdict; target binding consumes only a verified verdict and remains a separate lifecycle step.
UPSTREAM_DEPENDENCIES: Stable terminal/broker/server identity; process/window identity; terminal build metadata; terminal snapshot; evidence provenance.
DOWNSTREAM_CONSUMERS: Terminal target binding, terminal readiness, application bootstrap, and validation.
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
DATA_OWNERSHIP: 07-terminal owns identity verification criteria and verdicts. 04-platform/06-observation own raw evidence; canonical identity models own expected identity semantics.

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

# Terminal Identity Verification Contract


## 1. Responsibility

This contract evaluates whether observed terminal attributes and evidence match one expected stable terminal identity. It owns verification predicates and verdicts, not canonical identity construction or target binding.

## 2. Verdicts

Return exactly one:
- `MATCH`: authoritative, current evidence matches the expected terminal identity without unresolved conflict.
- `MISMATCH`: authoritative evidence positively establishes that the observed terminal is a different identity.
- `INDETERMINATE`: evidence is missing, stale, conflicting, ambiguous, or cannot establish a match/mismatch.

Only MATCH may be used as a precondition for target binding.

## 3. Required inputs

Expected terminal identity, observed installation/process attributes, current generation reference where applicable, source evidence/provenance, and verification-policy version.

Broker/server and build metadata may support consistency checks but cannot replace terminal installation identity.

## 4. Verification rules

- Compare observed attributes against the exact expected identity and declared uniqueness scope.
- Require evidence from approved 04-platform/06-observation sources.
- Preserve conflicting evidence and return INDETERMINATE until resolved.
- Do not modify the expected identity to force a match.
- A title/name match alone is insufficient.
- A terminal process from an earlier generation cannot satisfy current-generation verification.

## 5. Output and failure behavior

Output an immutable verification record with expected/observed identity references, generation, checked predicates, evidence references, verdict, policy version, and timestamp.

Missing/untrusted evidence produces INDETERMINATE. Positive contradictory evidence produces MISMATCH. Verification exceptions produce explicit failure and never MATCH.

## 6. Dependency direction

`expected terminal identity + observed identity/process evidence → identity verification → target binding / readiness consumers`

Target binding consumes MATCH but does not feed back into identity verification.

## 7. Required verification

Test exact match, positive mismatch, missing evidence, stale generation, ambiguous candidates, conflicting source attributes, and no title-only match.
