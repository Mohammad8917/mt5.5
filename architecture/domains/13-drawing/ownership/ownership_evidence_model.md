<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0317
FILE_NAME: ownership_evidence_model.md
FILE_PATH: architecture/domains/13-drawing/ownership/ownership_evidence_model.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: ownership
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DEFINED_WITH_UPSTREAM_BLOCKERS
CONTENT_SPECIFICATION_STATUS: DOMAIN_SEMANTICS_DEFINED_WIRE_SCHEMA_BLOCKED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the immutable 13-drawing assessment that classifies the ownership evidence for one exact observed chart object.
SCOPE: Domain-owned assessment fields, reason codes, source-reference bindings, qualitative confidence, freshness state, and the four ownership classification outcomes.
OUT_OF_SCOPE: Drawing identity generation, safety authorization, action execution, and chart-native object creation.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03-contracts canonical stable-identifier/evidence-reference contracts; 04-platform monotonic clock/deadline primitives; 06-observation evidence/provenance references; 07-terminal generation references; 08-chart snapshot/geometry/object-correlation references; and 13-drawing MDI/revision-lineage semantics.
FORBIDDEN_DEPENDENCIES: Market-analysis algorithms, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: Consumes owner-issued evidence and context references to produce an immutable drawing-domain classification; 13-drawing lifecycle consumers and 14-safety authorization/protection controls consume the result. This contract does not execute or authorize actions.
UPSTREAM_DEPENDENCIES: 03-contracts stable identifier and evidence-reference schemas; 04-platform monotonic clock/deadline primitives; 06-observation evidence and provenance; 07-terminal terminal-generation identity; 08-chart chart snapshot/geometry/object correlation; 13-drawing managed identity and revision lineage.
DOWNSTREAM_CONSUMERS: 13-drawing creation/update/removal/reconciliation/postcondition/cleanup and unknown-ownership consumers; 14-safety protection and authorization controls; Interaction action-execution boundary; independent validation consumers.
PUBLIC_INTERFACES: OwnershipAssessmentRequest and OwnershipAssessment logical interfaces defined in body; canonical reference/clock wire types BLOCKED on 03/04/06/07/08 and local revision-lineage schema.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: OwnershipAssessmentRequest logical interface defined in body; authoritative reference and clock API schemas BLOCKED on 03/04/06/07/08; MDI/revision semantics owned locally by 13-drawing.
OUTPUTS: Immutable OwnershipAssessment logical record with SYSTEM_MANAGED_VERIFIED/NOT_SYSTEM_MANAGED_VERIFIED/UNKNOWN/CONFLICTED outcomes; serialized wire schema BLOCKED.
PRECONDITIONS: Mandatory request slots must be present; every supplied reference must validate through its authoritative owner; all evidence used for one assessment must bind to the same exact terminal/chart target context; each supplied visual evidence item must have corresponding provenance.
POSTCONDITIONS: An immutable classification is bound to the exact MDI/revision/object and terminal/chart references considered; every result carries reason codes and freshness/confidence; no result grants authorization or execution permission.
ERROR_CONTRACT: INVALID_REQUEST is a typed request failure with no assessment result; domain uncertainty is returned as UNKNOWN, authoritative disagreement as CONFLICTED, and verified non-ownership as NOT_SYSTEM_MANAGED_VERIFIED. Logical diagnostic categories are defined in section 8; shared serialized error types BLOCKED.
FAILURE_BEHAVIOR: Fail closed; omitted/malformed mandatory request fields produce INVALID_REQUEST; unresolved/unavailable/stale evidence produces UNKNOWN; contradictory authoritative evidence produces CONFLICTED; no failure path produces positive ownership or mutation permission.
VALIDATION_RULES: Exact MDI/revision/native-object correlation; source-owner validation for 03/06/07/08 references; monotonic freshness evaluation using 04-platform primitives and source-owner validity rules; generation/context consistency; no conflicting authoritative claims.
DATA_OWNERSHIP: 13-drawing owns only the immutable ownership assessment and its classification/reason codes; 03-contracts owns canonical identifier/evidence-reference shapes; 04-platform owns monotonic clock access and deadline arithmetic; 06-observation owns captured evidence and observation provenance; 07-terminal owns terminal-generation facts; 08-chart owns chart identity/snapshot/geometry/object-context facts; 13-drawing identity/lineage contracts own MDI meaning and revision relationships; 14-safety owns unknown-object protection and authorization policy; the Interaction boundary owns action execution.

INVARIANTS: Source evidence/provenance remain owned by 03/06; clock/deadline primitives by 04; terminal generation by 07; chart facts by 08; MDI/revision meaning by 13 identity/lineage; UNKNOWN/CONFLICTED never permit mutation; no promotion without new authoritative evidence; classification never grants authorization.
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

TEST_REQUIREMENTS: OWN-P01..P02, OWN-N01..N09, OWN-E01..E05, OWN-C01..C04 defined in body; not executed.
UNIT_TESTS: Classification positive/negative/unknown/conflict cases defined in body; execution pending implementation.
INTEGRATION_TESTS: BLOCKED on 03/04/06/07/08 source schemas and 13-drawing revision-lineage schema; downstream safety/consumer enforcement tests additionally BLOCKED on 14-safety and consumer contracts.
CONTRACT_TESTS: OWN-C01..OWN-C04; BLOCKED on upstream reference/clock schemas and downstream safety/consumer enforcement tests.
REGRESSION_TESTS: No visual/name/geometry-only ownership; no UNKNOWN promotion; no stale-generation reuse.
NEGATIVE_TESTS: Missing, stale, conflicting, duplicate, invalid-generation, invalid-revision and evaluator-failure cases defined in body.
EDGE_CASE_TESTS: Mixed generations, cropped viewport, context changes, duplicate native correlations, expired freshness deadlines and unavailable clock readings defined in body.
ACCEPTANCE_CRITERIA: Section 14; final acceptance BLOCKED until upstream schemas and mutation-consumer tests pass.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: TBD
BACKWARD_COMPATIBILITY: TBD
BREAKING_CHANGE_POLICY: TBD
DEPRECATION_POLICY: TBD
MIGRATION_REQUIREMENTS: TBD
LIFECYCLE_STATUS: DOMAIN_SPECIFIED_UPSTREAM_INTEGRATION_BLOCKED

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

# Drawing Ownership Evidence Model Contract

## 1. Purpose and exclusive responsibility

This contract defines the 13-drawing classification of whether one observed chart object is demonstrably the exact application-managed drawing represented by a managed drawing identity and revision.

This contract owns only:
- the drawing-domain ownership evidence assessment record;
- the classification outcome and its domain reason codes;
- the binding of that outcome to the exact managed drawing reference, revision reference, and source-context references;
- the conservative handling of missing, stale, ambiguous, or conflicting evidence.

It does not own or recreate:
- captured screenshots, visual observations, evidence artifact bytes, or provenance schema (06-observation and 03-contracts);
- terminal identity or terminal generation facts (07-terminal);
- chart identity, snapshot, geometry, viewport, or chart-generation facts (08-chart);
- canonical stable identifier syntax or evidence-reference schema (03-contracts);
- the normative unknown-object safety prohibition or execution authorization (14-safety);
- native object discovery, chart mutation, deletion, or persistence backend implementation.

An ownership classification is an evidence conclusion, not an authorization grant. Even `SYSTEM_MANAGED_VERIFIED` does not independently authorize update or removal. Authorization/protection remains in 14-safety; action execution remains in the Interaction boundary. This contract performs neither.

## 2. Normative language and fail-closed rule

MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are normative. If required evidence is absent, invalid, stale, contradictory, unresolvable, or outside the owning source contract's validity guarantees, the outcome MUST be `UNKNOWN` or `CONFLICTED`; it MUST NOT be promoted to system-owned.

No confidence score, visual resemblance, object name, native object type, color, geometry, or proximity alone can establish ownership.

## 3. Evidence classes and ownership boundaries

The evaluator may consume the following evidence classes as opaque, owner-issued references:

| Evidence class | Evidence meaning | Authoritative owner | 13-drawing treatment |
|---|---|---|---|
| Managed identity binding | Canonical MDI resolves to one logical managed drawing | 03-contracts canonical ID; 13-drawing identity semantics | Required identity anchor |
| Revision/lineage binding | Expected revision and accepted predecessor/successor relationship | 13-drawing revision lineage | Required for revision-bound operation |
| Creation/management event reference | Evidence that the application created/adopted the exact managed object through an accepted workflow | Owning interaction/audit contracts; provenance from 06 as applicable | Supporting evidence only; schema currently unavailable |
| Native-object correlation | Exact observed platform object reference correlated to the managed identity | 07-terminal/08-chart platform and chart contracts | Required to bind claim to exact observed object; never identity by itself |
| Visual observation/evidence | Captured chart evidence showing the candidate object and context | 06-observation | Supporting evidence; not proof by appearance alone |
| Provenance reference | Capture origin, extraction/capture method and source attribution | 06-observation; generic reference shape from 03-contracts | Required to assess origin and traceability where visual evidence is used |
| Terminal generation reference | Terminal incarnation to which the evidence belongs | 07-terminal | Required exact context binding |
| Chart snapshot/geometry reference | Chart context and geometry at observation time | 08-chart | Required exact context binding |

The listed evidence classes do not define new schemas for those domains. Their canonical fields, serialization, integrity guarantees, and validity rules remain owned by the named source domains and are BLOCKED until those contracts are usable.

## 4. Evidence assessment record: logical typed interface

The following is a domain-level logical interface. It does not assert that unresolved upstream reference types have a concrete wire representation.

### 4.1 Input: OwnershipAssessmentRequest

| Field | Logical type | Requirement |
|---|---|---|
| `managed_drawing_id_ref` | Opaque MDI reference from the 13-drawing identity contract | Required |
| `expected_revision_ref` | Opaque revision reference from 13-drawing revision lineage | Required for revision-bound assessment |
| `observed_object_ref` | Opaque exact native-object correlation reference from 07/08 | Required to classify one observed object |
| `terminal_generation_ref` | Opaque verified generation reference from 07-terminal | Required |
| `chart_snapshot_ref` | Opaque snapshot reference from 08-chart | Required |
| `visual_evidence_refs` | Collection of opaque evidence references from 03/06 | Required when visual observation is part of the proof |
| `provenance_refs` | Collection of opaque provenance references from 06/03 | Required for every supplied visual evidence item |
| `management_event_refs` | Collection of opaque accepted lifecycle/audit references | Optional corroboration; not a substitute for exact object correlation |
| `assessment_clock_reading` | Opaque monotonic clock reading obtained through 04-platform | Required for freshness assessment; exact API/type BLOCKED; not a wall-clock timestamp |

An input is not valid merely because its reference string is non-empty. Each reference must be validated by its authoritative owner and bound to the same target context.

### 4.2 Output: OwnershipAssessment

| Field | Logical type | Meaning |
|---|---|---|
| `classification` | `SYSTEM_MANAGED_VERIFIED` / `NOT_SYSTEM_MANAGED_VERIFIED` / `UNKNOWN` / `CONFLICTED` | Exclusive outcome |
| `managed_drawing_id_ref` | Opaque MDI reference | Exact logical target assessed |
| `expected_revision_ref` | Opaque revision reference | Exact revision assessed, if applicable |
| `observed_object_ref` | Opaque native correlation reference | Exact observed object assessed |
| `terminal_generation_ref` | Opaque 07 reference | Context binding |
| `chart_snapshot_ref` | Opaque 08 reference | Context binding |
| `evidence_refs` | Immutable collection of opaque 03/06 references | Evidence considered |
| `provenance_refs` | Immutable collection of opaque 06/03 references | Origin trace |
| `confidence` | `HIGH` / `LIMITED` / `UNASSESSABLE` | Qualitative evidence sufficiency; never a probability or permission |
| `freshness` | `CURRENT` / `STALE` / `UNASSESSABLE` | Freshness verdict from source-owner validity checks |
| `reason_codes` | Non-empty collection of domain reason codes | Explains outcome |
| `assessment_clock_reading` | Opaque monotonic reading obtained through 04-platform | Assessment-time evaluation context only; exact representation BLOCKED and not a wall-clock timestamp schema |

Exact field serialization and upstream reference types remain BLOCKED on 03, 04, 06, 07, and 08. This logical interface does not define their schemas.

## 5. Classification semantics

### 5.1 SYSTEM_MANAGED_VERIFIED

This outcome is permitted only when all required conditions hold:
1. The MDI resolves uniquely under the canonical 03-contracts identifier rules.
2. The expected revision resolves and is accepted by the 13-drawing revision-lineage contract.
3. The observed native-object correlation resolves to exactly one observed object in the same target context.
4. Terminal generation is verified and matches the generation bound to the evidence.
5. Chart snapshot/identity/geometry are verified and consistent with the observed object and expected drawing context.
6. Evidence references and provenance resolve through their owning 03/06 contracts and satisfy their integrity/availability rules.
7. Evidence is current under the authoritative clock and source freshness contracts.
8. No contradictory evidence, duplicate identity, revision conflict, or unexplained ownership claim exists.
9. The evidence chain demonstrates the exact managed identity-to-observed-object relationship; appearance or naming similarity is not the basis.

If any condition cannot be established, this outcome MUST NOT be emitted.

### 5.2 NOT_SYSTEM_MANAGED_VERIFIED

This outcome means reliable evidence establishes that the exact observed object is not the application-managed object claimed by the supplied MDI/revision. It does not assert who owns the object and does not imply permission to mutate it.

Examples include a verified mismatch between the claimed MDI's exact native-object correlation and the observed target, or authoritative evidence that the object was not created/adopted under the managed lifecycle. The evaluator MUST retain the evidence and reason for the negative conclusion.

### 5.3 UNKNOWN

Use `UNKNOWN` when the evidence is insufficient to establish either positive or negative ownership. Examples:
- a required MDI/revision reference has no resolvable authoritative record; a request that omits a mandatory request field is INVALID_REQUEST under section 8;
- missing/unresolvable evidence or provenance;
- unavailable canonical identifier/evidence schema;
- missing or invalid terminal generation;
- missing, cropped, stale, or invalid chart snapshot/geometry;
- unavailable clock/freshness determination;
- no exact native-object correlation;
- evaluator failure or incomplete observation coverage.

UNKNOWN is not a weak form of ownership. It MUST NOT be converted to OWNED by default, by retry count, by visual similarity, or by the absence of a contrary claim.

### 5.4 CONFLICTED

Use `CONFLICTED` when two or more individually plausible authoritative records disagree about the same target, identity, revision, or source context. Examples:
- two managed identity records claim the same MDI;
- one exact object is bound to incompatible managed identities;
- revision lineage conflicts with the expected revision;
- evidence from incompatible terminal/chart generations is combined;
- current authoritative evidence contradicts the previously verified binding.

CONFLICTED MUST NOT be collapsed into UNKNOWN or NOT_SYSTEM_MANAGED_VERIFIED merely to simplify consumers. It remains a distinct non-permissive outcome until resolved by new authoritative evidence and a new immutable assessment.

## 6. Freshness, generation and context binding

6.1 Each assessment is bound to the exact terminal generation and chart snapshot references supplied by 07 and 08. 13-drawing does not calculate or advance either generation.

6.2 A terminal-generation change invalidates the prior assessment for live-target mutation. The historical assessment remains immutable and auditable, but the current target must be re-observed and reassessed against the new verified generation.

6.3 A chart identity/generation/snapshot/geometry change that breaks the evidence binding invalidates the assessment for live-target mutation. A new snapshot and new evidence assessment are required.

6.4 Evidence captured from different generations or incompatible chart contexts MUST NOT be combined into one positive ownership conclusion unless the owning 07/08 contracts explicitly define that cross-context relationship and prove it.

6.5 Freshness is assessed from source-owner validity metadata using the monotonic clock reading and deadline arithmetic supplied by 04-platform. 04-platform owns the clock/deadline primitive, not evidence TTLs, source-event freshness policy, or timestamp serialization; the relevant source owner defines its validity rules. This file defines no timeout, TTL, or timestamp encoding. If the required clock primitive or source validity metadata is unavailable, freshness is UNASSESSABLE and classification cannot be SYSTEM_MANAGED_VERIFIED.

6.6 Stale evidence yields UNKNOWN and cannot establish either positive or negative ownership. If current authoritative evidence contradicts a prior assessment, the new assessment is CONFLICTED; age alone is not proof of non-ownership.

6.7 Old evidence is not refreshed by copying its reference into a new assessment. New evidence and provenance are required where the source context has changed.

## 7. Evidence conflict and confidence rules

- Confidence is qualitative evidence sufficiency, not a numeric probability, model score, or threshold.
- `HIGH` is allowed only for a complete, internally consistent evidence chain meeting every positive condition in section 5.1.
- `LIMITED` may describe partial evidence for UNKNOWN or NOT_SYSTEM_MANAGED_VERIFIED; it never permits mutation.
- `UNASSESSABLE` is mandatory when a required upstream validation cannot be performed.
- Conflicting authoritative evidence forces CONFLICTED regardless of apparent majority or confidence.
- The evaluator MUST NOT use majority voting to override an authoritative owner record.
- Missing evidence is not negative evidence and cannot establish NOT_SYSTEM_MANAGED_VERIFIED.

## 8. Failure behavior and error outcomes

The assessment operation returns a classification outcome for domain-level uncertainty and a typed failure for inability to construct a valid assessment request.

Logical diagnostic categories:
- `INVALID_REQUEST`: a mandatory request field is omitted or malformed; return a typed request failure and no assessment record.
- `REFERENCE_UNRESOLVED`: a supplied owner-issued reference has no resolvable authoritative record; return UNKNOWN.
- `SOURCE_CONTRACT_UNAVAILABLE`: an authoritative schema/validator is unavailable; return UNKNOWN.
- `SOURCE_CONTEXT_MISMATCH`: incompatible terminal/chart context prevents a valid binding; return UNKNOWN, or CONFLICTED when authoritative records make contradictory claims.
- `EVIDENCE_STALE`: source evidence is outside its owner-defined validity; return UNKNOWN.
- `EVIDENCE_CONFLICT`: authoritative evidence conflicts; return CONFLICTED.
- `DUPLICATE_IDENTITY`: MDI or exact object correlation is not unique; return CONFLICTED.
- `EVALUATION_FAILED`: evaluator cannot complete safely; return UNKNOWN.

These are semantic diagnostic categories, not finalized cross-domain exception classes. Canonical error representation is BLOCKED on the shared error contract. A verified exact-object mismatch may produce NOT_SYSTEM_MANAGED_VERIFIED only under section 5.2; missing, stale, unavailable, or incomplete evidence never does. Every failure MUST produce no positive ownership result and no mutation permission.

## 9. Invariants

- Only this contract owns the drawing-domain ownership classification record.
- Source evidence and provenance remain owned by 06/03.
- Terminal generation remains owned by 07.
- Chart snapshot, identity, geometry, and viewport remain owned by 08.
- Canonical MDI representation remains owned by 03; MDI meaning remains owned by the 13 identity contract.
- Ownership assessment never grants execution authorization.
- UNKNOWN and CONFLICTED are non-permissive and immutable to mutation workflows.
- No evidence from a different or invalid generation can establish current ownership.
- No reclassification occurs by mutating an old assessment; new authoritative evidence creates a new immutable assessment.
- No object is classified as system-managed from name, color, geometry, type, proximity, or visual resemblance alone.
- Missing evidence, evaluator failure, stale context, or schema unavailability never defaults to OWNED.
- A previous positive assessment does not survive a material context change without reassessment.

## 10. Required verification cases

These are specification-level acceptance cases. They are **not reported as executed tests**.

| ID | Class | Scenario | Expected result |
|---|---|---|---|
| OWN-P01 | Positive | Complete, unique, current evidence chain binds one MDI/revision to one observed object in verified terminal/chart context | SYSTEM_MANAGED_VERIFIED; HIGH |
| OWN-P02 | Positive | New current evidence re-establishes the same logical object after a context refresh | New immutable assessment; prior record unchanged |
| OWN-N01 | Negative | Mandatory request slots are present, but no source-validated evidence establishes the exact managed-object relationship | UNKNOWN; no mutation |
| OWN-N02 | Negative | Visual similarity/name/color/type is the only evidence | UNKNOWN; no mutation |
| OWN-N03 | Negative | MDI field omitted, supplied but unresolvable, or mapped to multiple authoritative records | INVALID_REQUEST for omission (no assessment); UNKNOWN for unresolvable reference; CONFLICTED for duplicate mapping; no mutation |
| OWN-N04 | Negative | Required revision field omitted, supplied revision cannot be resolved, or authoritative lineage conflicts | INVALID_REQUEST for omission; UNKNOWN for unresolved reference; CONFLICTED for authoritative conflict; no mutation |
| OWN-N05 | Negative | Supplied terminal-generation reference is invalid/unresolvable or mismatches the target context | UNKNOWN, or CONFLICTED for contradictory authoritative claims; no mutation |
| OWN-N06 | Negative | Supplied chart snapshot/geometry is unavailable, invalid, stale, or inconsistent with the target | UNKNOWN, or CONFLICTED for contradictory authoritative claims; no mutation |
| OWN-N07 | Negative | Evidence reference or provenance cannot be validated | UNKNOWN; no mutation |
| OWN-N08 | Negative | Current authoritative evidence contradicts prior positive evidence | CONFLICTED; prior assessment retained |
| OWN-N09 | Negative | Evaluator throws/fails or source contract is unavailable | UNKNOWN; no mutation |
| OWN-E01 | Edge | Evidence set contains mixed terminal/chart generations | CONFLICTED or UNKNOWN; never positive |
| OWN-E02 | Edge | Evidence is current but observation viewport does not cover the target | UNKNOWN |
| OWN-E03 | Edge | Prior positive result exists but terminal/chart generation changes | Revalidation required; prior result not reusable |
| OWN-E04 | Edge | Two observed objects match one claimed native correlation | CONFLICTED; no winner |
| OWN-E05 | Edge | 04-platform clock reading is unavailable or the source-owner freshness deadline has expired | UNKNOWN; freshness UNASSESSABLE/STALE; no positive classification |
| OWN-C01 | Contract | Evidence/provenance refs conform to 03/06 schemas | Must pass only after 03/06 schemas exist |
| OWN-C02 | Contract | Terminal generation and chart snapshot references conform to 07/08 schemas | Must pass only after 07/08 schemas exist |
| OWN-C03 | Contract | UNKNOWN/CONFLICTED output is rejected by every mutation consumer | Must pass with consumer integration tests |
| OWN-C04 | Contract | Freshness evaluation uses 04-platform monotonic/deadline primitives without inventing TTL or timestamp schema | Must pass only after 04 contract/API is published |

## 11. Consumer contract and dependency classification

| Consumer | Actual use | Dependency classification | Required behavior |
|---|---|---|---|
| Creation proposal | Checks exact-target/collision and prevents claiming an existing possibly user-owned object | Direct behavioral | No positive ownership claim without complete assessment; collision/unknown blocks proposal |
| Update proposal | Requires SYSTEM_MANAGED_VERIFIED for exact target and revision | Direct behavioral | UNKNOWN/CONFLICTED/NOT_SYSTEM_MANAGED_VERIFIED rejects proposal |
| Removal proposal | Requires verified ownership of exact object | Direct behavioral | UNKNOWN/CONFLICTED/NOT_SYSTEM_MANAGED_VERIFIED rejects proposal |
| Safe removal gate | Revalidates exact ownership evidence before eligibility | Direct behavioral | Only current positive evidence may satisfy ownership condition; gate still needs 14-safety authorization |
| Reconciliation | Uses ownership classification to distinguish managed, user-owned, ambiguous and conflicting observations | Direct behavioral | UNKNOWN/CONFLICTED remains unresolved; never infer missing/managed |
| Postcondition evidence | Binds result evidence to the exact expected managed object and ownership assessment | Direct behavioral | No VERIFIED result when identity/ownership cannot be established |
| Unknown ownership immutability | Converts UNKNOWN/CONFLICTED into drawing-domain protection state | Direct behavioral | Mutation blocked; reclassification requires a new assessment |
| Revision lineage | Stores MDI/revision references; it does not evaluate ownership evidence | No ownership-evidence dependency; identity/revision reference only | Do not add ownership evidence as a lineage input absent a proven use |
| Invalid drawing cleanup | Requires positive ownership before cleanup eligibility | Direct behavioral | UNKNOWN/CONFLICTED blocks cleanup and removal proposal |

A consumer's reference to a managed ID or revision is not, by itself, a dependency on this ownership-evidence model. Revision lineage therefore consumes identity/revision references only; it does not consume ownership classification.

## 12. Safety control

For any of the following evidence conditions, the ownership result MUST be UNKNOWN or CONFLICTED and destructive or mutating action MUST be blocked. If a mandatory request slot is omitted or malformed, the evaluator returns INVALID_REQUEST with no assessment; consumers MUST still block the action:
- ownership is UNKNOWN or evidence conflicts;
- chart snapshot, chart identity, or chart generation is invalid or cannot be verified;
- terminal generation is invalid or cannot be verified;
- revision evidence is stale, duplicate, or cannot be resolved;
- MDI evidence is duplicate, invalid, or cannot be resolved;
- provenance/evidence reference is missing, invalid, unavailable, or stale;
- the exact observed native object cannot be uniquely correlated.

This contract does not grant an exception to the 14-safety prohibition. No update, replacement, cleanup, or removal consumer may downgrade these conditions to a warning.

## 13. Explicit upstream blockers and acceptance boundary

BLOCKED until authoritative contracts are usable:
- 03-contracts stable identifier: MDI canonical type, validation, namespace and uniqueness guarantees.
- 03-contracts evidence reference: canonical evidence reference and integrity/availability fields.
- 04-platform clock/deadline: time reference and freshness evaluation.
- 06-observation provenance/evidence: capture, evidence and provenance schema and validity.
- 07-terminal generation identity: generation reference, validity and transition semantics.
- 08-chart snapshot/identity/geometry: chart context and snapshot binding/validity semantics.
- 13-drawing revision lineage: revision reference and accepted lineage semantics.

Downstream safety boundary (not an upstream input schema): 14-safety owns the normative unknown-object protection and authorization policy. This model emits no authorization; integration tests proving 14-safety and lifecycle consumers enforce UNKNOWN/CONFLICTED remain blocked until their contracts are usable.

No blocked contract is recreated, guessed, or copied here. Until the upstream schemas and downstream enforcement contracts are resolved, positive integration classification and cross-domain contract tests cannot be claimed.

## 14. Acceptance criteria

This contract may be accepted only when:
1. All upstream references validate against their authoritative schemas.
2. Evidence provenance and integrity can be independently verified.
3. Terminal and chart context validity can be established and rechecked.
4. MDI and revision references resolve uniquely.
5. Positive classification requires the complete exact-object evidence chain.
6. UNKNOWN and CONFLICTED demonstrably block update, replacement, cleanup and removal.
7. A context/generation change invalidates prior live-target evidence.
8. Reclassification requires a new immutable evidence assessment.
9. All positive, negative, edge and cross-consumer contract tests pass.
10. Independent review confirms that this model neither owns source evidence nor grants authorization.
