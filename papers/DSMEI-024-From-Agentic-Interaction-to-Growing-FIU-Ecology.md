# DSMEI-024 — From Agentic Interaction to Growing FIU Ecology

*From Exploratory Intelligence Interaction to Qualified, Reusable, and Evolving Flow Intelligence*

**Author:** Sizhe Tan  
**Version:** v0.1.0  
**Status:** Research proposal; architecture and experiments are not yet validated.

## Abstract

Dual-System Mountain-Echo Intelligence (DSMEI) provides a framework for discovering and coordinating intelligence across independently growing systems. Agentic exploration can discover useful capabilities, perspective mappings, calling paths, and organizational methods, but repeated exploration may impose unnecessary inference, communication, verification, and coordination costs. This paper proposes an outcome-linked transition from exploratory interaction to Flow Intelligence Units (FIUs): qualified, reusable organizations of flow intelligence with explicit applicability conditions, execution methods, verification responsibilities, and evolution interfaces. The objective is not to replace agents with fixed workflows, but to establish a complementary ecology in which agents explore unresolved intelligence responsibilities, FIUs reuse qualified experience, and residuals initiate further exploration. Mother–child FIU relationships, three-site intelligence growth, recursive composition, and controlled proliferation provide candidate mechanisms for sustained organizational evolution. A synthetic laboratory and falsifiable hypotheses are proposed; no empirical superiority is asserted.

**Keywords:** DSMEI, FIU, Mountain-Echo, Agentic Interaction, Method Learning, Calling Path, MTE, MET, In-Situ Growth, Organizational Intelligence.

## 1. Research position

[DSMEI-023](DSMEI-023-Dynamic-Calling-Path-Discovery-and-Intelligence-Organization.md) treats calling paths as independent learning objects. The present paper asks what should happen after a path has been discovered and verified. A successful interaction is an event; a reusable method is a qualified abstraction of events. A growing FIU is an organized capability that can execute such methods, retain relevant evidence, and participate in subsequent method learning.

The transition is not automatic. A one-off successful interaction may never recur, and the cost of maintaining a specialized FIU may exceed its benefits. An ecology must therefore support temporary organizations, reusable templates, persistent units, and retirement rather than assuming that every successful trace deserves a new unit.

![From temporary intelligence organization to FIU](../figures/Fig-020-From-Temporary-Intelligence-Organization-to-FIU.png)

## 2. Complementary intelligence responsibilities

| Responsibility | Agentic exploration | Qualified FIU execution |
|---|---|---|
| Problem scope | Novel or unresolved | Declared applicability region |
| Method discovery | Search, generate, compare | Retrieve and adapt qualified methods |
| Calling path | Dynamically discovered | Reusable template with bounded variation |
| Evidence | Exploratory and heterogeneous | Explicit outcome and verification contracts |
| Residual handling | Investigate alternatives | Local repair or escalation |
| Growth | Discover new responsibilities | Retain, specialize, merge, or retire |

These are functional distinctions, not mutually exclusive implementation categories. An agent may execute an FIU; an FIU may invoke an agent for an unresolved subproblem. Neither requires an independent neural model. A deterministic module can implement a qualified flow, and an LLM can implement a method-generation responsibility.

## 3. From interaction trace to flow intelligence

Represent an interaction trace as a sequence or dependency graph of events containing the seed, driver, selected perspective, invoked method and version, admitted inputs, echo, cost, verification result, and residual. A trace records what occurred; it does not by itself establish why the outcome was successful.

The proposed transition has six stages:

1. Exploratory organization: discover candidate responsibilities and paths through Mountain-Echo.
2. Verified trace: establish the outcome under an independent task criterion.
3. Path template: separate stable dependencies from incidental execution details.
4. Organizational method: declare applicability, variation points, and fallback behavior.
5. Candidate FIU: package execution, verification, and growth interfaces.
6. Qualified FIU: admit the candidate to a registry after controlled tests and governance review.

Each transition can fail, be deferred, or be reversed. A template may be sufficient without creating a new persistent unit. Repeated success on nearly identical inputs is weaker evidence than success across relevant controlled deltas.

## 4. A functional FIU descriptor

For this paper, a proposed interface projection is

`F = (id, version, R, Q, G, M, V, K, H)`

where `R` denotes intelligence responsibilities, `Q` applicability and admission predicates, `G` the flow dependency graph, `M` versioned methods and adapters, `V` verification contracts, `K` governance and resource constraints, and `H` references to qualified history and residuals. This is not a replacement for the broader FIU research model.

The graph may contain sequential, parallel, and conditional edges. Iteration requires explicit termination conditions and budgets. A unit exposes its responsibilities and contracts without necessarily exposing its internal implementation or private history. An external caller must qualify the interface, not assume that matching names imply matching semantics.

## 5. Dual-level method intelligence

An FIU may possess two complementary levels of method intelligence:

- **Execution-level intelligence:** choose and execute a qualified method or flow for the current task.
- **Growth-level intelligence:** propose, test, retain, or retire changes to the execution methods and organizational structure.

The second level need not be implemented inside the same process as the first. A shared learning service, mother FIU, or authorized local control plane may perform it. Separating proposal, execution, and verification prevents a generated method from qualifying itself merely because it executed successfully.

## 6. Mountain-Echo as an FIU discovery interface

33A generates a driver from a task seed or residual. CPTU translates its perspective into the candidate unit's local applicability vocabulary. 33B performs per-node admission, localization, execution or capability reporting, and echo qualification. 33C integrates echoes, verifies outcomes, and decides whether to reuse, recall, defer, or explore.

A capability echo is not permission to execute. Discovery should return scoped capability descriptions, version information, cost estimates, evidence references, and unresolved conditions. Execution requires a separate authorization decision where appropriate.

Direct calling is preferable when the path and current context are qualified. Mountain-Echo is appropriate when the relevant capability, method, or path remains uncertain. Discovery is bounded by scope, budget, and stopping rules rather than unrestricted broadcast.

## 7. Method distillation and qualification

Distillation here means extracting a reusable method from interaction experience; it is not restricted to neural teacher–student training. Candidate generation may use human analysis, differential trees, LLM-assisted abstraction, program synthesis, or statistical learning.

A candidate should identify stable input/output contracts, essential dependencies, contextual conditions, variation points, failure modes, evidence requirements, and fallback routes. Incidental prompt wording, private data, and unnecessary intermediate outputs should not be retained by default.

Qualification requires held-out cases, controlled counterexamples, regression tests, and cost measurements. A method learned from a trace must not be evaluated only by replaying that trace. Failed candidates remain quarantined or are discarded; unresolved residuals may guide later experiments.

## 8. Mother–child FIU relationships

A mother FIU may provide a qualified organizational method, interface family, verification suite, or generation method from which child FIUs specialize. A child inherits only assets for which applicability, version compatibility, and authorization are established.

For example, a general event-pattern search FIU may support children for market curves and machine telemetry. Their shared method may concern event sequence localization, while their event definitions, evidence requirements, and fine-matching metrics remain domain-specific. A successful child specialization is not automatically valid for its siblings.

A child can contribute a candidate improvement back to the mother. Such upward inheritance requires cross-context verification. Lineage records should identify the source version, inherited assets, local deltas, qualification scope, and rollback target. A lineage graph is an engineering record, not proof of correctness.

## 9. Recursive composition and granularity relay

A qualified FIU may become a node in a higher-level calling path. Its internal flow can remain encapsulated while its external responsibilities are exposed through an open method interface. This permits granularity relay between algorithms, methods, FIUs, and larger intelligence organizations.

Composition requires more than individually qualified components. Interfaces, dependencies, shared state, resource contention, correlated errors, and end-to-end outcomes must also be qualified. A parent flow cannot infer its own reliability by multiplying component confidence scores without justified dependence assumptions.

Recursive composition must impose depth, fan-out, time, and resource limits. Cyclic dependencies are admissible only when explicitly governed by a bounded iteration contract.

## 10. Three-site intelligence growth

The calling system may retain better seed generation, driver selection, and echo integration methods. The responding FIU may retain better local dispatch, execution, and verification methods. The cross-system site may retain qualified perspective mappings, reusable calling contracts, and cooperation methods.

These three sites are logical growth locations, not necessarily three servers. Shared retention requires authorization from relevant asset owners. Local learning does not imply unrestricted export of data, model parameters, or interaction histories.

The guiding rule is: compute where qualified, retain where justified, generalize where verified, and share where authorized.

## 11. Residual-driven FIU evolution

Residuals may arise from changed input distributions, new perspectives, method failures, incompatible versions, missing evidence, or changed permissions. A residual should be localized before a new FIU is proposed.

Candidate responses include parameter adjustment, method replacement, local branch insertion, perspective translation repair, revised verification, or escalation to agentic exploration. MTE (Minimal Threshold Evolution) guides the search for a minimally sufficient qualified change. MET (Method Evolution and Transfer) concerns the evolution and transfer of methods; the terms are distinct.

Differential trees can organize historical variants and counterexamples. Two-Ways CCC can support qualified comparison and exclusion where the relevant perspectives are compatible. NCII-inspired weak inheritance may prioritize candidates but must not bypass verification.

## 12. Computational economy and admission

Let `C_explore` be the expected per-task cost of exploratory execution and `C_reuse` the expected cost of qualified reuse, including verification, fallback, and monitoring. Let `C_build` and `C_maintain` denote distillation and maintenance costs over a specified horizon of `N` eligible tasks.

A simple candidate admission condition is

`N * (C_explore - C_reuse) > C_build + C_maintain`.

This is a planning heuristic, not a universal decision rule. Costs must use comparable units or an explicitly weighted multi-objective score. Reliability, permissions, latency, and risk constraints remain mandatory. If eligible recurrence is uncertain, sensitivity analysis should be performed rather than treating N as known. A specialized FIU may also be justified by reliability or latency requirements even without direct monetary savings.

## 13. Controlled proliferation and simplification

A growing ecology should support creation, specialization, consolidation, suspension, and retirement. The registry should distinguish candidate, qualified, deprecated, suspended, and retired versions. A candidate cannot silently replace an active qualified unit.

A control plane may limit candidate creation, enforce duplicate checks, monitor utilization and drift, and require regression tests before promotion. Low-use units may be consolidated if their responsibilities and contracts are compatible. Historical evidence should remain traceable subject to retention policy. Growth is evaluated by useful capability and lifecycle cost, not by the number of FIUs.

## 14. Bottom-up laboratory: event-pattern matching

Consider a synthetic task family inspired by MCPMA-2027. A caller requests occurrences of a target event pattern in a time series. Initially, an agent discovers a sequence-search method, an anchor-framing method, a fine-matching method, and a verifier. These are existing specialist algorithms wrapped as Intelligence-Ready Algorithms, not algorithms invented by the orchestration layer.

After verified executions, a candidate FIU retains the three-phase dependency template: event sequence search, triggering-anchor framing, and fine matching. Adjacent-delta search and anchor-delta framing remain separate responsibilities. The verifier checks occurrence boundaries and task-specific acceptance criteria against labeled synthetic data.

A new event vocabulary may require a local translation repair. A missing VIP event may require an alternative search method. A new curve domain may justify a child FIU only after the inherited method and changed assumptions are tested. Unresolved cases return to bounded exploration rather than being forced through the old flow.

## 15. Reference orchestration pseudocode

```python
def solve(seed, registry, control):
    # Conceptual pseudocode; interfaces are not implemented here.
    for unit in registry.localize(seed):
        if not control.admit(unit, seed):
            continue
        result = control.execute_bounded(unit, seed)
        verdict = control.verify_independently(seed, result)
        if verdict.accepted:
            control.retain_authorized_trace(unit, result, verdict)
            return result
        control.record_residual(unit, verdict.residual)
        if control.exhausted():
            return control.defer(seed)
    if control.exhausted():
        return control.defer(seed)
    trace = control.explore_bounded(seed)
    verdict = control.verify_independently(seed, trace.result)
    if not verdict.accepted:
        return control.defer(seed, verdict.residual)
    control.retain_authorized_trace(None, trace, verdict)
    if control.distillation_justified(trace):
        candidate = control.propose_fiu(trace)
        # Promotion is a separate process using held-out evidence.
        control.enqueue_candidate_review(candidate)
    return trace.result
```

The pseudocode deliberately separates successful task completion from candidate promotion. Real implementations must handle exceptions, side effects, idempotency, access control, concurrent versions, and resource accounting.

## 16. Comparative experiments and evaluation

| Baseline | Configuration |
|---|---|
| B0 | Standalone specialist algorithms |
| B1 | Fixed manually composed workflow |
| B2 | Agentic discovery on every task |
| B3 | Cached successful paths with no adaptation |
| B4 | Qualified FIU reuse with fixed methods |
| B5 | FIU reuse with residual-driven local adaptation |
| B6 | Growing ecology with distillation, lineage, and retirement |

Use identical task distributions, available algorithms, permission boundaries, and outcome criteria where feasible. Include cold-start, repeated-task, novel-task, distribution-shift, and low-recurrence regimes. Separate training traces from held-out test cases and record all failed explorations.

Measure task success, false admission, residual resolution, inference and communication cost, wall-clock latency, verification cost, distillation overhead, reuse rate, adaptation success, regression rate, and registry maintenance cost. Report uncertainty across seeds and task families. Ablate path retention, local repair, mother–child inheritance, and retirement individually. A fixed workflow may outperform the ecology on stable tasks; this is a valid outcome.

## 17. Testable hypotheses and open residuals

- H24-01: For recurring qualified tasks, FIU reuse reduces total lifecycle cost relative to repeated exploration without unacceptable loss of task success.
- H24-02: Outcome-linked distillation improves held-out reliability relative to unqualified trace caching.
- H24-03: Local residual repair reduces adaptation cost relative to full path rediscovery under bounded structural changes.
- H24-04: Qualified mother–child inheritance reduces specialization effort relative to independent construction, without unacceptable negative transfer.
- H24-05: Controlled consolidation and retirement reduce maintenance cost relative to creation-only growth while preserving required capability coverage.

These local identifiers are proposed for reconciliation with the repository-wide hypothesis registry. Open questions include recurrence estimation, verification independence, correlated failures, ownership of derived methods, granularity selection, and how to measure organizational novelty. Related workflow systems, hierarchical planning, skill libraries, program synthesis, multi-agent learning, and continual learning provide important comparison directions; a dedicated literature review is still required.

## 18. Conclusion and relay

Agentic exploration and FIU execution can be complementary responsibilities within a growing intelligence ecology. The proposed architecture retains qualified historical intelligence, learns its appropriate organization, and reopens exploration when residuals exceed existing applicability boundaries. It does not require every agentic interaction to become a persistent unit, nor does it assume that recursive growth is inherently beneficial.

**Explore where intelligence is unresolved; reuse where methods are qualified; distill where recurrence justifies retention; evolve where evidence supports change.**

The next research step is to examine how interaction protocols themselves become growing intelligence assets, enabling independently evolving units to maintain compatible interfaces without requiring globally identical internal structures.

### Repository relay references

- [DSMEI-014 — Intelligence Symphonies](DSMEI-014-From-Algorithm-Solos-to-Self-Evolving-Intelligence-Symphonies.md)
- [DSMEI-016 — Three-Site Growth](DSMEI-016-In-Situ-Growth-and-Three-Site-Intelligence-Growth.md)
- [DSMEI-021 — Brain Unit Interaction](DSMEI-021-Mountain-Echo-as-an-AI-Brain-Unit-Interaction-Primitive.md)
- [DSMEI-025 — Growing Interaction Protocols](DSMEI-025-Growing-Interaction-Protocols-and-Shared-Intelligence.md)
- [SPEC-015-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation.md](../specs/SPEC-015-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation.md)
- [SPEC-016-Recursive-Multi-System-Composition-and-Intelligence-Orchestration.md](../specs/SPEC-016-Recursive-Multi-System-Composition-and-Intelligence-Orchestration.md)
- [SPEC-017-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution.md](../specs/SPEC-017-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution.md)
- [EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md](../examples/EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md)
- [FIU research repository](https://github.com/sizhet/Flow-Intelligence-Units)

Repository references include planned assets. Their presence and compatibility should be checked before release.
