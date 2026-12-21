<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
FILE_ID: MT55-MD-F01-1601
FILE_NAME: observation_persistence_port.md
FILE_PATH: architecture/domains/16-application/ports/observation_persistence_port.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 16-application
SUBDOMAIN: ports
SPECIFICATION_VERSION: 1.0.0
STATUS: OWNER_AND_BOUNDARY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: F01_ARCHITECTURE_BOUNDARY_DEFINED_METHOD_CONTRACT_PENDING
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the public Observation persistence boundary required by the 16-owned observation workflow.
SCOPE: Append candidate, commit batch, retrieve by stable identity, query, and enumerate revisions/lineage.
OUT_OF_SCOPE: Persistence adapter implementation, storage paths/vendor types, source-domain payload semantics, and method-specific operational details reserved for the owning port's subsequent method-contract specification.
OWNER: 16-application
ALLOWED_DEPENDENCIES: 03 generic repository-port rules; 06-observation individual Observation/Provenance/Lineage schemas; 09-market-data MarketObservationBatch schema; and 14-safety constraints where applicable.
FORBIDDEN_DEPENDENCIES: 15 adapter/private implementation; database/session/vendor/path details; source-domain implementation internals; and reverse dependencies from source domains into this port.
DEPENDENCY_DIRECTION: 16-owned public port → 15-persistence adapter → storage; source domains provide opaque schema-versioned payloads without depending on this port.
UPSTREAM_DEPENDENCIES: 03 generic repository-port rules and the exact source-owned schemas/references listed below.
DOWNSTREAM_CONSUMERS: 15-persistence adapter implementing this port; owning workflow and its explicitly authorized application consumers.
PUBLIC_INTERFACES: observation persistence port; Append candidate; commit batch; retrieve; query; enumerate revisions/lineage.
INTERNAL_INTERFACES: None; this is the public consumer-owned boundary.
CIRCULAR_DEPENDENCIES: FORBIDDEN
DATA_OWNERSHIP: 16-application owns this port and its use-case operation semantics; source domains retain exclusive ownership of payload schemas and meaning; 15 owns adapter/storage mechanics.
TEST_REQUIREMENTS: Static ownership, direction, reference, and no-adapter-leakage checks are required; executable method tests remain pending method-contract completion.
ACCEPTANCE_CRITERIA: Exactly one owner; correct source-schema owner; 15 implements without reverse dependency; no backend detail crosses the public boundary.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING
ADR_IDS: ADR-001 (PROPOSED; not yet approved)
RELATED_FILES: 03 repository_port_contract.md; corresponding 15 adapter contract; owning workflow; source schema contract.
ARCHITECTURE_APPROVAL: PENDING
CODE_REVIEW_STATUS: PENDING
-->

# Observation Persistence Port

## 1. Ownership

16-application is the sole owner of this public port because the corresponding application use case coordinates the persistence operation. This ownership is about the use-case boundary only; it does not transfer payload meaning from the source domain or storage implementation from 15.

## 2. Operations in scope

Append candidate; commit batch; retrieve; query; enumerate revisions/lineage.

## 3. Source-owned payloads

06-observation owns individual Observation, Observation Provenance, and Processing Lineage schemas/meaning; 09-market-data owns MarketObservationBatch identity, membership, ordering, and shared-context semantics.

The port carries source-owned schema identifiers/versions and payloads opaquely. It MUST NOT redefine source fields, change their meaning, or require 15 to import source-domain schema internals.

Authoritative source contracts: 06 `observation_provenance_record.md` and `processing_lineage_record.md` v0.1.0; 09 `market_observation_batch.md` v0.1.0; 03 evidence/provenance reference contracts v0.1.0.

## 4. Generic contract and implementer boundary

This port conforms to `architecture/domains/03-contracts/persistence/repository_port_contract.md`. 15-persistence implements it through an adapter. The 16 workflow invokes this public port and never instantiates or imports the 15 adapter. The adapter MUST NOT depend on 16 workflow implementation.

## 5. Method-contract status

This declaration fixes ownership and dependency direction only. Typed method requests/results, exact signatures, identity scope, preconditions/postconditions, transaction mapping, idempotency, concurrency, timeout/cancellation, and compatibility rules remain method-specific acceptance work. This file does not claim those details are complete and does not authorize implementation.

## 6. Architecture checks

- exactly one public owner: 16-application;
- source payload schema remains owned by the named source domain;
- 15 implements the port without depending on 16 workflow code;
- 16 has no dependency on 15-private classes, adapters, storage paths, or vendor types;
- no reverse dependency or cycle is present in ownership/import/call/data-flow graphs.
