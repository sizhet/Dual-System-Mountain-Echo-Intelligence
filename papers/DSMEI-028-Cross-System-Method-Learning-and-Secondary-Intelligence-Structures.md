# DSMEI-028 — Cross-System Method Learning and Secondary Intelligence Structures

**Subtitle:** From Interaction Residuals to Intelligence Responsibility Discovery and Growing Structural Organization  
**Author:** Sizhe Tan  
**Version:** v0.1.0  
**Status:** Research proposal and reference architecture; empirical validation pending  
**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)

## Abstract

Dual-System Mountain-Echo Intelligence (DSMEI) treats interaction between independently growing intelligence systems as a potential source of new intelligence, rather than merely a mechanism for consuming existing capabilities. Repeated calling, perspective translation, qualified echoing, integration, and adaptive recalling may reveal recurring intelligence responsibilities that are not adequately represented by the original systems. This paper proposes a method-learning architecture through which such responsibilities can be localized, experimentally separated, qualified, and organized into secondary intelligence structures. The Cross-System Perspective Translation Unit (CPTU) serves as a canonical example: a recurring cross-system translation requirement becomes a separately evaluable responsibility with explicit differential-tree methods, implicit ANN or Transformer implementations, and a hybrid Control Plane. The proposal distinguishes learning methods within an existing responsibility from learning how to discover and reorganize responsibilities themselves. It introduces a lifecycle, economic admission criteria, ownership boundaries, controlled proliferation mechanisms, and a staged validation laboratory. The architecture is a research hypothesis, not a claim that autonomous structural discovery has already been achieved.

**Keywords:** structural intelligence, method learning, secondary intelligence structure, Mountain-Echo, CPTU, responsibility discovery, differential tree, FIU, in-situ growth, MTE, MET.

## 1. From interaction to intelligence production

A conventional interaction architecture starts with a known collection of services and asks how they should exchange requests. DSMEI additionally asks what new intelligence responsibilities become visible through the interaction itself.

Consider two systems A and B. A generates a calling driver using its own perspectives. B interprets the driver using its independently developed perspectives, executes local methods, and returns qualified echoes. A integrates these echoes and decides whether to act, recall, or retain a residual. Repetition exposes translation failures, unnecessary searches, incompatible granularities, and recurring coordination costs.

These residuals are potential seeds of new method intelligence. Some can be repaired inside existing nodes. Others may justify a separately organized responsibility. Neither repetition nor complexity alone establishes that a new structure is necessary.

The proposed transition is:

```text
Cross-system interaction
  -> localized recurring residual
  -> candidate intelligence responsibility
  -> candidate methods and controlled experiments
  -> qualified responsibility boundary
  -> secondary intelligence structure, if justified
  -> new interaction capability and new residuals
```

The stable DSMEI skeleton remains 33A (calling-driver generation), CPTU (cross-system perspective translation), 33B (per-node echo intelligence), and 33C (echo integration and adaptive recalling). The implementations and allocations of these responsibilities remain open to evidence-driven evolution.

## 2. What makes a structure secondary?

A secondary intelligence structure is defined here functionally: an organized intelligence responsibility that operates on, supports, coordinates, evaluates, or transforms the intelligence operations of a reference structure. The designation is relative to that reference, not a universal hierarchy of intelligence.

A product localization tree may be primary relative to a product-search task. A structure that learns which product perspectives to activate from a caller's intent is secondary relative to that localization operation. The same translation structure may itself be primary relative to a translation task.

A secondary structure need not be a separate physical service, neural network, agent, or database. It may initially be a small module with a typed interface and independent evaluation. Nor does every auxiliary function qualify as growing intelligence: a fixed adapter may provide a useful structural responsibility without possessing a method-learning mechanism.

The proposed distinction is between a responsibility boundary, its implementation, and its capacity for growth. These must not be conflated.

## 3. Five levels of method learning

| Level | Learning object | Illustrative outcome |
|---|---|---|
| L1 | Parameters and configuration | Better translation threshold |
| L2 | Method selection | Choose explicit mapping or ANN |
| L3 | Method composition | Retrieve, translate, qualify, then recall |
| L4 | Responsibility allocation | Separate translation from local search |
| L5 | Organization generation and evolution | Create, merge, or retire a qualified secondary structure |

These levels are an analytical axis, not mandatory stages. A system may learn composition without changing its responsibility boundaries. L4 and L5 are especially important because they change how intelligence is organized, rather than only how an existing operation is performed.

Method generation, execution, and verification remain distinguishable at every level. A method that proposes a new responsibility must not automatically authorize or validate its own proposal.

## 4. A reference model for secondary structures

For engineering discussion, define a candidate structure as

$$
S=(r,I,O,M,L,V,K,H),
$$

where r is the responsibility descriptor, I and O are typed input and output contracts, M is the method family, L is localization and dispatch intelligence, V is the qualification and verification interface, K is the Control Plane and governance metadata, and H is versioned history, evidence, and residuals.

This is a functional projection for DSMEI, not a replacement for the existing Brain Unit or FIU models. Each component can initially be implemented minimally. A small registry and a deterministic method may suffice before a growing differential tree or learned model is warranted.

The responsibility descriptor specifies the reference structure, supported task scope, applicability, dependencies, exclusions, and expected outcomes. Output contracts should expose uncertainty, provenance, costs, and unresolved residuals where relevant. Missing evidence must remain missing rather than being converted into fabricated confidence.

## 5. Responsibility discovery as a learning problem

Let a qualified interaction trace contain the task context, driver, selected perspectives, methods, echoes, outcome evidence, resource costs, and residuals. A discovery method examines a collection of authorized traces and proposes a candidate responsibility with a bounded scope and a falsifiable rationale.

Candidate signals include repeated translation failures, duplicated methods across nodes, recurrent verification gaps, costly calling-path rediscovery, repeated incompatibility between granularities, and stable patterns of cooperation. A single consequential counterexample may also justify investigation, even without recurrence.

Discovery must distinguish a missing capability from a missing method, an incorrect dispatch decision, a data-quality issue, a permission restriction, or a genuinely new responsibility. Otherwise, the system may proliferate structures to compensate for ordinary defects.

An LLM can propose candidate decompositions; an ANN can identify recurring patterns; a differential tree can localize contrasting cases; human domain experts can provide constraints and counterexamples. These are candidate-generation methods, not sources of automatic qualification.

## 6. CPTU as the canonical secondary structure

The CPTU emerges from a concrete responsibility gap: A's calling perspectives are not necessarily B's localization perspectives. Translation is neither final matching nor local execution. It can therefore be separated and evaluated as an independent responsibility.

Its three proposed levels are:

| Level | Responsibility | Output |
|---|---|---|
| T1 | Perspective selection | Candidate target perspectives |
| T2 | Driver translation | Qualified local drivers and constraints |
| T3 | Localization method generation | Candidate search composition, granularity, and ordering |

For a driver d and context c, a translation method returns candidate tuples (p, d_local, q, u), representing target perspective, local driver, qualification information, and uncertainty. Qualification may be categorical or evidence-based; numerical confidence requires calibration.

The CPTU may employ an explicit mapping, a differential-tree dispatch structure, an ANN, a Transformer, an LLM-assisted candidate generator, or a qualified combination. Its value must be measured by downstream localization and task outcomes, not merely agreement with historical translation labels.

![Cross-system perspective translation unit](../figures/Fig-006-Cross-System-Perspective-Translation-Unit.png)

## 7. Explicit–implicit co-growth within a secondary structure

A secondary responsibility can have multiple implementations. DSMEI-026 and DSMEI-027 propose fast local differential-tree growth and slower aggregate model learning, linked through four distinct intelligence flows:

| Flow | Function |
|---|---|
| Tree-to-ANN | Transfer qualified examples and methods into model learning |
| ANN-to-Tree | Propose explicit candidate mappings or methods |
| Tree qualification of ANN | Check applicability, constraints, and evidence |
| ANN guidance of tree growth | Suggest gaps, branches, and controlled experiments |

A candidate extracted from a model is not qualified simply because it reproduces that model's output. Likewise, a tree that trained the model is not independent evidence of correctness. Outcome-linked evaluation and held-out counterexamples are necessary to reduce circular reinforcement.

The hybrid Control Plane should choose the least costly qualified implementation for the current task, with fallback and recovery when uncertainty remains. A simple explicit mapping may remain preferable even after extensive model training.

![Hybrid translation control plane](../figures/Fig-022-Bidirectional-Distillation-and-Hybrid-Control-Plane.png)

## 8. Beyond CPTU: candidate responsibility families

| Recurring interaction gap | Candidate secondary responsibility |
|---|---|
| Uncertain driver representation | Calling-driver selection intelligence |
| Heterogeneous perspectives | CPTU |
| Conflicting or correlated echoes | Scoring-tree intelligence with uncertainty |
| Repeated path rediscovery | Calling-path localization and adaptation |
| Unstable shared semantics | Protocol and vocabulary evolution |
| Repeated algorithm integration work | Algorithm refactoring method learning |
| Recurring responsibility gaps | Responsibility discovery intelligence |

These are candidate families, not a requirement to instantiate seven additional services. Multiple responsibilities may share one implementation, and a responsibility may be distributed across several units. The architecture should preserve qualified existing algorithms and introduce only the minimum necessary refactoring.

The scoring-tree example is especially instructive. Correlated echoes cannot safely be treated as independent votes. A secondary scoring structure may learn dependence-aware aggregation methods, but covariance estimates themselves require sufficient evidence and uncertainty treatment.

## 9. Lifecycle of responsibility qualification

1. Observe authorized interaction traces and identify a residual.
2. Localize the residual to the smallest plausible responsibility boundary.
3. Compare local repair, existing method reuse, and structural separation.
4. Generate a candidate responsibility contract and alternative implementations.
5. Execute controlled experiments in an isolated or reversible setting.
6. Verify downstream outcomes, compatibility, costs, and regression behavior.
7. Obtain authorization for placement, retention, and shared changes.
8. Activate a versioned structure, retain the evidence, and monitor its utility.
9. Revise, merge, simplify, suspend, or retire when evidence changes.

A candidate may stop at any stage. A successful experiment does not automatically justify a permanent structure. Failed candidates and their applicability limits can be useful historical intelligence when retention is authorized.

## 10. Computational economy and minimal evolution

For a declared evaluation horizon, let the estimated net value of separating a responsibility be

$$
\Delta U = N(B_{task}+C_{old}-C_{new})-C_{build}-C_{maintain}-C_{risk}.
$$

N is expected qualified reuse, B_task is incremental task benefit expressed in the same utility units as costs, C_old and C_new are comparable per-use costs, and the remaining terms represent construction, maintenance, and residual risk. If benefit cannot be credibly monetized or converted to a common utility scale, use separate quality and cost constraints rather than forcing a scalar score.

Admission requires hard constraints, independent qualification, and authorization in addition to favorable expected value. Estimates should include uncertainty and sensitivity to reuse frequency. For infrequent tasks, retaining a lightweight method reference may be preferable to constructing a persistent unit.

MTE means **Minimal Threshold Evolution**: seek a minimally sufficient qualified structural change. MET means **Method Evolution and Transfer**: evolve and transfer methods across suitable contexts. These concepts are complementary but not interchangeable. MTE does not imply that the smallest change is always globally optimal; controlled comparisons should test when broader reorganization is warranted.

## 11. Three-site growth and ownership

Secondary intelligence can grow at three logical sites: A, B, and the cross-system interaction layer X. A may retain calling and echo-integration methods; B may retain local response and localization methods; X may retain authorized perspective mappings, shared contracts, cooperation methods, and qualified organizational templates.

X is not necessarily a centralized repository. It may be implemented through distributed versioned contracts or separately retained compatible mappings. Sharing a method does not imply sharing raw data, private models, or unrestricted execution rights.

The placement of a secondary structure is itself a method-learning question, subject to data locality, competence, latency, privacy, ownership, and governance. In-situ computation and in-situ growth need not occur at the same physical site.

![Three-site intelligence growth](../figures/Fig-014-Three-Site-Intelligence-Growth.png)

## 12. Recursive composition and FIU evolution

A qualified secondary structure can participate in a higher-level Calling Path. For example, CPTU, local search, echo qualification, and integration may form a reusable FIU. The FIU may expose an execution method and a distinct growth method that localizes failures and proposes revisions.

The resulting structure can itself become the reference object of another secondary responsibility, such as FIU selection or organizational adaptation. This creates a potential recursive intelligence ecology, but recursion is not an instruction to create unlimited meta-levels.

Every additional level must justify its contribution, preserve traceability, and operate under explicit depth, cost, and authorization limits. Existing qualified paths should be reused directly when possible. Mountain-Echo discovery is appropriate when the path or capability remains uncertain.

## 13. Bottom-up laboratory: separating translation from search

Consider a synthetic buyer system A and supplier system B. A expresses the requirement “travel-ready work laptop” with a hard mass limit of 1.4 kg, price limit of $1,000, and minimum battery duration of nine hours. B organizes products by mass, price, battery test results, processor, and inventory.

| Product | Mass | Price | Battery evidence |
|---|---:|---:|---|
| P1 | 1.2 kg | $950 | 10 hours |
| P2 | 1.7 kg | $800 | 14 hours |
| P3 | 1.3 kg | $850 | Unknown |

P1 qualifies against the stated synthetic constraints; P2 fails the mass constraint; P3 remains unresolved. Unknown battery evidence is not negative evidence and cannot be silently replaced by a predicted value.

Initially, a search adapter handles both intent translation and local search. Repeated tasks expose different meanings of “travel-ready,” including connectivity and ruggedness in other contexts. The discovery method proposes separating perspective translation from search. A controlled comparison holds the catalog, task set, and verifier constant while varying only the translation responsibility boundary.

A successful separation may justify a small CPTU with explicit mappings and versioned applicability. Later, an ANN can be evaluated on authorized historical interactions. A new connectivity requirement should first be tested as a local extension; the system should not automatically rebuild the entire translation architecture.

## 14. Reference algorithm

The following Python-style pseudocode specifies responsibilities, not a runnable implementation. All helper functions require independent contracts and tests.

```python
def learn_secondary_structure(trace, registry, control):
    residual = localize_residual(trace)
    if not control.permits_learning(trace, residual):
        return defer(residual)
    alternatives = [reuse_existing(residual), local_repair(residual)]
    alternatives += propose_responsibility_boundaries(residual, registry)
    candidates = []
    for proposal in control.bounded(alternatives):
        contract = describe_contract(proposal)
        if not control.admit_experiment(contract):
            continue
        result = sandbox_execute(proposal, contract)
        evidence = independent_verify(result, contract)
        if evidence.qualified and control.within_budget(result):
            candidates.append((proposal, evidence))
    choice = choose_minimum_justified_change(candidates)
    if choice is None:
        return retain_authorized_residual(residual)
    if not control.authorize_activation(choice):
        return defer(choice)
    return registry.activate_versioned(choice, rollback=True)
```

A production implementation must handle concurrent updates, idempotency, incompatible versions, evidence lineage, rollback, and adversarial or misleading echoes. The candidate generator must not control the independent verifier or expand its own budget.

## 15. Comparative baselines and controlled delta experiments

| Baseline | Purpose |
|---|---|
| B0: fixed monolithic search | Measure incumbent quality and cost |
| B1: local repair only | Isolate benefit of structural separation |
| B2: manually separated CPTU | Measure value of a fixed responsibility boundary |
| B3: learned methods, fixed boundary | Separate method learning from organization learning |
| B4: candidate responsibility discovery | Evaluate discovery accuracy and overhead |
| B5: qualified adaptive organization | Evaluate lifecycle and long-run utility |

Use chronological and system-held-out splits where appropriate. Keep task constraints, data access, and verification criteria comparable. Introduce controlled deltas in perspective, granularity, evidence availability, method version, and interaction frequency. Ablate the discovery module, independent verifier, hybrid dispatch, and retention mechanism separately.

Report task success, constraint violations, localization recall, adaptation cost, time to qualified repair, discovery precision and recall against expert-adjudicated gaps, false structure admissions, maintenance cost, rollback rate, and net utility. Record unsuccessful experiments and resource consumption. No results are asserted here.

## 16. Testable hypotheses

- **H28-01 — Responsibility separation:** For recurring heterogeneous translation tasks, a qualified CPTU can improve adaptation cost relative to monolithic search at comparable task quality. Reject if separation adds cost without sufficient benefit.
- **H28-02 — Discovery:** Outcome-linked residual analysis identifies useful responsibility gaps more accurately than recurrence counting alone. Test against independently adjudicated gaps and report missed cases.
- **H28-03 — Co-growth:** Explicit–implicit hybrid methods improve adaptation across selected small-data and distribution-shift regimes relative to fixed single-method baselines. Reject if overhead offsets the improvement.
- **H28-04 — Minimal evolution:** Local repair before structural creation reduces unnecessary proliferation while preserving task quality under controlled deltas. Reject if it systematically prevents beneficial reorganization.
- **H28-05 — Organizational learning:** Qualified retention of secondary structures and calling paths reduces repeated exploration cost over a declared horizon. Reject if maintenance and verification erase the savings.

These are local paper identifiers to be reconciled with the repository-wide hypothesis registry. They are proposals, not validated findings.

## 17. Limitations and research openings

Existing modular software, workflow orchestration, hierarchical learning, AutoML, neuro-symbolic systems, and multi-agent organization already address portions of this problem. A formal related-work comparison is required before asserting novelty or priority. The proposed contribution is a research integration of independent growth, Mountain-Echo discovery, responsibility qualification, explicit–implicit co-growth, and organizational method learning.

The main unresolved problems are responsibility-boundary identifiability, causal attribution of improvements, limited counterfactual evidence, correlated verification errors, distribution shift, and combinatorial proliferation. A new structure may merely relocate complexity. Shared intelligence may also create conflicting ownership and incentives. Human review and fixed governance remain appropriate for consequential structural changes.

A practical MVP should begin with manually specified candidate boundaries and controlled experiments, then introduce LLM-assisted proposals, learned dispatch, and only later bounded autonomous discovery. The ability to decline a proposed structure is as important as the ability to generate one.

## 18. Conclusion and research connections

DSMEI suggests that intelligence interaction can reveal intelligence responsibilities that were previously implicit, duplicated, or unresolved. Method learning can then operate not only within existing responsibilities but also on their allocation, composition, and qualified structural organization. CPTU provides a concrete, testable starting point for this broader secondary-structure research program.

**Learn methods within responsibilities; discover responsibilities through residuals; separate only where qualification justifies separation; organize intelligence where cooperation creates value; evolve structures where verified evidence supports change.**

Related DSMEI texts:

- [DSMEI-007 — Cross-System Perspective Translation Intelligence](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md)
- [DSMEI-023 — Dynamic Calling Path Discovery and Intelligence Organization](DSMEI-023-Dynamic-Calling-Path-Discovery-and-Intelligence-Organization.md)
- [DSMEI-024 — From Agentic Interaction to Growing FIU Ecology](DSMEI-024-From-Agentic-Interaction-to-Growing-FIU-Ecology.md)
- [DSMEI-026 — Online Differential Tree Growth and Offline ANN Learning](DSMEI-026-Online-Differential-Tree-Growth-and-Offline-ANN-Learning.md)
- [DSMEI-027 — Bidirectional Distillation and Hybrid Translation Intelligence](DSMEI-027-Bidirectional-Distillation-and-Hybrid-Translation-Intelligence.md)
- [DSMEI-029 — Multi-System Mountain-Echo and Recursive Intelligence Composition](DSMEI-029-Multi-System-Mountain-Echo-and-Recursive-Intelligence-Composition.md)
- [EXT-011-Dynamic-Supply-Demand-Matching-and-Mutual-Intelligence-Evolution.md](../extensions/EXT-011-Dynamic-Supply-Demand-Matching-and-Mutual-Intelligence-Evolution.md)
- [SPEC-017-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution.md](../specs/SPEC-017-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Related research programs: [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer), [Flow Intelligence Units](https://github.com/sizhet/Flow-Intelligence-Units), [Node CCC Intelligence Inheritance](https://github.com/sizhet/Node-CCC-Intelligence-Inheritance), and [Evolutionary Freedom of Intelligence](https://github.com/sizhet/Evolutionary-Freedom-of-Intelligence). Repository links are research pointers, not independently verified literature evidence. Planned figures and forward references require release-time verification.
