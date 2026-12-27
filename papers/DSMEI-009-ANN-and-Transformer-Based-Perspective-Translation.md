# DSMEI-009 — ANN and Transformer-Based Perspective Translation

*Offline Learning of Cross-System Localization Perspectives, Structured Drivers, and Qualified Translation Methods*

**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Research proposal and reference architecture; empirical validation pending.

## Abstract

Two independently growing intelligence systems need not organize their objects, methods, or experience through identical localization perspectives. Their interaction nevertheless requires a calling intention expressed in one system to become an actionable localization driver in another. This paper isolates that transformation as a learning responsibility of the Cross-System Perspective Translation Unit (CPTU). It proposes offline artificial neural network (ANN) and Transformer learning from accumulated, qualified interaction trajectories, while retaining differential trees as explicit, incrementally growing method organizations. Three learning levels are distinguished: target perspective selection, local driver translation, and candidate localization method generation. The proposed architecture learns from downstream localization and echo outcomes rather than treating historical translations as unquestionable labels. It includes uncertainty calibration, permission-aware dispatch, recovery from premature exclusion, and controlled bidirectional distillation. A synthetic supply-demand example and a staged evaluation plan illustrate how the proposal can be tested without assuming that a neural architecture is superior to simpler alternatives.

**Keywords:** Mountain-Echo; CPTU; perspective translation; ANN; Transformer; differential tree; method learning; in-situ intelligence; offline learning.

## 1. Research position

[DSMEI-007](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md) defines perspective translation as an independent secondary intelligence structure. [DSMEI-008](DSMEI-008-Differential-Tree-Based-Translation-and-Method-Dispatch.md) develops its explicit, small-data implementation. This paper addresses the complementary question: what can be learned when repeated cross-system interactions accumulate sufficient evidence?

The proposed transition is not from differential trees to neural networks as mutually exclusive technologies. It is from isolated translation experience to a reusable portfolio of explicit and implicit translation methods. Existing algorithms remain eligible for refactoring and integration rather than replacement.

A narrowly defined learning responsibility offers an engineering advantage worth testing: the input, output, applicability conditions, downstream consequences, and residuals can be measured separately from the rest of the interaction. This is a hypothesis about modular learning efficiency, not a demonstrated advantage.

## 2. Responsibility boundaries

The generalized architecture separates three primary responsibilities:

- **33A:** interpret a qualified seed and generate a calling driver in System A.
- **33B:** perform target-side localization and generate qualified per-node echoes in System B.
- **33C:** integrate echoes, verify their relevance, and decide whether to recall, act, defer, or stop.

CPTU mediates between 33A and 33B. It translates a calling driver into candidate target perspectives and actionable local drivers. It does not own the caller's original intention, the target's final response qualification, or the caller's ultimate decision. It may run on either side or in an authorized shared layer.

A successful translation is not necessarily a successful interaction: the target may have no qualifying object, may decline access, or may lack current evidence. Conversely, a lucky match does not establish that a translation method is generally valid.

![Proposed offline translation learning architecture](../figures/Fig-008-Offline-ANN-and-Transformer-Translation-Learning.png)

*Figure 8: qualified historical trajectories feed offline learners; candidate outputs remain subject to local qualification and downstream verification.*

## 3. Formal learning problem

Let $D_A$ be a structured calling driver, $C$ the authorized context, and $R_B^v$ the versioned target perspective registry. Define a candidate-generating translation method:

$$T_\\theta(D_A,C,R_B^v)=\\{(p_j,d_j,m_j,q_j,u_j)\\}_{j=1}^{k}.$$

Here $p_j$ is a target perspective or perspective combination, $d_j$ is a local driver, $m_j$ is an optional candidate localization method, $q_j$ is an estimated qualification score, and $u_j$ describes uncertainty. The set may be empty with an explicit residual. A score is not proof of qualification, and uncertainty is not automatically a calibrated probability.

The target registry defines legal perspective identifiers, units, types, supported operations, and version constraints. It does not require a global ontology shared by both systems. Multiple translations may be valid for the same source intention; their value depends on context, cost, and downstream outcomes.

## 4. Three levels of learning

| Level | Learning responsibility | Candidate output | Verification |
|---|---|---|---|
| L1 | Perspective selection | Ranked or multi-label target perspectives | Coverage of useful perspectives and omission rate |
| L2 | Driver translation | Typed predicates, CCC expressions, ranges, structural patterns | Semantic fidelity, schema validity, localization utility |
| L3 | Localization method generation | Ordered or conditional composition of registered methods | Execution feasibility, cost, evidence and outcome |

L1 is a suitable first MVP. L2 introduces structured output constraints. L3 is a method-learning problem rather than merely a classification problem: it can propose a search order, granularity transition, conditional branch, or combination of local methods. A proposed method must remain a candidate until qualified and verified.

The three levels may share representations but should have independently measurable errors. A wrong perspective selection must not be misdiagnosed as a failure of the target's localization algorithm.

## 5. Historical interaction trajectories

A training record should preserve the causal sequence of an interaction rather than only its final match:

```yaml
trajectory_id: synthetic-001
source_driver: {intent: mobile_work, budget_usd: 1200}
source_schema_version: A-1
target_registry_version: B-3
candidate_perspectives: [mass, battery_runtime, price]
executed_driver_ref: driver-001
method_version: translation-4
selection_policy: exploratory-top-k
localization_outcome: {eligible_candidates: 2}
echo_status: qualified_positive
verification: {status: verified, scope: task_specific}
residuals: [workload_unspecified]
cost: {visited_nodes: 12}
```

The record above is illustrative, not measured data. Production records additionally require timestamps, authorization and retention scope, evidence references, outcome delay, missingness indicators, and the versions of the calling, localization, and verification methods. Store only information permitted for the learning purpose. Raw local assets need not be exported to a central learner.

## 6. Evidence qualification and supervision

Historical choices are not ground truth. A selected perspective may reflect a previous policy's blind spots. An unvisited perspective is not a negative label. A silent echo may indicate missing permission, missing understanding, unavailability, or timeout rather than absence of a match.

Training supervision can combine independently checked mappings, verified downstream outcomes, counterexamples, and bounded exploratory calls. Weak evidence may be retained with explicit provenance and reduced weight, following the spirit of Node CCC Intelligence Inheritance (NCII). Conflicting labels should be preserved as context-dependent alternatives or unresolved residuals rather than silently averaged away.

Selection bias is especially important: training solely on successful calls can reinforce the current dispatch policy. Log candidate sets and selection probabilities where feasible; use controlled exploration or independently adjudicated samples to estimate missed opportunities. Counterfactual estimators require support and defensible assumptions and cannot recover arbitrary unobserved outcomes.

## 7. Candidate model families

| Model | Appropriate starting condition | Main limitation |
|---|---|---|
| Explicit rules / differential tree | Sparse evidence, stable typed mappings | Manual or incremental organization effort |
| Logistic or multi-label classifier | Fixed features and finite target registry | Limited contextual composition |
| MLP (ANN) | Structured features with nonlinear interactions | Requires feature design and sufficient evidence |
| Dual encoder | Large perspective registry, candidate retrieval | Fine constraints may be lost in embeddings |
| Cross encoder | Small candidate set requiring joint interpretation | Higher per-pair inference cost |
| Transformer encoder / decoder | Variable-length contextual or compositional drivers | Training, inference, and output qualification costs |

A Transformer is a particular neural architecture, not an alternative to ANN in the broad taxonomic sense. Here the terminology distinguishes conventional feature-based neural models from attention-based models for engineering comparison. No model family is presumed to win across all regimes.

## 8. Structured attention and candidate generation

A Transformer may represent source intent, constraints, CCC components, and target perspective descriptions as typed tokens or structured embeddings. Cross-attention can condition a target perspective candidate on source components and relevant context. A registry-aware output head can rank perspective identifiers; a constrained decoder can produce a typed driver or method graph.

Attention weights alone do not establish semantic alignment or causal explanation. Validate generated identifiers, units, operators, method signatures, and hard constraints independently. Unknown perspectives should produce an abstention or registry-discovery request rather than an invented identifier. Generated code or method graphs must not execute solely because a model emitted them.

A practical two-stage architecture retrieves a high-recall set using a lightweight model and then applies a more expensive cross encoder or structured decoder to the survivors. Candidate expansion and fallback remain available when coverage is uncertain.

## 9. Learning objectives

A candidate multi-task objective is:

$$\\mathcal{L}=\\lambda_p L_{perspective}+\\lambda_d L_{driver}+\\lambda_m L_{method}+\\lambda_c L_{calibration}+\\lambda_o L_{outcome}.$$

Perspective loss can use multi-label supervision; driver loss can combine typed field prediction and semantic checks; method loss can supervise qualified method references or graphs. Calibration loss is evaluated on independent data. Outcome loss can estimate downstream localization utility, with observed costs and verified evidence rather than raw echo scores alone.

Weights are design parameters to tune on validation data. Missing labels require masks. Hard permission and safety constraints remain external gates, not soft penalties that can be traded against utility. Where multiple outputs are equivalent, evaluation should accept semantic equivalence rather than exact token identity.

## 10. Offline learning pipeline

1. Collect authorized trajectories with versioned provenance.
2. Separate verified, weakly supported, contradictory, and unresolved records.
3. Construct training, validation, calibration, and held-out test partitions. Group related trajectories and split chronologically where appropriate to avoid leakage.
4. Train simple baselines before more complex neural candidates.
5. Evaluate perspective coverage, driver validity, calibration, and downstream utility in replay or a controlled environment.
6. Register a candidate model with its applicability scope, schema versions, cost profile, and evaluation record.
7. Run shadow inference or bounded trials before promotion; retain a rollback target.

Offline replay cannot fully establish online utility when the new policy would visit different nodes. A controlled online experiment or simulator with independently known outcomes is needed to assess such changes.

## 11. Hybrid dispatch and two time scales

**Fast Local Growth + Slow Global Learning** is the proposed division of labor. A new qualified mapping can enter a local differential tree without waiting for model retraining. A neural learner can periodically aggregate authorized experience and discover regularities across contexts. The word global refers to the scope of the authorized learning corpus, not mandatory centralization of all intelligence assets.

The Control Plane may directly dispatch an exact qualified mapping even when abundant neural training data exist. It may use a neural candidate generator for unfamiliar combinations, invoke a more expensive model when justified, or abstain when no method is qualified. Data volume alone is not a dispatch criterion: distribution shift, evidence quality, cost, latency, permissions, and uncertainty also matter.

![Online and offline co-growth](../figures/Fig-021-Online-Tree-Growth-and-Offline-ANN-Learning.png)

*Figure 21: local updates and periodic offline learning operate on different time scales.*

## 12. Bidirectional distillation

Four paths are proposed:

- **Tree to ANN:** export authorized, qualified examples and applicability boundaries for training.
- **ANN to tree:** extract candidate mappings or method families, test them, and retain only qualified results.
- **Tree qualification of ANN:** apply explicit constraints and known counterexamples to neural candidates.
- **ANN guidance of tree growth:** identify poorly covered contexts or candidate distinctions for controlled investigation.

Distillation is not equivalent to copying model outputs into a registry. A teacher may be wrong, and an extracted rule may hold only locally. Preserve lineage, evidence, version, and rollback information. [DSMEI-027](DSMEI-027-Bidirectional-Distillation-and-Hybrid-Translation-Intelligence.md) will develop this responsibility further.

## 13. Bottom-up synthetic example

System A describes a need for a laptop suitable for mobile work. System B organizes products by mass, measured battery runtime, processor class, memory, connectivity, and price. A has a hard budget of USD 1,200; its remaining preferences are initially qualitative.

An explicit method maps budget to price and mobile work to mass and runtime. An offline learner proposes an additional connectivity perspective because previous verified mobile-work tasks sometimes required external displays. This is a candidate, not a newly imposed requirement.

| Synthetic product | Mass (kg) | Runtime (h) | Price (USD) | External display support |
|---|---:|---:|---:|---|
| B1 | 1.2 | 10 | 1100 | Yes |
| B2 | 1.5 | 13 | 950 | Unknown |
| B3 | 1.1 | 12 | 1350 | Yes |

B3 can be excluded under the hard budget. B1 and B2 remain candidates; unknown connectivity is not a negative fact. If the caller clarifies that external display support is mandatory, a qualified recall can request evidence for B2. If it is irrelevant, the extra perspective should not constrain the search. A verified clarification may generate a context-specific translation method or a counterexample to an overly broad rule.

The example demonstrates the distinction between perspective suggestion, driver construction, target-side qualification, and final echo integration. It does not demonstrate empirical model performance.

## 14. Reference pseudocode

```python
def translate(driver, context, registry, tree, model, policy):
    policy.require_authorized(driver, context)
    explicit = tree.retrieve(driver, context, registry.version)
    exact = policy.qualified_direct_method(explicit, driver)
    if exact is not None:
        return policy.validate(exact.apply(driver), registry, driver)

    candidates = list(explicit)
    if policy.allow_model(model, context):
        candidates.extend(model.propose(driver, context, registry))
    valid = policy.validate_candidates(candidates, registry, driver)
    selected = policy.select_with_coverage(valid, context.budget)
    if not selected or policy.coverage_uncertain(selected):
        return policy.recover_or_abstain(selected, driver, context)
    return selected

# Downstream verification is separate from translation.
# Qualified outcomes enter a versioned experience store.
# Local tree updates and offline training use separate promotion gates.
```

This is interface-level pseudocode, not an executable implementation. In particular, coverage uncertainty, validation, and recovery require concrete domain methods.

## 15. In-situ learning and intelligence ownership

The target can execute localization locally and return qualified evidence without exporting its full registry or private data. A local learner may train on its own interaction records. Shared mappings or model updates require explicit authorization; distributed training is an optional implementation, not an automatic privacy guarantee.

Three-site growth distinguishes source-side calling methods, target-side response and localization methods, and cross-system translation or protocol assets. Shared assets need ownership, access, retention, and revocation policies. Model training may make later removal of specific information difficult; retention decisions must precede ingestion.

## 16. Evaluation and controlled delta experiments

Compare manual mappings, differential trees, feature-based classifiers, MLPs, Transformer candidates, and hybrid dispatch using identical authorized information and comparable budgets. Report training cost separately from inference and update costs.

| Experiment | Controlled change | Primary measurement |
|---|---|---|
| E1 | Training corpus size | Learning curves, perspective recall, cost |
| E2 | Novel context or target perspective | Adaptation latency, omission rate |
| E3 | Remove downstream outcome supervision | End-to-end localization utility |
| E4 | Remove explicit qualification | Invalid driver and constraint violation rates |
| E5 | Single candidate versus bounded multi-candidate output | Recall, visited nodes, latency |
| E6 | Frozen model versus local tree updates | Recovery time after schema or context change |
| E7 | One-way versus bidirectional distillation | Verified reuse, regression, update cost |

Report macro and micro perspective recall, top-k coverage, driver semantic accuracy, calibration error and Brier score where probabilistic labels are meaningful, abstention coverage-risk curves, end-to-end precision and recall, cost per verified interaction, and failure categories. Use repeated seeds and confidence intervals where appropriate. Separate in-distribution, long-tail, temporal-shift, and new-perspective tests. No numerical acceptance threshold is asserted before a domain baseline is established.

## 17. Testable hypotheses and limitations

- **H009-1:** Offline neural learning improves held-out perspective selection over a fixed mapping baseline when sufficient qualified contextual data exist. Reject if improvement is absent under comparable evaluation conditions.
- **H009-2:** Outcome-linked supervision improves downstream localization utility relative to historical mapping imitation alone. Reject if utility fails to improve at comparable cost.
- **H009-3:** Registry-constrained decoding reduces invalid driver outputs without unacceptable perspective omissions. Reject if validity gains are offset by a predeclared unacceptable coverage loss.
- **H009-4:** Hybrid local updates reduce adaptation latency after a controlled context shift relative to a frozen neural model. Reject if recovery is not faster at comparable quality and cost.
- **H009-5:** Qualified bidirectional distillation increases reusable translation experience without unacceptable regression or overhead. Reject if retained methods do not generalize within their declared scope.

Important limitations include biased historical data, nonstationary registries, sparse evidence, strategic or unreliable echoes, calibration drift, premature pruning, privacy constraints, and the cost of maintaining multiple methods. The proposed decomposition may add overhead in simple tasks. Direct qualified calls should remain available. Related fields include semantic parsing, ontology alignment, neural retrieval, multi-task learning, constrained decoding, and continual learning; a systematic literature and novelty review remains pending.

## 18. Conclusion and research relay

The central proposition is that cross-system perspective translation can be isolated as a learnable intelligence responsibility without requiring a model to learn the entire Mountain-Echo interaction. Explicit differential trees provide a path for small-data method organization and immediate qualified growth; offline neural learners offer a complementary route for extracting contextual regularities from accumulated experience. Their combination is an open research architecture, not a validated superiority claim.

Minimal Threshold Evolution (MTE) concerns low-threshold structural evolution. Method Evolution and Transfer (MET) concerns the evolution and transfer of methods. The proposed addition of an independently learnable CPTU can be investigated through MTE, while qualified translation method adaptation and transfer belong to MET-related research. The terms are not interchangeable.

**Research principle:** Learn the translation responsibility independently; qualify its outputs structurally; verify its value through interaction; retain only evidence-supported growth.

### Related repository assets

- [DSMEI-007 — Cross-System Perspective Translation Intelligence](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md)
- [DSMEI-008 — Differential-Tree-Based Translation and Method Dispatch](DSMEI-008-Differential-Tree-Based-Translation-and-Method-Dispatch.md)
- [DSMEI-010 — Per-Node Echo Intelligence and Response Qualification](DSMEI-010-Per-Node-Echo-Intelligence-and-Response-Qualification.md)
- [SPEC-008-Per-Node-Echo-Intelligence-and-Response-Qualification.md](../specs/SPEC-008-Per-Node-Echo-Intelligence-and-Response-Qualification.md)
- [EX-010-Growing-Interaction-Protocol-and-Intelligence-Interoperability-Lab.md](../examples/EX-010-Growing-Interaction-Protocol-and-Intelligence-Interoperability-Lab.md)
- [EX-011-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation-Lab.md](../examples/EX-011-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation-Lab.md)
- [EXT-010-Echo-Integration-Scoring-Trees-and-Uncertainty-Aware-Intelligence.md](../extensions/EXT-010-Echo-Integration-Scoring-Trees-and-Uncertainty-Aware-Intelligence.md)

Planned assets are forward references. No experiments, model training, or literature-priority verification were performed for this paper.
