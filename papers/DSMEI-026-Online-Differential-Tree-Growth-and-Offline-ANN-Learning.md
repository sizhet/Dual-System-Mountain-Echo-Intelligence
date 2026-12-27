# DSMEI-026 — Online Differential Tree Growth and Offline ANN Learning

*Fast Local Growth and Slow Global Learning for Cross-System Perspective Translation*

**Author:** Sizhe Tan  
**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Research proposal; empirical validation pending

## Abstract

Dual-System Mountain-Echo Intelligence (DSMEI) treats perspective translation between independently growing intelligence systems as an identifiable intelligence responsibility. This paper proposes a hybrid architecture in which online differential-tree growth retains qualified local experience while offline artificial neural network (ANN) learning extracts reusable translation capabilities from accumulated interaction histories. The two mechanisms differ in update granularity, evidence requirements, computational cost, and generalization behavior. Neither is assumed universally superior. A Control Plane selects, combines, or abstains from candidate methods according to applicability, uncertainty, resource budgets, and downstream localization outcomes. The proposed architecture supports immediate local adaptation without requiring immediate global model retraining, while permitting periodic consolidation of experience into implicit intelligence. Cross-System Perspective Translation Unit (CPTU) provides a concrete experimental setting. The paper defines interfaces, lifecycle controls, synthetic examples, and falsifiable hypotheses rather than reporting experimental results.

**Keywords:** differential tree, ANN, Transformer, CPTU, online growth, offline learning, method dispatch, structural intelligence, Mountain-Echo, MTE.

## 1. Research motivation

A calling system A may organize its needs according to perspectives that differ substantially from the localization perspectives of responding system B. For example, A may express a requirement as suitability for mobile work, whereas B organizes products by weight, battery endurance, connectivity, and price. Translation is not merely lexical substitution: it may require selecting perspectives, generating executable drivers, preserving constraints, and estimating the uncertainty of the mapping.

A small number of verified interactions may justify a narrowly scoped explicit mapping but may not justify training a new neural model. Conversely, a large and diverse history may contain regularities that are expensive to enumerate manually. DSMEI therefore investigates two complementary growth mechanisms rather than prescribing a single learning substrate.

The guiding principle is **Fast Local Growth + Slow Global Learning**. Fast and slow refer to relative update cadences, not intrinsic speed guarantees. Global refers to aggregation across an authorized learning scope, not unrestricted access to every participating system.

## 2. Relationship to the DSMEI architecture

![Online differential-tree growth and offline ANN learning](../figures/Fig-021-Online-Tree-Growth-and-Offline-ANN-Learning.png)

*Figure 21: Two learning cadences connected by qualified interaction histories and a hybrid Control Plane.*

The architecture separates four responsibilities:

- 33A generates a calling driver from a seed, intent, delta, or residual.
- CPTU translates the driver into candidate target perspectives and locally executable representations.
- 33B performs qualified localization and response generation in situ.
- 33C integrates echoes, verifies outcomes, and decides whether to recall, act, or retain a residual.

CPTU is the primary experimental subject of this paper, but the learning architecture may also apply to calling-driver generation, response-method selection, and adaptive recalling. CPTU does not replace target localization or final response verification.

## 3. A shared intelligence responsibility with two implementations

Let a translation request be represented by $x=(d_A,c,P_B,v_B)$, where $d_A$ is the source driver, $c$ is authorized context, $P_B$ is the accessible target perspective catalog, and $v_B$ identifies its version.

A translation method returns a candidate set:

$$T(x)=\{(p_j,d_j,q_j,u_j)\}_{j=1}^{k}.$$

Here $p_j$ is a target perspective, $d_j$ is its candidate local driver, $q_j$ is a qualification record, and $u_j$ is an uncertainty estimate or an explicit unknown status. A qualification record is not necessarily a numerical confidence score.

The explicit method $T_E$ and implicit method $T_I$ implement the same responsibility contract. They need not share internal representations. Their outputs must be comparable through target schema validation and downstream outcomes. A composite method may use neural recall followed by explicit qualification, or explicit localization followed by neural assistance on unresolved branches.

## 4. Online differential-tree growth

A differential tree organizes qualified similarities and distinctions under specified perspectives. In this proposal, nodes may retain mapping methods, applicability conditions, exceptions, evidence references, and unresolved residuals rather than merely storing translated results.

A local growth operation begins with a verified discrepancy between expected and observed outcomes. The system identifies the smallest relevant distinction and proposes a scoped branch, revised condition, or new method. Unaffected branches remain unchanged unless evidence requires broader revision.

Candidate operations include:

- Add a previously unsupported perspective mapping.
- Specialize an inherited mapping under a new context condition.
- Separate conflicting cases through an operationally meaningful distinction.
- Merge redundant branches after equivalence and regression checks.
- Suspend or roll back a mapping whose evidence has become invalid.

Node CCC Intelligence Inheritance (NCII) motivates weak inheritance of candidate methods across related nodes. Inherited methods remain provisional until their applicability is qualified. Two-Ways CCC may help identify common portions and discriminating differences; exclusion must not remove uncertain but potentially relevant candidates without a recovery mechanism.

Online growth does not mean unconditional writes after every interaction. Updates require provenance, authorization, appropriate evidence, and bounded scope.

## 5. Offline ANN and Transformer learning

The implicit learning subsystem uses accumulated, authorized interaction records to learn candidate perspective selection and driver generation. Model choice is an empirical question.

| Candidate model | Possible responsibility |
|---|---|
| Multilayer perceptron | Fixed-schema attribute mapping |
| Multilabel classifier | Target perspective selection |
| Dual encoder | Candidate perspective retrieval |
| Cross encoder | Context-dependent candidate qualification |
| Transformer | Compositional or sequence-based driver translation |
| Structured decoder | Schema-constrained local driver generation |

The training objective should not merely reproduce historical translations. Historical selections may be wrong, biased, incomplete, or obsolete. Where available, downstream verified outcomes should contribute supervision.

An illustrative objective is

$$L=\lambda_p L_{perspective}+\lambda_d L_{driver}+\lambda_o L_{outcome}+\lambda_c L_{calibration}.$$

Each component requires an explicit definition and suitable labels. Missing outcome labels must be masked rather than interpreted as failures. Hard constraints and authorization checks remain outside the learned objective as mandatory runtime gates. Calibration should be assessed on held-out data; neural scores must not automatically be treated as probabilities.

## 6. The outcome-linked interaction record

A useful training record links the original request to the candidate mapping, actual execution, and verification result. It also distinguishes unavailable evidence from negative evidence.

```json
{
  "interaction_id": "synthetic-026-001",
  "source_driver": {"intent": "mobile_work"},
  "target_catalog_version": "catalog-v2",
  "candidate_perspectives": ["weight", "battery"],
  "local_driver": {"max_weight_kg": 1.4, "min_battery_h": 9},
  "method_version": "tree-map-v3",
  "echo_status": "PARTIAL",
  "verification": {"weight": "PASS", "battery": "UNKNOWN"},
  "residual": "battery_test_context_missing",
  "cost": {"visited_nodes": 4},
  "retention_scope": "authorized_synthetic_lab"
}
```

This is a research example, not the normative envelope schema. The record should additionally identify provenance, timestamps, relevant model versions, and permitted training uses in a real implementation. Records containing confidential assets may remain local or be replaced by authorized summaries; aggregation is not automatically permissible.

## 7. Two learning cadences

| Dimension | Online explicit growth | Offline implicit learning |
|---|---|---|
| Typical trigger | Verified local residual | Sufficient new authorized experience |
| Update unit | Scoped node, branch, or method | Candidate model version |
| Evidence | Case-specific and contextual | Dataset-level and held-out evaluation |
| Strength to investigate | Immediate local adaptation | Generalization across recurring patterns |
| Risk | Fragmentation and over-specialization | Drift, forgetting, and opaque errors |
| Release | Qualified local change | Validated model deployment |

A model may be retrained periodically or when monitored residuals justify it. A tree may also require expensive consolidation. Thus the two cadences are operational policies, not claims about the inherent complexity of either substrate.

## 8. Hybrid Control Plane and method dispatch

Dispatch is itself a method-learning responsibility. The Control Plane considers explicit mapping coverage, target schema version, evidence quality, model calibration, novelty, expected downstream utility, and budget.

A known exact mapping can be preferred even when a large neural model is available. An unfamiliar compositional request may justify neural candidate generation. An uncertain or out-of-distribution request may require multiple candidate methods, LLM-assisted interpretation, clarification, or abstention.

For admissible methods, an illustrative selection criterion is

$$m^*=\arg\min_m [\widehat C(m,x)+\alpha\widehat R(m,x)+\beta\widehat L(m,x)],$$

where cost, risk, and expected downstream loss are defined on compatible scales for the experiment. Mandatory constraints are applied before optimization. Unknown estimates must not be silently replaced with zero. If no method is qualified, the system returns a residual rather than forcing a mapping.

## 9. Two-phase localization and recovery

Translation errors can cause downstream false exclusions. A practical architecture therefore separates high-recall candidate generation from fine qualification. The first phase may use an explicit tree, a neural retrieval model, or their union. The second phase checks target perspective semantics, units, constraints, and executable driver validity.

If the responding system returns NOT_UNDERSTOOD, UNKNOWN, or PARTIAL, 33C may request an alternative perspective or broader candidate set within budget. Silence is not negative evidence. A high echo score is not necessarily a truth score. Recovery quality and omitted relevant perspectives must be measured, not merely the speed of initial retrieval.

## 10. Explicit–implicit intelligence exchange

Four exchange directions are proposed:

1. **Tree-to-ANN:** distill authorized, verified explicit mappings and their applicability conditions into training examples.
2. **ANN-to-Tree:** extract candidate mappings from recurring successful neural predictions, then independently validate them before retention.
3. **Tree qualification of ANN:** enforce explicit constraints and known exceptions on candidate neural outputs.
4. **ANN guidance of tree growth:** identify clusters of residuals or candidate missing distinctions for investigation.

Agreement between two methods trained on the same records is not independent evidence. Distillation must preserve uncertainty, provenance, scope, and negative or unresolved cases. DSMEI-027 develops these exchange mechanisms in greater detail.

## 11. Three-site growth and intelligence locality

System A can retain successful calling and recalling methods. System B can retain local response and localization improvements. The cross-system interaction structure can retain authorized perspective mappings and shared protocol refinements.

The translation unit may reside in A, B, or a governed shared layer. Placement depends on capability, data access, confidentiality, latency, and ownership. The architecture does not require a central repository of private histories. Local learning and aggregate learning can coexist through authorized summaries or other qualified exchange methods. Privacy is not guaranteed by locality alone.

## 12. Bottom-up synthetic example

Consider a buyer requesting a laptop for mobile work with a maximum weight of 1.4 kg, at least nine hours of battery life, and a price ceiling of 1,000 currency units. A supplier organizes products by hardware attributes and battery-test profiles.

An explicit mapping initially translates battery endurance into a single numeric field. A verified counterexample reveals that an advertised 11-hour light-use test does not establish nine hours under the buyer's workload. The tree retains a scoped distinction between test profiles rather than changing every battery mapping.

Later, an offline model trained on diverse authorized records may learn to propose the appropriate test profile for similar requests. Its output remains a candidate. The explicit qualification method checks the test context and returns UNKNOWN if evidence is missing.

| Product | Weight | Battery evidence | Price | Qualified outcome |
|---|---:|---|---:|---|
| P1 | 1.2 kg | 10 h under required profile | 950 | PASS |
| P2 | 1.7 kg | 14 h under required profile | 800 | FAIL: weight |
| P3 | 1.3 kg | 11 h under light-use profile only | 850 | UNKNOWN: battery |

The example demonstrates intended responsibility separation, not measured model performance. It also illustrates why an unresolved case should not become a negative training label.

## 13. Reference algorithm

The following Python-like pseudocode specifies the proposed control flow. Helper functions are interface placeholders; this is not an executable implementation.

```python
def translate(request, tree, model, control):
    explicit = tree.retrieve(request)
    candidates = control.admit(explicit, request)
    if not control.sufficient(candidates, request):
        if control.permits_model(request, model):
            implicit = model.propose(request)
            candidates += control.admit(implicit, request)
    qualified = control.validate_and_rank(candidates, request)
    if not qualified:
        return control.unresolved(request)
    return control.bounded_candidate_set(qualified)


def learn_from_outcome(record, tree, history, control):
    if not control.retention_authorized(record):
        return
    history.append(record)
    if control.supports_local_revision(record):
        patch = tree.propose_scoped_patch(record)
        if control.verify_patch(patch):
            tree.commit_versioned(patch)


def offline_cycle(history, incumbent, control):
    dataset = control.authorized_snapshot(history)
    train, validation, test = control.grouped_temporal_split(dataset)
    candidate = control.train_candidate(train, validation)
    if control.release_gate(candidate, incumbent, test):
        return control.versioned_deployment(candidate)
    return incumbent
```

Production deployment requires concurrency control, schema validation, audit records, rollback, and a test protocol that avoids repeated tuning on the final test set.

## 14. Experimental baselines and controlled deltas

Compare manual rules (B0), explicit differential tree (B1), offline ANN (B2), Transformer translation (B3), fixed hybrid composition (B4), and adaptive hybrid dispatch with qualified growth (B5). Include an oracle perspective mapping only as a diagnostic upper reference, not a deployable competitor.

Use the same authorized observations, target catalog, downstream executor, and verification criteria. Report compute and supervision budgets separately. Evaluate learning curves across small, medium, and large datasets without presuming a universal sample-size threshold.

Controlled deltas should include a new target perspective, changed units, altered applicability conditions, a rare counterexample, model distribution shift, and a changed resource budget. Split data by time and related interaction families to reduce leakage. Hold out combinations and entire perspective families to distinguish memorization from generalization.

## 15. Metrics and computational economy

Report perspective recall and precision, executable driver validity, constraint preservation, downstream task success, calibration, unresolved-case handling, adaptation delay, node visits, latency, training cost, memory, and maintenance cost. Track regression on previously qualified cases after every update.

The lifecycle cost of a hybrid system includes online retrieval, local updates, offline training, verification, deployment, and maintenance of both representations. Reduced inference cost alone does not establish overall economy. Report uncertainty intervals across repeated runs and disclose failure cases. Compare performance at matched quality or matched resource budgets where possible.

## 16. Falsifiable hypotheses

| ID | Hypothesis | Evidence against it |
|---|---|---|
| H26-01 | Scoped tree updates reduce adaptation delay for sparse verified local changes. | No improvement at matched quality and update cost. |
| H26-02 | Offline learning improves generalization to held-out recurring translation patterns as qualified history grows. | No improvement over explicit baselines or simple retrieval. |
| H26-03 | Hybrid dispatch improves the quality–cost frontier across heterogeneous requests. | Hybrid overhead dominates or a single method matches the frontier. |
| H26-04 | Explicit qualification reduces invalid neural driver execution without unacceptable recall loss. | Invalid execution persists or relevant mappings are excessively excluded. |
| H26-05 | Two-cadence growth reduces adaptation delay while preserving prior qualified behavior. | Regression, maintenance cost, or stale models negate the gain. |

These are paper-local identifiers to be reconciled with the repository-wide hypothesis registry. No hypothesis is reported as validated.

## 17. Limitations and research boundaries

Differential trees can fragment, encode poor distinctions, or become costly to maintain. Neural models can inherit biased histories, hallucinate mappings, forget prior capabilities, and fail under distribution shift. Hybrid systems add synchronization, versioning, and governance overhead. A local success may not generalize, and an aggregate model may not respect local semantics.

Related research includes online and continual learning, neuro-symbolic systems, case-based reasoning, knowledge distillation, active learning, retrieval and reranking, and mixture-of-experts routing. These are comparison directions, not a verified literature review or novelty claim.

MTE means **Minimal Threshold Evolution**: seek the smallest justified evolution that enables a needed capability. MET means **Method Evolution and Transfer**: the broader research direction concerning method evolution and transfer. The two terms are not interchangeable.

## 18. Conclusion and relay directions

The proposed architecture allows one intelligence responsibility to grow through complementary explicit and implicit mechanisms. Local evidence can produce a narrowly qualified change without immediate global retraining; accumulated experience can support broader learning without eliminating explicit local knowledge. The Control Plane, verification interface, and retention policy are essential to this complementarity.

**Grow locally where evidence is sufficient; learn across histories where generalization is justified; dispatch according to qualification; retain only verified and authorized intelligence.**

### Related research assets

- [DSMEI-007 — Cross-System Perspective Translation Intelligence](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md)
- [DSMEI-008 — Differential Tree Based Translation and Method Dispatch](DSMEI-008-Differential-Tree-Based-Translation-and-Method-Dispatch.md)
- [DSMEI-009 — ANN and Transformer Based Perspective Translation](DSMEI-009-ANN-and-Transformer-Based-Perspective-Translation.md)
- [DSMEI-027 — Bidirectional Distillation and Hybrid Translation Intelligence](DSMEI-027-Bidirectional-Distillation-and-Hybrid-Translation-Intelligence.md)
- [SPEC-009-Echo-Integration-Grouping-and-Residual-Localization.md](../specs/SPEC-009-Echo-Integration-Grouping-and-Residual-Localization.md)
- [EX-012-Recursive-Multi-System-Composition-and-Intelligence-Orchestration-Lab.md](../examples/EX-012-Recursive-Multi-System-Composition-and-Intelligence-Orchestration-Lab.md)
- [EX-013-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution-Lab.md](../examples/EX-013-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution-Lab.md)
- [EXT-010-Echo-Integration-Scoring-Trees-and-Uncertainty-Aware-Intelligence.md](../extensions/EXT-010-Echo-Integration-Scoring-Trees-and-Uncertainty-Aware-Intelligence.md)
- [Research — Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)

Planned figure and companion documents are forward references to be checked during repository release preparation.
