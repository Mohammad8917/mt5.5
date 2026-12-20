<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0307
FILE_NAME: drawing_revision_lineage.md
FILE_PATH: architecture/domains/13-drawing/history/drawing_revision_lineage.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: history
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the lineage model linking successive revisions of a managed drawing across updates and replacements.
SCOPE: Revision identity, predecessor/successor graph, revision ordering, replacement linkage, and historical traceability.
OUT_OF_SCOPE: Individual audit event schema, persistence storage implementation, and drawing validity policy.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03-contracts stable identifier/provenance contracts and 13-drawing managed drawing identity only.
FORBIDDEN_DEPENDENCIES: Market-structure detection, order execution, platform input injection internals, and persistence backend implementation.
DEPENDENCY_DIRECTION: Defines immutable lineage between managed drawing identities/revisions; proposals and lifecycle policies consume this history.
UPSTREAM_DEPENDENCIES: 03-contracts stable identifier/provenance; 13-drawing managed drawing identity.
DOWNSTREAM_CONSUMERS: 13-drawing update/replacement/removal/reconciliation/validity policies; 15-persistence; 18-validation.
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
DATA_OWNERSHIP: 13-drawing owns only the immutable revision-lineage graph, predecessor/successor relationships, revision ordering constraints, and replacement-link semantics. Managed drawing identity generation is owned by managed_drawing_identifier.md; audit-event records by drawing_change_audit_record.md; chart geometry and market/source facts remain owned by their source domains; record storage is owned by 15-persistence.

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

# Drawing Revision Lineage Contract

## 1. Responsibility

This contract defines immutable history and parent/successor relationships for managed drawing revisions. It does not decide whether a change is an update or replacement and does not store records.

## 2. Revision model

Each accepted drawing state has:
- stable managed drawing ID;
- unique immutable revision ID;
- exactly one predecessor revision for an in-place update, except the initial revision;
- change kind: CREATE, UPDATE, REPLACE_SUCCESSOR, INVALIDATE, REVALIDATE, or SUPERSEDE;
- source proposal ID and verified postcondition/reconciliation evidence;
- chart identity/generation and creation/update provenance.

Accepted revisions for one managed drawing ID form one linear parent chain. Competing proposals may be prepared from the same expected revision, but only one may commit; the other becomes STALE/CONFLICTED after compare-and-swap failure.

## 3. Replacement lineage

A replacement that creates a distinct logical/native drawing receives a new managed drawing ID and references the predecessor drawing ID through an explicit replaces/supersedes relation. The old identity and history are never reused or overwritten.

## 4. Invariants

- Revision IDs are immutable and never recycled.
- No cycles are allowed in predecessor/successor or replacement links.
- A revision cannot become current without verified postcondition evidence.
- A failed or UNKNOWN operation does not create an accepted revision.
- Historical revisions remain queryable after removal/supersession.

## 5. Inputs and outputs

Inputs are a managed drawing ID, expected current revision, accepted proposal, and verified postcondition/reconciliation evidence.

Output is an immutable lineage record and the new revision reference.

## 6. Failure behavior

Missing predecessor, duplicate revision, stale expected revision, lineage cycle, or missing verification evidence rejects the transition. No last-write-wins behavior is permitted.

## 7. Dependency direction

managed identity + accepted proposal + verified postcondition → revision lineage → update/replacement/reconciliation/history consumers

## 8. Required verification

Test linear updates, concurrent proposal conflict, replacement successor, invalidation/revalidation lineage, cycle rejection, and no revision commit from unknown postcondition.

