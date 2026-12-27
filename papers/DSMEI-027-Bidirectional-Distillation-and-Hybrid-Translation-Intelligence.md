# DSMEI-027 — Bidirectional Distillation and Hybrid Translation Intelligence

*From Explicit–Implicit Intelligence Complementarity to Qualified Intelligence Transfer and Co-Evolution*

**Author:** Sizhe Tan  
**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Research proposal and reference architecture; empirical validation pending.

## Abstract

Dual-System Mountain-Echo Intelligence (DSMEI) treats cross-system perspective translation as an independent intelligence responsibility. A Cross-System Perspective Translation Unit (CPTU) may employ explicit differential trees, artificial neural networks (ANNs), Transformers, and existing domain algorithms. Their coexistence alone, however, does not constitute intelligence co-growth. This paper proposes four directed intelligence flows: Tree-to-ANN distillation, ANN-to-Tree distillation, tree-based qualification of ANN outputs, and ANN-guided tree growth. The first two transfer candidate intelligence between representations; the latter two support qualification and discovery without requiring a complete transfer. A hybrid Control Plane coordinates these flows according to applicability, uncertainty, evidence, permissions, and computational economics. The objective is to combine fast local growth with slower aggregate learning while preserving independent verification and the ability to recover from incorrect translation and exclusion. A synthetic supply–demand laboratory and controlled experiments are proposed. No empirical superiority or complete extraction of neural intelligence is claimed.

**Keywords:** Structural Intelligence; CPTU; differential tree; ANN; Transformer; bidirectional distillation; method learning; qualification; Mountain-Echo; MTE.

## 1. From coexistence to co-growth

[DSMEI-026](DSMEI-026-Online-Differential-Tree-Growth-and-Offline-ANN-Learning.md) introduced a two-timescale architecture. A differential tree can retain a locally verified correction without waiting for model retraining. An ANN can learn recurring relationships across authorized interaction histories. Neither implementation is presumed universally superior.

The next research question is whether intelligence accumulated in one implementation can improve the other. A tree may provide structured training examples, constraints, and counterexamples. A model may propose mappings, identify unexplored combinations, and prioritize residuals. These are distinct responsibilities with different evidence requirements.

Distillation here denotes qualified transfer of useful behavior, representations, or methods. It includes but is broader than conventional teacher–student knowledge distillation. It does not imply that a neural model's internal reasoning is faithfully recovered by an explicit rule.

## 2. The translation responsibility

Let A and B be independently growing systems. A supplies a calling driver d, context c, and a task contract k. B exposes an authorized perspective registry P_B and compatible localization interfaces. CPTU proposes a set of candidates:

$$
T_{A\to B}(d,c,k)=\{(p_j,d_j,q_j,u_j)\}_{j=1}^{m}.
$$

Here p_j is a target perspective, d_j a translated localization driver, q_j an applicability or qualification descriptor, and u_j an uncertainty descriptor. Neither q_j nor u_j is necessarily a calibrated probability.

The three translation levels are perspective selection, driver translation, and localization method generation. The latter may propose a sequence of localization operations, thresholds, or conditional branches. Translation does not itself establish that a target object satisfies the original task. That judgment requires qualified execution and outcome verification.

33A generates the calling driver; CPTU translates it; 33B executes qualified local methods and produces echoes; 33C integrates echoes, verifies outcomes, and localizes residuals. These responsibilities remain distinguishable even when implemented within one process.

## 3. Four directed intelligence flows

![Fig-022 — Bidirectional Distillation and Hybrid Control Plane](../figures/Fig-022-Bidirectional-Distillation-and-Hybrid-Control-Plane.png)

*Planned figure: four directed flows between explicit and implicit implementations, governed by an independent verification loop.*

| Flow | Source | Destination | Primary responsibility |
|---|---|---|---|
| F1 | Differential tree and verified history | ANN / Transformer | Distill qualified examples and behavior |
| F2 | ANN / Transformer | Differential tree | Propose explicit mappings and methods |
| F3 | Explicit methods and constraints | ANN output | Qualify, constrain, or reject candidates |
| F4 | ANN / Transformer | Tree growth process | Prioritize gaps and candidate experiments |

F1 and F2 are transfer flows. F3 and F4 are assistance flows. An implementation may support one without supporting all four. The four-flow architecture is a proposed decomposition rather than a claim of a novel learning algorithm in each direction.

## 4. F1 — Tree-to-ANN distillation

A tree is not automatically a teacher of truth. Its retained methods have applicability conditions, evidence, versions, and possible errors. The training pipeline should extract qualified records rather than indiscriminately reproduce every branch.

A record may contain the original driver, source and target perspective versions, selected method, translated driver, downstream outcome, verification evidence, cost, residual, and authorization scope. Negative examples must distinguish verified incompatibility from missing evidence, silence, and denied access.

A candidate learning objective is:

$$
L(\theta)=\lambda_p L_{perspective}+\lambda_d L_{driver}+\lambda_o L_{outcome}+\lambda_c L_{constraint}.
$$

The terms represent perspective selection, driver generation, downstream outcome prediction, and constraint preservation. Their definitions and weights are experiment-specific. Missing labels must be masked rather than treated as failures. Hard constraints must also be enforced outside the learned loss.

Training can combine verified tree examples with independently labeled interaction records. Tree-derived labels should retain provenance so that teacher errors can be traced. Synthetic variations must be labeled as synthetic and separately validated. Model promotion requires held-out evaluation, including temporal and new-perspective splits, not merely agreement with the teacher.

## 5. F2 — ANN-to-Tree distillation

A model may repeatedly propose useful target perspectives or driver transformations. Such behavior can seed an explicit method candidate, but a high model score does not justify immediate insertion into a production tree.

The proposed sequence is:

1. Identify a recurring candidate behavior or a localized residual.
2. Extract a candidate mapping, condition, transformation, or method sequence.
3. Specify applicability, exceptions, dependencies, and expected evidence.
4. Generate positive, negative, boundary, and counterexample tests.
5. Execute the candidate in an isolated environment.
6. Verify downstream utility against independent evidence and existing methods.
7. Retain, narrow, revise, or reject the candidate; preserve rollback information.

Extraction may use constrained rule induction, symbolic search, human analysis, or LLM-assisted method generation. The resulting method is a behavioral abstraction with a defined scope, not proof of the model's internal causal mechanism. A candidate that fails explicit abstraction may remain useful as a qualified neural method.

## 6. F3 — Tree qualification of ANN outputs

Explicit structures can check known constraints, units, perspective versions, authorized operations, and applicability conditions. A tree may also provide counterexamples or a competing method for comparison.

Qualification should produce a typed decision: QUALIFIED, PARTIAL, REJECTED, or UNRESOLVED. These are internal candidate states, distinct from the Calling–Echo response statuses defined by DSMEI. A missing explicit rule is not evidence that the ANN output is wrong. Conversely, tree agreement is not independent evidence when the ANN was trained from that same tree.

A useful qualification design separates deterministic contract checks, evidence-based semantic checks, and downstream execution verification. Correlated evidence must not be counted twice in a scoring tree. Unknown uncertainty should remain unknown rather than being assigned an invented confidence.

## 7. F4 — ANN guidance of differential tree growth

The model may help identify high-frequency unresolved drivers, recurring perspective omissions, inconsistent branches, and candidate combinations that are expensive to discover by manual inspection.

A growth proposal can be represented as (target node, proposed delta, rationale, supporting records, expected benefit, test plan, resource budget). The proposal may suggest a branch split, a new perspective mapping, a method replacement, or consolidation of redundant branches.

A growth controller prioritizes experiments rather than accepting proposed changes as facts. Expected utility can combine recurrence, severity, likely information gain, and validation cost. These estimates should be calibrated where possible. A low-frequency but high-consequence residual must not be ignored solely because its frequency is small.

This is a discovery and experimental-design responsibility. The ANN does not need to generate a complete explicit method to contribute useful guidance.

## 8. Hybrid Control Plane and dispatch

The Control Plane selects among qualified direct methods, tree localization, neural proposals, parallel comparison, and bounded Mountain-Echo discovery. Selection depends on the current task, not simply on the size of the historical dataset.

| Condition | Candidate dispatch |
|---|---|
| Exact qualified mapping and compatible versions | Direct explicit method |
| Novel composition with sufficient model coverage | Neural candidate generation plus qualification |
| New perspective or distribution shift | Bounded exploration and local evidence collection |
| Conflicting candidates | Independent verification or adaptive recalling |
| Insufficient permission or budget | Defer or return a typed limitation |

For admissible methods m, a possible objective is to minimize expected execution, translation, verification, rework, and amortized maintenance costs subject to task quality and hard constraints. An uncertain estimate cannot waive a hard constraint. Dispatch itself may become a method-learning object, with a separately evaluated policy and rollback path.

## 9. Two-phase localization and recovery

Cross-system translation errors can remove relevant targets before fine matching. The first phase should therefore emphasize inexpensive candidate coverage. The second phase qualifies selected perspectives and translated drivers using stronger evidence and downstream checks.

Two-Ways CCC may support low-cost exclusion where its comparison conditions are satisfied. An exclusion based only on an uncertain learned mapping should be reversible. The system should retain exclusion reasons, permit bounded re-expansion, and distinguish verified negative echoes from unknown or unauthorized responses.

Measure candidate recall before fine qualification, final task success, false exclusion, and recovery cost. A higher translation accuracy score is insufficient if the resulting search misses relevant targets.

## 10. Fast local growth and slow global learning

The online loop observes a residual, localizes its affected branch, proposes a minimal change, verifies the change, and publishes a scoped version. The offline loop curates authorized histories, trains candidate models, evaluates them, and promotes only qualified versions.

The two loops operate on different timescales, but neither is required to run at a fixed frequency. A critical model defect may require immediate withdrawal. A tree correction may require substantial investigation before activation. Model updates should not overwrite verified local exceptions without regression tests.

MTE (Minimal Threshold Evolution) motivates bounded, evidence-supported structural changes. MET (Method Evolution and Transfer) concerns the evolution and transfer of methods. The two concepts are complementary and must not be conflated.

## 11. Three-site intelligence growth

At site A, calling methods and source-side translation knowledge may grow. At site B, target-side localization and response methods may grow in situ. At cross-system site X, authorized mappings, shared protocols, and qualified cooperation methods may be retained.

These are logical ownership and responsibility sites, not necessarily physical servers. A shared model need not contain raw private records from both systems. Training may use authorized derived examples, local training, or other governed arrangements. Derived artifacts can themselves reveal sensitive information and require review.

The principle is to retain intelligence where justified, generalize where verified, and share where authorized. Cross-system transfer must not silently expand permissions.

## 12. Bottom-up laboratory: laptop perspective translation

Consider a synthetic buyer system whose source perspective is travel-work suitability and a seller system organized by mass, battery runtime, price, and connectivity. The buyer's hard constraints are mass at most 1.4 kg, price at most USD 1,000, and verified runtime of at least nine hours under a specified workload.

| Product | Mass | Runtime | Price | Initial qualification |
|---|---:|---:|---:|---|
| P1 | 1.2 kg | 10 h, specified workload | 950 | Qualified |
| P2 | 1.7 kg | 14 h, specified workload | 800 | Rejected: mass |
| P3 | 1.3 kg | Unknown | 850 | Unresolved: runtime |

The tree initially contains a qualified mapping from travel-work to mass and runtime. F1 exports authorized verified examples, including P2's mass exclusion. P3 is not a negative runtime example.

Suppose a trained model proposes connectivity as an additional perspective for a recurring travel-work variant. F2 creates a candidate explicit mapping, scoped to tasks requiring external network access. F3 checks that connectivity is not silently converted into a universal hard constraint. F4 prioritizes an experiment on the new variant.

If independent evidence later establishes P3's runtime as 11 hours under the specified workload, its status may change. The local tree can retain that correction without retraining. A later offline learning cycle may use the new verified record. All values and events in this example are illustrative, not observed results.

## 13. Reference algorithm

The following Python-like pseudocode specifies responsibilities, not an executable implementation.

```python
def translate_and_learn(request, tree, model, control, history):
    control.admit(request)
    candidates = control.dispatch(request, tree, model)
    qualified = []
    for candidate in candidates:
        decision = tree.qualify(candidate, request.contract)
        if decision.allows_bounded_execution():
            qualified.append(candidate)
    echoes = execute_in_situ(qualified, request.budget)
    outcome = independent_verify(echoes, request.contract)
    residual = diagnose(request, candidates, echoes, outcome)
    history.retain_authorized(request, outcome, residual)
    if residual.requires_recovery():
        schedule_bounded_recall(residual, request.remaining_budget())
    if residual.supports_local_experiment():
        proposal = propose_tree_delta(residual, model)
        if sandbox_verify(proposal, independent_tests=True):
            tree.publish_if_authorized(proposal)
    return outcome, residual


def offline_cycle(history, tree, model, control):
    records = history.authorized_verified_records()
    examples = export_qualified_tree_examples(tree, records)
    candidate = train_candidate(model, examples, records)
    if heldout_and_regression_verify(candidate):
        control.promote_if_authorized(candidate)
    for proposal in extract_candidate_methods(candidate, records):
        enqueue_independent_validation(proposal)
```

Production implementation requires explicit resource accounting, version pinning, idempotency, exception handling, permission enforcement, and independent test construction. No execution results are asserted.

## 14. Comparative baselines and ablations

Use identical task contracts, available evidence, and resource limits across comparisons. Include all training, curation, maintenance, and verification costs.

| Baseline | Configuration |
|---|---|
| B0 | Fixed manual mappings |
| B1 | Online differential tree only |
| B2 | Offline ANN only |
| B3 | Transformer only, with equivalent mandatory contract checks |
| B4 | Hybrid dispatch without distillation |
| B5 | Hybrid with F1 only |
| B6 | Hybrid with F1 and F2 |
| B7 | Full four-flow architecture |

Ablate F3 and F4 individually while preserving mandatory safety and authorization checks. Compare against ordinary rule induction, supervised learning, active learning, and neuro-symbolic approaches where applicable. These related-work categories require a dedicated literature review; this paper makes no priority claim.

## 15. Controlled delta experiments

Vary training history size, perspective novelty, distribution shift, counterexample frequency, model error correlation, and tree maintenance budget. Hold the underlying task and verification procedure fixed where possible.

Evaluate perspective recall, driver validity, constraint violations, final task success, false exclusions, recovery cost, time to qualified local correction, training cost, retained method reuse, and regression failures. Report performance separately for frequent and long-tail tasks. Use chronological and entity-disjoint splits where appropriate, with multiple seeds and uncertainty intervals.

Avoid leakage through tree-derived examples generated from evaluation records. Track provenance and version lineage for both model and tree. Test a deliberately incorrect teacher mapping to measure error amplification and recovery. Include a no-change control to distinguish real learning gains from environmental variation.

## 16. Testable hypotheses

- **H27-01:** F1 improves downstream translation utility over an equally resourced model trained without qualified tree examples on a specified task distribution.
- **H27-02:** F2 produces reusable explicit methods whose held-out utility exceeds their validation and maintenance cost over a defined horizon.
- **H27-03:** F3 reduces invalid driver acceptance without an unacceptable loss of relevant candidate coverage, relative to mandatory contract checks alone.
- **H27-04:** F4 improves verified residual resolution per unit of experimental budget compared with frequency-based or random growth prioritization.
- **H27-05:** The full four-flow hybrid achieves a better measured quality–cost tradeoff than the strongest matched baseline under a specified mixture of stable, novel, and shifting tasks.

Each hypothesis can fail. Predefine quality thresholds, cost units, evaluation horizon, and minimum meaningful effects. These local identifiers are proposed for later reconciliation with the repository-wide hypothesis registry.

## 17. Open residuals and limitations

The major risks are circular validation, teacher-error amplification, incorrect neural generalization, brittle explicit extraction, excessive tree fragmentation, stale mappings, and governance overhead. Shared training history can create correlated errors across nominally independent methods. Model confidence is not a substitute for evidence.

A hybrid architecture may cost more than a simple fixed mapping on stable tasks. Some neural behavior may resist economical explicit abstraction. Some explicit methods may contribute little to neural learning. Negative results should inform dispatch, consolidation, and retirement decisions rather than motivate uncontrolled proliferation.

An important research opening is whether the four flows can themselves be organized as reusable secondary intelligence structures, with separate method generation, execution, verification, and lifecycle management. This is a candidate direction, not a demonstrated capability.

## 18. Conclusion and research relay

The proposed architecture treats explicit and implicit intelligence as potentially complementary implementations of a shared responsibility. Bidirectional distillation transfers qualified intelligence where useful; qualification and growth guidance provide additional forms of mutual assistance. The aim is not representational uniformity, but a growing ability to choose, verify, retain, and evolve methods across representations.

**Distill where transfer is useful; qualify where evidence is required; guide growth where intelligence remains unresolved; evolve only where verified outcomes justify change.**

### Repository connections

- [DSMEI-007 — Cross-System Perspective Translation Intelligence](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md)
- [DSMEI-026 — Online Differential Tree Growth and Offline ANN Learning](DSMEI-026-Online-Differential-Tree-Growth-and-Offline-ANN-Learning.md)
- [DSMEI-028 — Cross-System Method Learning and Secondary Intelligence Structures](DSMEI-028-Cross-System-Method-Learning-and-Secondary-Intelligence-Structures.md)
- [SPEC-009-Echo-Integration-Grouping-and-Residual-Localization.md](../specs/SPEC-009-Echo-Integration-Grouping-and-Residual-Localization.md)
- [SPEC-017-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution.md](../specs/SPEC-017-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution.md)
- [EX-012-Recursive-Multi-System-Composition-and-Intelligence-Orchestration-Lab.md](../examples/EX-012-Recursive-Multi-System-Composition-and-Intelligence-Orchestration-Lab.md)
- [EXT-010-Echo-Integration-Scoring-Trees-and-Uncertainty-Aware-Intelligence.md](../extensions/EXT-010-Echo-Integration-Scoring-Trees-and-Uncertainty-Aware-Intelligence.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

