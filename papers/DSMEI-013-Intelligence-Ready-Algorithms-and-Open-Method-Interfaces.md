# DSMEI-013 — Intelligence-Ready Algorithms and Open Method Interfaces

**Subtitle:** Minimal Algorithm Refactoring for Qualified Composition and Growing Method Intelligence  
**Author:** Sizhe Tan  
**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0 — Research proposal  
**Date:** December 18, 2026

## Abstract

The transition from isolated algorithms to growing intelligence organizations need not require the replacement of established domain algorithms. This paper proposes the Intelligence-Ready Algorithm (IRA): an algorithm made available to an intelligence organization through explicit responsibility descriptions, qualified method interfaces, execution contracts, evidence-bearing results, and controlled lifecycle management. An IRA need not learn internally. Its surrounding intelligence structure may learn when to call it, how to configure it, how to compose it with other methods, and when to revise or replace its role. Within Dual-System Mountain-Echo Intelligence (DSMEI), these interfaces support Seed-to-Calling-Driver Intelligence (33A), Cross-System Perspective Translation (CPTU), Per-Node Echo Intelligence (33B), and Echo Integration and Adaptive Recalling (33C). We propose a minimal adapter architecture, a method qualification contract, a controlled execution lifecycle, and an outcome-linked learning loop. The approach preserves historical algorithm intelligence while exposing new opportunities for structural growth. Its benefits are hypotheses rather than demonstrated experimental results.

**Keywords:** Intelligence-Ready Algorithm, open method interface, algorithm refactoring, structural intelligence, method learning, in-situ computation, DSMEI, FIU, MTE, MET.

## 1. Motivation: readiness is not internal intelligence

A mature numerical solver, inverted index, constraint checker, or statistical estimator may already perform its assigned computation effectively. Replacing it with a neural model solely to make a system appear AI-native may sacrifice accuracy, reproducibility, or computational economy.

The architectural question is instead whether an intelligence organization can discover that algorithm, establish its applicability, invoke it safely, interpret its results, and learn from its use. These are responsibilities that can reside outside the algorithm itself.

An IRA is therefore a relational property: an algorithm is ready for a specified organizational context, interface version, and responsibility. Readiness is neither a universal certification nor a claim of autonomous intelligence.

This paper develops the engineering consequences of [DSMEI-012](DSMEI-012-From-Algorithm-Replacement-to-Algorithm-Refactoring.md).

## 2. Formal model

Represent an IRA descriptor as

$$I=(a,r,S,P,Q,E,L).$$

Here $a$ identifies an implementation and version; $r$ describes one or more intelligence responsibilities; $S$ defines input and output schemas; $P$ describes applicability, assumptions and preconditions; $Q$ defines qualification and execution policies; $E$ defines evidence, uncertainty and residual reporting; and $L$ defines lifecycle, ownership and versioning rules.

A method instance is more specific than an algorithm identifier. It binds an implementation to a responsibility, configuration, context and qualification contract. The same algorithm may support several responsibilities, and one responsibility may admit several alternative algorithms.

For context $c$ and input $x$, dispatch is permitted only if the applicable mandatory predicates are satisfied. Unknown predicates are not automatically true. A policy may allow bounded exploratory execution when uncertainty is explicit and the operation is safe, authorized and reversible.

The readiness descriptor is not evidence that every possible invocation is valid. Qualification remains contextual and may expire.

## 3. Minimum Necessary Refactoring

Minimal Threshold Evolution (MTE) motivates a staged transition that preserves useful existing computation while introducing only the structural changes necessary for the next qualified capability. Minimality is relative to a stated target and cost model; it does not imply a proven global minimum.

| Stage | Added capability | Existing algorithm |
|---|---|---|
| R0 | Standalone execution | Unchanged |
| R1 | Typed invocation and result normalization | Usually unchanged |
| R2 | Applicability and evidence contract | Wrapped where possible |
| R3 | Registry discovery and qualified composition | Reused across responsibilities |
| R4 | Outcome-linked method learning | Internal learning optional |
| R5 | Qualified responsibility and organization evolution | Replacement only when justified |

A stable direct call may remain the best choice for a latency-critical routine. An adapter is justified when its benefits exceed its implementation, validation, maintenance and runtime costs. No universal requirement exists to advance every algorithm to R5.

![Existing algorithm refactoring architecture](../figures/Fig-011-Existing-Algorithm-Refactoring-Architecture.png)

*Figure 11. Planned conceptual illustration; not experimental evidence.*

## 4. Open method interface

An open method interface is a documented, extensible contract rather than a requirement to disclose proprietary source code or local data. It separates method discovery, qualification, execution and evidence interpretation.

A minimal contract exposes the following operations:

| Operation | Responsibility |
|---|---|
| describe | Return versioned capabilities, schemas and limitations |
| qualify | Evaluate applicability and return reasons or unresolved conditions |
| estimate | Provide optional resource and latency estimates with assumptions |
| execute | Run an authorized, qualified invocation |
| report | Return normalized results, provenance, cost and residuals |
| verify | Evaluate results against an independent criterion where available |

Verification may be provided by a separate unit. The executing algorithm must not be treated as an independent verifier of its own claims merely because it returns a confidence value.

Interfaces should support synchronous or asynchronous execution, explicit timeouts, cancellation where supported, and idempotency or deduplication for retryable requests. Side-effecting methods require separate authorization and must not be automatically retried without a suitable contract.

## 5. Reference descriptor

The following JSON is illustrative, not a finalized protocol standard.

```json
{
  "method_id": "catalog.battery_filter",
  "implementation_version": "1.0.0",
  "interface_version": "0.1.0",
  "responsibilities": ["33B.local_constraint_check"],
  "input_schema_ref": "battery_filter.input.v1",
  "output_schema_ref": "battery_filter.output.v1",
  "applicability": {
    "required_fields": ["battery_hours", "test_profile"],
    "unit": "hour",
    "comparable_test_profile_required": true
  },
  "execution": {
    "site": "system_b",
    "side_effects": "none",
    "timeout_ms": 100,
    "data_release": "authorized_summary_only"
  },
  "evidence": {
    "provenance_required": true,
    "unknown_supported": true,
    "residual_supported": true
  },
  "lifecycle": {
    "status": "candidate",
    "owner": "system_b",
    "qualification_ref": null
  }
}
```

The candidate status is deliberate: a syntactically correct descriptor is not a validated method. Registry entries should resolve schemas, versions, ownership and qualification references before production dispatch.

## 6. Responsibility mapping in DSMEI

| Responsibility | Candidate historical algorithms | Readiness requirement |
|---|---|---|
| 33A | Query expansion, intent classification, constraint extraction | Preserve seed intent and distinguish hard constraints from preferences |
| CPTU | Mapping rules, classifiers, neural encoders, structured decoders | Report target perspective, translation uncertainty and omitted constraints |
| 33B | Index search, numerical solvers, constraint checks | Execute locally under authorization and return qualified evidence |
| 33C | Ranking, clustering, active learning, optimization | Preserve provenance, uncertainty and decision constraints |

These mappings are many-to-many, not a prescribed pipeline. A clustering method may organize historical translation methods in CPTU and group echoes in 33C. Each use has its own applicability and evaluation contract.

A Control Plane can select a direct qualified method, a composition of methods, or a bounded Mountain-Echo discovery procedure. The selection itself may become a method-learning responsibility.

## 7. Qualification before execution

Qualification has several separable dimensions:

- **Structural:** schemas, types, units and interface versions are compatible.
- **Semantic:** the method addresses the intended responsibility and preserves required distinctions.
- **Empirical:** evidence supports the method within the relevant applicability region.
- **Operational:** latency, memory, resource and dependency constraints are acceptable.
- **Governance:** execution and disclosure are authorized by the relevant owners.

A hard permission or safety constraint cannot be compensated by a high utility score. After mandatory gates, a Control Plane may compare candidate methods using estimated utility, uncertainty and cost. Any scoring tree must distinguish evidence quality from task utility and avoid treating correlated evidence as independent.

A failed qualification is useful information: it may identify a missing perspective, incompatible unit, unsupported context or missing evidence. Such residuals can initiate a revised call or method proposal rather than forcing execution.

## 8. Execution and evidence envelopes

An invocation should carry a method reference, responsibility, input or authorized data reference, context, budget, correlation identifier, and expected result contract. Its response should identify the actual implementation and configuration used, status, result, evidence, uncertainty, residuals and measured cost.

The method result and the DSMEI echo are distinct objects. A successful numerical computation may still yield a NEGATIVE echo if a requirement is not satisfied. An execution timeout may produce DEFERRED or UNKNOWN, depending on the circumstances. An authorization failure must not be misrepresented as a negative match.

A response may contain partial results if the interface explicitly supports them. The receiving system must know which constraints were evaluated and which remain unresolved.

## 9. In-situ execution and ownership

An IRA interface can expose local computation without transferring the underlying intelligence assets. System B may retain its catalog, differential trees, models and proprietary methods while System A receives only authorized summaries and evidence references.

The principle is to move intelligence requests before moving intelligence assets when doing so is qualified and economical. Locality is not an absolute requirement: authorized replication or centralized execution may be preferable for small public datasets, batch processing or tightly coupled computations.

Three sites of growth remain distinct: A may improve its method selection; B may improve its local execution or response method; the A–B interaction layer may retain authorized interface mappings and cooperation methods. Shared experience does not imply shared ownership of every underlying asset.

## 10. Bottom-up example: battery qualification

Consider a synthetic request for a portable workstation with at least eight hours of battery life under a specified workload. A catalog search algorithm retrieves candidates; a battery constraint checker evaluates the threshold; a ranking method orders qualified candidates by weight and price.

| Candidate | Reported hours | Test profile | Qualified battery echo |
|---|---:|---|---|
| A | 9 | Required workload | POSITIVE |
| B | 7 | Required workload | NEGATIVE |
| C | 12 | Idle test | UNKNOWN |

The original threshold checker can remain unchanged. Its adapter establishes test-profile comparability before invoking it. Candidate C is not a qualified positive merely because twelve exceeds eight. A residual records the missing comparable measurement. System A may issue a targeted recall for that evidence.

The ranking method receives A as a qualified candidate and C as unresolved, rather than silently collapsing unknown into false or true. This example illustrates how interface qualification can improve organizational behavior without altering the numerical comparison algorithm. It does not demonstrate measured performance improvement.

## 11. Reference dispatch skeleton

```python
def dispatch(request, registry, policy, verifier):
    candidates = registry.find(request.responsibility)
    qualified = []
    residuals = []
    for method in candidates:
        if not policy.authorizes(method, request):
            continue
        q = method.qualify(request)
        if q.status == "QUALIFIED":
            qualified.append((method, q))
        else:
            residuals.append(q.residual)
    if not qualified:
        return unresolved(residuals)
    method = policy.select(qualified, request.budget)
    if method is None:
        return deferred("budget_or_policy")
    result = policy.execute_bounded(method, request)
    evidence = verifier.evaluate(request, method, result)
    policy.retain_authorized_experience(request, method, result, evidence)
    return normalize_result(result, evidence)
```

This is architecture-level pseudocode, not executable reference software. Production implementations require schema validation, exception handling, atomic budget accounting, access control, concurrency management and audit logging. Registry discovery itself must be bounded; enumerating every registered method is not the intended scaling strategy.

## 12. From execution history to method learning

Separate three responsibilities: method generation proposes a candidate method or composition; execution performs it under a contract; verification evaluates its outcome. Retention follows verification and applicable ownership rules.

A historical record may include context, selected method, alternatives considered, version, result, downstream outcome, cost, and residual. Differential trees can organize applicability distinctions and counterexamples. ANN or Transformer models may learn dispatch or composition patterns from sufficiently representative, authorized experience. Neither approach should learn that historical selection is necessarily optimal.

Method Evolution and Transfer (MET) concerns the evolution and transfer of methods; MTE means Minimal Threshold Evolution and concerns the minimal-threshold transition of intelligence structures. The two concepts may support one another but are not interchangeable.

## 13. Composition, FIU and recursive readiness

An IRA may be a simple function, a solver service, or a qualified composite method. A composite can expose the same interface at a higher granularity if it declares its own dependencies, aggregate costs, failure modes and evidence contract.

A repeatedly successful Calling Path may become a candidate Flow Intelligence Unit (FIU). Distillation requires more than recording a sequence: the organization must identify applicability conditions, branching rules, verification criteria and dependency versions. A composite must not claim stronger guarantees than its constituent methods and orchestration justify.

Recursive composition requires cycle detection, bounded depth, resource budgets and explicit ownership. A distributed Control Plane may coordinate local policies; a permanent central conductor is not assumed.

## 14. Lifecycle and controlled evolution

A proposed lifecycle is Candidate → Qualified → Active → Restricted or Deprecated → Retired. Requalification is required after material changes to implementation, interface, data distribution or operating assumptions. Rollback restores a previously qualified version only if its dependencies and current context remain compatible.

New methods should be evaluated in shadow execution or a controlled sandbox where appropriate. Promotion should use predefined acceptance criteria and preserve a reproducible comparison record. An adverse result may trigger restriction, rollback, or a new differential-tree branch rather than indiscriminate method proliferation.

The refactoring procedure itself can become a learnable secondary intelligence structure: discover a responsibility, propose an adapter, generate tests, verify behavior preservation, and retain qualified adapter patterns. Autonomous promotion remains a research objective, not an established capability.

## 15. MVP and controlled experiments

Use the same synthetic supply-demand tasks, algorithm implementations, resource budgets and evaluation criteria across the following configurations:

| Configuration | Controlled change |
|---|---|
| B0 | Standalone algorithms with fixed calls |
| B1 | Typed adapters only |
| B2 | Qualification and evidence contracts |
| B3 | Registry-based fixed composition |
| B4 | Context-aware dispatch and adaptive composition |
| B5 | Outcome-linked method retention and revision |

Measure task success, hard-constraint violations, false exclusion, abstention coverage, latency distributions, compute and communication cost, adapter maintenance effort, and reuse across new contexts. Include the overhead of qualification, verification and learning, not merely algorithm runtime.

Ablations should remove individual qualification gates, evidence reporting, contextual dispatch and learning separately. Use held-out contexts and chronological splits where learning is involved. Compare against strong fixed compositions and ordinary service interfaces, not only weak standalone baselines. Record failures and negative results.

## 16. Testable hypotheses and limitations

| ID | Hypothesis | Falsification criterion |
|---|---|---|
| H13-1 | Typed adapters preserve valid baseline behavior | Material output regressions on equivalence tests |
| H13-2 | Contextual qualification reduces invalid invocations | No reduction at comparable coverage and cost |
| H13-3 | Registry-based reuse reduces adaptation effort | Equal or greater total engineering effort across held-out tasks |
| H13-4 | Outcome-linked dispatch improves cost-adjusted utility | No held-out improvement over strong fixed dispatch |
| H13-5 | Qualified composition supports reusable higher-granularity methods | No reuse benefit after verification and maintenance costs |

Thresholds, sample sizes and statistical procedures should be fixed before experiments. Results may vary with domain, data quality, algorithm maturity and task distribution.

Existing software contracts, service registries, plugin architectures, workflow engines, AutoML and multi-agent systems already address substantial portions of this design. DSMEI proposes an integration with differential-tree organization, qualified cross-system interaction and growing method intelligence. A dedicated literature review is needed before asserting academic novelty or comparative superiority.

## 17. Conclusion

An algorithm need not become a learning model to participate in a learning intelligence organization. Its intelligence responsibility can be made explicit, its invocation qualified, its computation retained in situ, and its results connected to an outcome-linked method-learning loop.

The central engineering principle is:

> Preserve the qualified computation; refactor its organizational interface; learn its appropriate use; evolve its role only when evidence justifies the change.

This approach provides a proposed bridge from historical algorithm intelligence to coordinated and potentially self-evolving intelligence symphonies. Whether that bridge is economical and effective is an empirical question.

## Related repository assets

- [DSMEI-005 — Generalized Calling, Echo, and Recalling Architecture](DSMEI-005-Generalized-Calling-Echo-and-Recalling-Architecture.md)
- [DSMEI-012 — From Algorithm Replacement to Algorithm Refactoring](DSMEI-012-From-Algorithm-Replacement-to-Algorithm-Refactoring.md)
- [DSMEI-014 — From Algorithm Solos to Self-Evolving Intelligence Symphonies](DSMEI-014-From-Algorithm-Solos-to-Self-Evolving-Intelligence-Symphonies.md)
- [SPEC-012-Interaction-Driven-Language-Growth-and-Semantic-Qualification.md](../specs/SPEC-012-Interaction-Driven-Language-Growth-and-Semantic-Qualification.md)
- [EX-005-Echo-Integration-Grouping-and-Residual-Localization-Lab.md](../examples/EX-005-Echo-Integration-Grouping-and-Residual-Localization-Lab.md)
- [EXT-006-In-Situ-Computation-and-Multi-Site-Intelligence-Growth.md](../extensions/EXT-006-In-Situ-Computation-and-Multi-Site-Intelligence-Growth.md)
- [METHOD-REGISTRY.md](../registry/METHOD-REGISTRY.md)

Some links and the figure reference point to planned repository assets. No implementation, benchmark result, or literature-priority claim is asserted by this paper.
