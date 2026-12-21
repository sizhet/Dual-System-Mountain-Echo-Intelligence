# Ablation and Controlled Delta Experiments

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0 — proposed research design  
**Status:** Candidate experiments; no new system-level results claimed.

## 1. Purpose and research responsibility

This document specifies active structural experimentation as a method for discovering intelligence responsibilities, rather than merely ranking completed systems. Its primary object is the contribution of a qualified structure, method, dependency, interaction or organization under an explicit intervention and workload. It complements the [experiment protocol](EXPERIMENT-PROTOCOL.md), [benchmark design](BENCHMARK-DESIGN.md), [metrics](METRICS-AND-EVALUATION.md), and [testable hypotheses](TESTABLE-HYPOTHESES.md). Those documents govern evidence admission, workloads, metric definitions and claim-specific decisions respectively; this document does not replace them.

Ablation is not automatically causal attribution. Removing a component can change information access, capacity, tuning opportunities or downstream behavior. An observed difference belongs to the specified intervention and context, not necessarily to an intrinsic component value. Intelligence responsibility discovery requires a defensible comparator, an independent oracle and subsequent qualification of any proposed reallocation.

## 2. Four intervention families

| Family | Intervention | Required comparator |
|---|---|---|
| Structural ablation | Remove, replace or freeze a component or method | Full candidate and strong conventional replacement |
| Controlled delta | Change a versioned environmental or asset projection | Same snapshot without delta and full updated oracle |
| Responsibility reallocation | Change ownership of a responsibility independently of physical placement | Alternative ownership with matched information and permissions |
| Controlled evolution | Repair, extract, merge, retire or introduce a candidate asset | Frozen system and strongest applicable adaptive baseline |

Use replacement ablations where removal makes a system unusable. Report structural absence separately from disabling learning, freezing a learned asset, or replacing a method with a conventional implementation. Never disable mandatory safety, authorization or correctness checks in live operation. Unsafe variants are isolated simulations with synthetic data and no external effects.

## 3. Common experimental contract

Preregister the intervention, unit of analysis, target population, baseline tuning budget, workload and delta schedule, primary endpoint, practical effect margin, quality noninferiority margin, stopping rule and multiplicity policy. Freeze task semantics, oracle, evidence availability, authority, resource envelope and measurement instrumentation unless they are the named intervention. Randomize paired workload order and block by partner, task family or episode; use independent seeds and reset state for static comparisons. For growth experiments preserve state only within the assigned trajectory and isolate training from frozen future evaluation. Report missing runs, timeouts and failures rather than silently excluding them.

For a higher-is-better utility Y, define the paired ablation contrast D = Y(full) − Y(ablated). Reverse the sign for lower-is-better costs. For a delta, record both pre/post values and the matched no-delta trajectory; the difference-in-differences contrast is (Y_treated,post − Y_treated,pre) − (Y_control,post − Y_control,pre). Its interpretation requires a credible counterfactual; randomization or justified parallel trends and no uncontrolled spillovers are necessary. For binary factors A and B, the interaction contrast is Y11 − Y10 − Y01 + Y00. Nonzero interaction indicates context-dependent joint contribution, not a universal decomposition of intelligence.

Use clustered or paired uncertainty estimates appropriate to the unit of assignment. Follow the hypothesis ledger's preregistered margin m: support requires the lower confidence bound of D to exceed m and all guardrails to pass; an upper bound at or below m rejects the scoped superiority claim; otherwise the result is inconclusive. Apply the planned multiplicity correction (e.g., Holm) across confirmatory contrasts. Exploratory residual discovery is labeled separately. Do not use a failed significance test as proof of equivalence.

## 4. Controlled delta matrix

| Delta | Change | Hold fixed | Required observation |
|---|---|---|---|
| Semantic | Unit, scope, meaning or contract revision | Evidence, authority and resources | Dependent mapping review; independent mappings remain reusable |
| Evidence | New, superseded or conflicting observation | Semantics and task scope | Updated decision, provenance and localized recall |
| Capability | Method applicability or service availability | Evidence snapshot and semantics | Routing and applicability review |
| Resource | Capacity, budget or latency envelope | Meaning and evidence | Feasibility and reservation review, not automatic semantic invalidation |
| Authority | Execution, disclosure, training or retention grant | Technical correctness | Operation-specific admission blocked where revoked |
| Metadata | Description or non-consumed label | Contract meaning and consumed projections | No unnecessary semantic requalification |

Start with one delta per run, then test interactions, repeated updates, out-of-order delivery, duplicate events and reconciliation. Compare against a full updated oracle. Unknown dependency selectors trigger conservative review. Historical truth and current operational admission are distinct. A plan is not a reservation; lineage is not an executable dependency.

## 5. Candidate experiment suites

All suites below are proposed. IDs are local research identifiers, not registered operational assets. TH references use the DSMEI-TH namespace. R0–R4 denote the existing MVP stages; a suite spanning stages does not change the canonical hypothesis assignment.

### DSMEI-AD-001 — Localization and boundary coverage

**Stage:** R1. **Hypotheses:** TH-001. **Seeds:** [EX-001](../examples/EX-001-Minimal-Dual-System-Mountain-Echo-Lab.md).

- **Intervention and comparator:** Replace sequential differential localization with a tuned indexed discovery baseline; separately remove boundary compensation in an isolated copy.
- **Primary observations:** Eligible-responder recall, candidate count and total search cost; compare against exhaustive eligible-set oracle.
- **Controlled challenge:** Inject a nearest eligible responder across a partition boundary; vary partition density and query location.
- **Falsification / boundary:** A missed eligible responder defeats a completeness claim; equal recall with no cost gain defeats the scoped economy claim.

### DSMEI-AD-002 — Caller–responder responsibility and placement

**Stage:** R1. **Hypotheses:** TH-002. **Seeds:** [EX-002](../examples/EX-002-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking-Lab.md).

- **Intervention and comparator:** Cross caller-owned versus responder-owned mapping with caller-side versus responder-side execution placement (2×2); retain both parties’ admission checks.
- **Primary observations:** Mapping error, repeated translation work, IHP maintenance, disclosure and communication cost.
- **Controlled challenge:** Change one partner schema, then independently change capacity and metadata.
- **Falsification / boundary:** No advantage under matched information or an advantage explained solely by placement weakens the responsibility hypothesis.

### DSMEI-AD-003 — Calling driver and echo qualification

**Stage:** R1. **Hypotheses:** TH-003, TH-004. **Seeds:** [EX-003](../examples/EX-003-Generalized-Calling-Driver-and-Adaptive-Dispatch-Lab.md), [EX-004](../examples/EX-004-Per-Node-Echo-Intelligence-and-Response-Qualification-Lab.md).

- **Intervention and comparator:** Compare typed RPC/templates with generalized drivers; replace adaptive dispatch with fixed dispatch; simulate removal of echo checks only in a non-operational sandbox.
- **Primary observations:** Task completion, false acceptance, clarification cost and diagnostic completeness.
- **Controlled challenge:** Supply incompatible driver versions, ambiguous units, unauthorized or stale echoes.
- **Falsification / boundary:** Any false admission blocks promotion; a tuned typed interface matching all outcomes limits the claimed advantage.

### DSMEI-AD-004 — Evidence grouping and selective recall

**Stage:** R2. **Hypotheses:** TH-005. **Seeds:** [EX-005](../examples/EX-005-Echo-Integration-Grouping-and-Residual-Localization-Lab.md).

- **Intervention and comparator:** Replace root-aware grouping with naive counting in simulation; compare selective recall against full recomputation and conventional incremental caching.
- **Primary observations:** Unique evidence roots, decision agreement, missed invalidation and lifecycle cost.
- **Controlled challenge:** Duplicate an evidence root, inject conflict, then supersede one evidence revision.
- **Falsification / boundary:** Duplicate evidence must not increase independent support; disagreement with full oracle rejects soundness.

### DSMEI-AD-005 — In-situ computation and refactoring

**Stage:** R1–R2. **Hypotheses:** TH-006, TH-007, TH-015. **Seeds:** [EX-006](../examples/EX-006-In-Situ-Computation-and-Three-Site-Intelligence-Growth-Lab.md), [EX-007](../examples/EX-007-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Lab.md), [EX-015](../examples/EX-015-End-to-End-DSMEI-Integrated-MVP-Lab.md).

- **Intervention and comparator:** Compare remote execution, conventional cached RPC, adapter-only refactoring and DSMEI responsibility extraction; match access rights.
- **Primary observations:** Transferred bytes, regression failures, adaptation effort and end-to-end cost.
- **Controlled challenge:** Change a local contract while preserving unrelated functions; vary communication latency and data size.
- **Falsification / boundary:** A local speed gain offset by integration or maintenance cost is not a lifecycle advantage.

### DSMEI-AD-006 — Semantic and protocol growth

**Stage:** R3. **Hypotheses:** TH-008, TH-010. **Seeds:** [EX-008](../examples/EX-008-Interaction-Driven-Language-Growth-and-Semantic-Qualification-Lab.md), [EX-010](../examples/EX-010-Growing-Interaction-Protocol-and-Intelligence-Interoperability-Lab.md).

- **Intervention and comparator:** Compare fixed vocabulary, tuned active semantic alignment and retained qualified mappings; disable retention or compositional reuse separately.
- **Primary observations:** Held-out semantic-class coverage, clarification cost, false equivalence and regression.
- **Controlled challenge:** Introduce an ambiguous symbol and later revise its meaning; reserve unseen semantic classes.
- **Falsification / boundary:** Instance memorization without semantic generalization does not support language-growth claims.

### DSMEI-AD-007 — Calling paths and responsibility discovery

**Stage:** R3. **Hypotheses:** TH-009, TH-013. **Seeds:** [EX-009](../examples/EX-009-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths-Lab.md), [EX-013](../examples/EX-013-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution-Lab.md).

- **Intervention and comparator:** Compare fixed workflow, adaptive workflow planner, path reuse, and responsibility reallocation; include an expert-refactored comparator.
- **Primary observations:** Qualified path reuse, residual resolution, coupling, verification burden and net benefit.
- **Controlled challenge:** Inject a bottleneck, redundant computation or an unowned residual.
- **Falsification / boundary:** A shorter path or fewer modules alone does not establish improvement; reject if joint quality deteriorates.

### DSMEI-AD-008 — Explicit–implicit co-growth and transfer

**Stage:** R3. **Hypotheses:** TH-011, TH-016. **Seeds:** [EX-011](../examples/EX-011-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation-Lab.md), [EX-016](../examples/EX-016-Cross-Domain-DSMEI-Application-and-Algorithm-Refactoring-Lab.md).

- **Intervention and comparator:** Compare explicit-only, implicit-only, conventional hybrid and DSMEI hybrid; ablate F1–F4 individually and selected combinations.
- **Primary observations:** Held-out class accuracy, extraction fidelity, calibration, verification failures, transfer gain and total learning cost.
- **Controlled challenge:** Shift semantic classes and partner distributions without exposing test labels.
- **Falsification / boundary:** Shared training roots are not independent confirmation; no held-out gain or negative transfer limits the claim.

### DSMEI-AD-009 — Retention and conditional inheritance

**Stage:** R2–R3. **Hypotheses:** TH-014. **Seeds:** [EX-014](../examples/EX-014-Integrated-Validation-Governance-and-Evolution-Control-Lab.md).

- **Intervention and comparator:** Compare no retention, conventional versioned reuse, unconditional inheritance in simulation, and dependency-qualified retention.
- **Primary observations:** Qualified reuse, false inheritance, requalification cost and lifecycle net benefit.
- **Controlled challenge:** Change one consumed semantic projection, then revoke retention authority independently.
- **Falsification / boundary:** Stale or unauthorized reuse blocks admission; retention with negative net benefit is not economically justified.

### DSMEI-AD-010 — Recursive composition and allocation

**Stage:** R4. **Hypotheses:** TH-012, TH-018. **Seeds:** [EX-012](../examples/EX-012-Recursive-Multi-System-Composition-and-Intelligence-Orchestration-Lab.md), [EX-018](../examples/EX-018-Multi-System-Competition-Cooperation-and-Collective-Intelligence-Lab.md).

- **Intervention and comparator:** Compare tuned workflow/constraint solver with recursive composition; ablate joint qualification or canonical resource accounting only in simulation.
- **Primary observations:** Joint feasibility, objective value, resource conflicts and orchestration cost.
- **Controlled challenge:** Reduce shared capacity, revoke a member grant, and introduce a cyclic delegation candidate.
- **Falsification / boundary:** Member-level passes do not establish joint feasibility; double allocation rejects the candidate.

### DSMEI-AD-011 — Mutual matching

**Stage:** R2. **Hypotheses:** TH-017. **Seeds:** [EX-017](../examples/EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab.md).

- **Intervention and comparator:** Compare one-way search, full bidirectional join, tuned incremental join and DSMEI mutual matching.
- **Primary observations:** Pairwise decision agreement, affected pairs, predicate evaluations and maintenance cost.
- **Controlled challenge:** Change one supplier capability or demand threshold; preserve unrelated records.
- **Falsification / boundary:** Any missed affected pair rejects soundness; parity with incremental join is not unique advantage.

### DSMEI-AD-012 — Collective learning

**Stage:** R4. **Hypotheses:** TH-019. **Seeds:** [EX-019](../examples/EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md).

- **Intervention and comparator:** Compare static routing, workflow reuse, local partner learning and authorized shared cooperation learning.
- **Primary observations:** Frozen future-episode performance, qualified method reuse, transfer failure, learning and recovery costs.
- **Controlled challenge:** Change partners, task distributions, permissions and resources in randomized episode blocks.
- **Falsification / boundary:** Successful current cooperation without future attributable improvement is not collective learning.

### DSMEI-AD-013 — Formal and economic controls

**Stage:** R0. **Hypotheses:** TH-020, TH-021, TH-022. **Seeds:** [EX-020](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md).

- **Intervention and comparator:** Compare full versus short-circuit decisions, measured lifecycle accounting versus simplified cost model, covariance-aware versus diagonal uncertainty.
- **Primary observations:** Decision equivalence, diagnostic coverage, cost prediction error and uncertainty calibration.
- **Controlled challenge:** Vary truth assignments, reuse horizon and evidence correlation independently.
- **Falsification / boundary:** Violation of assumptions limits the formal result; decision equivalence does not imply diagnostic equivalence.

### DSMEI-AD-014 — Dependency-localized requalification

**Stage:** R2. **Hypotheses:** TH-023. **Seeds:** [EX-020](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md).

- **Intervention and comparator:** Compare full regression oracle, conventional build graph and typed IDG; inject missing edges and unknown selectors in isolated copies.
- **Primary observations:** Missed invalidation, impact precision, traversal and maintenance cost.
- **Controlled challenge:** Change a consumed projection, unrelated metadata, authority and resource constraints separately.
- **Falsification / boundary:** A missed required review rejects soundness; conservative over-invalidation is a measurable cost, not proof of incorrectness.

## 6. Priority factorial programs

### A. Responsibility versus deployment

Use two independently maintained processes with different schemas and authorized IHP projections. The caller-owned arm owns task-level perspective selection and qualification; the responder-owned comparator performs mapping responsibility under the same task information. Cross ownership with physical execution location. Both parties retain local admission and verification. Record the four cell means, main effects and interaction, and stratify by partner novelty, schema change frequency and task complexity. A delegated translator can be compatible with caller ownership. Do not confuse responsibility assignment with network placement.

### B. Four-flow hybrid ablation

F1 transfers qualified explicit examples to implicit learning; F2 extracts explicit candidate methods from implicit intelligence; F3 explicitly qualifies implicit proposals; F4 uses implicit proposals to guide explicit structural growth. F1/F2 are transfer flows; F3/F4 are assistance flows. Compare four architecture arms and, where feasible, a 2^4 factorial over optional flows. For F3-off retain an independent conventional verifier; an unverified proposal must never be operationally admitted. If a combination is infeasible, report it as such rather than assigning a zero score. Use equal training information, compute and tuning budgets; account for extra verification and extraction work. Distinguish held-out instances from unseen semantic classes. Trace common evidence roots and report negative transfer.

### C. Cooperation learning trajectories

Assign entire partner/task trajectories to static routing, tuned workflow reuse, local partner learning or shared cooperation learning. Use the same episode distribution and permissions; shared learning receives no extra private information without a matched authorized comparator. Evaluate frozen policies on future episodes and separately measure online recovery after changes. Report capability gains and losses, qualified retained methods, invalidation and total cost. A single successful cooperation episode is not evidence of growth.

## 7. Controlled evolution and MTE

Minimal Threshold Evolution (MTE) selects the smallest justified intervention under a declared intervention ordering, not necessarily the smallest code patch. Method Evolution and Transfer (MET) separates generation, execution and verification. Compare local repair, conventional reuse, responsibility reallocation, extraction, merge/retirement and deferral. Record implementation, migration, verification, communication, maintenance and recovery costs. For a fixed reuse horizon N and comparable quality, the simplified incremental net benefit is N(d−h)−B−M, with baseline per-use cost d, candidate cost h, build cost B and maintenance cost M. Measure the full lifecycle when costs vary; no economic benefit overrides mandatory qualification. Preserve negative results and rollback limitations. Requalification is scope-specific, and external effects cannot be assumed reversible.

## 8. Executable reference illustration

The following synthetic arithmetic illustrates interaction contrasts, a controlled-delta contrast, and noncompensatory admission. It does not implement DSMEI, estimate causal effects from real data, or test distributed systems.

```python
from itertools import product

def interaction(y):
    return y[1,1] - y[1,0] - y[0,1] + y[0,0]

def delta_contrast(t0, t1, c0, c1):
    return (t1-t0) - (c1-c0)

def net(n, d, h, build, maintain):
    return n*(d-h)-build-maintain

def admit(gates, benefit):
    return bool(gates) and all(g is True for g in gates) and benefit > 0

assert interaction({(0,0):10,(1,0):12,(0,1):13,(1,1):15}) == 0
assert interaction({(0,0):10,(1,0):12,(0,1):13,(1,1):18}) == 3
assert delta_contrast(10,14,10,12) == 2
assert net(7,10,6,20,8) == 0
assert net(8,10,6,20,8) == 4
assert admit([True,True],4)
assert not admit([True,None],4)
assert not admit([True,False],100)
assert not admit([True,True],0)
assert not admit([],100)
for gates in product([True,False,None], repeat=3):
    assert admit(gates,1) == (gates == (True,True,True))
```

## 9. Evidence ledger and relay

Each run records experiment ID, hypothesis IDs, intervention revision, baseline revision, immutable pre/post snapshots, delta ID and changed projection, dependency snapshot, authority scope, workload digest, seed, environment, generator/executor/verifier identities and shared evidence roots, raw observations, cost counters, failures, analysis revision and uncertainty. Record functional qualification, comparative evidence and operational admission separately. Use the [open residual ledger](OPEN-RESIDUALS-AND-RELAY.md) for counterexamples and unresolved effects; use the [research priorities](RESEARCH-PRIORITIES.md) and [MVP roadmap](MVP-VALIDATION-ROADMAP.md) to select the next feasible experiment. Consult [comparative advantages and limitations](COMPARATIVE-ADVANTAGES-AND-LIMITATIONS.md) before promoting any claim.

Relay deliverables include a minimal reproducible case, frozen comparator, executable intervention, raw evidence, independent review, applicability boundary and new residuals. SISL is a natural research home for responsibility extraction and boundary compensation; NCII for conditional inheritance; MET for method learning; FIU for recursive composition; BUSI for partner and organization learning. These are proposed research interfaces, not assertions of cross-repository implementation or release status.

The long-term research hypothesis is that active structural experimentation can become a reusable secondary intelligence structure for diagnosing and guiding intelligence evolution. It must itself be independently qualified, economically justified and subject to regression monitoring.
