# DSMEI — Comparative Advantages and Limitations

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
**Version:** v0.1.0 | Research synthesis | Proposed architecture, not a validated general-purpose system

## 1. Research position

DSMEI investigates how independently maintained intelligence systems can discover, qualify, invoke and improve their interactions without requiring identical internal representations or a common learning substrate. Its central proposition is organizational: existing algorithms can become intelligence-ready assets, and their cooperation, interfaces, responsibilities and methods can themselves become objects of learning.

The proposition does not establish priority over existing distributed computing, multi-agent systems, semantic mediation, database optimization, workflow orchestration or continual learning. Many constituent mechanisms already exist. The research question is whether their particular integration and evidence-governed evolution yield additional benefits under realistic constraints. A strong conventional composition may reproduce the same behavior and may be preferable.

This synthesis complements [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) and [Testable Hypotheses](TESTABLE-HYPOTHESES.md). It does not promote any claim's evidence status.

## 2. Three evidence levels

| Level | Meaning | Permitted interpretation |
|---|---|---|
| I — Conditional formal property | A mathematical or logical result under stated assumptions | Valid within those assumptions; not a system-wide performance result |
| II — Illustrated engineering property | A finite synthetic example or local executable fixture | Demonstrates a mechanism in that fixture; not external validity |
| III — Hypothesized comparative advantage | An architectural or evolutionary proposition | Requires controlled comparison against strong alternatives |

These levels classify evidence, not architectural maturity or operational authorization. A formal result may be irrelevant to a deployed workload; an illustrated property may be shared by a conventional implementation. An untested proposition may be important without being established. Negative and inconclusive findings remain research assets.

## 3. Conditional formal foundations

### 3.1 Decision-only short circuit (CL-020)

For pure predicates evaluated against one consistent snapshot under the specified three-valued conjunction semantics, a definitive FAIL permits termination without evaluating remaining predicates. If no FAIL occurs, an UNKNOWN must not be converted into PASS. The decision can equal exhaustive evaluation while the diagnostic record differs. Side effects, changing snapshots, mandatory audit observations and authorization checks require separate treatment. This is a conventional logical property, not a DSMEI-exclusive advantage.

### 3.2 Lifecycle economy (CL-021)

For N comparable uses, baseline per-use cost d, candidate per-use cost h, incremental build cost B and maintenance cost M, the candidate has positive net benefit only if N(d-h) > B+M. The simplified model assumes comparable quality and a common cost unit. Variable workloads require summing realized costs, including exploration, communication, training, verification, recovery and retirement. If d <= h and incremental fixed costs are nonnegative, this model supplies no positive break-even point. Safety and authority cannot be purchased by a favorable cost result.

### 3.3 Correlated evidence (CL-022)

For fixed weights w and random metric vector X with finite covariance matrix Sigma, Var(w^T X) = w^T Sigma w. This identity does not establish calibration, independence, a Gaussian distribution or validity of learned weights. Two-Ways CCC can help localize common structural evidence; structural commonality is not itself a covariance estimator. Unknown dependence should remain an uncertainty residual rather than be silently set to zero.

### 3.4 Dependency-localized maintenance (CL-023)

A conservative impact traversal can avoid missing affected registered consumers if the dependency graph is complete for the relevant scope, change selectors are sound, snapshots are consistent and notifications are reconciled. Reachability is a candidate impact bound, not proof of actual semantic change. Missing edges, hidden model dependencies, stale events and cycles invalidate simplistic guarantees. Traversal cost excludes graph construction, reconciliation and requalification. Compare against conventional build graphs and incremental dataflow.

## 4. Comparative advantage and limitation ledger

The following local CA identifiers organize comparative questions; they do not replace CL, TH or OR identifiers. All proposed advantages beyond the bounded formal and illustrated properties remain hypotheses.

### DSMEI-CA-001 — Cross-system localization

**Traceability:** DSMEI-CL-001 / TH-001.

**Potential advantage.** Independent schemas can be searched through qualified perspectives without centralizing all assets.

**Strong comparator.** Indexed typed service discovery with semantic adapters.

**Limitation.** Boundary distortion, incomplete profiles and expensive candidate qualification can reduce recall or erase savings.

**Discriminating experiment.** Vary overlap, skew, profile completeness and query selectivity; compare eligible-responder recall and total cost at equal quality.

### DSMEI-CA-002 — Caller-side mapping and handshaking

**Traceability:** DSMEI-CL-002 / TH-002.

**Potential advantage.** The caller owns task-level perspective selection and learns partner-specific usage while the responder publishes authorized capability projections.

**Strong comparator.** Versioned service catalogs with tuned caller and responder adapters.

**Limitation.** Caller knowledge can be incomplete; duplicated mappings across callers may cost more than shared mediation. Physical translation may be delegated.

**Discriminating experiment.** Factorially vary responsibility ownership and physical placement, holding information, permissions and adapter quality constant.

### DSMEI-CA-003 — Generalized calling drivers and qualified echoes

**Traceability:** DSMEI-CL-003 / TH-003, DSMEI-CL-004 / TH-004.

**Potential advantage.** Typed language, CCC, SQL, residual and method drivers can expose different local capabilities through explicit contracts.

**Strong comparator.** Typed RPC, structured tool calling, schema validators and tuned templates.

**Limitation.** More driver families increase interoperability and validation burden; syntax validity does not establish semantics or truth.

**Discriminating experiment.** Compare task coverage, false acceptance, clarification cost and bounded discovery under unfamiliar contracts.

### DSMEI-CA-004 — Evidence grouping and adaptive recall

**Traceability:** DSMEI-CL-005 / TH-005.

**Potential advantage.** Provenance-aware grouping and residual localization may avoid redundant observations and unnecessary recomputation.

**Strong comparator.** Provenance DAG, incremental cache and conventional statistical evidence fusion.

**Limitation.** Deduplication may discard meaningful independent observations; selective recall can miss dependencies; shared roots do not fully characterize dependence.

**Discriminating experiment.** Inject duplicate, conflicting, missing and revised evidence; compare full-oracle decisions and diagnostic completeness separately.

### DSMEI-CA-005 — In-situ computation and three-site growth

**Traceability:** DSMEI-CL-006 / TH-006.

**Potential advantage.** Move qualified requests before moving intelligence assets when local execution is advantageous; retain local and cooperation intelligence at justified sites.

**Strong comparator.** Remote procedure execution, federated queries and caching.

**Limitation.** Network latency, local capacity, confidentiality and repeated remote calls can favor authorized data movement or centralized execution.

**Discriminating experiment.** Measure bytes, latency, compute, disclosure and maintenance under changing data locality; distinguish caller, responder and cooperation growth from physical deployment.

### DSMEI-CA-006 — Algorithm refactoring

**Traceability:** DSMEI-CL-007 / TH-007.

**Potential advantage.** Preserve mature implementations while exposing responsibilities, applicability, verification and governance as intelligence-ready interfaces.

**Strong comparator.** Conventional adapter refactoring and regression-tested modular services.

**Limitation.** Wrapping a poorly understood algorithm does not repair it; interfaces can hide coupling or add unnecessary indirection.

**Discriminating experiment.** Compare metadata-only, adapter, extraction, internal repair and replacement interventions using regression and lifecycle cost.

### DSMEI-CA-007 — Interaction-driven language and protocol growth

**Traceability:** DSMEI-CL-008 / TH-008, DSMEI-CL-010 / TH-010.

**Potential advantage.** Repeated semantic residuals may support task-qualified vocabulary and compositional interaction methods.

**Strong comparator.** Active schema alignment, fixed vocabularies and versioned protocol negotiation.

**Limitation.** Bootstrap semantics, ambiguity, drift and coordination overhead remain; finite symbol learning is not evidence about historical human language origins.

**Discriminating experiment.** Use opaque symbols, discriminating probes, unseen semantic classes and frozen held-out tasks; count unresolved interpretations and negotiation costs.

### DSMEI-CA-008 — Calling path intelligence

**Traceability:** DSMEI-CL-009 / TH-009.

**Potential advantage.** Successful interaction paths may become reusable, qualified cooperation methods.

**Strong comparator.** Typed workflow planner with caching and learned routing.

**Limitation.** Local node qualification does not imply path correctness; cached paths can become stale or overfit partners.

**Discriminating experiment.** Change edge semantics, permissions and partner capabilities; compare recovery, path reuse and full verification cost.

### DSMEI-CA-009 — Explicit–implicit co-growth

**Traceability:** DSMEI-CL-011 / TH-011.

**Potential advantage.** Explicit differential dispatch and learned translation may complement each other through distillation, extraction, qualification and growth guidance.

**Strong comparator.** Tuned symbolic dispatch, neural classifier and conventional hybrid.

**Limitation.** Model proposals can hallucinate; extracted rules may be brittle; shared training evidence is not independent verification.

**Discriminating experiment.** Ablate F1–F4 separately and jointly; test unseen semantic classes, calibration, training cost and independent qualification.

### DSMEI-CA-010 — Recursive composition

**Traceability:** DSMEI-CL-012 / TH-012.

**Potential advantage.** Qualified interaction units and FIUs may support reusable multi-system cooperation at multiple granularities.

**Strong comparator.** Typed workflow engine and constraint solver.

**Limitation.** Joint contracts, cycles, shared resources and correlated failures can dominate; member qualification is insufficient.

**Discriminating experiment.** Test nested compositions with shared resource identities, depth limits, revoked grants and joint oracle checks.

### DSMEI-CA-011 — Intelligence responsibility discovery

**Traceability:** DSMEI-CL-013 / TH-013.

**Potential advantage.** Repeated residuals may reveal useful secondary structures or opportunities to reallocate, merge or retire responsibilities.

**Strong comparator.** Coupling analysis, expert refactoring and automated modularization.

**Limitation.** Responsibility boundaries are context-dependent; splitting can create communication and verification bottlenecks.

**Discriminating experiment.** Compare local repair, reuse, reallocation, extraction and consolidation on held-out workloads with matched resources.

### DSMEI-CA-012 — Evidence-governed retention

**Traceability:** DSMEI-CL-014 / TH-014.

**Potential advantage.** Separate generation, execution and verification can support selective method retention and conditional inheritance.

**Strong comparator.** Held-out regression, approval and versioned artifact management.

**Limitation.** Role separation alone does not ensure independent evidence; repeated test reuse can overfit; retention and training require distinct permissions.

**Discriminating experiment.** Track candidate yield, false retention, regression, verifier dependence and maintenance cost across revisions.

### DSMEI-CA-013 — Integrated interaction and transfer

**Traceability:** DSMEI-CL-015 / TH-015, DSMEI-CL-016 / TH-016.

**Potential advantage.** A common interaction skeleton may reduce repeated engineering across domains while retaining domain-specific semantics.

**Strong comparator.** Integrated typed RPC/cache/workflow and tuned domain adapters or transfer learning.

**Limitation.** Domain semantics and ground truth cannot be inherited by naming alone; negative transfer and integration overhead may dominate.

**Discriminating experiment.** Compare independent implementations on frozen domain tasks; separate reusable infrastructure from domain adaptation costs.

### DSMEI-CA-014 — Mutual matching and allocation

**Traceability:** DSMEI-CL-017 / TH-017, DSMEI-CL-018 / TH-018.

**Potential advantage.** Directional calls may localize mutual eligibility before global resource allocation.

**Strong comparator.** Incremental bidirectional relational joins and constraint programming or mixed-integer optimization.

**Limitation.** Mutual eligibility does not imply feasible allocation; incentives, concurrency and atomic reservation require separate mechanisms.

**Discriminating experiment.** Compare oracle match sets, feasible assignments, objective value and total update cost under capacity and authority deltas.

### DSMEI-CA-015 — Collective learning and inheritance

**Traceability:** DSMEI-CL-019 / TH-019.

**Potential advantage.** Repeated cooperation may produce qualified partner knowledge, shared methods and evolving organization rather than merely consume intelligence.

**Strong comparator.** Shared workflow libraries, local partner learning and conventional continual learning.

**Limitation.** Nonstationarity, conflicting incentives, privacy, forgetting and correlated failures may prevent durable gains.

**Discriminating experiment.** Use repeated cooperation episodes with changing partners, tasks and permissions; evaluate future frozen tasks and full learning costs.

## 5. What the current examples actually support

The previously executed [EX-020 integrated local benchmark](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md) is documented in the claim ledger. Its five synthetic procurement subjects and three predicates yield the following counts:

| Evaluation | Initial | Update | Total |
|---|---:|---:|---:|
| Exhaustive reference | 15 | 3 | 18 |
| Conventional short circuit without cache | 12 | 3 | 15 |
| DSMEI selective recall | 12 | 1 | 13 |
| Conventional short circuit with incremental cache (analytical) | 12 | 1 | 13 |

The 27 finite truth-table cases passed in the previously reported execution. The cache comparator is analytical, not a separately timed implementation. Counts exclude setup, network, semantic change and authorization test costs. Simulated requalification and grants do not establish independent verification or distributed security. No new execution is claimed here.

The example demonstrates why strong baselines matter: the apparent improvement over exhaustive evaluation disappears at the predicate-count level against an ordinary incremental cache. DSMEI's additional research opportunity lies in maintaining qualified interactions as semantics, partners and responsibilities change, not in claiming exclusive ownership of caching.

The [hybrid learning example](../examples/EX-011-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation-Lab.md) illustrates bounded extraction and qualification; it does not establish general neural-symbolic transfer. The [mutual matching example](../examples/EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab.md) illustrates selective pair updates that conventional incremental joins can also achieve. These examples are research seeds, not production benchmarks.

## 6. When conventional architectures are sufficient

| Situation | Prefer the simpler qualified option | Reconsider DSMEI only if |
|---|---|---|
| Stable known endpoint and schema | Direct typed RPC | Partner or semantic discovery becomes recurrent |
| Exact indexed query | Database query and optimizer | Cross-system responsibility or semantic residuals remain |
| Fixed repeatable workflow | Workflow engine | Paths and responsibilities require recurrent qualified adaptation |
| Stable deterministic rule | Direct rule execution | Method applicability or evolution becomes a material problem |
| Known resource allocation model | Constraint solver | Distributed discovery and changing cooperation contracts dominate |
| Adequate learned classifier | Existing model with appropriate validation | Explicit extraction or hybrid qualification provides measured benefit |
| One-off task | Bounded direct execution or exploration | Expected reuse justifies building and maintaining new assets |

Direct Calling When Qualified; Mountain-Echo When Uncertain. Even uncertain tasks need bounded search, clarification or abstention, not unrestricted calling. The decision to retain an architecture should be reversible where possible; simplification and retirement are legitimate evolution outcomes.

## 7. System-wide limitations and failure modes

- **Scalability:** n independent systems allow n(n-1) directed pairwise relationships, but this is not a runtime complexity bound. Joint contracts may introduce combinatorial search. Sparse qualified relationships, budgets and pruning require measured recall and cost. No general logarithmic bound follows from differential trees.
- **Semantic interoperability:** IHP is an authorized projection, not complete knowledge of a partner. UTN identifiers do not prove equivalence. Unknown mappings must remain unresolved until qualified.
- **Distributed consistency:** stale profiles, out-of-order deltas, partial failure and concurrent resource allocation require explicit reconciliation, idempotency and consistency contracts. A plan is not a reservation.
- **Authority and privacy:** execution, disclosure, retention, training and transfer grants are distinct. Local computation does not automatically guarantee privacy. Revocation cannot automatically undo historical external effects.
- **Statistical validity:** correlated evidence, adaptive testing, selection bias and changing evaluation populations can distort scores. Report uncertainty and failures; do not use a composite score to compensate for mandatory gate violations.
- **Evolution stability:** growth may produce duplication, brittle dependencies, catastrophic forgetting or negative transfer. Require bounded experiments, regression checks and conditional inheritance; retain only justified assets.
- **Organizational incentives:** cooperation is not automatic. Conflicting objectives, strategic reports and unequal costs require domain-specific governance. A technical interaction protocol is not a complete theory of society.
- **Engineering maturity:** local examples do not demonstrate a production distributed system, autonomous method learning, emergent language or a self-evolving society. Integration, security and independent replication remain open.

## 8. Comparative decision and research roadmap

Use the B0–B4 comparison roles in [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), not a predetermined ranking. Compare equal task semantics, available information, quality, authority and resource budgets. Record both component-level and integrated-system costs. Freeze evaluation contracts before experiments; distinguish functional qualification, comparative evidence and operational admission.

The [Benchmark Design](BENCHMARK-DESIGN.md), [Metrics and Evaluation](METRICS-AND-EVALUATION.md) and [Experiment Protocol](EXPERIMENT-PROTOCOL.md) govern workload selection, measurement and evidence promotion. For comparative hypotheses, orient paired differences so positive values favor the candidate, preregister a practical margin and quality guardrails, and use uncertainty intervals with the specified multiplicity policy. A result below the required margin is not automatically proof of inferiority; an inconclusive result is not support. Mandatory gate violations block operational promotion regardless of score.

Prioritize three discriminating experiments:

1. Caller-owned versus responder-owned mapping with physical placement independently varied (R1). Establish actual independent processes and qualified interaction before claiming distributed benefits.
2. Explicit-only, implicit-only, conventional hybrid and DSMEI hybrid translation with F1–F4 ablations (R3). Evaluate unseen semantic classes and full learning costs.
3. Repeated cooperation under changing partners, tasks, authority and resources (R4). Compare static routing, workflow reuse, local partner learning and shared cooperation learning on future frozen tasks.

Follow [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md) and [Research Priorities](RESEARCH-PRIORITIES.md). Earlier local and incremental qualification remains prerequisite to later evolutionary claims. Negative results should refine [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md), not be hidden.

## 9. Research responsibility and conclusion

DSMEI's primary research home is qualified cross-system interaction. SISL addresses secondary structure and responsibility discovery; MET (Method Evolution and Transfer) addresses generation, execution and verification; NCII addresses conditional inheritance; FIU addresses recursive flow composition; LMSI addresses language-mediated intelligence; EFI addresses open-ended evolution; BUSI addresses growing partner, cooperation and organization intelligence. These are research interfaces, not claims of completed integrations.

MTE (Minimal Threshold Evolution) guides the selection of the smallest justified intervention among qualified alternatives, including retaining the current architecture. It is distinct from MET. Neither term implies a universal optimization guarantee.

The central open question is whether a qualified interaction infrastructure can become an economically sustainable environment for intelligence production. The value of DSMEI will depend on evidence that it improves not merely individual task performance, but also the ability to learn, retain, reorganize and transfer intelligence under changing conditions. Until such evidence exists, the architecture should be treated as a research program with bounded demonstrated properties and explicit limitations.
