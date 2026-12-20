<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0309
FILE_NAME: drawing_creation_proposal.md
FILE_PATH: architecture/domains/13-drawing/lifecycle/drawing_creation_proposal.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: lifecycle
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the proposal model for requesting creation of a new managed drawing object before any chart mutation occurs.
SCOPE: Creation intent, target chart/timeframe, drawing type, anchors, style reference, evidence, and approval state.
OUT_OF_SCOPE: Native chart object creation workflow, drawing state reconciliation, and final rendered object state.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 08-chart chart identity/viewport, 09-market-data observations, 10-market-structure qualified references, and 13-drawing managed identity/ownership-evidence/anchor/style/validity contracts only.
FORBIDDEN_DEPENDENCIES: Market-analysis algorithms, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Consumes approved chart/structure references and emits an immutable creation proposal; 05-interaction consumes the proposal for authorized execution.
UPSTREAM_DEPENDENCIES: 08-chart chart snapshot/viewport; 09-market-data observations; 10-market-structure qualified references; 13-drawing managed identity, ownership evidence for exact-target/collision checks, anchors, style, and validity.
DOWNSTREAM_CONSUMERS: 05-interaction creation workflow; 13-drawing reconciliation/postcondition verification; 15-persistence; 17-presentation.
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
DATA_OWNERSHIP: 13-drawing owns only the immutable drawing-creation proposal record, its proposal-state vocabulary, and bindings to the exact intended drawing/chart context and source references. Managed identity, anchors, style, validity, ownership, and source evidence remain defined by their respective contracts; chart and market facts remain source-domain owned; execution authorization and chart mutation are owned by 14-safety and 05-interaction.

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

# Drawing Creation Proposal Contract

## 1. Responsibility

This contract defines an immutable proposal to create one new application-managed chart drawing. It does not perform native chart mutation or authorize input.

## 2. Required proposal fields

A proposal MUST reference:
- proposal ID and managed drawing logical ID;
- exact terminal generation, chart identity, symbol, and timeframe;
- registered drawing type and required anchor set;
- semantic time/price anchors and source structure/observation references;
- semantic style token and timeframe visibility policy;
- ownership expectation and application namespace;
- validity/expiry policy reference;
- source evidence/provenance;
- rulebook/analysis revision where the drawing represents a market-structure result;
- proposal version and creation reason.

## 3. Preconditions

All anchors must be resolved and compatible with the target chart. The drawing type and style token must be registered. Source structure references must be qualified/accepted by their owning domain. The proposal must not claim ownership of an existing object or overwrite a possibly user-owned object.

## 4. Proposal states

Return one of PROPOSED, REJECTED, EXPIRED, SUPERSEDED, or INVALID. PROPOSED is an intent only; it is not permission to execute and does not prove that a chart object exists.

## 5. Immutability and execution boundary

Once issued, a proposal is immutable. Any change to target, drawing type, anchor, style, or source reference creates a new proposal revision. 05-interaction validates ownership/safety/authorization and performs UI execution; 13-drawing verifies the result through reconciliation/postcondition evidence.

## 6. Failure behavior

Missing anchors, unqualified structure references, stale chart generation, unknown drawing type/style, or ambiguous ownership prevents PROPOSED. No default geometry or style is invented.

## 7. Dependency direction

08/09/10 source references + 13 identity/anchor/style/validity → creation proposal → 05-interaction / 13 reconciliation

13-drawing does not depend on interaction execution.

## 8. Required verification

Test valid proposal, missing/ambiguous anchor, stale chart generation, unsupported drawing type, unqualified source reference, proposal immutability, and no chart mutation from proposal creation.

