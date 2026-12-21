# ADR-001 — Repository Port Ownership and Dependency Direction

- **Status:** PROPOSED — pending independent review and approval by the authority designated under the 01-foundation ADR policy.
- **Decision owner:** 03-contracts (generic public-contract boundary).
- **Affected domains:** 01-foundation (ADR governance), 03-contracts, 06-observation, 09-market-data, 11-intelligence, 12-analysis-tools, 13-drawing, 15-persistence, 16-application, 18-validation.
- **Scope:** Observation, Analysis, and Evidence repository boundaries covered by the repository-port ownership registry.
- **Decision date:** 2026-12-21.
- **Designated approval authority:** GitHub repository owner account `Mohammad8917`, as verified from the repository ownership control. If this account authored or materially prepared this ADR, it MUST NOT self-approve; an independent delegate must first be recorded under the 01-foundation ADR policy.
- **Approval evidence:** Not yet available. No approval event bound to this ADR revision and scope has been recorded. This proposal is not an accepted architectural decision.

## Context

The generic repository contract in 03 assigns concrete-port semantics to the consumer that declares the port, while the three repository contracts in 15 describe 15 as owner of public repository ports. This makes the public owner ambiguous and risks consumers binding directly to persistence implementation details. Source-domain payload ownership is separately established: 06 owns Observation meaning, 11 owns Analysis meaning, and evidence-producing domains own their own artifact/provenance meaning.

The application workflows in 16 coordinate observation capture/handoff, Level-Four analysis persistence, and recovery. Independent evidence review is owned by 18 and requires access to committed evidence and integrity status.

## Considered alternatives

1. **Keep 15 as owner of public ports.** Rejected: violates consumer-owned concrete-port semantics and couples consumers to the persistence domain.
2. **Move payload schemas into 15.** Rejected: transfers domain meaning to infrastructure and creates schema coupling.
3. **Let each producer own every persistence port.** Rejected: producer ownership does not necessarily match the use case that coordinates persistence; it also creates producer-specific storage dependencies.
4. **Consumer-owned ports with source-owned payload schemas and 15-owned adapters.** Proposed: preserves single ownership and dependency inversion.

## Proposed decision

1. 03 owns only technology-neutral interoperability rules and the ownership registry; it does not define concrete port methods.
2. 16 owns the ObservationPersistencePort and AnalysisPersistencePort because its application workflows coordinate those persistence use cases.
3. 16 owns the EvidenceSubmissionPort for evidence submitted by application workflows.
4. 18 owns the EvidenceReviewPort because independent evidence review is its use case and it requires committed artifact/metadata and integrity results.
5. 06 remains owner of Observation and Observation Provenance schemas/semantics. 11 remains owner of Analysis schemas/semantics. Each evidence producer remains owner of its artifact content and producer-specific provenance.
6. 15 owns only adapter implementations, opaque envelope handling, durable storage, transaction execution, persistence recovery, and integrity/retention mechanics. 15-private interfaces are not public ports.
7. Quarantine and authorized deletion remain 15-internal lifecycle operations unless a separately approved consumer use case later establishes a public command port. 14-safety owns privacy constraints; it does not become the repository-port owner.
8. The 16 Recovery workflow's checkpoint/backup boundary is separately identified as a 16-owned RecoveryCheckpointPersistencePort; 15 supplies the adapter and recovery/storage mechanics.

## Consequences

- The three 15 repository contracts must be reframed as adapter contracts.
- Consumer-owned port declarations are maintained in 16 and 18.
- Source-domain schema contracts remain authoritative and are referenced opaquely.
- Consumer workflows must stop naming 15 as the public-port owner.
- Static contract checks can verify document ownership and references, but executable import/call graph checks remain unavailable until implementation code exists.
- F-01 remains BLOCKED until independent review approves this proposal and verifies all graph layers.

## Acceptance criteria

- One owner per public port and per public operation.
- No public port is declared by 15.
- No consumer depends on a 15-private API or adapter.
- Payload schema ownership remains in 06, 11, and each evidence-producing domain.
- All four graph layers are acyclic and have the permitted direction.
- All relevant paths and branch references resolve to the owning domain.
- Repeatable static checks pass against exact branch SHAs; executable import/call checks are reported UNVERIFIED until code exists.

## Approval

- Designated authority: GitHub repository owner account `Mohammad8917`, subject to the no-self-approval rule and any valid, explicit delegation recorded under 01-foundation ADR policy.
- Required approval evidence: an explicit GitHub pull-request review with state `APPROVED`, issued by the designated authority (or valid delegate), whose review record identifies this ADR ID, exact ADR revision/blob SHA, affected scope, and target baseline. A commit, merge, ordinary comment, or implementation is not approval.
- Approval status: PENDING — no qualifying approval record is present.
- ADR status remains PROPOSED. It MUST NOT transition to ACCEPTED until the required approval evidence is independently verified.
- No implementation or F-01 closure is authorized by this proposal alone.
