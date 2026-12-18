# DSMEI-008 — Differential-Tree-Based Translation and Method Dispatch

*Small-Data Perspective Translation, Qualified Method Inheritance, and Incremental Structural Growth*

**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Author:** Sizhe Tan  
**Status:** Proposed research architecture and experimental design; not an empirical report.

## Abstract

Two independently growing intelligence systems need not share identical localization perspectives. A Cross-System Perspective Translation Unit (CPTU) must identify appropriate target perspectives, construct locally interpretable drivers, and, where necessary, propose localization methods. This paper develops an explicit, differential-tree-based implementation of that responsibility for environments with limited historical interaction data, changing perspectives, and heterogeneous domain algorithms. Rather than treating translation as a static correspondence table, the architecture organizes qualified translation methods by applicability, structural differences, evidence, and residuals. It separates method generation, dispatch, execution, and verification, allowing local counterexamples to initiate controlled structural growth. Existing domain algorithms remain reusable intelligence assets. The proposed architecture complements offline ANN and Transformer learning rather than presuming superiority over them. A synthetic supply–demand example, reference algorithm, and controlled evaluation plan make the proposal experimentally accessible.

**Keywords:** differential tree, CPTU, method dispatch, CCC, localization, small-data learning, weak inheritance, in-situ growth, method learning.

## 1. Research position

[DSMEI-007](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md) isolates perspective translation as an intelligence responsibility. The present paper asks how that responsibility can become operational before a large training corpus exists.

The central proposition is that a translation system can begin with a small number of explicit methods and grow through qualified interactions. A differential tree provides a candidate organization for this process. Its purpose is not merely to retrieve a stored translation, but to localize a method capable of generating a translation under the current conditions.

This is a proposed engineering route, not a claim that differential trees universally outperform statistical models. Small data may be insufficient for either approach; useful growth requires informative evidence, domain knowledge, or controlled exploration.

## 2. Responsibility boundary

Within the generalized Calling–Echo–Recalling architecture:

- **33A:** System A generates a calling driver from a qualified seed.
- **CPTU:** translates calling perspectives into candidate localization perspectives and drivers acceptable to System B.
- **33B:** System B qualifies and executes local localization and generates echoes.
- **33C:** System A integrates echoes, verifies their utility, and determines whether to recall, act, defer, or stop.

CPTU may propose a localization method but does not automatically acquire authority to execute it. Nor does a successful translation establish that a match exists. The receiver retains control of local execution and evidence disclosure.

![Small-data differential-tree dispatch](../figures/Fig-007-Small-Data-Differential-Tree-Dispatch.png)

*Figure 1. Proposed organization of explicit translation intelligence. Planned figure; not an experimental result.*

## 3. From correspondence to method organization

A simple mapping might associate `portable_work` with `mass_kg`. This is useful but incomplete. Portability may also involve battery endurance, charger mass, or connectivity. The relevant target perspectives depend on context and the intended operation.

A translation method therefore has a richer contract:

| Field | Responsibility |
|---|---|
| Method ID and version | Stable reference to a particular implementation |
| Source applicability | Qualified source types, context, intent, and granularity |
| Target contract | Supported perspective identifiers and schema versions |
| Transformation | Executable rule, adapter, composition, or candidate generator |
| Preconditions | Required evidence, permissions, units, and dependencies |
| Qualification | Validation scope, uncertainty, counterexamples, and expiry |
| Cost profile | Estimated and observed execution and downstream cost |
| Residual handler | Missing semantics, unsupported inputs, or ambiguity |
| Provenance | Parent method, author, experiment, and verification references |

Methods may be deterministic, statistical, or LLM-assisted. The tree organizes their applicability and dispatch; it need not implement their internal computations.

## 4. Formal model

Let a source driver be `d`, context be `c`, and the authorized target perspective registry at version `v` be `P_B(v)`.

A method `m` has an applicability predicate `A_m(d,c,v)` and a transformation `T_m(d,c,v)`. Its output is a set of candidate tuples:

```text
T_m(d,c,v) = {(p_j, q_j, g_j, k_j, u_j, e_j)}
```

Here `p_j` is a target perspective, `q_j` a local driver, `g_j` a granularity, `k_j` a constraint set, `u_j` an uncertainty descriptor, and `e_j` a provenance reference. Each perspective must be authorized and compatible with the target registry. Uncertainty is not assumed to be a calibrated probability.

The dispatch problem is to select a feasible method or bounded portfolio of methods that preserves source intent while balancing expected downstream utility, omission risk, and cost. Hard constraints and permissions are feasibility conditions, not soft scoring terms.

## 5. Differential-tree semantics

A differential tree organizes methods through explicit distinctions in applicability. Its root represents a broad task family, not an assertion that one method works universally. Child nodes record differentiating conditions relative to their parents.

```text
Translation family: mobile computing request
  |-- travel-oriented
  |     |-- long unplugged operation
  |     |-- short commute
  |-- desk-oriented
  |     |-- external display requirement
  |-- unresolved or novel context
```

A node can reference several methods, a parent fallback, evidence summaries, and unresolved residuals. A method may be referenced by multiple nodes; a registry avoids duplicating implementations. Multiple perspective trees may index the same methods by intent, object type, target schema, or constraint regime.

A branch must express a testable distinction. The presence of a branch does not itself establish that its method is superior. Overlapping applicability requires explicit conflict resolution or bounded candidate evaluation.

## 6. CCC-assisted localization and weak inheritance

CCC-based comparison can help identify common and differing structural conditions between a new driver and previously qualified cases. The common portion may justify reusing parts of a historical method; the differing portion identifies what needs adaptation or further evidence.

Two-Ways CCC may support low-cost exclusion when incompatibility is established under the relevant perspective. Missing information must not be treated as incompatibility. A hard exclusion requires a sound predicate for the declared scope; heuristic exclusions should be recoverable.

Weak inheritance, following the NCII research direction, is a candidate-generation mechanism. A child context may inherit a parent method provisionally, but inherited confidence is not proof of applicability. New constraints, changed units, or target schema changes can invalidate inheritance.

## 7. Dispatch procedure

Dispatch is a staged operation:

1. Validate the calling envelope, source intent, permissions, and target registry version.
2. Localize relevant method families using available perspectives and structural differences.
3. Exclude demonstrably incompatible methods; preserve unknown cases as residuals.
4. Evaluate applicability, evidence freshness, cost, and omission risk.
5. Select a qualified direct method, a bounded candidate portfolio, or an exploratory method-generation route.
6. Generate target drivers and validate their contracts before transmission.
7. Record downstream localization outcomes and attribute failures to the appropriate responsibility.

A direct qualified mapping may be cheaper than tree traversal. The control plane should permit direct dispatch rather than forcing every interaction through a hierarchy.

## 8. Method generation, execution, and verification

The tree is not the entire learning system. Three distinct method-learning responsibilities remain necessary:

- **Generation:** retrieve, adapt, compose, or propose a new translation method.
- **Execution:** apply the selected method to produce candidate target drivers.
- **Verification:** test semantic fidelity, contract validity, downstream localization utility, and cost.

An LLM may propose a method or a distinguishing condition. Existing rules, unit converters, ontology adapters, SQL expressions, and learned models may execute parts of it. Independent tests determine whether the proposal becomes qualified.

A positive echo alone is insufficient evidence of translation correctness: a receiver may return a plausible but irrelevant result. Conversely, a negative echo may reflect unavailable supply rather than a faulty translation. Verification should include labeled or controlled cases where these explanations can be separated.

## 9. Residual-driven structural growth

When a method fails, retain a structured residual containing the source driver, context, method version, target registry version, observed outcome, expected behavior, and uncertainty about the cause.

A proposed branch is justified when a distinguishing condition explains a repeatable difference in method applicability or utility. The growth cycle is:

```text
Residual -> candidate distinction -> candidate method
         -> controlled comparison -> qualification
         -> local insertion / revision / rejection
         -> regression monitoring
```

A single counterexample can justify a safety restriction or provisional branch, but generally cannot establish broad statistical superiority. Growth should be reversible. Branch merging, retirement, and rollback are as important as branch creation.

**Minimal Threshold Evolution (MTE)** motivates investigating the smallest sufficient structural change. It does not imply that every local change is beneficial. **Method Evolution and Transfer (MET)** concerns the evolution and transfer of the methods organized within this structure. The two concepts are distinct.

## 10. Control plane and uncertainty

The control plane governs exploration and dispatch. A candidate scoring tree may combine semantic coverage, applicability evidence, uncertainty, estimated cost, and expected downstream utility. Correlated evidence must not be counted repeatedly as independent support.

The following policies are illustrative:

| Situation | Candidate policy |
|---|---|
| Exact, current, qualified mapping | Direct dispatch |
| Related context with limited evidence | Bounded inherited-method trial |
| Several plausible perspectives | High-recall candidate portfolio |
| New target perspective | Adapter proposal and controlled validation |
| Schema or unit mismatch | Reject or request clarification |
| Insufficient permissions | Do not dispatch restricted content |
| Budget exhausted | Defer and retain residual |

An uncalibrated score should be labeled as such. A low score is not necessarily grounds for irreversible pruning. Candidate budgets, retry limits, cycle detection, and explicit stop conditions prevent uncontrolled proliferation.

## 11. Bottom-up example: portable work computers

Consider a synthetic buyer system A and supplier system B. A organizes requests by activity and mobility; B indexes products by mass, tested battery endurance, memory, and price. Their perspectives are not globally isomorphic.

A driver requests a computer for field analysis, with a mass limit of 1.5 kg, a budget of USD 1,200, and a preference for at least eight hours of unplugged operation. A historical method `M1` maps the travel context to mass and price. A second method `M2` adds tested battery endurance for long unplugged work.

| Product | Mass (kg) | Price (USD) | Tested endurance (h) |
|---|---:|---:|---:|
| P1 | 1.2 | 1050 | 6 |
| P2 | 1.4 | 1150 | 10 |
| P3 | 1.6 | 1000 | 12 |
| P4 | 1.3 | 1100 | Unknown |

`M1` localizes P1, P2, and P4. It preserves the hard mass and price constraints but omits the endurance preference. `M2` retains the same hard constraints and introduces endurance as a ranking perspective, not a hard filter. P2 is supported by the available endurance evidence; P1 falls below the preference; P4 remains unknown and may warrant a follow-up call. P3 violates the explicit mass limit.

If repeated verified field-work cases show that `M1` omits an important preference, the tree can add a long-unplugged-operation branch referencing `M2`. A short commute case may still use `M1` when endurance is irrelevant. The distinction is context-dependent, not a universal replacement of `M1`.

This example is hand-constructed to illustrate the mechanism. It does not measure learning performance or establish a general ranking rule.

## 12. Reference algorithm

```python
def translate(driver, context, registry, tree, control):
    validate_envelope(driver, context, registry)
    candidates = tree.localize(driver, context, control.search_budget)
    feasible = []
    for method in candidates:
        state = method.qualify(driver, context, registry)
        if state == "incompatible":
            continue
        if state == "unknown":
            control.record_residual(method, driver, context)
            continue
        feasible.append(method)
    selected = control.select_bounded(feasible, driver, context)
    if not selected:
        return control.defer_or_propose(driver, context)
    outputs = []
    for method in selected:
        if not control.reserve(method.estimated_cost):
            break
        proposal = method.transform(driver, context)
        outputs.extend(registry.validate_candidates(proposal))
    return control.package(outputs, provenance=selected)


def learn_from_interaction(record, tree, control):
    residual = control.attribute_residual(record)
    if not residual.is_actionable:
        return "retain evidence"
    proposal = control.propose_local_change(residual, tree)
    report = control.compare_with_parent_and_baselines(proposal)
    if report.meets_predeclared_qualification():
        return tree.insert_versioned(proposal, report)
    return "retain candidate or reject"
```

The pseudocode defines interfaces, not an executable implementation. Contract validation, resource accounting, concurrency, and evidence attribution require concrete implementations. Unknown applicability may be explored through a separately authorized trial, not silently promoted to qualified dispatch.

## 13. In-situ growth and ownership

Translation methods can reside in A, B, or an authorized interaction layer. A may retain methods for constructing target-compatible requests; B may retain adapters for interpreting external drivers; a shared layer may retain mutually approved mappings and protocol versions.

This realizes three-site intelligence growth without requiring unrestricted exchange of raw data or internal trees. Only authorized evidence and method assets may cross system boundaries. Retention should respect ownership, revocation, and compatibility policies.

Local updates should carry dependency versions so that a changed target schema can invalidate affected mappings without rebuilding unrelated branches. Distributed updates require conflict handling and consistency policies; locality alone does not solve these problems.

## 14. Complementarity with ANN and Transformer learning

Explicit methods offer a practical starting point when domain knowledge is available and examples are scarce. As verified interactions accumulate, they can become training evidence for offline models. Conversely, a trained model can propose candidate perspectives or distinctions that explicit methods have not covered.

Four candidate pathways are relevant: tree-to-model distillation, model-to-tree candidate extraction, explicit qualification of model outputs, and model-guided exploration of tree residuals. Each requires independent validation; model-generated labels must not be mistaken for ground truth.

The division of labor is conditional. A simple classifier may be cheaper than a large tree; a qualified rule may remain preferable even with abundant data. [DSMEI-009](DSMEI-009-ANN-and-Transformer-Based-Perspective-Translation.md) develops the offline learning route, while DSMEI-026 and DSMEI-027 examine hybrid growth and distillation.

## 15. Computational economy and failure modes

Tree dispatch cost depends on branching, depth, overlap, predicate cost, and the number of perspectives visited. Worst-case traversal may examine every method. No logarithmic complexity is guaranteed. Measure translation cost together with downstream search and recalling cost; inexpensive translation can be costly if it produces poor localization.

| Failure mode | Mitigation to evaluate |
|---|---|
| Sparse or biased evidence | Provisional qualification and controlled probes |
| Premature pruning | Preserve unknowns and recoverable candidate paths |
| Incorrect inheritance | Context-specific regression tests |
| Branch explosion | Minimum support policies, merge, retirement, budgets |
| Stale target schema | Versioned contracts and invalidation |
| Conflicting methods | Explicit precedence or bounded comparative execution |
| Misattributed echo failure | Responsibility-specific diagnostic experiments |
| Sensitive data leakage | Local processing, permissions, minimal disclosure |

## 16. Controlled experiments and hypotheses

Use a reproducible synthetic benchmark first, followed by independently sourced domain cases where permission and ground truth permit. Compare static mapping, flat method registry, differential-tree dispatch, a simple learned classifier, and hybrid dispatch under equivalent information and resource budgets. Split cases by context family and time to test novelty and drift; prevent leakage from test outcomes into method construction.

| ID | Falsifiable hypothesis | Primary evaluation |
|---|---|---|
| H008-1 | With informative explicit priors, tree dispatch improves small-data adaptation over static mapping | End-to-end utility versus labeled examples |
| H008-2 | Local counterexample-driven branching reduces update cost relative to global rebuilding at comparable quality | Update time, regression rate |
| H008-3 | Qualified inheritance reduces new-context adaptation effort without unacceptable omission | Trials to qualification, missed valid targets |
| H008-4 | Bounded high-recall dispatch reduces upstream omission relative to single-method selection | Target recall, total cost |
| H008-5 | Versioned residual-driven growth improves adaptation under target schema drift | Recovery time, retained accuracy |

Ablate differential localization, inheritance, residual retention, versioning, and adaptive dispatch separately. Report uncertainty across repeated runs, negative results, tree size, method count, latency, candidate coverage, and downstream success. Count human rule-authoring and verification effort as costs. Predeclare acceptable quality and resource thresholds before experiments.

## 17. MVP and open research residuals

The first MVP can use Python predicates, a versioned JSON method registry, two or three small perspective trees, and a deterministic synthetic receiver. Start with manually qualified methods and a controlled counterexample. Demonstrate one local branch insertion, one rejected proposal, one rollback, and one target-schema invalidation before introducing an LLM or ANN.

Open questions include automatic discovery of useful distinctions, evidence thresholds for branching, multi-perspective conflict resolution, attribution across 33A/CPTU/33B/33C, and the cost of maintaining a growing method ecology. These are research tasks rather than completed capabilities.

## 18. Conclusion

Differential-tree-based translation offers a proposed path from a few explicit, qualified methods to a growing cross-system translation capability. Its distinctive design emphasis is to organize the methods that produce translations, not only the translations themselves. Local structural differences become opportunities for method adaptation and controlled growth. Existing algorithms can be retained behind qualified interfaces, and accumulated experience may later support statistical learning.

**Localize the applicable method, generate the translation, verify the interaction, and retain only qualified growth.**

## Related repository assets

- [DSMEI-007 — Cross-System Perspective Translation Intelligence](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md)
- [DSMEI-009 — ANN and Transformer-Based Perspective Translation](DSMEI-009-ANN-and-Transformer-Based-Perspective-Translation.md)
- [SPEC-007 — Differential Tree Translation and Dispatch](../specs/SPEC-007-Differential-Tree-Translation-and-Dispatch.md)
- [EX-009 — Small-Data Differential Tree Translation](../examples/EX-009-Small-Data-Differential-Tree-Translation.md)
- [EX-013 — New Perspective Adaptation and Online Growth](../examples/EX-013-New-Perspective-Adaptation-and-Online-Growth.md)
- [Method Registry](../registry/METHOD-REGISTRY.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)

Repository links include planned forward references. Related-work comparisons and empirical claims require subsequent literature review and experimental validation.
