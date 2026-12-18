# DSMEI-012 — From Algorithm Replacement to Algorithm Refactoring

## Preserving Historical Algorithm Intelligence and Enabling Growing Intelligence Orchestration

**Author:** Sizhe Tan  
**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Research proposal and reference architecture; empirical validation pending.

## Abstract

The development of AI need not entail the replacement of established domain algorithms by general-purpose learned models. Search indexes, optimization procedures, statistical estimators, matching algorithms, control laws, and domain-specific rules embody accumulated human intelligence. Dual-System Mountain-Echo Intelligence (DSMEI) proposes an alternative evolutionary route: preserve these assets where they remain qualified, expose their intelligence responsibilities through explicit interfaces, and integrate them into independently growing systems capable of cross-system interaction and method learning. This paper distinguishes implementation refactoring from intelligence-responsibility refactoring, introduces a minimum necessary refactoring principle, and develops an architecture for transforming isolated algorithmic solos into coordinated and potentially self-evolving intelligence symphonies. The architecture separates method generation, execution, and verification, supports in-situ computation, and treats orchestration and refactoring themselves as learnable methods. A synthetic supply-demand example, reference pseudocode, comparative baselines, and falsifiable hypotheses establish an initial engineering research program. No empirical superiority or universal complexity advantage is claimed.

**Keywords:** algorithm refactoring, structural intelligence, Mountain-Echo, method learning, intelligence-ready algorithm, in-situ computation, MTE, MET, orchestration.

## 1. Motivation: Historical Algorithms as Intelligence Assets

A mature algorithm is not merely executable code. It may embody decades of domain analysis, mathematical insight, engineering optimization, and operational experience. Replacing it with a learned approximation can discard guarantees, reproducibility, specialized efficiency, and accumulated qualification evidence.

Conversely, retaining an algorithm unchanged in an isolated application can limit its participation in new forms of intelligence. Its input assumptions may be implicit; its outputs may not carry evidence; its applicability may not be discoverable; and its failures may never become learning opportunities.

The DSMEI proposal is to preserve useful algorithmic intelligence while changing its structural relationship with other intelligence assets. A learned model may discover when to invoke an exact solver rather than approximate the solver itself. A differential tree may organize the conditions under which several existing search methods are applicable. A local node may expose a qualified response without exporting its underlying database.

Replacement remains appropriate when an incumbent is demonstrably inadequate. Refactoring is an alternative to indiscriminate replacement, not an obligation to preserve every historical implementation.

## 2. Two Meanings of Refactoring

Conventional software refactoring generally changes internal software structure while preserving externally observable behavior. Intelligence-responsibility refactoring, as proposed here, changes the way an algorithm participates in a larger intelligence system. It may preserve the original implementation entirely while adding an adapter, qualification contract, evidence interface, and lifecycle.

| Dimension | Isolated algorithm | Intelligence-ready algorithm |
|---|---|---|
| Responsibility | Implicit in application code | Explicit and discoverable |
| Invocation | Fixed caller and input | Qualified callable interface |
| Applicability | Assumed or documented separately | Machine-readable conditions |
| Output | Result | Result, status, provenance and residual where available |
| Selection | Fixed engineering decision | Controlled method dispatch |
| Evolution | Manual release cycle | Versioned, verified method learning |

The new interface may introduce externally observable behavior, such as abstention or evidence metadata. Therefore, it is not necessarily behavior-preserving refactoring in the strict software-engineering sense. The original algorithm's numerical and semantic contracts should nevertheless be preserved unless a separately qualified modification is intended.

## 3. Minimum Necessary Refactoring

The guiding principle is **Minimum Necessary Refactoring**: introduce only the structural changes required to make an algorithm participate effectively and safely in a growing intelligence system.

MTE means **Minimal Threshold Evolution**. In this setting, a research hypothesis inspired by MTE is that a small interface-level change may enable a substantial expansion in an algorithm's interaction capability. MTE is not a proof that the smallest code change is always optimal. MET means **Method Evolution and Transfer**, and concerns the evolution and transfer of methods. These concepts are complementary but distinct.

A practical sequence is:

1. Preserve the original implementation and regression tests.
2. Identify the intelligence responsibility and applicability boundary.
3. Add a minimal callable adapter and versioned contract.
4. Expose available evidence, cost, status and residual information.
5. Integrate controlled selection and downstream verification.
6. Introduce further learning or structural changes only when justified by evidence.

A stable, well-qualified direct call should not be replaced by expensive discovery merely to conform to an architectural pattern. Direct calling when qualified; Mountain-Echo when uncertain.

## 4. Intelligence-Ready Algorithms

Let an existing algorithm be represented by a partial mapping `f: X → Y`. Its proposed intelligence-ready wrapper is:

`IRA = (id, version, R, I, Q, f, O, V, K)`

Here R is the responsibility descriptor; I is the input contract; Q is the applicability and admission predicate; O is the output contract; V is the verification interface; and K is the resource and governance metadata. The wrapper is a reference model, not a mandatory universal schema.

An invocation returns a typed outcome containing the result when available, qualification status, evidence references, cost, and residual. An algorithm that cannot provide calibrated confidence must report that limitation rather than fabricate a probability. A deterministic solver can provide feasibility certificates or explicit failure codes instead of a learned confidence score.

A responsibility can have several candidate methods; a method can serve several responsibilities. The registry must support this many-to-many relationship rather than force each algorithm into a single permanent category.

See [DSMEI-013](DSMEI-013-Intelligence-Ready-Algorithms-and-Open-Method-Interfaces.md) and [SPEC-012](../specs/SPEC-012-Intelligence-Ready-Algorithm-Adapter.md) for the planned interface elaboration.

## 5. Refactoring Within the Mountain-Echo Skeleton

![Existing algorithm refactoring architecture](../figures/Fig-011-Existing-Algorithm-Refactoring-Architecture.png)

*Figure 11 (planned). Existing algorithms retain their specialized implementations while adapters expose qualified responsibilities to the interaction architecture.*

DSMEI provides a relatively stable interaction skeleton with open internal methods:

- **33A — Calling Driver Intelligence:** query expansion, intent classification, constraint extraction, and method proposal.
- **CPTU — Cross-System Perspective Translation Unit:** ontology mappings, differential-tree dispatch, neural retrieval, and structured translation.
- **33B — Per-Node Echo Intelligence:** local indexes, exact matching, inventory checks, statistical estimation, optimization, and evidence qualification.
- **33C — Echo Integration and Adaptive Recalling:** grouping, ranking, uncertainty-aware scoring, residual localization, and adaptive experiment selection.

These assignments are illustrative. A ranking method may also be used within CPTU, and a classifier may serve both 33A and 33B. The responsibility contract, not the algorithm's conventional name, determines its placement.

The skeleton does not require a common implementation language, global data model, or universal neural representation. Each system retains its local perspectives, assets, and control authority.

## 6. From Algorithm Solo to Intelligence Symphony

![From algorithm solos to self-evolving symphonies](../figures/Fig-012-From-Algorithm-Solos-to-Self-Evolving-Symphonies.png)

*Figure 12 (planned). Three evolutionary stages of algorithm organization.*

**Stage A — Algorithm Solo.** A specialized algorithm solves a bounded task. Its value may already be substantial. The architecture should preserve this competence.

**Stage B — Algorithm Symphony.** Multiple algorithms cooperate through qualified interfaces, with explicit responsibility allocation and coordinated execution. The resulting workflow may initially be entirely human-designed.

**Stage C — Self-Learning and Self-Evolving Intelligence Symphony.** The system learns from verified outcomes to select, compose, adapt, and potentially reorganize methods. Candidate organizations are evaluated before promotion. This stage is a research objective, not a demonstrated capability of the current repository.

The conductor metaphor does not imply a permanent centralized controller. Control responsibilities may be distributed across local nodes, system-level policies, and negotiated interaction protocols. Independent systems may refuse a call or constrain the information they disclose.

## 7. Five Levels of Method Learning

| Level | Learning object | Example |
|---|---|---|
| L1 | Parameters and configurations | Select an index threshold |
| L2 | Method selection | Choose exact search or approximate retrieval |
| L3 | Method composition | Combine coarse retrieval and exact verification |
| L4 | Responsibility allocation | Move qualification to the evidence-owning node |
| L5 | Organization generation and evolution | Discover and validate a reusable interaction structure |

These levels describe different learning objects, not a mandatory progression. A fixed composition may outperform a learned composition; a parameter update may be sufficient. L4 and L5 require especially careful governance because changes can alter authority, interfaces, and failure propagation.

Method learning separates candidate generation, execution, and verification. A candidate produced by an LLM is not automatically a qualified method. A successful single execution is not automatically evidence of general applicability. Retention requires scope, version, evidence, and appropriate tests.

## 8. In-Situ Computing and Growth

An algorithm may be most effectively executed where its data, specialized hardware, domain knowledge, and authorization already reside. DSMEI proposes sending a qualified calling driver to that location and receiving an authorized echo instead of routinely moving the underlying intelligence assets.

This is conditional: communication overhead, cross-node dependencies, reproducibility requirements, and security constraints may justify other placements. Data locality alone does not determine optimal intelligence locality.

Refactoring can enable three sites of growth:

- System A retains improved calling, selection, and integration methods.
- System B retains improved local response and qualification methods.
- The A–B interaction layer retains authorized mappings, qualified links, and reusable interaction methods.

Shared growth need not imply shared ownership or a centralized repository. Retention and transfer must follow each participant's authorization and evidence policies.

## 9. Bottom-Up Example: Product Search and Recommendation

Consider a buyer seeking a travel laptop and a supplier maintaining a catalog. The buyer organizes needs by mobility, work context, and budget; the supplier organizes products by technical attributes and stock. Their perspectives are non-isomorphic.

Existing algorithms can be refactored into the following responsibilities:

| Existing asset | Proposed responsibility | Qualification or residual |
|---|---|---|
| Interest prediction | Seed generation | Inferred interest is not consent |
| Query expansion | 33A driver generation | Preserve hard constraints |
| Two-tower retrieval | CPTU candidate localization | Approximation may omit candidates |
| Inverted index | 33B local retrieval | Index freshness |
| Inventory lookup | 33B response qualification | Timestamp and availability scope |
| Ranking | 33C echo scoring | Utility assumptions and uncertainty |
| Diversity selection | 33C grouping | Grouping may hide rare candidates |
| Feedback analysis | Residual localization | Distinguish observed from inferred causes |
| Controlled experiments | Method verification | Cost, bias and applicability |

Suppose a synthetic catalog contains P1 (1.2 kg, 10 hours, $950), P2 (1.7 kg, 14 hours, $800), and P3 (1.3 kg, battery unknown, $850). The buyer specifies a hard budget of $1,000, a maximum weight of 1.4 kg, and a minimum battery life of 9 hours. P1 satisfies the supplied attributes, P2 fails weight, and P3 remains unknown on battery. These values are invented for illustration.

A refactored interaction first uses a qualified index to exclude P2, then requests local battery evidence for P3. It does not treat missing evidence as a negative response. If a supplier can provide qualified evidence that P3 lasts 11 hours under the relevant test conditions, the buyer may compare P1 and P3 using its own utility method. If evidence remains unavailable, P3 stays unresolved.

The new intelligence is not a replacement laptop-search algorithm. It is the qualified organization of retrieval, evidence checking, scoring, and adaptive recalling. A reverse supplier-initiated call can reuse portions of this skeleton while respecting different objectives and permissions.

## 10. Algorithm Refactoring as Method Learning

Refactoring itself can become a secondary intelligence responsibility. Given an existing algorithm and a target interaction context, a candidate refactoring method may propose responsibility descriptors, input/output adapters, applicability tests, and verification procedures.

A human or LLM may initially generate such proposals. Explicit registries and differential trees can organize validated examples by algorithm family, contract mismatch, resource requirements, and failure mode. Later, learned models may propose adapters from accumulated qualified histories.

The learning target is not merely the production of adapter code. It includes the ability to discover which responsibilities should be exposed, what must remain local, when a wrapper is sufficient, and when deeper redesign is justified.

Autonomous promotion is not assumed. Security-sensitive or authority-changing adapters require independent review and explicit authorization. See [EXT-006](../extensions/EXT-006-Autonomous-Algorithm-Refactoring-Method-Learning.md).

## 11. Reference Execution Skeleton

The following pseudocode illustrates the control boundary. It is not a tested implementation.

```python
def invoke_responsibility(request, registry, policy, budget):
    candidates = registry.localize(request.responsibility, request.context)
    qualified = [m for m in candidates
                 if policy.permits(m, request)
                 and m.applicable(request)
                 and budget.can_reserve(m.estimated_cost)]
    if not qualified:
        return deferred_or_unknown(request, reason="no qualified method")
    method = policy.select(qualified, request)
    reservation = budget.reserve(method.estimated_cost)
    try:
        result = method.execute_in_situ(request, reservation)
        echo = method.qualify(result, request)
        return policy.authorized_echo(echo)
    finally:
        budget.reconcile(reservation)


def retain_candidate(candidate, independent_evidence, registry, policy):
    verdict = verify(candidate, independent_evidence)
    if verdict.passed and policy.approves_promotion(candidate, verdict):
        registry.promote_versioned(candidate, verdict)
    else:
        registry.record_residual(candidate, verdict)
```

A production implementation would additionally need enforced timeouts, cancellation, resource accounting, schema validation, provenance, idempotency, error handling, and isolation of untrusted candidate code. Method selection must not bypass hard constraints or authorization.

## 12. Comparative Baselines and Controlled Delta Experiments

Compare five configurations using identical tasks, data snapshots, and evaluation budgets where applicable:

| Configuration | Controlled architectural change |
|---|---|
| B0 | Original standalone algorithm or existing production pipeline |
| B1 | Minimal adapter, no dynamic orchestration |
| B2 | Fixed qualified multi-algorithm composition |
| B3 | Dynamic method selection and adaptive recalling |
| B4 | Versioned learning of selection or composition from verified outcomes |

Include a strong incumbent workflow and, where appropriate, a learned end-to-end alternative. Avoid comparing a mature DSMEI configuration only against an artificially weak standalone baseline.

Additional ablations remove evidence metadata, in-situ execution, residual-driven recalling, or method retention one at a time. A separate experiment evaluates automatic adapter proposals against human-designed adapters, including review effort and regression failures.

Measure task success, constraint violations, latency distributions, compute and communication costs, adapter development effort, method reuse, adaptation time, and retained-method regression rate. Report cold-start and amortized costs separately. A benefit is meaningful only relative to the extra overhead and the task's quality requirements.

## 13. Testable Hypotheses

| ID | Hypothesis | Falsification condition |
|---|---|---|
| H12-01 | Minimal adapters can preserve incumbent task behavior while exposing reusable responsibilities. | Regression failures or adapter effort outweigh measured reuse benefits. |
| H12-02 | Qualified composition improves cost-adjusted task utility on heterogeneous tasks. | Strong fixed or standalone baselines match or exceed utility under equal budgets. |
| H12-03 | In-situ refactoring reduces asset movement in suitable distributed workloads. | Communication, coordination, or local execution overhead eliminates the benefit. |
| H12-04 | Verified method learning improves adaptation to new task conditions. | Held-out adaptation does not improve or regression rates become unacceptable. |
| H12-05 | Qualified historical refactoring examples reduce effort on related adapter tasks. | Transfer fails to reduce total engineering and review cost at matched correctness. |

Pre-register thresholds, workload definitions, sample sizes, and uncertainty reporting before experiments. These local hypothesis identifiers are proposed for this paper; the repository-wide hypothesis registry should reconcile them with its canonical IDs.

## 14. Failure Modes and Research Boundaries

Over-refactoring can turn a simple function call into an expensive distributed workflow. Responsibility descriptions may be too vague for reliable dispatch. Adapters can conceal semantic mismatches, alter units, or silently relax constraints. Dynamic selection may destabilize a previously reliable system. Correlated echoes can create false confidence. Historical success may be biased by earlier selection policies. Learned orchestration can overfit recurring tasks and fail on new contexts. Recursive organization can proliferate without delivering proportional utility.

Mitigations include minimum necessary interfaces, exact contract tests, versioned registries, direct-call fast paths, independent verification, explicit unknown states, resource budgets, controlled experiments, and rollback. Some algorithms are not suitable for dynamic orchestration, especially where strict timing or certification requirements prohibit uncontrolled changes.

Existing software composition, service-oriented architectures, workflow systems, algorithm portfolios, AutoML, and multi-agent systems already address important parts of this problem. The proposed DSMEI contribution is their potential integration with independent structural growth, cross-system localization, qualified echo interaction, and method learning. A systematic related-work and novelty assessment remains pending.

## 15. MVP and Open Research Directions

Begin with a small synthetic supply-demand environment and a handful of existing deterministic methods. Establish the original pipeline and regression tests. Add minimal adapters and a registry. Implement fixed composition before dynamic selection. Introduce controlled residual-driven recalling and retain only verified improvements. Measure the cost of each added responsibility.

Subsequent work should investigate learnable responsibility discovery, hybrid explicit–implicit dispatch, cross-system ownership of refactored methods, FIU packaging of reusable compositions, and recursive organization under bounded resources. A failed experiment is valuable evidence for narrowing the applicability of the framework.

Related planned assets: [EX-005](../examples/EX-005-Refactoring-Existing-Search-and-Recommendation-Algorithms.md), [EX-006](../examples/EX-006-Algorithm-Solo-versus-Coordinated-Algorithm-Symphony.md), [DSMEI-014](DSMEI-014-From-Algorithm-Solos-to-Self-Evolving-Intelligence-Symphonies.md), and [ALGORITHM-REFACTORING-REGISTRY](../registry/ALGORITHM-REFACTORING-REGISTRY.md).

## 16. Conclusion

The primary purpose of DSMEI is not to replace existing domain algorithms, but to provide an open structural framework through which these algorithms can be refactored, qualified, composed, coordinated, and progressively integrated into growing method-learning systems.

The objective is to transform isolated algorithmic solos into coordinated intelligence symphonies, and ultimately into self-learning and self-evolving symphonies of intelligence, where justified by evidence.

**Give existing intelligence new structural life rather than deprive it of its existing value.**

This is a research direction, not a claim that every algorithm benefits from orchestration. The decisive engineering question is whether the new organization delivers qualified improvements at acceptable total cost while preserving valuable incumbent intelligence.

---

**Repository note:** Figure links and references to subsequent papers, specifications, examples, extensions, and registries are planned forward references. The synthetic example and pseudocode are illustrative; no implementation, benchmark, or literature-priority verification is reported here.
