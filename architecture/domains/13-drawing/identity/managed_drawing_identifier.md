<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0308
FILE_NAME: managed_drawing_identifier.md
FILE_PATH: architecture/domains/13-drawing/identity/managed_drawing_identifier.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: identity
SPECIFICATION_VERSION: 1.0.0
STATUS: SPECIFICATION_DEFINED_WITH_UPSTREAM_BLOCKERS
CONTENT_SPECIFICATION_STATUS: DOMAIN_SEMANTICS_DEFINED_WIRE_SCHEMA_BLOCKED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the drawing-domain identity meaning, uniqueness scope, and lifecycle invariants for one application-managed logical drawing.
SCOPE: Drawing-domain uniqueness scope, logical identity lifecycle, and stable association with revisions/replacements; canonical namespace and allocation mechanism remain owned by 03-contracts.
OUT_OF_SCOPE: Drawing geometry, chart-native object IDs, and ownership evidence classification.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 03-contracts canonical stable identifier; 13-drawing revision lineage; 07-terminal terminal-generation reference; 08-chart chart-context/snapshot and native-object correlation references, only for target-bound resolution.
FORBIDDEN_DEPENDENCIES: Market-analysis algorithms, order execution, direct terminal input implementation, and persistence backend internals.
DEPENDENCY_DIRECTION: The logical identity core depends on the canonical identifier contract and local revision-lineage semantics; optional live-target correlation consumes opaque 07-terminal/08-chart references. Lifecycle proposals and consumers depend on this contract, never the reverse.
UPSTREAM_DEPENDENCIES: 03-contracts stable identifier contract; 13-drawing revision lineage; 07-terminal terminal-generation identity and 08-chart chart-context/snapshot contracts only for observed-target binding.
DOWNSTREAM_CONSUMERS: Drawing creation, update, removal, safe-removal gating, reconciliation, postcondition evidence, unknown-ownership immutability, revision lineage, and invalid-drawing cleanup consumers.
PUBLIC_INTERFACES: ManagedDrawingIdentityLookup and ManagedDrawingIdentityResolution logical interfaces; canonical StableIdentifier wire type BLOCKED on 03-contracts and revision-reference/transition schema BLOCKED on 13-drawing revision lineage.
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: ManagedDrawingIdentityLookup logical interface defined in body; canonical identifier schema BLOCKED on 03-contracts, revision reference schema BLOCKED on 13-drawing lineage, and optional live-target references BLOCKED on 07/08.
OUTPUTS: ManagedDrawingIdentityResolution logical interface defined in body; serialized identifier/revision/reference fields BLOCKED on 03-contracts and 13-drawing revision lineage.
PRECONDITIONS: The MDI reference must be validated by 03-contracts; identity-only lookup does not require a revision; revision-bound lookup requires a supplied, resolvable revision; target-bound lookup additionally requires source-validated 07/08 context references.
POSTCONDITIONS: Resolved identity is unique and immutable; non-resolved outcomes never authorize mutation.
ERROR_CONTRACT: Resolution outcomes are RESOLVED, NOT_FOUND, INVALID, DUPLICATE, and UNKNOWN; every non-RESOLVED outcome carries a domain reason code. Shared serialized error types remain BLOCKED.
FAILURE_BEHAVIOR: Missing required request fields or source-validated malformed identifiers yield INVALID; absent registered identity yields NOT_FOUND; duplicate registration yields DUPLICATE; unavailable/unresolvable authoritative references yield UNKNOWN. No local ID generation, inferred identity, duplicate winner, or mutation on any non-RESOLVED result.
VALIDATION_RULES: Canonical syntax/namespace/allocation/collision guarantees are delegated to 03-contracts; revision validity and lineage are delegated to the 13-drawing lineage contract; optional terminal/chart target references are validated by 07/08; drawing-domain uniqueness and lifecycle invariants are defined in this body.
DATA_OWNERSHIP: 13-drawing owns the managed-drawing identity meaning, drawing-domain uniqueness/lifecycle rules, and revision/replacement relationship; 03-contracts owns canonical identifier representation, namespace, allocation and collision guarantees; chart identity and market facts remain owned by their source domains.

INVARIANTS: One immutable MDI per logical drawing; updates preserve MDI; distinct replacements allocate a new MDI and explicit lineage; historical IDs are never reused; native IDs are never MDIs; non-RESOLVED identity never authorizes mutation.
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

TEST_REQUIREMENTS: MDI-P01..P03, MDI-N01..N06, MDI-E01..E04, MDI-C01..C02 defined in body; not executed.
UNIT_TESTS: Positive, negative and edge acceptance cases defined in body; execution pending implementation.
INTEGRATION_TESTS: BLOCKED on 03-contracts canonical identifier and 13-drawing revision-lineage schemas; target-bound integration additionally BLOCKED on 07-terminal and 08-chart reference contracts.
CONTRACT_TESTS: MDI-C01 and MDI-C02; BLOCKED on upstream schemas.
REGRESSION_TESTS: No native object identifier substitution, identifier reuse, or duplicate-resolution regression.
NEGATIVE_TESTS: Missing, invalid, duplicate, unknown, native-ID substitution and unsafe reuse cases defined in body.
EDGE_CASE_TESTS: Stale/mismatched terminal or chart binding, omitted required revision, unavailable canonical validator/allocator, and unresolved upstream references defined in body.
ACCEPTANCE_CRITERIA: Section 13; final acceptance BLOCKED until canonical and revision contracts plus consumer tests pass.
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

# Managed Drawing Identifier Contract

## 1. Purpose and exclusive responsibility

This contract defines the **13-drawing meaning and lifecycle rules** for identifying one logical drawing managed by the application. It does not define or copy the canonical serialized identifier format, identifier-generation primitive, namespace encoding, or collision guarantees owned by `03-contracts/identifiers/stable_identifier_contract.md`.

The managed drawing identifier (MDI) is an opaque canonical stable-identifier value allocated under the 03-contracts contract and interpreted here as the identity of one logical managed drawing across its in-place revisions.

This contract owns:
- the fact that an MDI denotes one logical managed drawing;
- the drawing-domain uniqueness scope and lifecycle constraints;
- the relationship between MDI, revision identity, and replacement identity;
- rejection rules for missing, duplicate, malformed, unresolvable, or ambiguous references.

This contract does not own:
- canonical identifier syntax, encoding, entropy, generation algorithm, collision-resistance guarantees, or cross-domain serialization;
- MT5 native object names, native object handles, terminal object indices, or chart-local object identifiers;
- evidence capture, provenance serialization, terminal generation, chart identity/snapshot, authorization, or persistence implementation.

## 2. Normative language

MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are normative requirements. A proposal or record that cannot satisfy a MUST requirement is invalid or unresolved; consumers MUST fail closed.

## 3. Logical identity and namespace

3.1 One MDI identifies exactly one logical managed drawing within the application identity domain defined by 03-contracts. It is not a symbol, timeframe, chart, terminal, revision, or native MT5 object identifier.

3.2 The MDI value is represented in this domain as an **opaque StableIdentifier reference**. Its concrete type, textual form, namespace encoding, and validation algorithm are not redefined here. They are BLOCKED on the canonical 03-contracts stable identifier schema.

3.3 The drawing-domain uniqueness rule is: at most one logical managed drawing may be registered for one canonical MDI. Two distinct logical drawings MUST NOT share an MDI, even if they have identical geometry, names, styles, symbols, or timeframes.

3.4 MDI scope is application-managed logical identity, not chart-local uniqueness. Moving or re-rendering the same logical drawing in a different chart context does not itself create a new logical identity. Whether a move is supported remains governed by the relevant lifecycle/chart contracts.

## 4. Allocation and generation boundary

4.1 An MDI MUST be allocated through the canonical stable-identifier facility defined by 03-contracts. This file intentionally does not prescribe UUID, ULID, random bytes, counters, timestamps, prefixes, or any other generation mechanism.

4.2 Allocation MUST occur once for a newly accepted logical drawing identity. A failed proposal that never establishes a managed drawing MUST NOT cause a consumer to invent or reuse an identifier outside the canonical allocator contract.

4.3 The canonical allocator MUST provide the uniqueness and collision guarantees required by its own contract. Until that contract defines and verifies those guarantees, production allocation and collision-proof claims are BLOCKED.

4.4 A collision or duplicate registration MUST be treated as an integrity conflict. Consumers MUST NOT choose one record arbitrarily, overwrite either record, merge them, or infer ownership from the collision.

## 5. Stability across revisions and replacements

5.1 An in-place update preserves the same MDI. The update creates a distinct immutable revision reference; it does not create a new logical drawing identity.

5.2 A revision identifier is not an MDI. Revision identity and ordering are owned by the revision-lineage contract. This contract does not prescribe the revision identifier's canonical representation.

5.3 A replacement that represents a distinct logical drawing MUST receive a newly allocated MDI. The new MDI MUST NOT reuse the predecessor's MDI. The revision-lineage contract records the explicit replacement/supersession relationship between the old and new logical drawings.

5.4 A visual redraw, native object recreation, or changed MT5 native object name does not by itself decide whether the logical MDI is preserved or replaced. That decision belongs to the lifecycle replacement-versus-update policy and MUST be recorded through accepted lineage.

5.5 Removed, superseded, abandoned, or historically invalidated MDIs MUST NOT be recycled for a later logical drawing. Historical references remain non-reassignable.

## 6. MDI versus native MT5 object identity

6.1 MDI is application-level logical identity. An MT5 native object name/handle is a platform-level correlation value scoped to a particular chart/terminal context.

6.2 A native object identifier MAY be stored as an observed correlation reference only when the owning terminal/chart contracts define its type and scope. It MUST NOT be substituted for an MDI.

6.3 Native object identifiers may be absent, changed, reused by the platform, duplicated in observations, or invalidated by chart/terminal lifecycle changes. Such events do not authorize changing or reusing the MDI.

6.4 A match based only on native name, visible label, object type, geometry, color, or visual similarity MUST NOT establish MDI identity or system ownership.

## 7. Domain record and typed interface

The following is the **logical domain interface**, not a claim that the canonical wire schema is already available.

### 7.1 Input: ManagedDrawingIdentityLookup

| Field | Logical type | Requirement |
|---|---|---|
| `stable_identifier_ref` | Opaque `StableIdentifier` reference from 03-contracts | Required |
| `expected_revision_ref` | Opaque revision reference owned by revision lineage | Optional for identity-only lookup; required for revision-bound operations |
| `observed_terminal_generation_ref` | Opaque terminal-generation reference owned by 07-terminal | Required only when validating a live observed target; exact wire type BLOCKED |
| `observed_chart_context_ref` | Opaque chart-context/snapshot reference owned by 08-chart | Required only when validating a live observed target; exact wire type BLOCKED |
| `observed_native_object_ref` | Opaque native correlation reference owned by the platform/chart contract | Optional for identity-only lookup; required for live-target binding; never substitutes for MDI |

### 7.2 Output: ManagedDrawingIdentityResolution

| Field | Logical type | Meaning |
|---|---|---|
| `resolution` | `RESOLVED` / `NOT_FOUND` / `INVALID` / `DUPLICATE` / `UNKNOWN` | Resolution outcome |
| `managed_drawing_id` | Opaque MDI reference | Present only when exactly one valid identity record is resolved |
| `current_revision_ref` | Opaque revision reference | Present only when independently established by revision lineage |
| `conflict_refs` | Collection of opaque record references | Present for duplicate/conflict diagnosis; no winner is selected |
| `reason_code` | Domain-defined stable reason code | Required for every non-RESOLVED outcome |

The field names above define semantic slots only. Their serialized field names, exact types, nullability encoding, and reference wrappers remain BLOCKED until 03-contracts and revision-lineage contracts publish compatible schemas.

## 8. Validation and failure behavior

- Missing MDI: return `INVALID`; do not synthesize one during lookup.
- Canonical validation failure: return `INVALID`; the canonical validation result must come from 03-contracts.
- No matching registered identity: return `NOT_FOUND`; do not infer identity from appearance.
- More than one record for one MDI: return `DUPLICATE`; preserve all conflicting records and block mutation.
- Canonical reference cannot be resolved, or required source contract is unavailable: return `UNKNOWN`.
- Required revision field omitted for a revision-bound lookup: return `INVALID`; never select the latest revision implicitly. A supplied revision reference that cannot be validated or resolved because its authoritative contract is unavailable yields `UNKNOWN`.
- A valid MDI with no registered identity record returns `NOT_FOUND`; this is distinct from a missing MDI request field (`INVALID`).
- Native object correlation missing or ambiguous: the logical MDI may still resolve, but the live target binding is unverified and MUST NOT be mutated.
- Terminal/chart generation mismatch: retain the logical MDI but mark the observed binding stale/unknown; do not silently rebind it to another chart incarnation.
- Unavailable authoritative schemas/validators or incomplete source resolution yield `UNKNOWN`; malformed request data yields `INVALID`; evaluator failure yields a non-permissive `UNKNOWN` with a diagnostic reason.

## 9. Invariants

- One MDI maps to at most one logical managed drawing.
- An MDI is immutable for the lifetime of that logical drawing.
- In-place revisions preserve MDI and have distinct revision references.
- A distinct replacement receives a new MDI and an explicit lineage link.
- MDI and native MT5 object identity are never interchangeable.
- No identifier is inferred from visual similarity, name similarity, geometry, or object type.
- No duplicate or unresolved identifier is eligible for update, removal, cleanup, or ownership promotion.
- Historical identifiers are never recycled.
- No consumer may bypass the canonical 03-contracts allocator or validator.

## 10. Required verification cases

These are specification-level acceptance cases. They are **not reported as executed tests**.

| ID | Class | Scenario | Expected result |
|---|---|---|---|
| MDI-P01 | Positive | One canonical stable ID resolves to one registered logical drawing | RESOLVED |
| MDI-P02 | Positive | In-place update creates a new revision for the same MDI | MDI unchanged; revision differs |
| MDI-P03 | Positive | Distinct replacement is registered with a newly allocated MDI and lineage link | Two distinct identities; explicit link |
| MDI-N01 | Negative | Missing identifier on lookup | INVALID; no generated fallback |
| MDI-N02 | Negative | Canonical 03-contracts validator rejects the identifier | INVALID |
| MDI-N03 | Negative | Two logical records claim the same MDI | DUPLICATE; no winner or mutation |
| MDI-N04 | Negative | Native MT5 object name is supplied in place of MDI | Reject as wrong identity kind |
| MDI-N05 | Negative | Identity inferred from matching label/geometry/type | Reject inference |
| MDI-N06 | Negative | Historical MDI is proposed for reuse | Reject as reuse conflict |
| MDI-E01 | Edge | Native object correlation disappears after chart change | MDI remains; target binding UNKNOWN/stale |
| MDI-E02 | Edge | Required revision reference omitted for update/removal | INVALID; block revision-bound operation |
| MDI-E03 | Edge | Canonical allocator/validator unavailable | BLOCKED/UNKNOWN; no local substitute |
| MDI-E04 | Edge | Required terminal-generation or chart-context reference is unavailable for target binding | UNKNOWN target binding; no rebind or mutation |
| MDI-C01 | Contract | Producer and consumer exchange the canonical 03-contracts stable-ID type | Must pass only after 03 schema exists |
| MDI-C02 | Contract | Revision lineage accepts same MDI for update and distinct MDI for replacement | Must pass only after revision schema exists |

## 11. Consumer contract

- Creation proposal: uses MDI as the identity to allocate/reference and uses identity resolution for collision/existing-target checks. Behavioral dependency.
- Update proposal: requires exact MDI plus expected revision. Behavioral dependency.
- Removal proposal: requires exact MDI plus expected revision and exact target correlation. Behavioral dependency.
- Safe removal gate: consumes resolved MDI and revision-bound identity evidence; it does not allocate or redefine identity. Behavioral dependency.
- Reconciliation: compares observed object correlation against MDI/revision binding. Behavioral dependency.
- Postcondition evidence: binds the expected MDI and revision to post-action evidence. Behavioral dependency.
- Unknown ownership immutability: uses MDI resolution as one input; unresolved identity is non-permissive. Behavioral dependency.
- Revision lineage: consumes MDI as an opaque identity reference and does not own its generation. Reference dependency.
- Invalid drawing cleanup: requires resolved MDI and revision before eligibility can be considered. Behavioral dependency.

No consumer may interpret a reference-only MDI as proof of ownership or authorization.

## 12. Explicit upstream blockers and acceptance boundary

BLOCKED until the named owner publishes a usable contract:
- 03-contracts stable identifier: canonical type, namespace, serialization, validation, allocator, and collision guarantees.
- 13-drawing revision lineage: exact revision reference schema and accepted transition semantics.
- 08-chart and 07-terminal: exact target binding semantics for operations that correlate an MDI to a live native object.
- 14-safety: authorization remains separate; this contract grants no mutation permission.

The domain meaning and fail-closed rules are specified here. Wire-level type compatibility, allocation proof, integration tests, and operational acceptance are not established. This file is therefore not independently PASS-eligible.

## 13. Acceptance criteria

This contract may be accepted only when:
1. 03-contracts publishes its canonical stable-identifier schema and allocator/validator guarantees.
2. Revision lineage publishes a compatible revision reference and update/replacement transition contract.
3. All listed consumers bind the same canonical MDI type without local redefinition.
4. Positive, negative, edge, and contract tests above are implemented and pass.
5. Duplicate, unknown, stale, and invalid identifiers demonstrably block every mutation path.
6. Independent review confirms no native MT5 object identifier is treated as an MDI.
