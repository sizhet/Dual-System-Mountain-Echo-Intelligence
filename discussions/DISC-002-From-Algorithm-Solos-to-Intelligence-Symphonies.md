# DISC-002 — From Algorithm Solos to Intelligence Symphonies

## From Algorithm Replacement to Refactoring, Orchestration, and Growing Method Intelligence

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Author:** Sizhe Tan  
**Version:** v0.1.0  
**Discussion date:** December 18, 2026  
**Status:** Reconstructed research discussion; architectural proposals and untested hypotheses.

> The purpose is not to deprive existing intelligence of its value, but to give existing intelligence a new structural life.

## 1. Purpose and provenance

This discussion preserves the first major extension of the original dual-system Mountain-Echo proposal. It records the conceptual transition from treating Structural Intelligence (SI) as a source of alternative algorithms to treating it as an open framework for organizing, inheriting, and progressively evolving existing algorithmic intelligence.

The initiating observation was that the dual-system skeleton should not be understood as an attempt to replace the algorithms already developed in commerce, information retrieval, engineering, or other disciplines. Rather, it should provide those algorithms with an AI-era interface and stage, particularly a stage on which method learning becomes possible.

The metaphor introduced in the discussion was a transition from algorithmic solos to an algorithmic symphony, and ultimately to a self-learning and self-evolving intelligence symphony.

This document is an English reconstruction of the research discussion, not a verbatim transcript. It separates the initiating proposition, subsequent elaboration, critical qualifications, and proposed experiments. The engineering details below are illustrative refinements, not claims of completed implementation.

## 2. The initiating proposition: preserve historical intelligence

A mature search algorithm, numerical solver, database optimizer, or domain-specific rule engine embodies accumulated human intelligence. Its value does not disappear when a new AI architecture becomes available.

An AI system that replaces such an algorithm without examining its applicability, guarantees, cost, and accumulated engineering knowledge may destroy useful intelligence rather than increase it.

The original proposition therefore changes the question:

- Instead of asking which new algorithm should replace the existing algorithm, ask which intelligence responsibility the existing algorithm already performs well.
- Instead of asking whether the algorithm is itself an AI model, ask whether its intelligence can participate in an AI system through a qualified interface.
- Instead of requiring every algorithm to learn internally, ask whether the surrounding organization can learn when, where, and how to use it.

The third question is particularly important. A deterministic algorithm may remain unchanged while the intelligence responsible for selecting and composing it grows substantially.

## 3. Algorithm replacement versus algorithm refactoring

| Dimension | Replacement-first approach | Refactoring-first approach |
|---|---|---|
| Historical assets | Candidates for substitution | Candidates for qualified inheritance |
| Internal computation | Frequently redesigned | Preserved where useful |
| Interface | Often coupled to one application | Explicit responsibility and invocation contract |
| Learning target | New algorithm or model | Selection, composition, adaptation, and organization |
| Validation | New solution performance | Regression plus system-level outcomes |
| Evolution | Migration to another implementation | Incremental, reversible changes |

Refactoring here has a broader meaning than conventional behavior-preserving software refactoring. Conventional refactoring improves internal software structure while preserving observable behavior. Intelligence responsibility refactoring may additionally expose applicability conditions, evidence, resource requirements, and composition opportunities. It may change the surrounding workflow while preserving the incumbent algorithm's qualified computation.

Replacement remains legitimate when evidence demonstrates that an incumbent is inadequate. Refactoring is a default research strategy, not a prohibition on replacement.

## 4. Three stages of intelligence organization

![From algorithm solos to self-evolving symphonies](../figures/Fig-012-From-Algorithm-Solos-to-Self-Evolving-Symphonies.png)

### S0 — Algorithm Solo

A professional algorithm solves a defined problem. Its selection and integration are largely decided outside the algorithm, typically by engineers. It may be exceptionally efficient within its qualified domain.

### S1 — Algorithm Symphony

Multiple algorithms cooperate through explicit interfaces, dependencies, conditions, and verification responsibilities. Their composition can be fixed or dynamically selected. A database index, a neural retrieval model, and a constraint checker may each perform a distinct part of one task.

### S2 — Self-Evolving Intelligence Symphony

The organization itself becomes a learning object. Historical outcomes, counterexamples, costs, and residuals support proposals to change method selection, composition, responsibility allocation, and organization. Candidate changes must be independently qualified before activation.

The metaphor does not imply a permanent central conductor. Coordination responsibilities can be distributed across local control planes, shared contracts, and higher-level FIUs. Nor does the metaphor imply that every task requires a symphony: a qualified solo may remain the best solution.

## 5. The AI-era interface: Intelligence-Ready Algorithms

![Existing algorithm refactoring architecture](../figures/Fig-011-Existing-Algorithm-Refactoring-Architecture.png)

An Intelligence-Ready Algorithm (IRA) is an algorithm whose contribution to an intelligence organization can be described, invoked, qualified, evaluated, composed, and revised or replaced under controlled conditions.

Following DSMEI-012, a reference interface is:

```text
IRA = (id, version, R, I, Q, f, O, V, K)
```

Here `R` describes responsibilities; `I` is the input contract; `Q` is the applicability and admission predicate; `f` is the existing computation; `O` is the output contract; `V` is the verification interface; and `K` describes resource and governance requirements.

An adapter should expose what is known, rather than invent guarantees that the underlying algorithm does not possess. A heuristic score is not automatically a probability. A successful invocation is not automatically a correct result. Missing evidence should be represented explicitly.

The mapping between methods and responsibilities is many-to-many. A single algorithm can support several responsibilities, and several algorithms can compete or cooperate within one responsibility.

## 6. A common stage: the DSMEI interaction skeleton

The original dual-system proposal identified three major responsibilities: 33A, Seed-to-Calling-Driver Intelligence; 33B, Per-Node Echo Intelligence; and 33C, Echo Integration and Adaptive Recalling. Subsequent discussion separated Cross-System Perspective Translation (CPTU) as an additional responsibility.

These responsibilities provide a stage on which existing methods can participate without requiring a universal internal representation.

| Responsibility | Illustrative incumbent methods |
|---|---|
| Seed generation | Interest prediction, event detection, explicit user constraints |
| 33A driver generation | Query expansion, rule-based rewriting, LLM interpretation |
| CPTU | Schema mapping, dual encoders, classifiers, differential-tree dispatch |
| 33B localization | Inverted indexes, range search, nearest-neighbor search |
| 33B qualification | Inventory checks, constraint solvers, domain rules |
| 33C integration | Ranking, diversity selection, evidence aggregation |
| Verification and retention | Regression tests, outcome analysis, controlled experiments |

These mappings are examples, not mandatory placements. The correct allocation depends on the task, evidence, local capabilities, permissions, and costs.

## 7. Bottom-up example: a supply–demand symphony

Consider two independent systems. A buyer system organizes demand by task and constraints; a seller system organizes products by technical attributes and inventory. The buyer requests a laptop for travel, with a maximum price of $1,000, maximum mass of 1.4 kg, and minimum verified battery duration of nine hours.

The following synthetic catalog is deliberately small:

| Product | Price | Mass | Battery evidence |
|---|---:|---:|---|
| P1 | $950 | 1.2 kg | 10 h |
| P2 | $800 | 1.7 kg | 14 h |
| P3 | $850 | 1.3 kg | Unknown |

A text retrieval model may identify all three as travel laptops. A range index efficiently excludes P2 on mass. A constraint checker qualifies P1. P3 remains UNKNOWN with respect to battery duration; it must not be promoted to a verified match or silently treated as a negative result.

The seller can return qualified echoes without transferring its entire catalog. The buyer can request battery evidence for P3 if the expected value of clarification justifies the cost. If a comparable, authorized test later establishes 11 hours, P3 may become qualified for this task.

The important intelligence is not simply the retrieval score. It is the organization of retrieval, constraint checking, evidence qualification, adaptive recalling, and retention. The original algorithms remain useful. Their surrounding method organization becomes learnable.

## 8. Five levels of method learning

| Level | Learning object | Example |
|---|---|---|
| L1 | Parameters and configuration | Tune retrieval threshold |
| L2 | Method selection | Choose index versus neural retrieval |
| L3 | Method composition | Retrieve, filter, verify, then rank |
| L4 | Responsibility allocation | Move qualification to the seller's local system |
| L5 | Organization generation and evolution | Distill a reusable supply–demand FIU |

These levels are functional distinctions, not a mandatory maturity sequence. Parameter learning and structural learning can proceed concurrently. An improvement at L5 need not alter any algorithm's parameters.

The discussion emphasized that L4 and L5 expand the scope of method learning: the organization of intelligence becomes an object of intelligence itself.

## 9. Method generation, execution, and verification

The earlier Method Evolution and Transfer (MET) research distinguishes method generation, execution, and verification. That separation is directly relevant here.

A method generator may propose a new sequence of algorithms. An execution layer invokes the qualified components. A verifier evaluates task outcomes, constraint preservation, and costs. Retention is a separate governed decision.

A proposed organization should not certify itself merely because its components agree. For example, a retrieval model trained on historical ranking decisions and a ranking model trained on the same decisions may produce correlated errors. Independent outcome evidence is required where correctness matters.

A reference learning cycle is:

```text
localize historical method
    -> propose bounded organizational delta
    -> qualify interfaces and permissions
    -> execute in controlled setting
    -> verify against incumbent and task contract
    -> retain, revise, reject, or roll back
```

Minimal Threshold Evolution (MTE) motivates the smallest justified structural change. MET concerns method evolution and transfer. These terms are distinct.

## 10. Refactoring as a method-learning responsibility

A further research opening emerged during the discussion: the refactoring process itself may become learnable.

Initially, engineers identify an algorithm's responsibility and write an adapter. An LLM may assist in extracting interface candidates, applicability assumptions, and tests from authorized documentation. A verifier checks the adapter against actual behavior. Qualified examples of this process can then be retained as refactoring methods.

A future refactoring intelligence unit could localize similar historical integrations, propose candidate adapters, identify missing evidence, and recommend bounded experiments. It must not infer authority to deploy code, modify security boundaries, or retain proprietary assets merely from its ability to generate an adapter.

This is a secondary intelligence responsibility: it supports the organization of professional computation rather than directly solving the original domain problem. Its own methods can be generated, executed, verified, and evolved.

## 11. Minimum Necessary Refactoring

A key qualification of the original metaphor is that more structure is not necessarily more intelligence.

A minimal adapter may be sufficient. A fixed workflow may outperform a dynamic organization on a stable task. A deterministic method may be faster and more reliable than an LLM-mediated invocation. A new registry or control plane may impose maintenance costs that exceed its benefits.

The proposed principle is **Minimum Necessary Refactoring**: preserve qualified computation; expose only the additional responsibilities and interfaces justified by the task; increase structural complexity only when verified outcomes support it.

For a candidate organization `o`, an illustrative lifecycle objective is:

```text
J(o) = E[execution + discovery + verification + rework]
       + build_cost(o)/N + maintenance_cost(o)/N
```

Here `N` is the expected number of qualified uses within a defined horizon. Minimize this objective subject to task quality, hard constraints, authorization, and reliability requirements. Costs must use a consistent unit or a documented multi-objective comparison. The formula is a proposed accounting model, not an established optimality theorem.

## 12. In-situ intelligence and the three sites of growth

Refactoring need not centralize algorithms or their data. A qualified request may be sent to the system that already possesses the relevant computation, and only the authorized echo returned.

Three logical sites can retain different intelligence:

| Site | Candidate retained intelligence |
|---|---|
| A | Demand interpretation, driver generation, echo integration methods |
| B | Local search, response qualification, specialized execution methods |
| X (interaction layer) | Authorized mappings, reusable contracts, cooperation methods |

X need not be a central repository. Shared intelligence may be represented through distributed agreements, versioned references, or compatible local records. Ownership and authorization remain explicit.

This connects the algorithm symphony proposition to the subsequent discussion of in-situ computation and in-situ growth.

## 13. Critical reflections and related research boundaries

The discussion does not claim that algorithm orchestration, modular software, workflow learning, AutoML, service composition, or multi-agent coordination are new. These established research areas provide important baselines and potential assets for refactoring.

The proposed DSMEI research emphasis is their integration with independently growing systems, cross-perspective localization, qualified calling and echoing, residual-driven adaptation, and learning at the level of intelligence responsibilities.

Several unresolved issues remain:

- Interface overhead can erase computational savings.
- Dynamic method selection can introduce instability or hidden dependencies.
- Historical success can be misleading under distribution shift.
- An organization can amplify correlated errors among its components.
- A learned orchestration policy may be harder to audit than a fixed workflow.
- Excessive specialization can fragment registries and increase maintenance costs.

The symphony metaphor is useful only if these issues are treated as engineering problems rather than hidden behind architectural language. Formal related-work and priority claims require a separate literature review.

## 14. Proposed controlled experiments

Use the same task distribution, data access, incumbent algorithms, and quality requirements across the following configurations:

| Baseline | Configuration |
|---|---|
| B0 | Standalone incumbent algorithm |
| B1 | Incumbent with typed adapter |
| B2 | Fixed multi-algorithm composition |
| B3 | Dynamic qualified dispatch and adaptive recalling |
| B4 | Outcome-linked learning and versioned organizational evolution |

Evaluate both stable and changing task distributions. Include sparse data, new perspectives, missing evidence, changed constraints, and component failure. Use chronological or held-out evaluation to prevent historical outcome leakage. Compare quality at matched resource budgets, and cost at matched quality thresholds.

Measure task success, hard-constraint violations, recall, latency, communication, verification effort, adapter maintenance, path reuse, and adaptation cost. Report uncertainty and failure cases. Include a no-change baseline to test whether a proposed structural modification is necessary.

Candidate hypotheses are:

- D2-H1: Typed adapters improve reuse across tasks without unacceptable regression or overhead.
- D2-H2: Qualified composition improves selected multi-responsibility tasks relative to a standalone incumbent.
- D2-H3: Dynamic dispatch improves adaptation under changing conditions, but not necessarily under stable conditions.
- D2-H4: Outcome-linked retention reduces repeated exploration cost over a specified lifecycle horizon.
- D2-H5: Minimum Necessary Refactoring reduces unnecessary organizational growth relative to unrestricted candidate creation.

These are local discussion identifiers, to be reconciled with the canonical hypothesis registry. None has been experimentally established in this document.

## 15. Integrated consensus and research high-water marks

The discussion reached the following architectural consensus:

1. Existing algorithms are historical intelligence assets, not presumptive obstacles to AI evolution.
2. A qualified interface can enable an algorithm to participate in method learning without requiring the algorithm itself to learn.
3. Intelligence organization has responsibilities beyond those of its participating nodes.
4. Method learning can extend from parameters and selection to composition, responsibility allocation, and organization evolution.
5. Refactoring itself can become a candidate secondary intelligence responsibility.
6. A growing organization should learn when to preserve a solo, when to compose a symphony, and when to simplify or retire a composition.

The principal research statement is:

> From Algorithm Replacement to Growing Algorithm Orchestration. The primary purpose of Dual-System Mountain-Echo Intelligence is not to replace existing domain algorithms, but to provide an open structural framework through which these algorithms can be refactored, qualified, composed, coordinated, and progressively integrated into growing method-learning systems. The objective is to transform isolated algorithmic solos into coordinated intelligence symphonies, and ultimately into self-learning and self-evolving symphonies of intelligence.

This is a research direction, not an assertion that the envisioned self-evolving system has already been realized.

## 16. Research relay and repository connections

- [Original dual-system proposal](DISC-001-Original-Dual-System-Mountain-Echo-Proposal.md)
- [Next discussion: in-situ computation and growth](DISC-003-In-Situ-Computation-and-In-Situ-Growth.md)
- [DSMEI-012: Algorithm refactoring](../papers/DSMEI-012-From-Algorithm-Replacement-to-Algorithm-Refactoring.md)
- [DSMEI-013: Intelligence-ready algorithms](../papers/DSMEI-013-Intelligence-Ready-Algorithms-and-Open-Method-Interfaces.md)
- [DSMEI-014: Intelligence symphonies](../papers/DSMEI-014-From-Algorithm-Solos-to-Self-Evolving-Intelligence-Symphonies.md)
- [DSMEI-028: Secondary intelligence structures](../papers/DSMEI-028-Cross-System-Method-Learning-and-Secondary-Intelligence-Structures.md)
- [SPEC-012: Algorithm adapter](../specs/SPEC-012-Intelligence-Ready-Algorithm-Adapter.md)
- [EX-005: Refactoring existing algorithms](../examples/EX-005-Refactoring-Existing-Search-and-Recommendation-Algorithms.md)
- [EX-006: Solo versus symphony](../examples/EX-006-Algorithm-Solo-versus-Coordinated-Algorithm-Symphony.md)
- [EXT-006: Autonomous refactoring method learning](../extensions/EXT-006-Autonomous-Algorithm-Refactoring-Method-Learning.md)
- [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer)
- [Flow Intelligence Units](https://github.com/sizhet/Flow-Intelligence-Units)

Planned figures and forward references are subject to repository-level release verification. The catalog is synthetic, the evaluation protocol is proposed, and no benchmark results are reported.

**Closing reflection:** Let qualified algorithms retain their professional strengths. Let their interfaces enable cooperation. Let verified cooperation become reusable method intelligence. Let the organization evolve only where evidence justifies change.
