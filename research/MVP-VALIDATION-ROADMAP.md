# DSMEI MVP Validation Roadmap

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
**Version:** v0.1.0 — proposed research and engineering plan  
**Horizon:** SI-2027; milestone-driven rather than calendar commitments

## 1. Purpose and research contract

The objective is to turn independent intelligence systems into qualified interaction partners, and subsequently investigate whether repeated interactions can produce reusable methods and growing organizations. An MVP is a qualified engineering seed, not a miniature implementation of every proposed capability.

This roadmap follows [Guiding Principles](GUIDING-PRINCIPLES.md), [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), and [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md). It adopts the existing R0–R4 stage assignments without renumbering claims or hypotheses. The [machine-readable registry](../registry/DSMEI-REGISTRY.json) is a candidate inventory, not an operational capability catalog. Its 206 records do not imply 206 implemented or qualified assets.

The immediate priority is a read-only interaction between two independently maintained processes with different semantic schemas. Later milestones add persistence, controlled method learning and joint organization. A simpler architecture should remain in use whenever it meets the same requirements more economically.

**Build small, qualify independently, retain selectively, and grow recursively.**

### Common milestone contract

Each milestone produces versioned code, fixtures, an independently authored oracle, baseline implementations, a run manifest, raw results, failure cases, a qualification decision and an open-residual ledger. A gate may be PASS, FAIL or INCONCLUSIVE; an unexecuted gate is NOT_ASSESSED. Passing a finite fixture is not proof of general correctness. All gates below are proposed, not reported results.

Use MET (Method Evolution and Transfer) to separate generation, isolated execution and independent verification. Use MTE (Minimal Threshold Evolution) to select a justified minimal intervention among technically qualified and authorized alternatives. Neither principle licenses automatic deployment or unbounded growth.

## 2. R0 — Reproducible Local Contracts

**Objective:** establish executable reference semantics and measurement infrastructure before distributing computation.

**Hypotheses:** DSMEI-TH-020, DSMEI-TH-021, DSMEI-TH-022.

**Deliverables:** a local test runner; three-valued decision oracle; typed subject and evidence fixtures; cost ledger; uncertainty-aware scoring reference; reproducible run manifests. Start from EX-020 and EX-005. Separate decision-only outputs from complete diagnostics.

**Experiments:** enumerate all 27 combinations of three PASS/FAIL/UNKNOWN predicates and compare exhaustive conjunction against short-circuit evaluation. Include missing values, exact thresholds, wrong units and conflicting evidence roots. Evaluate fixed-weight variance against a known covariance matrix, including perfectly correlated inputs; compare estimated covariance on independent held-out samples. Record predicate counts separately from latency, memory and maintenance overhead. Test economic break-even with measured or explicitly hypothetical cost components.

| Gate | Acceptance criterion |
|---|---|
| MVP-AT-001 | All 27 finite truth-table cases agree with the independently specified oracle; UNKNOWN is not silently converted to PASS. |
| MVP-AT-002 | Duplicate evidence roots do not increase the independent-evidence count; conflicts remain visible in diagnostic mode. |
| MVP-AT-003 | Known-covariance reference calculations agree within a preregistered numerical tolerance; diagonal approximation is identified as an assumption. |
| MVP-AT-004 | Cost ledger distinguishes measured values, analytical counts and hypothetical inputs; replay reproduces deterministic outputs. |

**Baseline:** B0 exhaustive oracle and B1 conventional short-circuit, provenance grouping and covariance-aware scoring. No comparative superiority is required for the functional gate. Any economic advantage is evaluated separately.

**Exit:** all applicable mandatory gates pass on the frozen suite. The local oracle and measurement contract become versioned dependencies of R1. Existing Markdown illustrations are starting fixtures, not automatic gate passes.

## 3. R1 — Independent-System Interaction

**Objective:** demonstrate actual cross-system localization and qualified calling, not two functions sharing one hidden schema.

**Hypotheses:** DSMEI-TH-001, DSMEI-TH-002, DSMEI-TH-003, DSMEI-TH-004, DSMEI-TH-006.

**Deliverables:** two separately launched services with independent namespaces, schema versions and local stores; authenticated read-only transport; authorized IHP projection; caller-owned perspective mapping; typed calling driver; responder admission and per-node echo; bounded calling control plane; correlation and provenance logs.

### Minimal end-to-end workload

System A owns a procurement task: travel mass at most 1400 g, price at most 100000 cents, measured runtime at least 540 minutes. System B owns device mass, charger mass, price and runtime observations under its own schema. A receives a qualified projection, proposes a mapping from travel mass to device plus charger mass, and qualifies the mapping against independently authored examples. B performs local computation and returns authorized evidence or a decision under the echo contract. Missing charger mass remains UNKNOWN unless an independent decisive failure already determines the decision. No private store or implicit shared schema is accessible to A.

Use EX-001 through EX-004 and EX-006 as starting fixtures. Introduce a third unseen schema only after the initial two-system contract is stable. Direct calling is preferred when the mapping is qualified; uncertain discovery uses bounded Mountain-Echo with explicit stopping and residual reporting.

| Gate | Acceptance criterion |
|---|---|
| MVP-AT-005 | Independent processes exchange authenticated, versioned IHP projections; malformed, unauthorized or incompatible profiles are rejected. |
| MVP-AT-006 | Caller-owned mapping produces oracle-equivalent decisions on frozen boundary, missing-data and ambiguity cases; physical translation placement is recorded separately. |
| MVP-AT-007 | Wrong correlation, subject, unit, semantic version or disclosure scope cannot enter the accepted echo set. |
| MVP-AT-008 | Timeout, transport failure, NOT_UNDERSTOOD and NOT_AUTHORIZED remain distinguishable from a qualified negative echo. |
| MVP-AT-009 | Bounded discovery terminates under deadline, work and fan-out budgets and preserves unresolved residuals. |
| MVP-AT-010 | Read-only interaction cannot mutate remote state; execution and disclosure permissions are checked separately. |

**Comparisons:** typed RPC with manually authored adapters; conventional service discovery and schema matching; caller-owned versus responder-owned mapping under matched information budgets. Cross mapping responsibility with physical placement as separate experimental factors. Measure semantic error, translation reuse, disclosure, communication, latency and profile maintenance.

**Exit:** qualified read-only interaction works across independent process restarts. Authentication, permission and failure tests pass. No claims of autonomous semantic learning or language emergence follow from this milestone.

## 4. R2 — Incremental Intelligence Maintenance

**Objective:** retain qualified intelligence across changes without silently reusing stale or unauthorized assets.

**Hypotheses:** DSMEI-TH-005, DSMEI-TH-007, DSMEI-TH-015, DSMEI-TH-017, DSMEI-TH-023.

**Deliverables:** persistent operational registry distinct from candidate records; typed IDG edges; immutable revisions and dependency snapshots; delta journal; conservative impact localization; selective recall; legacy algorithm adapters; mutual matching graph; integrated benchmark harness. Begin with a simple indexed dispatch baseline before adding Differential Trees. Test boundary coverage and maintenance costs before qualifying a tree as a replacement.

### Controlled delta program

| Delta | Expected responsibility |
|---|---|
| Semantic | Review affected mapping and consuming contracts. |
| Evidence | Update the affected evidence leaf and dependent decisions. |
| Capability | Reassess routing and applicability. |
| Resource | Reassess feasibility without automatically invalidating semantics. |
| Authority | Block affected operations; preserve authorized historical evidence. |
| Metadata | Avoid semantic requalification when the changed projection is proven irrelevant. |

Unknown selectors require conservative review. Reconcile missed, duplicated and out-of-order events against authoritative versions. Lineage is not an executable dependency. A graph traversal provides an impact candidate set, not proof that every reached asset changed.

| Gate | Acceptance criterion |
|---|---|
| MVP-AT-011 | Persistent records survive restart; duplicate events are idempotent and version gaps trigger reconciliation. |
| MVP-AT-012 | Across the frozen delta suite, no actually affected asset identified by the full oracle is omitted from required review. |
| MVP-AT-013 | Stale or revoked assets cannot be admitted; unrelated qualified assets remain eligible when their dependencies and authority are unchanged. |
| MVP-AT-014 | Refactored legacy methods preserve independently specified behavior, including failures and boundary cases. |
| MVP-AT-015 | Mutual matching requires both directional qualifications; the resulting graph is not treated as a global allocation or commitment. |
| MVP-AT-016 | Indexed and Differential Tree localization are compared against exhaustive search; boundary misses block qualification. |

**Comparisons:** full rebuild, conventional incremental cache, versioned build graph, indexed join and typed workflow. Include EX-005, EX-007, EX-015, EX-017 and EX-020. Record false invalidation, missed impact, predicate counts, wall time, index construction, storage, verification and recovery cost. Do not claim a speedup from reachability complexity alone.

**Exit:** persistent scoped qualification and delta maintenance pass the independent oracle suite. Selective reuse is allowed only with current dependencies, authority and lifecycle. A conventional implementation may be retained if it is equally effective or cheaper.

## 5. R3 — Hybrid Method Learning

**Objective:** investigate whether qualified interactions can produce reusable new methods, semantic mappings and responsibility assignments.

**Hypotheses:** DSMEI-TH-008, DSMEI-TH-009, DSMEI-TH-010, DSMEI-TH-011, DSMEI-TH-013, DSMEI-TH-014, DSMEI-TH-016.

**Deliverables:** isolated candidate generator and executor; independent verifier; explicit mapping and method registry; optional ANN or Transformer proposal service; authorized training and retention ledger; semantic residual queue; calling-path candidates; responsibility-discovery experiment harness.

### Four intelligence flows

- F1: explicit-to-implicit distillation from qualified examples.
- F2: implicit-to-explicit extraction of candidate mappings or methods.
- F3: explicit qualification of implicit proposals.
- F4: implicit guidance of explicit structure growth.

F1 and F2 are transfer mechanisms; F3 and F4 are assistance mechanisms. Agreement between models trained from common evidence is not independent verification. Separate held-out instances, held-out semantic classes and held-out partners. Do not expose target labels or semantic class identifiers that trivially encode the desired answer. Freeze the independent oracle before learning.

### Responsibility discovery

Register a repeated semantic mismatch, duplicated computation, verification bottleneck or unowned residual as an Intelligence Responsibility Residual. Compare local repair, reuse, responsibility reallocation, secondary structure extraction and deferral. Select the smallest justified intervention under MTE after correctness, authority and economic gates. Record rejected candidates as well as retained ones.

| Gate | Acceptance criterion |
|---|---|
| MVP-AT-017 | Candidate generation, execution and verification have separately auditable roles and evidence dependencies. |
| MVP-AT-018 | Unqualified, stale or unauthorized proposals cannot enter active execution or retention. |
| MVP-AT-019 | Explicit-only, implicit-only, conventional hybrid and DSMEI hybrid arms use matched information and compute budgets; all four flows can be ablated. |
| MVP-AT-020 | Held-out semantic classes and partners are tested separately from held-out instances; leakage checks pass. |
| MVP-AT-021 | Protocol or vocabulary changes are versioned and independently qualified; unresolved meanings remain unresolved. |
| MVP-AT-022 | Responsibility extraction or method retention includes a recorded counterfactual baseline, lifecycle cost and regression result. |

**Comparisons:** conventional schema learning, rule extraction, retrieval-augmented tool agents, workflow reuse, continual learning and neuro-symbolic systems. Start with EX-008 through EX-011, EX-013, EX-014 and EX-016. Measure qualified coverage, false admission, calibration, learning curves, extraction fidelity, verification burden and total lifecycle cost. A hand-authored extraction demonstration is not autonomous method learning.

**Exit:** the learning pipeline is reproducible and safe within its declared scope. Comparative hypotheses receive separate supported, refuted or inconclusive outcomes. A negative result may qualify the experimental infrastructure but does not qualify the proposed learning advantage. R4 may use only methods independently qualified for its actual tasks.

## 6. R4 — Recursive Collective Learning

**Objective:** test whether qualified interactions and retained cooperation methods improve future collective capability under changing partners, resources and permissions.

**Hypotheses:** DSMEI-TH-012, DSMEI-TH-018, DSMEI-TH-019.

**Deliverables:** at least three independently maintained systems; joint contracts; recursive composite IHP; resource allocation and reservation interface; bounded delegation; cooperation-method registry; longitudinal evaluation harness; conditional inheritance and revocation tests.

Begin with read-only allocation proposals. Add simulated commitments, then real commitments only in an isolated authorized environment with atomic reservation or a specified compensation protocol. Never treat a feasible plan as an actual reservation. Expand nested composites to canonical resource identities to detect shared capacity and cycles. Qualification of individual nodes and edges is necessary but insufficient for joint qualification.

| Gate | Acceptance criterion |
|---|---|
| MVP-AT-023 | Composite qualification checks joint contracts, resource identity, delegation scope, cycle and work limits. |
| MVP-AT-024 | Allocation agrees with an independent exhaustive oracle on small fixtures; concurrent reservation tests prevent overcommitment before commitment capability is admitted. |
| MVP-AT-025 | Authority withdrawal blocks affected future operations and retention; historical external effects are not assumed reversible. |
| MVP-AT-026 | Mother–child inheritance preserves only verified applicable contracts; lineage alone grants no execution or disclosure rights. |
| MVP-AT-027 | Frozen future-episode evaluation distinguishes retained cooperation learning from repeated successful execution and additional compute. |
| MVP-AT-028 | Joint failure, partner departure and resource changes produce bounded recovery or explicit unresolved residuals. |

**Comparisons:** constraint solver, static orchestration, tuned workflow reuse, adaptive multi-agent routing and conventional shared learning. Use EX-012, EX-018 and EX-019. Track realized task utility, unmet demand, resource utilization, coordination cost, qualified methods retained, transfer failures and long-horizon maintenance. Report individual and collective objectives separately where incentives conflict.

**Exit:** joint contracts and the longitudinal experiment protocol are independently qualified. Claims of collective learning require measured future-episode improvement attributable to retained learning, not merely successful cooperation. BUSI is a related research home for deeper partner and organization intelligence; DSMEI retains responsibility for qualified interaction and its evolution interfaces.

## 7. Cross-stage experimental governance

### Lifecycle and admission

Candidate → isolated → qualified → active is a proposed lifecycle, not an automatic progression. Suspension, rejection and retirement remain available. Evidence maturity, qualification outcome and lifecycle are independent. Operational admission requires matching scope and revision, fresh dependencies, operation-specific authority, active lifecycle and resource feasibility. Mandatory gates are noncompensatory. Training, transfer, retention, execution and disclosure grants must be distinguished.

### Cost and comparative decision

For equal quality and scope, compare total lifecycle cost: construction, execution, communication, verification, maintenance and recovery. In the simplified constant-cost case, net benefit is N(d − h) − B − M, where N is reuse count, d and h are baseline and candidate per-use costs, B is additional construction cost and M is additional maintenance cost. Positive benefit is conditional on these assumptions. Report sensitivity to reuse frequency and drift. Use the B0–B4 comparison roles defined in the baseline document, not an assumed ranking.

Before experiments, freeze primary metrics, practical effect margins, sample units, sample sizes, analysis method, stopping rules and treatment of failures. Report uncertainty intervals and all mandatory violations. Functional gates may pass even if comparative advantage is refuted; do not promote the comparative claim in that case. An inconclusive mandatory gate blocks dependent operational advancement.

### Run manifest and evidence ledger

Record run ID, hypothesis and claim IDs, code commit, data digest, environment, baseline revisions, task contract, IHP and dependency versions, authority scope, seeds, budget, raw counters, oracle identity, evidence roots, results, failures and analysis code. Record generator, executor and verifier roles. Preserve authorized negative evidence. Independent replication and new workloads are required before broader claims.

## 8. Traceability and implementation organization

The following is a proposed implementation layout, not a report of existing code:

```text
implementation/
  contracts/       # versioned semantic and interaction contracts
  services/        # independent caller and responder processes
  localization/    # adapters, indexes, differential dispatch
  registry/        # operational records, separate from candidate inventory
  dependency/      # typed IDG and delta reconciliation
  learning/        # isolated proposal and verification pipelines
  orchestration/   # joint contracts, delegation and allocation
  tests/           # independent oracles and mandatory gates
  benchmarks/      # baseline arms, workload manifests and analysis
  evidence/        # authorized run records and qualification decisions
```

Use SPEC-001 as the architectural contract and SPEC-018 as the governance contract. R1 primarily implements SPEC-002 through SPEC-010; R2 adds SPEC-011 and dependency-aware maintenance; R3 adds SPEC-012 through SPEC-015 and SPEC-017; R4 adds SPEC-016 and joint governance. These are implementation priorities, not exclusive ownership of specifications. Each stage must use the applicable earlier contracts.

| Stage | Assigned hypotheses | Count | Proposed gates |
|---|---|---:|---|
| R0 | TH-020, TH-021, TH-022 | 3 | MVP-AT-001–004 |
| R1 | TH-001, TH-002, TH-003, TH-004, TH-006 | 5 | MVP-AT-005–010 |
| R2 | TH-005, TH-007, TH-015, TH-017, TH-023 | 5 | MVP-AT-011–016 |
| R3 | TH-008, TH-009, TH-010, TH-011, TH-013, TH-014, TH-016 | 7 | MVP-AT-017–022 |
| R4 | TH-012, TH-018, TH-019 | 3 | MVP-AT-023–028 |

### Source fixtures and contracts

- [SPEC-001-DSMEI-Reference-Architecture](../specs/SPEC-001-DSMEI-Reference-Architecture.md)
- [SPEC-002-Independent-System-and-Subject-Model](../specs/SPEC-002-Independent-System-and-Subject-Model.md)
- [SPEC-003-Seed-Delta-and-Residual-Interface](../specs/SPEC-003-Seed-Delta-and-Residual-Interface.md)
- [SPEC-004-Intelligence-Handshaking-Profile](../specs/SPEC-004-Intelligence-Handshaking-Profile.md)
- [SPEC-005-Caller-Side-Perspective-Mapping-and-Translation-Interface](../specs/SPEC-005-Caller-Side-Perspective-Mapping-and-Translation-Interface.md)
- [SPEC-006-Generalized-Calling-Driver-Interface](../specs/SPEC-006-Generalized-Calling-Driver-Interface.md)
- [SPEC-007-Calling-Control-Plane-and-Adaptive-Dispatch](../specs/SPEC-007-Calling-Control-Plane-and-Adaptive-Dispatch.md)
- [SPEC-008-Per-Node-Echo-Intelligence-and-Response-Qualification](../specs/SPEC-008-Per-Node-Echo-Intelligence-and-Response-Qualification.md)
- [SPEC-009-Echo-Integration-Grouping-and-Residual-Localization](../specs/SPEC-009-Echo-Integration-Grouping-and-Residual-Localization.md)
- [SPEC-010-In-Situ-Computation-and-Three-Site-Intelligence-Growth](../specs/SPEC-010-In-Situ-Computation-and-Three-Site-Intelligence-Growth.md)
- [SPEC-011-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Interface](../specs/SPEC-011-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Interface.md)
- [SPEC-012-Interaction-Driven-Language-Growth-and-Semantic-Qualification](../specs/SPEC-012-Interaction-Driven-Language-Growth-and-Semantic-Qualification.md)
- [SPEC-013-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths](../specs/SPEC-013-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths.md)
- [SPEC-014-Growing-Interaction-Protocol-and-Intelligence-Interoperability](../specs/SPEC-014-Growing-Interaction-Protocol-and-Intelligence-Interoperability.md)
- [SPEC-015-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation](../specs/SPEC-015-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation.md)
- [SPEC-016-Recursive-Multi-System-Composition-and-Intelligence-Orchestration](../specs/SPEC-016-Recursive-Multi-System-Composition-and-Intelligence-Orchestration.md)
- [SPEC-017-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution](../specs/SPEC-017-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution.md)
- [SPEC-018-Integrated-Validation-Governance-and-Evolution-Control](../specs/SPEC-018-Integrated-Validation-Governance-and-Evolution-Control.md)
- [EX-001-Minimal-Dual-System-Mountain-Echo-Lab](../examples/EX-001-Minimal-Dual-System-Mountain-Echo-Lab.md)
- [EX-002-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking-Lab](../examples/EX-002-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking-Lab.md)
- [EX-003-Generalized-Calling-Driver-and-Adaptive-Dispatch-Lab](../examples/EX-003-Generalized-Calling-Driver-and-Adaptive-Dispatch-Lab.md)
- [EX-004-Per-Node-Echo-Intelligence-and-Response-Qualification-Lab](../examples/EX-004-Per-Node-Echo-Intelligence-and-Response-Qualification-Lab.md)
- [EX-005-Echo-Integration-Grouping-and-Residual-Localization-Lab](../examples/EX-005-Echo-Integration-Grouping-and-Residual-Localization-Lab.md)
- [EX-006-In-Situ-Computation-and-Three-Site-Intelligence-Growth-Lab](../examples/EX-006-In-Situ-Computation-and-Three-Site-Intelligence-Growth-Lab.md)
- [EX-007-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Lab](../examples/EX-007-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Lab.md)
- [EX-008-Interaction-Driven-Language-Growth-and-Semantic-Qualification-Lab](../examples/EX-008-Interaction-Driven-Language-Growth-and-Semantic-Qualification-Lab.md)
- [EX-009-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths-Lab](../examples/EX-009-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths-Lab.md)
- [EX-010-Growing-Interaction-Protocol-and-Intelligence-Interoperability-Lab](../examples/EX-010-Growing-Interaction-Protocol-and-Intelligence-Interoperability-Lab.md)
- [EX-011-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation-Lab](../examples/EX-011-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation-Lab.md)
- [EX-012-Recursive-Multi-System-Composition-and-Intelligence-Orchestration-Lab](../examples/EX-012-Recursive-Multi-System-Composition-and-Intelligence-Orchestration-Lab.md)
- [EX-013-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution-Lab](../examples/EX-013-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution-Lab.md)
- [EX-014-Integrated-Validation-Governance-and-Evolution-Control-Lab](../examples/EX-014-Integrated-Validation-Governance-and-Evolution-Control-Lab.md)
- [EX-015-End-to-End-DSMEI-Integrated-MVP-Lab](../examples/EX-015-End-to-End-DSMEI-Integrated-MVP-Lab.md)
- [EX-016-Cross-Domain-DSMEI-Application-and-Algorithm-Refactoring-Lab](../examples/EX-016-Cross-Domain-DSMEI-Application-and-Algorithm-Refactoring-Lab.md)
- [EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab](../examples/EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab.md)
- [EX-018-Multi-System-Competition-Cooperation-and-Collective-Intelligence-Lab](../examples/EX-018-Multi-System-Competition-Cooperation-and-Collective-Intelligence-Lab.md)
- [EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab](../examples/EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md)
- [EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md)

## 9. Open residuals and relay priorities

The critical path is R0 → R1 → R2, followed by independently qualified R3 and R4 capabilities. Research branches can run in parallel using isolated fixtures, but must not claim integrated readiness before their dependencies pass. No fixed calendar dates or staffing estimates are asserted. Initial relay priorities are independent-process interaction, semantic qualification, durable dependency maintenance, unseen semantic transfer and joint commitment. A failed gate should produce a stable residual record containing the failing contract, counterexample, affected scope, owner, candidate intervention and re-test requirement.

The roadmap does not establish autonomous language emergence, general superiority, autonomous organization evolution or production-grade distributed security. Existing local examples are research seeds. The next document, `OPEN-RESIDUALS-AND-RELAY.md`, should organize unresolved responsibilities and independent research entry points rather than expanding the core architecture indiscriminately.

**One primary research home, multiple qualified research links.**
