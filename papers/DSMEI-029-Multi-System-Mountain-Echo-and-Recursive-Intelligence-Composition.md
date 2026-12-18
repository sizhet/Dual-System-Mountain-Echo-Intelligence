# DSMEI-029 — Multi-System Mountain-Echo and Recursive Intelligence Composition

**From Dual-System Interaction to Open, Distributed, and Growing Intelligence Organizations**

Author: Sizhe Tan  
Research series: Dual-System Mountain-Echo Intelligence (DSMEI)  
Version: v0.1.0  
Status: Conceptual research and proposed engineering architecture; empirical validation pending.

## Abstract

Dual-System Mountain-Echo Intelligence separates independently growing intelligence systems from the methods through which they discover, interpret, and respond to one another. This paper extends that separation to multiple systems and recursive organizational composition. Rather than treating a population of agents as a permanently connected network or assuming that all participants share a representation, the proposed architecture discovers qualified intelligence responsibilities through bounded calling, cross-system perspective translation, per-node echo generation, and evidence-aware integration. A verified organization may subsequently expose a qualified interface at a higher granularity, becoming a participant in another Mountain-Echo interaction. This recursive closure is conditional: successful local computation does not automatically establish organizational capability, permission, or economic value. We propose a reference model, distributed control responsibilities, incremental organizational repair, retention and ownership rules, and a staged laboratory for testing whether reusable organizations can reduce repeated exploration while preserving independent verification and local growth. The architecture inherits existing algorithms rather than requiring their replacement. Its principal research hypothesis is that intelligence interaction can become a controlled method of producing new intelligence organizations.

**Keywords:** Mountain-Echo, recursive composition, Structural Intelligence, FIU, method learning, distributed control, intelligence locality, Minimal Threshold Evolution, cross-system localization.

## 1. From two systems to an open population

The dual-system model is the minimal cross-system interaction case. System A generates a seed and a calling driver; system B interprets the request through its own localization perspectives and returns qualified echoes. A integrates those echoes and decides whether to act, recall, defer, or retain experience. Neither system is required to adopt the other's internal differential trees.

A multi-system extension should preserve this independence. It should not merely replace B with a list of agents and broadcast every request. Different participants may provide complementary methods, competing solutions, independent verification, or translation between otherwise incompatible perspectives. Some may decline participation. Others may be unavailable or unable to interpret the request.

The minimal architectural extension is therefore to generalize the set of eligible responding systems and introduce explicit organizational dependencies. The original 33A, CPTU, 33B, and 33C responsibilities remain meaningful. New responsibilities arise in discovery scope, dependency qualification, cross-system coordination, and organizational retention.

![Recursive multi-system intelligence ecology](../figures/Fig-023-Recursive-Multi-System-Intelligence-Ecology.png)

## 2. Three levels of Mountain-Echo

| Level | Interaction object | Principal additional responsibility |
|---|---|---|
| Single-system | Nodes within one localization organization | Local search and grouping |
| Dual-system | Two independently organized systems | Cross-perspective translation and qualified interaction |
| Multi-system | Multiple independently governed systems | Responsibility discovery, dependency coordination, and organizational qualification |

These levels are relative to the observation granularity. A composite system may contain many internal units while appearing as one participant at an external interface. Conversely, a nominally single agent may expose several independently qualified responsibilities.

The levels do not imply a mandatory progression for every application. Direct invocation or single-system localization remains preferable when it already satisfies the task contract at lower cost.

## 3. Reference model of a multi-system interaction

Let the eligible population at time t be S_t = {S_1, ..., S_n}. Eligibility is scoped by authorization, capability, availability, and the current task. Each system maintains its own perspectives, methods, evidence, local control policies, and growth history.

Define a candidate organization as the proposed functional tuple:

$$ O = (V, E, R, I, Q, C, H, L). $$

- V: participating units and their versioned identities.
- E: typed dependencies, including data, control, verification, and conditional relations.
- R: allocation of intelligence responsibilities.
- I: external and internal interface contracts.
- Q: applicability and qualification conditions.
- C: resource, permission, and coordination policies.
- H: provenance and verified interaction history.
- L: lifecycle, ownership, and evolution rules.

This tuple is a functional projection, not a replacement for the FIU or Calling Path models. A graph of available units is not yet an organization. The organization must specify how responsibilities combine to satisfy an externally observable task contract.

For a seed s and task contract T, the caller may generate candidate organizations O_1 through O_k. Their qualification depends on the validity of their interfaces, dependencies, evidence, and end-to-end outcomes, not solely on the individual scores of participating nodes.

## 4. Multi-system calling and echo responsibilities

The proposed interaction cycle extends the dual-system responsibilities as follows.

| Responsibility | Multi-system interpretation |
|---|---|
| 33A | Generate a driver and decompose unresolved responsibility where justified |
| CPTU | Translate into candidate target perspectives and local driver contracts |
| 33B | Admit, localize, execute, and return qualified echoes in situ |
| 33C | Group echoes, assess compatibility and uncertainty, integrate evidence, and decide next actions |
| Organizational control | Qualify dependencies, allocate resources, coordinate execution, and manage lifecycle |

A call can request a result, a method candidate, a capability description, a verification service, or a bounded organizational proposal. These are distinct requests. A capability echo is not proof that a particular task has been executed successfully.

Echo statuses remain compatible with DSMEI-010: POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED, and DEFERRED. Silence is not negative evidence. A refusal must not trigger unauthorized attempts to reach the same protected asset through another participant.

## 5. Discovery without unrestricted broadcast

A multi-system population can be organized through capability registries, differential trees, qualified historical paths, and local discovery gateways. Mountain-Echo should operate on the unresolved portion of the task rather than repeatedly exploring the entire population.

A staged discovery method may first reuse an applicable historical path, then search coarse capability groups, translate candidate requests, and obtain bounded capability echoes. Fine qualification is reserved for plausible candidates. When a cheap exclusion is based on uncertain translation, the caller should retain an omission residual and allow controlled recovery.

For n participants and m requests, unrestricted pairwise exploration can require O(nm) request evaluations before considering recursive calls. Indexing and group-level filtering may reduce visited units, but no logarithmic complexity is guaranteed without assumptions about the organization, distribution, and query workload.

The guiding principle remains: **Direct Calling When Qualified; Mountain-Echo When Uncertain.**

## 6. Echo grouping and organizational evidence

Echoes should be grouped by responsibility, applicability, evidence source, dependency, and relevant perspective. Multiple responses may be complementary, mutually exclusive, or redundant. An organization may require one method generator, one executor, and an independent verifier rather than three alternative generators.

A Scoring Tree with Uncertainty can represent multiple evaluation perspectives, but hard constraints must not be compensated by unrelated high scores. Correlated evidence should not be counted as independent confirmation. Two systems relying on the same model, dataset, or upstream method may reproduce the same error.

A candidate organization therefore needs both component qualification and composition qualification. The latter tests whether interfaces preserve meaning, execution order is valid, assumptions remain consistent, and the combined result meets the task contract.

See [EXT-004](../extensions/EXT-004-Mountain-Echo-Scoring-Trees-with-Uncertainty.md) for the planned uncertainty-aware scoring extension.

## 7. Recursive composition and granularity relay

A qualified organization may expose an external interface describing its responsibility, applicability, accepted drivers, expected echoes, resource limits, evidence contract, and version. A higher-level caller can then interact with that organization without reconstructing every internal path.

Let Q_T(O) denote qualification of O for a scoped task family T. Define Wrap(O,T) as an adapter exposing only the qualified capability of O. The proposed conditional closure is:

$$ Q_T(O) \land Authorized(O,T) \Rightarrow Wrap(O,T) \in S^{candidate}_{g+1}. $$

Membership in the higher-granularity candidate population is not automatic admission for every task. The external interface must be separately qualified, and the caller must be able to obtain appropriate evidence or audit references.

This is a granularity relay rather than a claim that all organizations are mathematically closed under arbitrary composition. Internal complexity can be hidden for ordinary invocation while remaining available to authorized diagnostic and verification methods.

## 8. Recursive organization lifecycle

The proposed lifecycle contains eight stages:

1. Localize an unresolved responsibility and its task contract.
2. Retrieve qualified historical paths and identify remaining gaps.
3. Discover candidate participants through bounded Mountain-Echo.
4. Generate candidate compositions and qualify their dependencies.
5. Execute in situ and verify end-to-end outcomes.
6. Retain a scoped path or method when recurrence and evidence justify it.
7. Expose a higher-granularity interface only after independent qualification.
8. Monitor, repair, specialize, consolidate, expire, or retire the organization.

An organization can remain temporary indefinitely. Permanent retention, promotion to an FIU, and exposure as a new external node are separate decisions. Failed promotion should not invalidate useful local methods.

See [DSMEI-023](DSMEI-023-Dynamic-Calling-Path-Discovery-and-Intelligence-Organization.md) and [DSMEI-024](DSMEI-024-From-Agentic-Interaction-to-Growing-FIU-Ecology.md).

## 9. Distributed Control Plane

A multi-system Control Plane is a set of responsibilities, not necessarily a central controller. Local systems retain authority over their resources, methods, and data. A task-level coordinator can manage dependencies and aggregate budgets without gaining unrestricted access to local intelligence assets.

| Control responsibility | Possible placement |
|---|---|
| Local admission and resource policy | Participating system |
| Task contract and stopping conditions | Initiating system or delegated coordinator |
| Perspective and interface qualification | Local CPTU or authorized shared service |
| Dependency and budget accounting | Task-level coordinator |
| Independent outcome verification | Qualified verifier with appropriate access |
| Shared protocol evolution | Authorized participating owners |

Delegation must not increase permissions. Recursive calls inherit bounded scope and resource allocations. A shared coordinator should not silently override local denials. If a distributed agreement cannot be established, the organization may defer or terminate rather than fabricate consensus.

## 10. In-situ computation and multi-site growth

The three-site model of dual-system interaction generalizes to n local growth sites and one or more scoped cross-system growth sites. These are logical ownership and retention locations, not necessarily separate physical servers.

Each local system can retain authorized improvements to its own calling, translation, execution, and response methods. A cross-system site may retain qualified mappings, interaction contracts, organizational templates, and cooperation methods. A higher-granularity FIU may maintain its own execution and growth intelligence while referencing underlying assets rather than copying them.

Shared intelligence does not imply public intelligence. Retention requires explicit ownership, purpose, access, version, and expiration policies. A reusable path may reference a capability without retaining private input data or internal model parameters.

Move intelligence requests before moving intelligence assets where this is economical and authorized. Data movement remains legitimate when necessary for qualified computation or verification.

## 11. Organizational Delta and Minimal Threshold Evolution

A new task rarely requires every responsibility to be rediscovered. Compare the new task contract with the scope of a qualified historical organization. Localize differences in constraints, perspectives, participant availability, evidence requirements, or dependencies.

An Organizational Delta is a typed description of these differences, not necessarily a numerical subtraction. Two-Ways CCC can help distinguish retained common structure from relevant differences when the comparison perspectives are qualified. NCII may guide candidate inheritance from weak evidence, but inherited applicability remains provisional until verified.

Minimal Threshold Evolution (MTE) favors a sufficiently qualified local change over unnecessary reconstruction. Replace one incompatible adapter, repair one dependency, or introduce one missing verifier before generating an entirely new organization. A local change still requires impact analysis and regression testing of affected dependencies.

MTE is distinct from Method Evolution and Transfer (MET), which concerns the evolution and transfer of methods.

## 12. Controlled proliferation and computational economy

Recursive composition introduces risks of repeated discovery, cyclic dependencies, redundant FIUs, stale interfaces, and unbounded resource consumption. The architecture should enforce call depth, fan-out, total work, deadline, and retention budgets. Cycle detection must use task and dependency identities, not merely participant names, because a legitimate workflow may revisit a unit with a changed state.

For a proposed retained organization, estimate the lifecycle benefit over a declared horizon:

$$ B(O)=N_q(C_{explore}-C_{reuse})-C_{build}-C_{verify}-C_{maintain}-C_{risk}. $$

All costs must use compatible units. N_q is the expected number of applicable, authorized reuses, not the total number of future requests. Risk costs are uncertain estimates and cannot replace hard safety or permission constraints. Promote only if the expected benefit and qualification evidence justify retention relative to simpler alternatives.

The ecology should learn to merge equivalent organizations, retire obsolete interfaces, and simplify overgrown structures. Growth is an increase in qualified capability, not merely an increase in node count.

## 13. Bottom-up laboratory: event-pattern matching

Consider a synthetic market-curve pattern matching task. The initiating unit requests occurrences of a peak-valley-peak pattern with a specified magnitude and duration tolerance. The experiment is a computational pattern-search laboratory, not a trading strategy or evidence of investment performance.

| Unit | Local responsibility |
|---|---|
| A | Seed and task contract generation |
| B | Event sequence localization |
| C | Triggering-anchor framing and geometric filtering |
| D | Fine structural matching |
| E | Independent exhaustive reference verification |
| F | Path retention and method distillation |

A initially discovers B, C, D, and E through bounded capability calls. CPTU maps the caller's event vocabulary and tolerance semantics into their local contracts. The candidate path B → C → D is verified against E on small synthetic sequences. F retains a scoped path template only if tests support its applicability.

The retained organization may later expose a pattern-matching FIU interface. A higher-level research unit can call that FIU alongside a data-quality unit and a reporting unit. If the event vocabulary changes, the system should first test a local translation or localization repair rather than automatically rebuilding the entire organization.

A controlled negative case changes the duration convention from inclusive sample count to elapsed intervals. Every component can be individually functional while the composed path returns incorrect matches. The independent reference verifier should expose the discrepancy and prevent promotion until the contract is repaired.

This example connects DSMEI with the proposed three-phase architecture in [MCPMA-2027](https://github.com/sizhet/Market-Curve-Pattern-Match-Algorithm-2027). No benchmark results are asserted.

## 14. Reference pseudocode

The following Python-like pseudocode describes responsibilities rather than a runnable implementation. Budget accounting is shared across nested calls; each subcall receives a bounded allocation from the parent.

```python
def organize(task, context, budget, ancestry):
    if budget.exhausted() or context.cycle_detected(task, ancestry):
        return deferred(task, reason="bounded discovery stopped")

    path = context.registry.retrieve(task)
    if path and qualify_path(path, task, context):
        candidates = [path]
    else:
        gaps = localize_responsibility_gaps(task, path)
        echoes = bounded_mountain_echo(gaps, context, budget)
        candidates = compose_candidates(path, echoes, task, budget)

    for candidate in rank_eligible(candidates, task, context):
        if budget.exhausted():
            break
        if not qualify_dependencies(candidate, task, context):
            continue
        result = execute_in_situ(candidate, task, budget, ancestry)
        verdict = independent_verify(result, task, budget)
        if verdict.qualified:
            if authorized_retention(candidate, verdict, context):
                retain_scoped_experience(candidate, verdict)
            return qualified_echo(result, verdict)
        record_residual(candidate, verdict, context)

    return deferred(task, reason="no qualified organization")
```

Promotion is deliberately outside the execution loop. A separate growth method compares recurrence, lifecycle cost, held-out verification, and ownership conditions before publishing a composite interface. The pseudocode omits implementation-specific scheduling, transaction handling, and distributed failure recovery; these are open engineering responsibilities.

## 15. Comparative baselines and controlled experiments

Use identical task contracts, eligible capabilities, verification criteria, and resource accounting across baselines.

| Baseline | Purpose |
|---|---|
| B0: monolithic domain algorithm | Establish incumbent quality and cost |
| B1: fixed workflow | Isolate the value of dynamic discovery |
| B2: unrestricted discovery within a fixed budget | Measure filtering and coordination overhead |
| B3: capability registry with direct dispatch | Isolate adaptive recalling and composition |
| B4: dynamic composition without retention | Isolate historical path reuse |
| B5: retained paths without recursive wrapping | Isolate higher-granularity reuse |
| B6: full bounded recursive architecture | Evaluate combined effects |

Run controlled deltas involving participant removal, new perspectives, incompatible interface versions, correlated evidence, permission changes, and repeated task families. Include a workload with no recurrence to expose unnecessary retention costs. Hold out task families and later time periods to distinguish generalization from memorization.

Measure end-to-end correctness, false exclusions, visited systems, message volume, latency, compute cost, verification cost, adaptation time, qualified reuse rate, organizational maintenance cost, and permission or budget violations. Report uncertainty across repeated trials and account for training and construction costs, not only inference.

## 16. Testable hypotheses

The following local identifiers are proposed for later reconciliation with the canonical research registry.

- H29-01: Bounded capability localization reduces discovery work relative to unrestricted discovery at matched task success and comparable resource budgets.
- H29-02: Qualified historical path reuse reduces repeated exploration cost on recurring tasks without unacceptable loss of correctness.
- H29-03: Organizational Delta repair reduces adaptation cost relative to full reconstruction for localized contract changes, at matched verification quality.
- H29-04: Qualified recursive interfaces reduce higher-level coordination cost on recurring composite tasks after accounting for interface and maintenance costs.
- H29-05: Distributed admission, explicit dependency qualification, and bounded recursion reduce governance violations and uncontrolled work relative to a comparable unconstrained orchestration policy in a sandbox.

Each hypothesis may fail. For example, highly heterogeneous tasks may offer little reuse; translation overhead may dominate; a monolithic algorithm may be cheaper and more accurate. The objective is to identify applicability boundaries, not to establish universal architectural superiority.

## 17. Related work, limitations, and research relay

Multi-agent systems, contract-net coordination, service discovery, hierarchical planning, actor systems, workflow engines, distributed computing, and compositional software already address substantial parts of this problem. DSMEI proposes a particular integration of independently growing localization structures, qualified calling and echoing, in-situ intelligence, method learning, and recursive organizational retention. A formal literature comparison remains necessary; no priority or novelty over specific prior systems is claimed here.

Open residuals include compositional correctness under partial observability, distributed failure recovery, correlated verification, privacy-preserving evidence, cross-system incentive conflicts, interface drift, and the computational limits of responsibility discovery. Higher-granularity wrapping can conceal important assumptions, so diagnostic access and evidence contracts need careful design. Recursive composition should not be treated as proof of open-ended intelligence growth.

Planned engineering relays:

- [SPEC-016 — Dynamic Calling Path and Organization Lifecycle](../specs/SPEC-016-Dynamic-Calling-Path-and-Organization-Lifecycle.md)
- [SPEC-018 — Permissions, Budgets, Trust and Controlled Proliferation](../specs/SPEC-018-Permissions-Budgets-Trust-and-Controlled-Proliferation.md)
- [EX-020 — Growing Multi-System Intelligence Ecology](../examples/EX-020-Growing-Multi-System-Intelligence-Ecology.md)
- [EXT-001 — Multi-System Mountain-Echo and Recursive Composition](../extensions/EXT-001-Multi-System-Mountain-Echo-and-Recursive-Composition.md)
- [EXT-014 — Toward an Open Ecology of Self-Evolving Intelligence Symphonies](../extensions/EXT-014-Toward-an-Open-Ecology-of-Self-Evolving-Intelligence-Symphonies.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

These are planned repository references and should be checked at release. The proposed model, example, and pseudocode have not been empirically validated.

## 18. Conclusion

Multi-System Mountain-Echo generalizes dual-system interaction without requiring a common internal representation or unrestricted central control. Its more consequential proposal is conditional recursive composition: a qualified intelligence organization can expose a higher-granularity capability and participate in further intelligence interaction. This makes organizational method learning a potential bridge between existing algorithms, dynamic calling paths, growing FIUs, and open intelligence ecologies.

Five guiding principles summarize the proposed architecture:

1. Discover unresolved intelligence rather than broadcast every request.
2. Qualify the composition, not merely its participating nodes.
3. Preserve local autonomy and authorization across granularity relays.
4. Retain and promote organizations only when evidence and lifecycle economy justify the change.
5. Learn how to create, repair, simplify, and retire organizations, not merely how to execute them.

**From independently growing intelligence to qualified cooperation; from qualified cooperation to reusable organization; from reusable organization to new, bounded opportunities for intelligence growth.**
