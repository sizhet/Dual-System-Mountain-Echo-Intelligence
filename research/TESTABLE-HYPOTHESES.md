# DSMEI — Testable Hypotheses

**Version:** v0.1.0  
**Status:** Proposed experimental research plan; no new empirical results claimed.  
**Research home:** Dual-System Mountain-Echo Intelligence (DSMEI)

## 1. Purpose and scope

This document translates the 23 claims in [CLAIMS-AND-EVIDENCE.md](CLAIMS-AND-EVIDENCE.md) into independently addressable experimental tasks. It operationalizes [GUIDING-PRINCIPLES.md](GUIDING-PRINCIPLES.md) without converting architectural arguments or synthetic illustrations into established comparative advantages. Hypothesis identifiers are local stable identifiers, not operational qualification records. Each hypothesis has a primary claim; cross-claim interactions are secondary research questions.

The central question is whether qualified cross-system interaction can become an economically justified means of producing reusable intelligence, beyond executing existing algorithms. Computational efficiency, method learning and organizational evolution must be measured separately. An efficient cache does not establish autonomous learning; a successful workflow does not establish collective learning.

## 2. Common experimental contract

Use identical task semantics, authority, data snapshots, resource budgets and output obligations across arms. Compare against tuned strong baselines, not deliberately weak implementations. Count discovery, communication, verification, training, storage, maintenance and recovery costs. Report predicate counts separately from wall-clock latency and monetary cost. Record unsuccessful and deferred tasks in denominators; do not condition results only on successful calls.

For superiority experiments define a positive improvement D in the primary metric (reverse sign for costs). Before observing test results, select a practically meaningful margin m, a quality noninferiority margin q, a sampling plan and a confidence level. H0: D <= m; H1: D > m. Support requires the lower confidence bound to exceed m and the quality guardrail to pass. A confidence interval crossing the margin is inconclusive, not evidence of equivalence. For safety and authority, any confirmed violation blocks operational promotion regardless of aggregate performance. No universal numerical margins are asserted here; they must be justified per workload and frozen before testing.

Use paired task instances and identical random seeds where appropriate; randomize arm order, separate tuning and test sets, and cluster uncertainty by partner, task family or episode rather than treating repeated echoes as independent samples. Estimate sample size from pilot variance and target power; report effect sizes and intervals, and control multiplicity for confirmatory families (for example Holm correction). Preserve negative results and deviations from the registered plan. Deterministic finite contracts require exhaustive checks where feasible, not statistical significance tests.

## 3. Hypothesis ledger

All entries begin as PROPOSED / NOT_ASSESSED. R0–R4 are proposed engineering stages, not evidence grades. The named examples are starting fixtures, not independent comparative evidence.

### DSMEI-TH-001 — Cross-system localization

- **Claim:** DSMEI-CL-001; **stage:** R1; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** qualified direct routing plus bounded Mountain-Echo versus catalog routing.
- **Strong baseline:** Indexed typed service discovery.
- **Independent variables:** partner count, schema heterogeneity, discovery budget.
- **Primary dependent variable:** cost per correctly resolved task.
- **Guardrails and secondary metrics:** missed eligible partners; false admission.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Disable bounded discovery; vary unseen partner proportion.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-001-Minimal-Dual-System-Mountain-Echo-Lab](../examples/EX-001-Minimal-Dual-System-Mountain-Echo-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-002 — Caller-side mapping and handshaking

- **Claim:** DSMEI-CL-002; **stage:** R1; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** caller-owned mapping versus responder-owned mapping with equal information.
- **Strong baseline:** Versioned service catalog and tuned schema adapters.
- **Independent variables:** caller task diversity, profile freshness, semantic drift.
- **Primary dependent variable:** total mapping and maintenance cost per correct task.
- **Guardrails and secondary metrics:** semantic false acceptance; disclosure volume.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Swap mapping responsibility while holding physical deployment fixed.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-002-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking-Lab](../examples/EX-002-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-003 — Generalized calling drivers

- **Claim:** DSMEI-CL-003; **stage:** R1; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** adaptive driver selection versus fixed qualified driver.
- **Strong baseline:** Typed RPC and tuned request templates.
- **Independent variables:** driver family, task mix, payload budget.
- **Primary dependent variable:** correct tasks per total compute unit.
- **Guardrails and secondary metrics:** wrong semantic scope; unauthorized effects.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Freeze driver selection; compare language and structured forms with identical semantics.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-003-Generalized-Calling-Driver-and-Adaptive-Dispatch-Lab](../examples/EX-003-Generalized-Calling-Driver-and-Adaptive-Dispatch-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-004 — Per-node echo qualification

- **Claim:** DSMEI-CL-004; **stage:** R1; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** local echo qualification plus caller admission versus caller-only validation.
- **Strong baseline:** Typed response validator.
- **Independent variables:** invalid response rate, local validation placement.
- **Primary dependent variable:** invalid evidence admitted per attempted task.
- **Guardrails and secondary metrics:** valid evidence rejection; latency.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Remove local qualification while preserving caller checks.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-004-Per-Node-Echo-Intelligence-and-Response-Qualification-Lab](../examples/EX-004-Per-Node-Echo-Intelligence-and-Response-Qualification-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-005 — Evidence grouping and residual recall

- **Claim:** DSMEI-CL-005; **stage:** R2; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** root-aware grouping and targeted recall versus baseline.
- **Strong baseline:** Provenance DAG and incremental cache.
- **Independent variables:** duplicate roots, conflicts, evidence update frequency.
- **Primary dependent variable:** cost per correct updated decision.
- **Guardrails and secondary metrics:** conflict loss; missed invalidation.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Disable root grouping or selective recall separately.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-005-Echo-Integration-Grouping-and-Residual-Localization-Lab](../examples/EX-005-Echo-Integration-Grouping-and-Residual-Localization-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-006 — In-situ computation and growth

- **Claim:** DSMEI-CL-006; **stage:** R1; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** in-situ execution versus authorized asset transfer.
- **Strong baseline:** Remote procedure execution with caching.
- **Independent variables:** asset size, network cost, reuse count, local compute cost.
- **Primary dependent variable:** total lifecycle cost per resolved task.
- **Guardrails and secondary metrics:** privacy violations; output disagreement.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Change execution placement independently of ownership and retention.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-006-In-Situ-Computation-and-Three-Site-Intelligence-Growth-Lab](../examples/EX-006-In-Situ-Computation-and-Three-Site-Intelligence-Growth-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-007 — Algorithm refactoring

- **Claim:** DSMEI-CL-007; **stage:** R2; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** responsibility-oriented IRA refactoring versus conventional wrapping.
- **Strong baseline:** Conventional adapter refactoring and regression suite.
- **Independent variables:** legacy coupling, interface drift, task reuse.
- **Primary dependent variable:** maintenance cost per qualified task.
- **Guardrails and secondary metrics:** regression failures; external effects.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Compare metadata-only, adapter, extraction and replacement interventions.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-007-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Lab](../examples/EX-007-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-008 — Interaction-driven language growth

- **Claim:** DSMEI-CL-008; **stage:** R3; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** residual-driven semantic probes versus active alignment baseline.
- **Strong baseline:** Active semantic alignment and fixed vocabulary.
- **Independent variables:** initial ambiguity, probe budget, unseen meanings.
- **Primary dependent variable:** held-out semantic task accuracy at equal probe cost.
- **Guardrails and secondary metrics:** false semantic agreement; unresolved ambiguity.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Remove discriminating probes; test unseen meanings rather than new instances only.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-008-Interaction-Driven-Language-Growth-and-Semantic-Qualification-Lab](../examples/EX-008-Interaction-Driven-Language-Growth-and-Semantic-Qualification-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-009 — Calling path intelligence

- **Claim:** DSMEI-CL-009; **stage:** R3; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** learned calling paths versus static or tuned planner.
- **Strong baseline:** Typed workflow planner with caching.
- **Independent variables:** task graph diversity, edge failures, reuse frequency.
- **Primary dependent variable:** cost per successfully completed held-out task.
- **Guardrails and secondary metrics:** invalid intermediate contracts; cycles.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Freeze path learning; perturb one edge contract.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-009-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths-Lab](../examples/EX-009-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-010 — Growing interaction protocols

- **Claim:** DSMEI-CL-010; **stage:** R3; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** qualified semantic and method extension versus conventional versioning.
- **Strong baseline:** Versioned protocol negotiation and schema evolution.
- **Independent variables:** protocol drift, mixed versions, negotiation budget.
- **Primary dependent variable:** backward-compatible correct task coverage.
- **Guardrails and secondary metrics:** silent semantic breakage; unauthorized disclosure.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Freeze vocabulary growth; test mixed-version peers.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-010-Growing-Interaction-Protocol-and-Intelligence-Interoperability-Lab](../examples/EX-010-Growing-Interaction-Protocol-and-Intelligence-Interoperability-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-011 — Explicit–implicit co-growth

- **Claim:** DSMEI-CL-011; **stage:** R3; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** bidirectional hybrid learning versus strongest single or hybrid baseline.
- **Strong baseline:** Tuned symbolic dispatch and neural classifier.
- **Independent variables:** training volume, drift, task novelty, label budget.
- **Primary dependent variable:** held-out correct task coverage per lifecycle cost.
- **Guardrails and secondary metrics:** calibration error; unsafe admission.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Ablate F1 explicit-to-implicit, F2 extraction, F3 qualification, F4 growth guidance separately.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-011-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation-Lab](../examples/EX-011-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-012 — Recursive composition

- **Claim:** DSMEI-CL-012; **stage:** R4; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** recursive composite IHP versus explicit flattened workflow.
- **Strong baseline:** Typed workflow engine and constraint solver.
- **Independent variables:** composition depth, shared resources, joint contracts.
- **Primary dependent variable:** qualified composite reuse cost.
- **Guardrails and secondary metrics:** double allocation; joint contract failure.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Remove composite abstraction while retaining identical feasibility checks.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-012-Recursive-Multi-System-Composition-and-Intelligence-Orchestration-Lab](../examples/EX-012-Recursive-Multi-System-Composition-and-Intelligence-Orchestration-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-013 — Responsibility discovery

- **Claim:** DSMEI-CL-013; **stage:** R3; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** IDG residual-driven responsibility discovery versus expert refactoring.
- **Strong baseline:** Coupling analysis and conventional refactoring.
- **Independent variables:** change locality, redundant work, dependency coupling.
- **Primary dependent variable:** maintenance cost over held-out change sequences.
- **Guardrails and secondary metrics:** new coupling; correctness regressions.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Hide dependency residual signals; equalize intervention budgets.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-013-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution-Lab](../examples/EX-013-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-014 — Evidence-governed retention

- **Claim:** DSMEI-CL-014; **stage:** R3; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** MET-separated generation, execution and verification versus baseline.
- **Strong baseline:** Held-out regression and approval pipeline.
- **Independent variables:** candidate quality, verifier independence, evidence overlap.
- **Primary dependent variable:** false retention rate on hidden tests.
- **Guardrails and secondary metrics:** false rejection; verification cost.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Compare shared versus independent evidence roots, not merely distinct role labels.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-014-Integrated-Validation-Governance-and-Evolution-Control-Lab](../examples/EX-014-Integrated-Validation-Governance-and-Evolution-Control-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-015 — Integrated interaction

- **Claim:** DSMEI-CL-015; **stage:** R2; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** DSMEI integrated skeleton versus equivalent conventional stack.
- **Strong baseline:** Integrated typed RPC, cache and workflow stack.
- **Independent variables:** task mix, drift, network faults, budget.
- **Primary dependent variable:** correct resolved tasks per total lifecycle cost.
- **Guardrails and secondary metrics:** authorization violations; unresolved task rate.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Ablate each structure independently and test interactions.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-015-End-to-End-DSMEI-Integrated-MVP-Lab](../examples/EX-015-End-to-End-DSMEI-Integrated-MVP-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-016 — Cross-domain transfer

- **Claim:** DSMEI-CL-016; **stage:** R3; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** qualified cross-domain method transfer versus fresh implementation.
- **Strong baseline:** Domain-specific adapters and transfer learning.
- **Independent variables:** domain shift, adaptation budget, source similarity.
- **Primary dependent variable:** cost to reach predeclared target-domain quality.
- **Guardrails and secondary metrics:** negative transfer; hidden target leakage.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Hold out entire domains; compare no-transfer and source-only methods.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-016-Cross-Domain-DSMEI-Application-and-Algorithm-Refactoring-Lab](../examples/EX-016-Cross-Domain-DSMEI-Application-and-Algorithm-Refactoring-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-017 — Mutual matching

- **Claim:** DSMEI-CL-017; **stage:** R2; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** mutual Mountain-Echo versus incremental join.
- **Strong baseline:** Incremental bidirectional relational join.
- **Independent variables:** demand and supply size, missing evidence, update locality.
- **Primary dependent variable:** cost per correct mutual match update.
- **Guardrails and secondary metrics:** one-sided acceptance; stale consent.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Disable directional qualification; vary asymmetric constraints.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab](../examples/EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-018 — Collective resource allocation

- **Claim:** DSMEI-CL-018; **stage:** R4; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** localized candidate discovery plus global solver versus solver with indexed candidates.
- **Strong baseline:** Constraint programming or mixed-integer optimization.
- **Independent variables:** capacity contention, task priority, candidate density.
- **Primary dependent variable:** objective gap at fixed total budget.
- **Guardrails and secondary metrics:** infeasible or double-committed allocation.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Use same solver and objective; ablate candidate localization.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-018-Multi-System-Competition-Cooperation-and-Collective-Intelligence-Lab](../examples/EX-018-Multi-System-Competition-Cooperation-and-Collective-Intelligence-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-019 — Collective learning and inheritance

- **Claim:** DSMEI-CL-019; **stage:** R4; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** qualified cooperation method retention versus tuned shared library.
- **Strong baseline:** Shared workflow library and continual learning.
- **Independent variables:** partner turnover, task novelty, authority changes.
- **Primary dependent variable:** held-out cooperation cost and quality over episodes.
- **Guardrails and secondary metrics:** negative transfer; stale inherited methods.
- **H0:** No practically meaningful improvement over the strong baseline under the common contract.
- **H1:** The proposed intervention improves the primary metric beyond the preregistered margin while satisfying guardrails.
- **Controlled delta / ablation:** Freeze partner learning and shared method retention separately.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab](../examples/EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-020 — Three-valued decision equivalence

- **Claim:** DSMEI-CL-020; **stage:** R0; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** short-circuit versus full pure-predicate evaluation.
- **Strong baseline:** Exhaustive three-valued conjunction.
- **Independent variables:** truth combinations, ordering, missing values.
- **Primary dependent variable:** decision mismatch count.
- **Guardrails and secondary metrics:** diagnostic coverage differences.
- **H0:** At least one in-contract input produces a different decision.
- **H1:** All in-contract inputs produce identical decisions.
- **Controlled delta / ablation:** Introduce side effects or snapshot changes as out-of-contract counterexamples.
- **Falsification and decision:** A single in-contract mismatch refutes the equivalence claim; diagnostic differences alone do not.
- **Starting fixture:** [EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-021 — Conditional computational economy

- **Claim:** DSMEI-CL-021; **stage:** R0; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** reuse versus repeated execution.
- **Strong baseline:** Measured lifecycle cost accounting.
- **Independent variables:** reuse count, fixed cost, maintenance, per-use cost.
- **Primary dependent variable:** observed net benefit.
- **Guardrails and secondary metrics:** quality or authority differences.
- **H0:** Measured net benefit does not agree with the cost model within a preregistered tolerance.
- **H1:** Measured net benefit agrees within tolerance when all modeled assumptions hold.
- **Controlled delta / ablation:** Sweep break-even boundary; include verification and recovery costs.
- **Falsification and decision:** A discrepancy beyond tolerance requires model revision; positive benefit is not guaranteed.
- **Starting fixture:** [EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-022 — Uncertainty-aware linear scoring

- **Claim:** DSMEI-CL-022; **stage:** R0; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** covariance-aware scoring versus independence assumption.
- **Strong baseline:** Covariance-aware statistical ensemble.
- **Independent variables:** correlation, sample size, distribution shift.
- **Primary dependent variable:** variance estimation error on held-out samples.
- **Guardrails and secondary metrics:** miscalibration; unstable covariance.
- **H0:** Covariance-aware estimation offers no meaningful improvement over the diagonal estimator in the tested correlated regime.
- **H1:** Covariance-aware estimation improves held-out variance estimation within the specified regime.
- **Controlled delta / ablation:** Compare known covariance, estimated covariance and diagonal approximation.
- **Falsification and decision:** Reject the comparative advantage for the tested scope if the upper confidence bound does not exceed the margin; otherwise report inconclusive when support criteria are unmet. Any confirmed mandatory contract violation blocks promotion.
- **Starting fixture:** [EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

### DSMEI-TH-023 — Dependency-localized maintenance

- **Claim:** DSMEI-CL-023; **stage:** R2; **status:** PROPOSED / NOT_ASSESSED.
- **Intervention:** typed IDG impact localization versus full rebuild and indexed dependency baseline.
- **Strong baseline:** Versioned build graph and full regression oracle.
- **Independent variables:** edge completeness, delta type, graph topology.
- **Primary dependent variable:** missed impacted assets and maintenance cost.
- **Guardrails and secondary metrics:** stale admission; unnecessary invalidation.
- **H0:** Impact localization misses at least one actually affected asset or offers no meaningful maintenance benefit.
- **H1:** No affected assets are missed in the tested oracle cases, and maintenance cost improves beyond the margin.
- **Controlled delta / ablation:** Inject omitted edges and cycles; compare conservative closure to full oracle.
- **Falsification and decision:** Any missed affected asset refutes the tested soundness requirement; cost improvement must be evaluated separately.
- **Starting fixture:** [EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md). Extend it with independent held-out cases and record the actual implementation and oracle before running the experiment.

## 4. Priority experimental programs

### A. Caller-side perspective mapping

Use at least two independent processes with distinct schemas and independently authored task contracts. Compare caller-owned and responder-owned mapping in a factorial design with physical placement as a separate factor. Exchange authorized IHP projections; introduce semantic, metadata and resource deltas independently. Measure mapping errors, repeated translation work, profile maintenance, communication and disclosure. Test unseen partner schemas and deliberately ambiguous mappings. A responder-side implementation may be more economical in some regimes; the principle assigns task-level responsibility, not mandatory deployment.

### B. Explicit–implicit co-growth

Compare explicit-only, implicit-only, conventional hybrid and DSMEI hybrid arms under matched label and compute budgets. Test all four transfer/assistance flows separately and together. Separate held-out instances from held-out semantic classes. Freeze the oracle before training, prevent source/target leakage, and trace common evidence roots. Report learning curves, calibration, extraction fidelity, independent verification failures and maintenance costs. Distillation agreement is not independent evidence. A manually authored extraction rule is not proof of autonomous method generation.

### C. Growing cooperation method intelligence

Use repeated episodes with changing partners, tasks, permissions and resources. Compare static routing, tuned workflow reuse, local partner learning and authorized shared cooperation learning. Evaluate frozen policies on future episodes as well as online adaptation. Track qualified methods produced, reuse frequency, retention cost, invalidation and transfer failure. A successful episode is not evidence of growth unless subsequent performance or qualified capability changes are attributable to retained learning. Joint qualification and resource feasibility remain independent gates.

## 5. Controlled delta and ablation matrix

| Delta | Hold fixed | Required observation |
|---|---|---|
| Semantic | Resources, authority | Affected mapping and dependent contract review |
| Evidence | Semantics, task scope | Correct updated judgment and localized recall |
| Capability | Evidence snapshot | Routing and applicability changes |
| Resource | Semantic mapping | Feasibility and reservation changes, not semantic invalidation |
| Authority | Technical correctness | Operation-specific admission and retention blocking |
| Metadata | Contract meaning | No unnecessary semantic requalification |

Use single-factor changes first, then factorial combinations to detect interaction effects. Compare complete and ablated systems with identical mandatory safety gates; unsafe ablations are isolated simulations only. Record actual dependencies rather than inferring them from registry associations or mother–child lineage. For IDG experiments use an independent full recomputation oracle and injected missing-edge counterexamples.

## 6. Evidence promotion and reproducibility

Every run must record hypothesis ID, claim ID, run ID, source commit and data digest, environment, baseline versions, task and semantic contracts, authority scope, dependency snapshot, seeds, sample units, budget, raw counters, failures, effect estimates and analysis code. Record the verifier's identity and evidence dependencies. Preserve unsuccessful runs under the same retention policy as successful ones.

An illustration can become EXPERIMENTALLY_TESTED only for the actually executed scope after the run and its evidence are recorded. Qualification PASS requires a separate scoped verification record; operational admission additionally requires current authority, lifecycle, dependencies and resources. No automatic promotion of the 206 candidate registry records follows from this plan. Replication on independent workloads is required before broad comparative claims. MET (Method Evolution and Transfer) separates generation, execution and verification; MTE (Minimal Threshold Evolution) selects a justified minimal intervention after mandatory gates, not merely the cheapest action.

## 7. MVP priorities and relay

R0: finite logic, cost accounting and uncertainty contracts. R1: two independent read-only processes, authenticated IHP exchange, semantic mapping and qualified echoes. R2: persistent registry, typed dependency updates and integrated comparison. R3: held-out semantic transfer, hybrid learning and independent method verification. R4: recursive cooperation, joint resource allocation and collective learning. Advancement requires the preceding stage's applicable contracts to pass; independent research branches may proceed without claiming integrated readiness.

Next research document: `BASELINES-AND-RELATED-WORK.md`. Establish the comparison families and literature review before freezing experimental protocols. Open residuals include real distributed authorization, atomic resource commitment, independent evidence acquisition, unseen semantic transfer, and long-horizon organizational learning. The proposed experiments do not establish language emergence, general autonomous evolution or superiority over existing systems.
