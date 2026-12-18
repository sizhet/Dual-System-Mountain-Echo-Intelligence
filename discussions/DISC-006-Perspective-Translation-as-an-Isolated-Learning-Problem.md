# DISC-006 — Perspective Translation as an Isolated Learning Problem

*From Cross-System Localization Mismatch to Explicit–Implicit Intelligence Co-Growth*

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Author:** Sizhe Tan  
**Version:** v0.1.0  
**Discussion date:** 2026-12-18  
**Status:** Research discussion reconstruction; proposed architecture and untested hypotheses.

## 1. Origin of the discussion

The fifth extension of the original dual-system Mountain-Echo proposal concerns a particular difficulty hidden inside cross-system interaction. System A generates a Calling Driver according to its own localization perspectives. System B organizes its intelligence according to independently developed perspectives. A driver meaningful to A may therefore be unsuitable for direct localization in B.

The original research suggestion was to isolate this translation problem and make it an independent learning responsibility. With sufficient historical interaction records, ANN or Transformer methods could potentially learn useful translations offline. With limited experience, a differential tree could organize explicit translation methods and dispatch them according to local conditions.

The discussion subsequently extended this proposal into a hybrid architecture, with reciprocal transfer between explicit and implicit intelligence. This document reconstructs the reasoning rather than presenting a verbatim transcript or reporting completed experiments.

## 2. Why isolate perspective translation?

A system may fail to respond even though it possesses the required capability. The caller may have expressed its request in a perspective that does not correspond directly to the responding system's organization. Conversely, a translated request may appear plausible while silently losing a mandatory constraint.

Consider a buyer describing a laptop as suitable for frequent travel and remote work. A seller may organize its catalog by mass, measured battery endurance, workload capability, connectivity, price and availability. The buyer's perspective is not identical to any single catalog attribute. A translation method must discover which combinations of attributes are relevant, under what conditions, and at what granularity.

This responsibility is distinct from selecting the final product. It is also distinct from merely translating words between languages. Two systems using the same natural language can still possess incompatible localization structures.

Isolation is functional, not necessarily physical: the responsibility may be implemented inside either system or in an authorized interaction layer. A separate service is justified only when its benefits exceed its integration and maintenance costs.

## 3. Cross-System Perspective Translation Unit (CPTU)

![Planned Figure 006 — Cross-System Perspective Translation Unit](../figures/Fig-006-Cross-System-Perspective-Translation-Unit.png)

The proposed CPTU receives a driver, task context and relevant knowledge of the responding system. Its output is a set of candidate local perspectives and translated drivers:

```text
T_A_to_B(d, c, k) = {(p_j, d_j, q_j, u_j)}
```

Here `d` is the original driver, `c` is the task context, `k` is authorized knowledge about the target system, `p_j` is a candidate target perspective, `d_j` is a translated local driver, `q_j` describes its qualification and `u_j` describes uncertainty. Neither qualification nor uncertainty must be represented as a probability unless calibrated evidence supports that interpretation.

A candidate should also retain provenance, applicability conditions, unresolved constraints, version information and an estimated execution cost when available. The original request remains accessible to authorized verification so that translation cannot silently redefine success.

The CPTU sits between 33A (Seed-to-Calling-Driver Intelligence) and 33B (Per-Node Echo Intelligence). Feedback from 33C (Echo Integration and Adaptive Recalling) supplies downstream evidence for improving translation. The separation does not eliminate the need for local response qualification.

## 4. Three levels of translation intelligence

| Level | Learning object | Illustrative output |
|---|---|---|
| L1 | Perspective selection | Relevant catalog perspectives |
| L2 | Driver translation | Local constraints, CCC expressions or queries |
| L3 | Localization method generation | Qualified sequence of searches, filters and verification operations |

L1 identifies where to look. L2 determines how to express the request in the target structure. L3 proposes how to organize localization itself, potentially including search order, granularity changes and multiple perspectives.

At L3 the distinction between translation and method generation becomes especially important. A proposed method is not an executable entitlement. Its applicability, resource consumption and authorization must be checked before execution, and its results must be independently verified.

The three levels need not be implemented together. A reliable L1 mapping may already be sufficient for an existing local search engine.

## 5. Small-data differential-tree translation

![Planned Figure 007 — Small-Data Differential Tree Dispatch](../figures/Fig-007-Small-Data-Differential-Tree-Dispatch.png)

A differential tree can organize explicit methods by conditions that distinguish their applicability. Its leaves need not store fixed answers; they can reference qualified translation methods, local algorithms, adapters or candidate generation procedures.

For example, a travel-related request might initially dispatch to a general portability method. A counterexample involving a mobile workstation can reveal that workload capability must be retained even when portability is important. A new branch can represent that distinction without replacing every previously qualified mapping.

An incremental update should:

1. Localize the failed or unresolved mapping.
2. Identify the smallest relevant contextual difference.
3. Propose a local method, exception or branch.
4. Test positive, negative and boundary cases.
5. Verify downstream localization outcomes.
6. Retain, narrow, merge or reject the proposed change.

NCII (Node CCC Intelligence Inheritance) provides a related research direction for using weak evidence from neighboring nodes as candidate guidance. Such inheritance is not proof that the inherited method is applicable. Two-Ways CCC may help exclude candidates where qualified contradictions are available, but uncertain exclusions must remain reversible.

The small-data advantage is a hypothesis, not a universal property of trees. Poorly selected perspectives, expensive branch maintenance and sparse evidence can make an explicit organization less economical than a simple baseline.

## 6. Offline ANN and Transformer learning

![Planned Figure 008 — Offline ANN and Transformer Translation Learning](../figures/Fig-008-Offline-ANN-and-Transformer-Translation-Learning.png)

When enough qualified historical interaction experience accumulates, statistical learning becomes another possible implementation of CPTU. The training object should be an outcome-linked interaction record rather than merely a pair of expressions:

```text
record = (source_driver, context, target_perspectives,
          translated_driver, echo, verification, cost,
          provenance, versions, authorization_scope)
```

Historical dispatch decisions are not necessarily correct labels. A translation that produced a successful result may have succeeded despite an irrelevant mapping, and a failed result may reflect unavailable inventory rather than translation error. Training should distinguish verified outcomes, ambiguous attribution and missing labels.

Candidate implementations include multilabel classifiers for perspective selection, small neural networks for stable attribute mappings, dual encoders for candidate retrieval, cross encoders for fine qualification and Transformers for contextual or compositional translation. Structured decoders can propose local drivers, while external validators enforce hard constraints.

No particular model family is assumed superior. A deterministic mapping or small classifier may be preferable when the target interface is stable. A Transformer is a candidate when contextual composition and heterogeneous representations justify its cost.

Evaluation must separate training and test entities and, where appropriate, use chronological splits to expose drift. Candidate mappings should be evaluated on downstream localization utility as well as agreement with historical labels.

## 7. Fast local growth and slow global learning

![Planned Figure 021 — Online Tree Growth and Offline ANN Learning](../figures/Fig-021-Online-Tree-Growth-and-Offline-ANN-Learning.png)

The two implementations support different learning timescales. An explicit differential tree may retain a qualified local exception immediately after a bounded experiment. An offline model can aggregate larger collections of qualified experience and learn recurring relationships across cases.

This motivates the principle:

**Fast Local Growth + Slow Global Learning.**

The distinction is relative, not a fixed scheduling rule. Some neural systems can adapt online, and some tree updates require expensive verification. The important point is that a local correction need not wait for global retraining, and global learning should not overwrite qualified local exceptions without evidence.

The local system retains current versions, applicability boundaries and unresolved residuals. Periodic aggregate learning can propose broader mappings. Promotion of those mappings requires held-out verification and compatibility checks against local constraints.

## 8. Four directed flows of explicit–implicit co-growth

![Planned Figure 022 — Bidirectional Distillation and Hybrid Control Plane](../figures/Fig-022-Bidirectional-Distillation-and-Hybrid-Control-Plane.png)

| Flow | Direction | Responsibility |
|---|---|---|
| F1 | Tree to ANN | Supply qualified examples, boundaries and outcome-linked experience |
| F2 | ANN to Tree | Extract candidate explicit mappings or reusable methods |
| F3 | Tree to ANN output | Qualify, constrain or challenge neural candidates |
| F4 | ANN to Tree growth | Suggest missing perspectives, residual clusters and experiments |

F1 and F2 are proposed forms of qualified knowledge transfer. F3 and F4 are assistance flows that need not transfer an entire method. The term distillation here denotes functional transfer of useful intelligence, not a claim that the internal reasoning of a neural model has been faithfully recovered.

F2 is particularly important for computational economy. A frequently successful neural translation may become a candidate for an inexpensive explicit method. Before retention, the candidate must be tested on counterexamples and independently verified against the original task.

F3 must distinguish lack of an explicit rule from evidence that a candidate is wrong. F4 should prioritize experiments rather than automatically create new branches. Agreement between a model and a tree that supplied its training data is not independent corroboration.

## 9. Hybrid Control Plane and method dispatch

The Control Plane should select methods according to applicability, uncertainty, cost, data availability, distribution shift and permissions, rather than simply switching from trees to neural models at a fixed sample count.

| Condition | Candidate dispatch |
|---|---|
| Exact, current, qualified mapping | Direct explicit method |
| Novel combination of familiar perspectives | Neural proposal plus qualification |
| Sparse evidence or newly introduced perspective | Bounded explicit or LLM-assisted exploration |
| Conflict between methods | Independent verification or adaptive recalling |
| Insufficient authorization or budget | Defer, narrow or return a qualified unresolved status |

Dispatch itself can become a method-learning responsibility. The system can compare methods under controlled conditions and retain context-dependent selection policies. Mandatory safety, authorization and evidence checks must not be removed by learned dispatch.

A useful default is broad candidate coverage followed by fine qualification. Translation errors upstream can cause irreversible loss of relevant candidates; uncertain pruning should therefore permit recovery or re-calling. A two-phase implementation is only one candidate and must be compared against simpler alternatives.

## 10. Bottom-up example: travel and remote-work laptop

Consider the following synthetic catalog. Battery endurance is measured under the specified workload; missing evidence is not a negative result.

| Product | Mass | Battery | Price |
|---|---:|---:|---:|
| P1 | 1.2 kg | 10 h | $950 |
| P2 | 1.7 kg | 14 h | $800 |
| P3 | 1.3 kg | Unknown | $850 |

The caller clarifies a maximum mass of 1.4 kg, a minimum endurance of 9 hours and a maximum price of $1,000. The target catalog has separate perspectives for each attribute. An explicit method translates the confirmed constraints into three local predicates.

P1 satisfies these three constraints; P2 fails the mass constraint; P3 remains unresolved because endurance is unknown. None of these results establishes suitability for an unspecified workload or network requirement.

A neural method may suggest adding connectivity as a relevant perspective. That is a candidate clarification, not permission to introduce a new mandatory requirement. If the caller confirms that network access is essential, the local driver can be revised. If P3 later obtains qualified evidence of 11 hours under the specified workload, its endurance status can be updated without retraining the entire translation model.

The example demonstrates distinct responsibilities: perspective selection, translation, local execution, echo qualification, adaptive recalling and retention. All values are illustrative, not experimental findings.

## 11. Three-site growth and ownership

The interaction can generate intelligence at three logical sites:

- A retains improved calling methods and clarified demand perspectives.
- B retains improved response methods, local perspective distinctions and qualified exceptions.
- X retains authorized mappings, interaction protocols and reusable cooperation methods.

X need not be a centralized repository. It may consist of distributed records, shared interfaces or compatible private copies. Training data, derived mappings and model updates can reveal sensitive information even when raw records remain local. Authorization and retention policies must therefore cover derived intelligence as well as source assets.

This is an application of in-situ computation and growth, not a requirement to avoid all centralized learning. Placement should be selected according to qualification, lifecycle cost and governance.

## 12. A secondary intelligence structure

CPTU illustrates the secondary intelligence structure paradigm discussed in the preceding research session. An initially embedded interaction difficulty becomes an explicit responsibility with its own methods, registry, qualification conditions, residuals and learning lifecycle.

Its own translation methods can be generated, executed and verified independently of the final matching algorithm. Its dispatch policies and distillation procedures can themselves become further learning objects.

The relationship is relative: CPTU is secondary to the encompassing localization task but primary within a perspective-translation task. Recursion does not justify unlimited proliferation. A new structure should be retained only when separation improves reuse, reliability, adaptability or lifecycle economy compared with a local repair.

MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer. The former guides economical structural change, while the latter provides a related method-learning research direction. They are not interchangeable terms.

## 13. Reference learning loop

The following pseudocode is a proposed interface sketch, not tested software.

```python
def translate_and_learn(driver, context, target, control):
    control.check_permission(driver, target)
    candidates = control.dispatch_translation(driver, context, target)
    candidates = control.qualify_candidates(candidates, driver, context)
    echoes = target.execute_authorized(candidates, control.remaining_budget())
    outcome = control.verify_against_original(driver, context, echoes)
    residual = control.diagnose(driver, candidates, echoes, outcome)
    if control.may_recall(residual):
        control.enqueue_bounded_recall(residual)
    if control.may_retain(outcome, residual):
        control.retain_versioned_experience(outcome, residual)
    return outcome, residual
```

Offline training and explicit candidate extraction operate on authorized retained records. Neither operation should automatically promote its output to production. Candidate changes require independent verification, versioning and rollback support.

## 14. Proposed comparative laboratory

The proposed experiment compares manual mappings, explicit differential trees, a small ANN, a Transformer, a hybrid dispatcher without transfer, and a hybrid dispatcher with the four co-growth flows. The same underlying catalog, task constraints and downstream verification should be used across conditions.

Controlled deltas include historical sample size, unseen perspective combinations, newly introduced target perspectives, distribution drift, counterexamples and resource budgets. Ablations should remove individual optional assistance flows without removing mandatory qualification checks.

Measure perspective recall and precision, constraint preservation, downstream task success, uncertainty calibration where applicable, translation latency, total lifecycle cost, recovery after drift, time to qualify a new mapping and reusable method retention. Report unresolved and unauthorized cases separately from incorrect responses. Include maintenance and verification costs rather than inference cost alone.

## 15. Testable hypotheses and open residuals

| Local ID | Hypothesis | Evidence against it |
|---|---|---|
| D06-H1 | Explicit trees support economical small-data local adaptation | Simpler baselines adapt equally well at lower total cost |
| D06-H2 | Offline neural learning improves novel contextual translation | Held-out outcomes do not improve or constraints are lost |
| D06-H3 | Hybrid dispatch improves the quality–cost tradeoff | Integration overhead dominates any improvement |
| D06-H4 | Qualified reciprocal transfer improves adaptation and reuse | Transfer amplifies errors or adds no measurable benefit |
| D06-H5 | Independent CPTU organization improves cross-task reuse | Embedded translation is equally reliable and cheaper to maintain |

These local identifiers should be reconciled with the repository-wide hypothesis registry. No hypothesis is presented as validated.

Open residuals include causal attribution of translation failures, long-tail coverage, calibration under distribution shift, correlated evidence, extraction fidelity, privacy of derived mappings, the economics of local branching, and the possibility that dispatch and distillation should become independently qualified secondary structures.

Related research families include schema and ontology alignment, semantic parsing, information retrieval, transfer learning, neuro-symbolic systems and knowledge distillation. A formal literature review is still needed before asserting comparative novelty or priority.

## 16. Integrated consensus and research relay

The central insight is not that neural networks should replace explicit localization methods, or that differential trees should replace neural networks. It is that cross-system perspective translation can be isolated as a learning responsibility, allowing multiple existing and future algorithms to participate through qualified interfaces.

**Learn from qualified interaction outcomes, not merely historical translation decisions.**

**Let local intelligence grow without waiting for global retraining; let global learning propose generalizations without erasing qualified local distinctions.**

**Separate a responsibility when evidence justifies separation, and retain the resulting structure only while its value justifies its lifecycle cost.**

This direction links the original dual-system Mountain-Echo proposal to algorithm refactoring, in-situ growth, growing interaction protocols and secondary intelligence structures. It also opens a general research question: how many other apparently embedded AI difficulties can become independently learnable intelligence responsibilities through the same kind of functional separation?

### Repository connections

- [DSMEI-007 — Cross-System Perspective Translation Intelligence](../papers/DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md)
- [DSMEI-008 — Differential Tree Based Translation and Method Dispatch](../papers/DSMEI-008-Differential-Tree-Based-Translation-and-Method-Dispatch.md)
- [DSMEI-009 — ANN and Transformer Based Perspective Translation](../papers/DSMEI-009-ANN-and-Transformer-Based-Perspective-Translation.md)
- [DSMEI-026 — Online Differential Tree Growth and Offline ANN Learning](../papers/DSMEI-026-Online-Differential-Tree-Growth-and-Offline-ANN-Learning.md)
- [DSMEI-027 — Bidirectional Distillation and Hybrid Translation Intelligence](../papers/DSMEI-027-Bidirectional-Distillation-and-Hybrid-Translation-Intelligence.md)
- [DSMEI-028 — Cross-System Method Learning and Secondary Intelligence Structures](../papers/DSMEI-028-Cross-System-Method-Learning-and-Secondary-Intelligence-Structures.md)
- [DISC-007 — Integrated Consensus and Research Reflections](DISC-007-Integrated-Consensus-and-Research-Reflections.md)

All figure links are planned repository-relative references. Their availability and all cross-references must be checked before release.
