# Repository Port Ownership — F-01 Acceptance Cases

**Scope:** F-01 only. These are deterministic architecture/document checks, not executable implementation tests. Each run must record the exact branch HEADs, file paths, and Blob SHAs inspected.

| ID | Check | Required evidence | Pass condition |
|---|---|---|---|
| F01-OWN-01 | Unique public-port owner | 03 ownership registry and each consumer-owned port header | Every public port/operation has exactly one owner; no row assigns 15 as public owner. |
| F01-OWN-02 | 15 adapter-only boundary | Three 15 repository adapter contracts | Each declares PUBLIC_INTERFACES=NONE and names only its 16/18 consumer-owned port bindings. |
| F01-PAY-01 | Payload-schema ownership | 06 provenance contracts; 11 analysis contracts; producer evidence contracts | 06 owns Observation meaning; 11 owns Analysis meaning; evidence producers own artifact/provenance meaning; 15 stores opaque envelopes. |
| F01-DEP-01 | Consumer dependency direction | 16 workflows; 18 independent review; consumer-owned port files | Consumers invoke owner-domain ports and do not name/import 15-private APIs or adapters. |
| F01-DEP-02 | Adapter direction | 15 adapter contracts and port declarations | 15 implements the port; no adapter-to-consumer implementation dependency is declared. |
| F01-GRAPH-01 | Ownership graph | Registry plus port/adapter owner headers | Each public port has one owner and one implementer; no ownership cycle. |
| F01-GRAPH-02 | Import graph | Executable source tree and import graph | Acyclic consumer → public port → adapter → storage direction. If no executable source exists, mark UNVERIFIED, never PASS. |
| F01-GRAPH-03 | Call graph | Executable call graph/runtime trace | Calls cross only the public port; no direct consumer-to-adapter call. If no executable source exists, mark UNVERIFIED. |
| F01-GRAPH-04 | Payload flow | Source schema contracts, workflow contracts, adapter contracts | Source-owned payload meaning flows opaquely through consumer port to 15; no semantic ownership transfer. |
| F01-REF-01 | Reference integrity | Exact paths and owner branch trees | Every referenced public port/adapter/schema path exists in the corresponding owner branch tree. |
| F01-CONS-01 | Consumer alignment | 16 observation/analysis/recovery workflows and 18 evidence review | Workflow dependencies point to 16/18-owned ports, not 15 repository contracts as public APIs. |
| F01-COMP-01 | Cross-contract consistency | 03 registry, 15 adapters, 16/18 ports, affected consumer workflows | Owner, implementer, payload owner, and dependency direction agree in every affected contract. |

## Repeatable execution protocol

1. Resolve the exact branch HEAD for every affected owner branch.
2. Fetch every listed file at that branch SHA and record its Blob SHA.
3. Parse the registry and verify unique owner assignments.
4. Verify all referenced paths exist in the corresponding owner branch tree.
5. Search all affected consumer contracts for direct references to 15-private adapters, repository classes, storage paths, or backend types.
6. Inspect executable import/call graphs if source code exists. If it does not, record the graph checks as UNVERIFIED.
7. Retain the full assertion output and input SHA manifest. A prose statement that tests passed is not evidence.

## Current execution status

NOT_EXECUTED. The presence of these acceptance cases is not test execution evidence. No PASS is granted by this file.
