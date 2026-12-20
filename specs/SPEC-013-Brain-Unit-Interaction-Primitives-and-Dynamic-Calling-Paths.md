# SPEC-013 — Brain Unit Interaction Primitives and Dynamic Calling Paths

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; not an experimentally validated implementation.

## 1. Purpose and scope

This specification defines the interaction primitives through which independent Brain Units discover, execute, qualify, retain, and evolve calling paths. A calling path is a learnable method of organizing intelligence responsibilities, not merely a trace of messages or a fixed workflow. The intended transition is from temporary cooperation to qualified reusable cooperation and, where justified, a Flow Intelligence Unit (FIU).

DSMEI owns the interaction and path qualification contract. FIU research owns the deeper representation and genealogy of reusable flow intelligence. Brain Unit Society Intelligence (BUSI) owns the broader study of partner intelligence, collective learning, and organizational evolution. These boundaries permit cross-project reuse without requiring a single centralized architecture.

The terms MUST, SHOULD, and MAY express requirements, recommendations, and permitted alternatives within this proposed specification.

## 2. Dependencies

- [SPEC-001 — DSMEI Reference Architecture](SPEC-001-DSMEI-Reference-Architecture.md)
- [SPEC-003 — Seed, Delta, and Residual Interface](SPEC-003-Seed-Delta-and-Residual-Interface.md)
- [SPEC-004 — Intelligence Handshaking Profile](SPEC-004-Intelligence-Handshaking-Profile.md)
- [SPEC-005 — Caller-Side Perspective Mapping](SPEC-005-Caller-Side-Perspective-Mapping-and-Translation-Interface.md)
- [SPEC-006 — Generalized Calling Driver Interface](SPEC-006-Generalized-Calling-Driver-Interface.md)
- [SPEC-007 — Calling Control Plane](SPEC-007-Calling-Control-Plane-and-Adaptive-Dispatch.md)
- [SPEC-008 — Per-Node Echo Intelligence](SPEC-008-Per-Node-Echo-Intelligence-and-Response-Qualification.md)
- [SPEC-009 — Echo Integration](SPEC-009-Echo-Integration-Grouping-and-Residual-Localization.md)
- [SPEC-010 — Three-Site Intelligence Growth](SPEC-010-In-Situ-Computation-and-Three-Site-Intelligence-Growth.md)
- [SPEC-011 — Intelligence-Ready Asset Interface](SPEC-011-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Interface.md)
- [SPEC-012 — Semantic Qualification](SPEC-012-Interaction-Driven-Language-Growth-and-Semantic-Qualification.md)

## 3. Brain Unit model

A Brain Unit is an independently governed intelligence responsibility with a qualified interaction interface. It may be an agent, algorithm adapter, service, structural computation unit, or composite FIU. It need not be a language model or possess human-like cognition.

A unit MUST retain authority over admission, local method execution, resource use, and disclosure. Caller and responder are temporary roles. A responder may become a caller for a subordinate responsibility, subject to delegated authorization and remaining budget. This does not transfer ownership of its internal intelligence to the initiating unit.

## 4. Interaction primitives beyond prompts

| Primitive | Responsibility |
|---|---|
| HANDSHAKE | Obtain an authorized, versioned capability projection |
| CALL | Activate a qualified responsibility using a generalized driver |
| ECHO | Return qualified evidence, status, and residuals |
| GROUP | Align and organize multiple echoes |
| CLARIFY | Resolve semantic or perspective ambiguity |
| RECALL | Initiate a bounded residual-driven follow-up |
| DELEGATE | Request a subordinate responsibility within granted authority |
| QUALIFY | Evaluate evidence, applicability, or a candidate path |
| RETAIN | Preserve an authorized, qualified reusable asset |
| REVOKE | Withdraw permission or invalidate a dependency |

These are logical operations, not a frozen transport protocol. GROUP and QUALIFY may be local computations rather than network messages. RETAIN does not imply permission to share. REVOKE must be enforceable at the owning system; downstream copies require explicit retention and revocation policies.

Language prompts are one driver representation. CCC, UTN, SQL, event sequences, residuals, method references, and composite drivers may activate the same primitive when qualified. Executable content MUST be treated as untrusted until admitted under local policy.

## 5. Bidirectional and multidirectional interaction

In bidirectional interaction, A calls B and B returns an echo. B may independently call A to resolve a missing constraint or request a qualified capability. A reverse call is a distinct interaction with its own authority, correlation identifier, and budget; it is not implicit permission granted by the original call.

Multidirectional interaction extends this model to several independent units. A caller MAY group candidate partners by perspective, use a qualified direct call, or conduct bounded Mountain-Echo discovery. Broadcasting to every unit is not the default. Each caller owns its task-level perspective selection and mapping, even when translation execution is delegated.

## 6. Dynamic calling path representation

Define a path candidate as a typed directed graph:

$$P=(N,E,C,Q,B,V)$$

Here N contains responsibility-bearing nodes, E contains typed interaction and dependency edges, C contains task context and constraints, Q contains applicability and qualification conditions, B contains resource bounds, and V contains versioned evidence and dependencies.

A path may contain branches, parallel calls, joins, or bounded iterations. It is not necessarily a linear sequence. Distinguish the proposed graph, the actual execution trace, and the retained method graph. A trace alone does not establish applicability to a future task.

Edges SHOULD identify driver and echo contracts, required semantic mappings, dependency type, and authorization scope. Nodes SHOULD identify responsibilities rather than hard-code a provider when qualified substitution is possible.

## 7. Logical interface example

The following synthetic candidate illustrates a bounded path. Field names are proposed logical contracts, not a normative wire schema.

```json
{
  "path_id": "path-laptop-01",
  "version": 1,
  "status": "CANDIDATE",
  "seed_ref": "seed-laptop-01",
  "nodes": [
    {"id": "A", "responsibility": "constraint_integration"},
    {"id": "B", "responsibility": "catalog_localization"},
    {"id": "C", "responsibility": "battery_evidence"}
  ],
  "edges": [
    {"from": "A", "to": "B", "primitive": "CALL", "driver_ref": "d1"},
    {"from": "B", "to": "A", "primitive": "ECHO"},
    {"from": "A", "to": "C", "primitive": "RECALL", "guard": "battery_unknown"},
    {"from": "C", "to": "A", "primitive": "ECHO"}
  ],
  "dependencies": ["ihp-B@3", "ihp-C@2", "mapping-battery@1"],
  "budget": {"max_calls": 4, "max_depth": 2, "max_rounds": 2},
  "qualification": {"state": "PENDING", "evidence_refs": []},
  "retention_scope": "caller_local"
}
```

Budget units and deadline semantics MUST be defined by the implementation. An execution MUST record actual resource consumption and preserve unresolved residuals.

## 8. Discovery and adaptive dispatch

The control plane SHOULD first locate a retained path whose applicability, dependencies, and permissions remain valid. Otherwise it generates candidates from local methods, partner profiles, explicit differential trees, or qualified neural proposals. Candidate generation is separate from execution and verification.

Discovery SHOULD progressively narrow the search using task constraints and multi-perspective localization. A candidate that fails a hard constraint may be excluded only when the exclusion evidence is qualified. Unknown capability must not be confused with negative capability.

```mermaid
flowchart TD
 A[Seed and constraints] --> B[Locate reusable path]
 B --> C{Qualified path available?}
 C -->|Yes| D[Execute within budget]
 C -->|No| E[Bounded Mountain-Echo discovery]
 E --> F[Generate candidate graph]
 F --> D
 D --> G[Integrate echoes and residuals]
 G --> H{Further calling justified?}
 H -->|Yes| E
 H -->|No| I[Verify outcome and path]
 I --> J{Retention justified?}
 J -->|Yes| K[Retain path or propose FIU]
 J -->|No| L[Preserve authorized residuals]
```

## 9. Distributed control and recursion

The initiating caller owns the overall task budget and termination decision. Each participating unit owns local admission and execution decisions. Delegation MUST allocate a bounded portion of the parent budget rather than create new unrestricted resources.

Implementations MUST enforce depth, call count, deadline, and cancellation constraints. Correlation identifiers and idempotency keys SHOULD prevent duplicate side effects. Repeated responsibility-context pairs SHOULD trigger cycle detection; explicitly qualified iterative algorithms may repeat under a finite iteration limit. A cancellation request is not proof that a remote side effect was reversed.

The MVP SHOULD use read-only interactions. Side-effecting methods require separate authorization, compensation policies, and outcome verification.

## 10. Path qualification and lifecycle

Suggested states are CANDIDATE, EXECUTED, QUALIFIED, RETAINED, SUSPENDED, and RETIRED. Execution success alone MUST NOT promote a path to QUALIFIED. Verification should assess task correctness, evidence provenance, semantic alignment, dependency validity, authorization, cost, and robustness under declared variations.

Qualification is scoped to a task family, version, environment, and acceptance criteria. A qualified path can become stale. Profile Delta, method changes, revoked permission, or semantic drift MUST trigger dependency-aware review before reuse. Failed candidates and rejected branches may be retained only where policy permits, with their failure context preserved.

## 11. From temporary paths to FIUs

A temporary organization becomes a reusable path when its responsibilities and dependencies can be represented and independently verified. A reusable path MAY become an FIU candidate when it exposes a coherent input/output contract, applicability conditions, internal orchestration, evidence requirements, and governance.

An FIU is not merely a renamed successful trace. Its external responsibility MUST be qualified separately from its internal components. A parent FIU may call child FIUs, preserving lineage and version dependencies. Internal replacement requires regression qualification at the parent boundary. The system SHOULD prefer the simplest adequate path, including a single qualified unit.

## 12. Calling path method learning

Path learning separates generation, execution, and verification. Learnable objects include node selection, perspective ordering, driver generation, edge selection, grouping strategy, stopping rules, and responsibility allocation. The learning system MAY propose adding, replacing, merging, or removing nodes and edges.

Explicit differential-tree dispatch can retain qualified local path methods. Offline ANN or Transformer learning may propose candidates from authorized outcome-linked histories. Neural confidence is not path qualification. Candidate methods extracted from implicit models require independent testing, and agreement between models trained on shared evidence is not independent corroboration.

## 13. Three-site growth and governance

Site A retains caller-side partner mappings, dispatch methods, and path candidates. Site B retains responder-side local execution and qualification improvements. Site X may retain jointly qualified semantic contracts and cooperation methods under explicit shared governance. Site X is logical, not necessarily a separate server.

A retained path MUST NOT expose private methods, raw data, or credentials merely because it references a participant. Profile access, execution authority, evidence disclosure, retention, and redistribution are distinct permissions. Revocation and expiry must be checked at reuse time. Shared learning is conditional on consent and verification, not automatic centralization.

## 14. Computational economy

For N expected comparable future executions, a candidate reuse strategy may be economically justified when:

$$N(C_{explore}-C_{reuse})>C_{build}+C_{maintain}$$

All costs must use consistent units and include relevant mapping, verification, communication, and maintenance overhead. N is an estimate, not a guarantee. Correctness, authorization, and risk constraints remain independent gates. If reuse is slower or more fragile than direct execution, simplification or retirement may be preferable.

## 15. Bottom-up example

A buyer unit A seeks a laptop below $1,000, no heavier than 1.4 kg, with at least nine hours of battery life. Catalog unit B returns synthetic candidates P1 ($950, 1.2 kg, 10 h), P2 ($800, 1.7 kg, 14 h), and P3 ($850, 1.3 kg, battery unknown). A excludes P2 on qualified weight evidence, conditionally accepts P1, and preserves P3's battery residual.

A discovers evidence unit C through an authorized profile and maps the battery perspective, including workload and measurement conditions. If C supplies a compatible hypothetical 11-hour result for P3, A may qualify P3 after checking provenance and comparability. Otherwise P3 remains unresolved. A retains a conditional catalog-to-evidence path only after testing it against other cases, including incompatible battery tests and absent evidence. B and C retain their own local improvements; no private catalog or test database need be transferred.

## 16. MVP acceptance tests

All tests below are proposed and unexecuted.

| ID | Test | Expected result |
|---|---|---|
| T01 | Qualified direct path | Avoid unnecessary discovery |
| T02 | Unknown partner capability | Preserve uncertainty and bound discovery |
| T03 | Reverse call | Require distinct authorization |
| T04 | Delegated budget | Never exceed parent allocation |
| T05 | Cyclic calls | Detect or terminate within limits |
| T06 | Duplicate call | Respect idempotency contract |
| T07 | Partial echo | Preserve directional residual |
| T08 | Conflicting evidence | Do not silently merge incompatible claims |
| T09 | Successful single trace | Do not automatically qualify a method |
| T10 | Profile version change | Revalidate affected dependencies |
| T11 | Revoked authorization | Block affected reuse |
| T12 | FIU promotion | Verify external contract and lineage |
| T13 | Simpler equivalent path | Prefer it when qualified and cheaper |
| T14 | Neural candidate | Require independent qualification |
| T15 | Budget exhaustion | Stop with explicit open residuals |

Compare against a fixed workflow, direct API dispatch, and bounded discovery without path retention on identical task sets. Measure correctness, coverage, unresolved residuals, calls, latency, resource consumption, and maintenance cost. Include held-out task variations and report failures, not only successful traces.

## 17. Open residuals and research direction

Open questions include graph generalization, reliable partner substitution, distributed verification, concurrent budget accounting, path equivalence, and the economics of long-lived cooperation. The initial MVP should use explicit graphs and deterministic guards before introducing learned orchestration. No autonomous organizational superiority or open-ended growth is claimed as demonstrated.

**Guiding principle:** Discover cooperation through qualified interaction; retain cooperation as a method only after verification; evolve cooperation without surrendering the autonomy of its participants.
