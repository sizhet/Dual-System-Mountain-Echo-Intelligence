# DSMEI Benchmark Design

**Version:** v0.1.0 | **Status:** Proposed research protocol | **Scope:** R0–R4

## 1. Purpose and research boundaries

Dual-System Mountain-Echo Intelligence (DSMEI) proposes a framework for qualified interaction between independently maintained intelligence systems and for the growth of methods and organizations through such interaction. This benchmark specifies how to test that proposal without treating architecture diagrams, registered candidates or successful toy examples as comparative evidence.

Three distinct levels are evaluated: I, current intelligence performance; II, growth of qualified method capability; III, evolution of intelligence responsibilities and organizations. A gain at one level does not establish a gain at another. Count qualified task coverage and retained capability, not merely methods, agents, registry entries or messages. Report failures and negative results as research assets.

Read [guiding principles](GUIDING-PRINCIPLES.md), [claims](CLAIMS-AND-EVIDENCE.md), [hypotheses](TESTABLE-HYPOTHESES.md), [baselines](BASELINES-AND-RELATED-WORK.md), [roadmap](MVP-VALIDATION-ROADMAP.md), [priorities](RESEARCH-PRIORITIES.md), [residuals](OPEN-RESIDUALS-AND-RELAY.md) and the [candidate registry](../registry/DSMEI-REGISTRY.json). These documents govern scope; this benchmark does not grant operational qualification.

## 2. Common comparison contract

Use B0 exhaustive reference oracle, B1 strong conventional components, B2 composed conventional architecture, B3 adaptive intelligence architecture and B4 DSMEI candidate, as defined in the baseline document. B0 is a correctness reference, not necessarily a competitive deployment. Match task semantics, accessible information, authority, resource constraints, quality requirements and tuning budgets. Include setup, offline training, verification, maintenance, communication and recovery. Record hardware, model and software versions. Where implementations differ in maturity, report that limitation rather than attributing all differences to architecture.

Separate functional qualification from comparative advantage. A candidate that violates a mandatory semantic, safety, authorization or resource constraint cannot compensate with a high aggregate score. Use a held-out oracle independent of the candidate implementation; shared code and shared evidence roots must be disclosed. For real external effects, use authorized sandbox fixtures and explicit commitment contracts; never bypass authority to run an ablation.

## 3. Benchmark suites

Each suite has a stable DSMEI-BM identifier. Hypothesis references below are primary coverage assignments, not claims of completed validation. Examples are starting fixtures, not independent comparative datasets.

### DSMEI-BM-001 — Qualified localization and interaction

- **Level:** I. **Hypotheses:** DSMEI-TH-001, DSMEI-TH-002, DSMEI-TH-003, DSMEI-TH-004, DSMEI-TH-015.
- **Strong baseline:** Typed RPC, indexed service discovery, schema adapters.
- **Workload and intervention:** Vary partner count, schema overlap, selectivity and discovery budget; compare caller-owned and responder-owned mapping independently of deployment location.
- **Primary measurements:** False acceptance, recall of eligible responders, messages, bytes, mapping maintenance and p95 latency.
- **Ablation and stress:** Remove IHP delta, qualified direct dispatch or bounded exploration separately; test stale profiles and opaque capabilities.
- **Acceptance:** satisfy the scoped oracle and mandatory gates first; test the corresponding preregistered hypothesis against its strongest applicable baseline. A null or adverse result remains reportable.
- **Fixture entry points:** [EX-001](../examples/EX-001-Minimal-Dual-System-Mountain-Echo-Lab.md), [EX-002](../examples/EX-002-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking-Lab.md), [EX-003](../examples/EX-003-Generalized-Calling-Driver-and-Adaptive-Dispatch-Lab.md), [EX-004](../examples/EX-004-Per-Node-Echo-Intelligence-and-Response-Qualification-Lab.md), [EX-015](../examples/EX-015-End-to-End-DSMEI-Integrated-MVP-Lab.md).

### DSMEI-BM-002 — Evidence integration and selective maintenance

- **Level:** I. **Hypotheses:** DSMEI-TH-005, DSMEI-TH-023.
- **Strong baseline:** Provenance DAG, incremental cache, versioned build graph.
- **Workload and intervention:** Replay evidence updates, conflicting roots and semantic changes on identical snapshots; compare selective maintenance with full recomputation.
- **Primary measurements:** Oracle disagreement, missed invalidations, affected-set precision, recomputation and maintenance cost.
- **Ablation and stress:** Remove root deduplication or typed delta selectors; inject missing dependency edges and delayed notifications.
- **Acceptance:** satisfy the scoped oracle and mandatory gates first; test the corresponding preregistered hypothesis against its strongest applicable baseline. A null or adverse result remains reportable.
- **Fixture entry points:** [EX-005](../examples/EX-005-Echo-Integration-Grouping-and-Residual-Localization-Lab.md), [EX-020](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md).

### DSMEI-BM-003 — In-situ computation and refactoring

- **Level:** I/II. **Hypotheses:** DSMEI-TH-006, DSMEI-TH-007.
- **Strong baseline:** Remote query pushdown, typed legacy adapters, conventional refactoring.
- **Workload and intervention:** Vary data volume, locality, repeated demand and interface change; preserve legacy regression behavior.
- **Primary measurements:** Transferred bytes, end-to-end cost, regression failures, adapter build and upkeep effort.
- **Ablation and stress:** Compare remote execution, permitted asset transfer and local execution; remove reusable adapters.
- **Acceptance:** satisfy the scoped oracle and mandatory gates first; test the corresponding preregistered hypothesis against its strongest applicable baseline. A null or adverse result remains reportable.
- **Fixture entry points:** [EX-006](../examples/EX-006-In-Situ-Computation-and-Three-Site-Intelligence-Growth-Lab.md), [EX-007](../examples/EX-007-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Lab.md).

### DSMEI-BM-004 — Semantic and protocol growth

- **Level:** II. **Hypotheses:** DSMEI-TH-008, DSMEI-TH-010.
- **Strong baseline:** Schema matching, learned communication, versioned protocol negotiation.
- **Workload and intervention:** Introduce ambiguous symbols, unseen semantic classes and changing contracts; permit equal probe budgets.
- **Primary measurements:** Held-out semantic accuracy, false equivalence, unresolved ambiguity, probe cost and qualified vocabulary reuse.
- **Ablation and stress:** Disable discriminating probes or semantic versioning; separate memorization from generalization.
- **Acceptance:** satisfy the scoped oracle and mandatory gates first; test the corresponding preregistered hypothesis against its strongest applicable baseline. A null or adverse result remains reportable.
- **Fixture entry points:** [EX-008](../examples/EX-008-Interaction-Driven-Language-Growth-and-Semantic-Qualification-Lab.md), [EX-010](../examples/EX-010-Growing-Interaction-Protocol-and-Intelligence-Interoperability-Lab.md).

### DSMEI-BM-005 — Calling paths and responsibility discovery

- **Level:** II/III. **Hypotheses:** DSMEI-TH-009, DSMEI-TH-013.
- **Strong baseline:** Adaptive workflow planner, modular refactoring and dependency analysis.
- **Workload and intervention:** Introduce repeated subpaths, bottlenecks and unowned residuals; compare local repair, reuse, extraction and reallocation.
- **Primary measurements:** Verified task coverage, path failure, lifecycle cost and independently qualified responsibility changes.
- **Ablation and stress:** Disable path retention or responsibility discovery; compare with a human-designed decomposition under equal effort.
- **Acceptance:** satisfy the scoped oracle and mandatory gates first; test the corresponding preregistered hypothesis against its strongest applicable baseline. A null or adverse result remains reportable.
- **Fixture entry points:** [EX-009](../examples/EX-009-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths-Lab.md), [EX-013](../examples/EX-013-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution-Lab.md).

### DSMEI-BM-006 — Hybrid learning and cross-domain transfer

- **Level:** II. **Hypotheses:** DSMEI-TH-011, DSMEI-TH-016.
- **Strong baseline:** Explicit rules, neural model, conventional neuro-symbolic hybrid, transfer learning.
- **Workload and intervention:** Use temporal and semantic-class splits; vary sample count and drift; track explicit-to-implicit and implicit-to-explicit flows.
- **Primary measurements:** Held-out risk, coverage, calibration, verification cost, transfer benefit and negative transfer.
- **Ablation and stress:** Ablate F1 distillation, F2 extraction, F3 qualification and F4 growth guidance individually and in combinations.
- **Acceptance:** satisfy the scoped oracle and mandatory gates first; test the corresponding preregistered hypothesis against its strongest applicable baseline. A null or adverse result remains reportable.
- **Fixture entry points:** [EX-011](../examples/EX-011-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation-Lab.md), [EX-016](../examples/EX-016-Cross-Domain-DSMEI-Application-and-Algorithm-Refactoring-Lab.md).

### DSMEI-BM-007 — Retention and conditional economy

- **Level:** II. **Hypotheses:** DSMEI-TH-014, DSMEI-TH-021.
- **Strong baseline:** Versioned workflow cache, held-out regression and conventional retention policy.
- **Workload and intervention:** Repeat tasks with changing reuse horizons, authorization and verification costs; compare frozen and adaptive policies.
- **Primary measurements:** Invalid reuse, accepted method quality, amortized cost, break-even and rollback burden.
- **Ablation and stress:** Remove retention or independent verification in sandbox only; compare against retaining nothing and conventional qualified reuse.
- **Acceptance:** satisfy the scoped oracle and mandatory gates first; test the corresponding preregistered hypothesis against its strongest applicable baseline. A null or adverse result remains reportable.
- **Fixture entry points:** [EX-014](../examples/EX-014-Integrated-Validation-Governance-and-Evolution-Control-Lab.md), [EX-019](../examples/EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md).

### DSMEI-BM-008 — Mutual matching and collective allocation

- **Level:** I/III. **Hypotheses:** DSMEI-TH-017, DSMEI-TH-018.
- **Strong baseline:** Incremental relational join, constraint solver and centralized scheduler.
- **Workload and intervention:** Vary supply/demand, capacity, consent and concurrent requests; distinguish pairwise eligibility from joint feasibility.
- **Primary measurements:** Pairwise oracle agreement, feasible objective gap, capacity violations, coordination cost and commitment failures.
- **Ablation and stress:** Remove reverse qualification or global allocation constraints in simulation; test shared resource contention.
- **Acceptance:** satisfy the scoped oracle and mandatory gates first; test the corresponding preregistered hypothesis against its strongest applicable baseline. A null or adverse result remains reportable.
- **Fixture entry points:** [EX-017](../examples/EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab.md), [EX-018](../examples/EX-018-Multi-System-Competition-Cooperation-and-Collective-Intelligence-Lab.md).

### DSMEI-BM-009 — Recursive composition and collective learning

- **Level:** III. **Hypotheses:** DSMEI-TH-012, DSMEI-TH-019.
- **Strong baseline:** Typed workflow composition, adaptive multi-agent architecture and shared qualified memory.
- **Workload and intervention:** Change partners, task distributions, member contracts and permissions across episodes; compare frozen and growing organizations.
- **Primary measurements:** Joint qualification, retained capability under drift, recovery cost, transfer benefit and unauthorized inheritance.
- **Ablation and stress:** Freeze organization or shared learning; separate lineage from actual dependency and test recursive resource double counting.
- **Acceptance:** satisfy the scoped oracle and mandatory gates first; test the corresponding preregistered hypothesis against its strongest applicable baseline. A null or adverse result remains reportable.
- **Fixture entry points:** [EX-012](../examples/EX-012-Recursive-Multi-System-Composition-and-Intelligence-Orchestration-Lab.md), [EX-019](../examples/EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md).

### DSMEI-BM-010 — Formal correctness and uncertainty

- **Level:** I. **Hypotheses:** DSMEI-TH-020, DSMEI-TH-022.
- **Strong baseline:** Exhaustive truth oracle and covariance-aware statistical estimator.
- **Workload and intervention:** Enumerate finite three-valued cases; generate correlated estimators with known covariance and controlled missingness.
- **Primary measurements:** Decision equivalence, diagnostic completeness, variance error, interval coverage and calibration.
- **Ablation and stress:** Compare independence assumption with known covariance; test non-pure predicates and incompatible estimands as counterexamples.
- **Acceptance:** satisfy the scoped oracle and mandatory gates first; test the corresponding preregistered hypothesis against its strongest applicable baseline. A null or adverse result remains reportable.
- **Fixture entry points:** [EX-005](../examples/EX-005-Echo-Integration-Grouping-and-Residual-Localization-Lab.md), [EX-020](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md).

## 4. Workload construction and experimental controls

Use three tiers: deterministic synthetic fixtures for exhaustive checks; generated workloads with known ground truth for scaling and controlled delta; independently curated domain workloads for external validity. Record generator version, seed, distributions, missingness, permissions and ground-truth construction. Include difficult negative cases, ambiguous mappings, out-of-cell nearest candidates and correlated evidence. Do not silently drop timeouts, denials or unresolved cases.

Start with the laptop procurement contract (travel mass, price and measured runtime), then supply-demand matching, and finally an independently designed domain such as market-pattern search or geological retrieval. Domain transfer requires an explicit adapter and new oracle; common vocabulary does not establish semantic equivalence. No real financial or geological efficacy is implied by these proposed workloads.

Partition by subject, partner, time and semantic class as appropriate. Prevent evidence-root leakage between training and evaluation. Use paired task streams and common random seeds where feasible. Freeze the benchmark version before candidate tuning; reserve a blind holdout and log all changes. Randomize execution order, warm-up policy and repeated runs. Determine sample size and minimum meaningful effect before confirmatory testing, using pilot variability rather than arbitrary universal thresholds. Report paired effect sizes and confidence intervals, clustered by independent experimental unit; control multiplicity for confirmatory families. Report exploratory findings separately.

## 5. Controlled delta and ablation protocol

| Delta | Controlled change | Expected test responsibility |
|---|---|---|
| Semantic | Meaning or unit contract | Invalidate dependent mappings; preserve unrelated assets |
| Evidence | Observation revision | Recall affected leaves; compare against fresh oracle |
| Capability | Available method or interface | Requalify dispatch and calling paths |
| Resource | Capacity or availability | Reassess feasibility without confusing it with truth |
| Authority | Grant or revocation | Block affected operations; preserve authorized historical evidence |
| Metadata | Nonsemantic description | Avoid unnecessary requalification if classification is verified |

For each delta record the pre-state, changed projection, expected affected set, observed invalidation set and post-state oracle. First isolate one factor, then test interactions and out-of-order delivery. Missing or uncertain dependency information requires conservative review. Reachability is an impact upper bound, not proof that all reached assets changed. Test idempotency, reconciliation and freshness under delayed notifications.

Ablations must preserve comparable information and quality requirements. Distinguish removal of a component from replacement by a strong conventional alternative. For hybrid intelligence use a factorial design when affordable; otherwise report confounding. For growth experiments include frozen, conventional adaptive and DSMEI adaptive variants with equal initial knowledge and learning budgets. Use independent runs, not repeated episodes from one evolving system as independent samples.

## 6. Metric dictionary

| Metric | Definition and boundary |
|---|---|
| Decision error | Incorrect decisions / oracle-labeled eligible tasks; report unknown and blocked separately |
| False acceptance | Incorrect PASS / oracle-negative cases; also report count and denominator |
| Coverage | Correctly resolved tasks / eligible tasks; do not reward abstention as correctness |
| Localization recall | Retrieved eligible targets / all oracle-eligible targets |
| Diagnostic completeness | Required diagnostic fields correctly supplied / required fields |
| Invalidation recall | Affected assets flagged / oracle-affected assets |
| Invalidation precision | Oracle-affected assets flagged / all flagged assets |
| Interaction cost | Messages, bytes, latency distribution and compute by participant |
| Qualified method yield | Independently qualified retained methods / generated candidates; report useful task coverage too |
| Transfer gain | Held-out quality or cost improvement over matched no-transfer baseline |
| Growth gain | Paired change in qualified capability relative to frozen and adaptive baselines |
| Evolution gain | Change in joint capability and lifecycle cost after qualified responsibility reorganization |
| Recovery cost | Time, compute, verification and lost service after controlled change |
| Allocation gap | Difference from feasible reference objective, with feasibility checked first |

Undefined denominators are reported as N/A, not zero or perfect performance. Report counts alongside rates. Measure p50/p95 latency and throughput under specified concurrency; do not equate predicate counts with elapsed time. For probabilistic predictions report calibration and proper scoring rules only where probabilities have defined semantics. For fixed linear scores with comparable estimators, variance is w^T Sigma w; structural commonality alone does not establish covariance.

Lifecycle cost C = C_build + C_train + C_execute + C_communicate + C_verify + C_maintain + C_recover. Report resource units separately unless a justified conversion is specified. For matched quality, net benefit is C_baseline minus C_candidate over the same horizon. Under constant per-use costs d and h and incremental fixed cost B, benefit is N(d-h)-B. Sensitivity analysis must include reuse uncertainty and maintenance. MTE (Minimal Threshold Evolution) selects a minimal justified intervention satisfying required gates, not necessarily the maximum estimated benefit. MET (Method Evolution and Transfer) separates generation, execution and verification.

## 7. Local reference illustration

EX-020 reports 15 initial and 3 update predicate calls for full evaluation, 12 and 3 for short-circuit evaluation, and 12 and 1 for selective recall. A conventional incremental cache has the same analytical 12 and 1 count. These are prior synthetic illustration counts, not measured latency or a new experiment. The following executable accounting check only verifies arithmetic and the distinction between functional and economic admission.

```python
counts = {"full": (15, 3), "short": (12, 3),
          "selective": (12, 1), "cache_analytical": (12, 1)}
assert sum(counts["full"]) == 18
assert sum(counts["short"]) == 15
assert sum(counts["selective"]) == 13
assert counts["selective"] == counts["cache_analytical"]
def net(n, d=10, h=6, fixed=28):
    return n*(d-h)-fixed
def admit(gates, benefit):
    return all(gates) and benefit > 0
assert net(7) == 0
assert net(8) == 4
assert not admit([True, False, True], net(100))
assert not admit([True, True, True], net(7))
assert admit([True, True, True], net(8))
```

This check is not a benchmark engine, statistical experiment or proof of DSMEI superiority.

## 8. Evidence ledger and promotion

Each run must record run ID, benchmark revision, suite and hypothesis IDs, candidate and baseline revisions, dataset digest, split IDs, oracle revision, dependency snapshot, authority scope, environment, seeds, resource budgets, raw counters, exclusions, failures, uncertainty estimates and verifier identity. Retain permitted raw evidence and scripts, not only summary scores. Distinguish independent evidence roots from repeated echoes. Use the qualification registry's separate evidence maturity, qualification and lifecycle axes. Registration is not qualification; qualification is not operational authorization.

A result can support a claim only within its tested scope. Promote evidence after reproducibility review, oracle checks and appropriate independent comparison; preserve contradictory results and reopen affected claims after relevant deltas. A failed hypothesis is not repaired by changing its threshold after observing results. Record any revised protocol as a new version.

## 9. Execution roadmap and relay

R0 prioritizes BM-010 and local accounting checks. R1 prioritizes BM-001 and the interaction portion of BM-003 using genuinely independent processes and schemas. R2 prioritizes BM-002, refactoring and mutual matching. R3 prioritizes BM-004 through BM-007, with independent method verification and held-out semantic classes. R4 prioritizes joint allocation and BM-009. These are suggested suite execution priorities, not replacements for the hypothesis-to-phase assignments in the MVP roadmap. Each phase must satisfy its existing acceptance criteria before claiming the corresponding capability.

Publish a minimal runnable harness first, then persistent evidence and delta replay, then learning and organizational experiments. Keep the benchmark contract independent of candidate implementation. Invite relay contributions of stronger baselines, counterexamples, independent datasets, cost models and reproducibility reviews. Cross-DOI transfer to SISL, MET, NCII, FIU and BUSI should reuse the metric and evidence contracts while independently qualifying domain semantics.

**Current status:** All ten suites are proposed. No new comparative system experiment, distributed implementation or autonomous learning result is claimed by this document.
