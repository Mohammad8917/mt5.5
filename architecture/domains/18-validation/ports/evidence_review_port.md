<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
FILE_ID: MT55-MD-F01-1801
FILE_NAME: evidence_review_port.md
FILE_PATH: architecture/domains/18-validation/ports/evidence_review_port.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 18-validation
SUBDOMAIN: ports
SPECIFICATION_VERSION: 1.0.0
STATUS: OWNER_AND_BOUNDARY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: F01_ARCHITECTURE_BOUNDARY_DEFINED_METHOD_CONTRACT_PENDING
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the public evidence retrieval boundary required by the 18-owned independent evidence review use case.
SCOPE: Retrieve committed artifact/metadata, request or consume integrity verification, and bounded evidence query for a declared independent review.
OUT_OF_SCOPE: Evidence submission, artifact capture, source payload semantics, integrity algorithm implementation, quarantine/deletion lifecycle, and storage backend details.
OWNER: 18-validation
ALLOWED_DEPENDENCIES: 03 generic repository-port and evidence/provenance references; source-owned evidence references; 15-produced integrity/storage outcomes only through this public boundary.
FORBIDDEN_DEPENDENCIES: 15-private adapter/storage APIs; producer implementation/schema internals; direct database/session/path/vendor details; and review-result self-certification.
DEPENDENCY_DIRECTION: 18-owned EvidenceReviewPort → 15-persistence adapter → storage/integrity services; evidence producers remain independent and do not depend on 18.
UPSTREAM_DEPENDENCIES: 03 generic contracts; source-owned evidence references; 15 adapter implementation through the declared port.
DOWNSTREAM_CONSUMERS: 18 independent evidence review and its authorized validation workflows.
PUBLIC_INTERFACES: EvidenceReviewPort; committed artifact/metadata retrieval, integrity-result request/consumption, and bounded review query.
INTERNAL_INTERFACES: None; this is the public consumer-owned boundary.
CIRCULAR_DEPENDENCIES: FORBIDDEN
DATA_OWNERSHIP: 18 owns the review-specific read port and review operation semantics; source domains own artifact meaning; 15 owns adapter/storage/integrity mechanics.
TEST_REQUIREMENTS: Verify unique ownership, no adapter leakage, opaque source references, and one-way adapter implementation.
ACCEPTANCE_CRITERIA: Exactly one owner; 15 implements without depending on 18 review implementation; no 18 dependency on 15-private interfaces.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING
ADR_IDS: ADR-001 (PROPOSED; not yet approved)
RELATED_FILES: 03 repository_port_contract.md; 15 evidence_repository_contract.md; independent_evidence_review.md.
ARCHITECTURE_APPROVAL: PENDING
CODE_REVIEW_STATUS: PENDING
-->

# Evidence Review Port

## 1. Ownership

18-validation is the sole owner because independent evidence review is the use case that requires committed evidence to be retrieved and assessed. This port does not make 18 the owner of evidence content or integrity algorithms.

## 2. Operations in scope

The port provides the review use case with:
- retrieval of a committed artifact by canonical evidence reference;
- retrieval of committed metadata/manifest;
- request or consumption of a persistence-produced integrity verification result;
- bounded query by approved evidence/provenance/target references.

It does not expose evidence submission, quarantine, retention, or deletion operations.

## 3. Source and integrity ownership

Evidence-producing domains own artifact bytes, producer-specific metadata, and provenance meaning. 03 owns canonical reference shapes. 15 owns integrity computation and storage mechanics. 18 defines only the review-facing request/response semantics and consumes integrity outcomes without redefining their state model.

## 4. Adapter boundary

15-persistence implements this port through an adapter. 18 invokes only this public port and MUST NOT import, instantiate, or call a 15-private repository, storage gateway, database session, or path API. The adapter MUST NOT import 18 review implementation or acceptance logic.

## 5. Method-contract status

Typed method requests/results, filters, ordering, bounds, freshness, timeout/cancellation, status mapping, and compatibility remain method-specific work. This F-01 declaration fixes ownership and dependency direction only; it is not a complete operational contract and does not authorize implementation.

## 6. Architecture checks

- unique public owner: 18-validation;
- 15 is implementer only;
- producer payload/provenance meaning remains source-owned;
- 18 has no dependency on 15-private APIs;
- no reverse edge or cycle exists in ownership/import/call/data-flow graphs.
