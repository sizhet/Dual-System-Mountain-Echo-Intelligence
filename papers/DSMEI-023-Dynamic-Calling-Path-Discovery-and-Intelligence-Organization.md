# DSMEI-023 — Dynamic Calling Path Discovery and Intelligence Organization

*From Qualified Intelligence Discovery to Growing Organizational Method Intelligence*

**Author:** Sizhe Tan  
**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Research proposal and reference architecture; empirical validation pending.

## Abstract

A calling path need not be a permanently prescribed sequence of intelligent components. In an ecology of independently growing Brain Units, the appropriate participants, methods, dependencies and execution locations may themselves be uncertain. This paper proposes Dynamic Calling Path Discovery as a distinct intelligence responsibility within Dual-System Mountain-Echo Intelligence (DSMEI). A seed or residual initiates bounded discovery; qualified echoes identify candidate capabilities; organizational methods compose these capabilities into executable paths; independent outcome verification determines whether the resulting organization deserves retention. Repeatedly qualified paths may be distilled into reusable Flow Intelligence Units (FIUs), while new residuals can initiate controlled structural evolution. The proposal preserves existing professional algorithms and distinguishes discovery, execution, verification and retention. It provides a formal model, lifecycle, reference algorithm and falsifiable experimental program without assuming that dynamic organization necessarily outperforms static workflows.

**Keywords:** Mountain-Echo, Calling Path, Brain Unit, Method Learning, FIU, Intelligence Organization, Differential Tree, In-Situ Growth, MTE, MET.

## 1. From node intelligence to path intelligence

A collection of capable nodes does not automatically constitute a capable organization. A task may fail even when each participant performs its local operation correctly: the selected participants may be inappropriate, their interfaces incompatible, their dependencies incorrectly ordered, or their combined evidence insufficient.

DSMEI therefore distinguishes three learning objects:

- **Node intelligence:** what a node can accomplish under qualified conditions.
- **Calling-path intelligence:** how qualified nodes and methods should be connected to accomplish a task.
- **Organizational intelligence:** how paths, responsibilities and governance should be generated, selected, retained and evolved.

The third object includes learning when *not* to construct a new organization. A previously qualified direct call or fixed workflow may be the best method.

## 2. Mountain-Echo as discovery rather than indiscriminate execution

A calling seed can arise from a user request, a new pattern, a failed method, a structural delta or an unresolved residual. The caller may know the required responsibility without knowing which unit can perform it.

Mountain-Echo sends a bounded, authorized discovery driver to relevant localization structures. A responding node may return capability information, applicability conditions, evidence references, cost estimates or an explanation of why the request cannot be fulfilled. Discovery does not automatically authorize execution.

A capability advertisement is a candidate, not proof of capability. Silence is not negative evidence. Unknown, deferred, not understood and not authorized responses must remain distinguishable from qualified negative responses.

**Direct calling when qualified; Mountain-Echo when uncertain.**

This rule connects the proposed discovery responsibility to the generalized calling architecture of DSMEI-005 and the typed drivers of DSMEI-022.

## 3. Formal model of a calling path

Let a Brain Unit expose a versioned set of method interfaces and responsibility descriptors. Let a task seed be represented by `s`, its context by `c`, and its control constraints by `k`.

Define a candidate calling path as:

$$P=(V,E,B,Q,W,G)$$

where:

| Element | Meaning |
|---|---|
| V | Selected unit–method–version bindings |
| E | Typed data, control and evidence dependencies |
| B | Input, output and intermediate binding contracts |
| Q | Applicability and qualification conditions |
| W | Outcome verification and acceptance plan |
| G | Governance, permissions, resource budgets and stopping conditions |

A path is a logical execution graph, not necessarily a linear sequence or a physical network route. Parallel branches, conditional branches and bounded iterations are permitted. For the initial MVP, each execution round is an acyclic graph; iteration is represented by explicitly budgeted transitions between rounds.

A path is qualified only for a declared task class, context, dependency versions and evidence scope. Qualification does not imply universal validity.

## 4. Discovery and composition responsibilities

The four DSMEI responsibilities cooperate without being collapsed into one planner.

| Responsibility | Contribution to path discovery |
|---|---|
| 33A | Generate capability-seeking drivers from seeds and residuals |
| CPTU | Translate task perspectives into candidate capability and interface perspectives |
| 33B | Localize capabilities, qualify applicability and return evidence-bearing echoes |
| 33C | Integrate echoes, identify gaps, compare candidate compositions and recall adaptively |

A path-composition method may be implemented as a separate secondary intelligence structure. Its responsibility is to construct compatible candidate organizations, not to replace the domain methods inside them.

The Control Plane authorizes discovery and execution, enforces budgets and selects the applicable organizational method. These functions may be distributed across participants; no permanent central conductor is required.

## 5. A bounded organizational lifecycle

![Planned figure: Dynamic Calling Path Discovery](../figures/Fig-019-Dynamic-Calling-Path-Discovery.png)

*Figure 19: Seed-driven discovery, capability qualification, path composition, execution, verification and retention.*

The proposed lifecycle contains eight stages:

1. **Seed and responsibility localization:** identify the task and unresolved responsibilities.
2. **Historical path retrieval:** search for previously qualified paths and check current applicability.
3. **Bounded capability discovery:** call relevant registries or nodes for missing responsibilities.
4. **Candidate composition:** connect compatible methods and construct an explicit verification plan.
5. **Pre-execution qualification:** check types, permissions, versions, dependencies, budgets and risks.
6. **In-situ execution:** invoke authorized methods at qualified locations and collect evidence.
7. **Outcome verification:** compare results with independently defined acceptance conditions; localize residuals.
8. **Retention or repair:** retain qualified paths, revise candidates, defer unresolved tasks or roll back unsafe changes.

Every transition can fail. A failed path should preserve useful diagnostic evidence where authorized, without being promoted to a qualified method.

## 6. Path selection and computational economy

For a candidate path P, estimate utility under task context c:

$$J(P|c)=\widehat U(P,c)-\lambda\widehat C(P,c)-\mu\widehat R(P,c).$$

Here U is expected task utility, C includes discovery, translation, execution, verification and maintenance costs, and R represents estimated failure or uncertainty penalties. The coefficients must be defined for the application; quantities require compatible scales or explicit normalization.

Optimization is subject to hard constraints: permission, required evidence, resource ceilings, interface compatibility and safety conditions. A high estimated score cannot override a failed hard constraint. Unknown estimates should be represented as unknown or intervals rather than invented precision.

Path discovery can become combinatorial. Candidate caps, typed compatibility checks, hierarchical localization, cached mappings and bounded search are engineering options, not guarantees of sublinear complexity. The system must account for the cost of discovering a path as well as the cost of executing it.

## 7. Differential trees and historical path intelligence

Historical paths can be organized by task perspective, applicability conditions, method versions, execution context and residual classes. A differential tree may retain a common qualified path at a parent node and local variants at descendants.

When a new task differs only in one constraint, the system can propose a localized substitution instead of reconstructing the entire path. Two-Ways CCC may help identify shared conditions and residual differences, provided the comparison is qualified for the relevant perspective.

NCII weak-evidence inheritance may supply candidate applicability to related contexts. Inherited evidence is not equivalent to fresh verification. A new method version, changed data distribution or altered dependency can invalidate earlier qualification.

A counterexample can initiate a branch, restrict an applicability condition or invalidate a path. Conversely, repeated evidence may justify merging variants. Growth includes simplification and retirement.

## 8. Organizational delta and controlled repair

Define an organizational delta as a typed change to a path: addition, removal, substitution, dependency modification, placement change, qualification restriction or verification revision.

A residual should first be localized to the smallest plausible responsibility or dependency. Candidate repairs can then be evaluated through controlled delta experiments while holding unrelated components fixed where feasible.

**MTE — Minimal Threshold Evolution** motivates the smallest justified change that crosses the required capability threshold. It does not require a globally minimal edit, nor does it prohibit larger redesigns when local repair fails.

**MET — Method Evolution and Transfer** concerns the evolution and qualified transfer of methods, including organizational methods. These concepts are complementary but distinct.

## 9. From temporary organization to FIU

![Planned figure: From Temporary Intelligence Organization to FIU](../figures/Fig-020-From-Temporary-Intelligence-Organization-to-FIU.png)

*Figure 20: Repeated qualified interaction, path retention, method abstraction and FIU distillation.*

A successful execution may justify retaining a trace. It does not by itself justify creating a new permanent Brain Unit. Repeated success across a declared task family may motivate abstraction into a reusable method or FIU.

The proposed promotion sequence is:

`Temporary organization → Verified trace → Qualified path template → Reusable organizational method → Candidate FIU → Qualified FIU`

A candidate FIU should expose its responsibility, inputs, outputs, applicability, internal dependency versions, verification interface, cost and residual behavior. Promotion requires independent testing, including counterexamples and comparison with the original composition.

An FIU can preserve references to existing units rather than copying their intelligence assets. Its internal path may remain visible for diagnosis. Distillation is a hypothesis about economical reuse, not a requirement to compress every workflow into a new unit.

## 10. Three-site intelligence growth

For an interaction between systems A and B, path discovery may produce distinct growth at three logical sites:

- **Site A:** improved seed interpretation, capability discovery, path selection and integration methods.
- **Site B:** improved local capability descriptions, localization methods, response qualification and execution methods.
- **Site X (A–B):** qualified interface mappings, reusable links, shared protocols and cooperation methods.

Site X need not be a central database or a third physical system. Shared retention requires authorization and explicit ownership. A local trace may contain information that cannot be exported; a permitted interface descriptor may still support future discovery.

In-situ execution and in-situ growth are related but distinct placement decisions. A path can invoke a remote method without transferring its implementation or retaining its private data.

## 11. Explicit and implicit organizational learning

Explicit methods can use typed graphs, differential trees, rules, registries and verified templates. ANN or Transformer models may learn candidate capability mappings, path rankings or composition proposals from authorized historical traces. LLMs may help interpret novel seeds, propose adapters or generate candidate organizational methods.

None of these generators should be treated as the final verifier. Their proposals must satisfy interface contracts and independent outcome checks. Offline learning can improve candidate selection while online differential-tree growth handles new residuals and local exceptions.

The architecture permits bidirectional distillation: verified explicit paths can provide training examples, while learned proposals can be extracted, tested and retained as explicit methods. No model family is assumed to be universally superior.

## 12. Bottom-up laboratory: event-pattern matching

Consider a synthetic research task: find occurrences of an event pattern in a time series and verify their structural similarity. The caller has an event sequence and a residual indicating that some candidate occurrences lack a qualified anchor.

Six logical units are available:

| Unit | Responsibility |
|---|---|
| BU-01 | Seed and residual generation |
| BU-02 | CCC and event-sequence localization |
| BU-03 | Method retrieval and applicability checking |
| BU-04 | Candidate method generation |
| BU-05 | Execution and outcome verification (separate logical interfaces) |
| BU-06 | Retention and distillation |

A historical path uses BU-02 to retrieve event candidates, BU-03 to select an anchor-framing method, and BU-05 to execute and verify. A new event representation invalidates the anchor method's input contract. Rather than replacing the complete path, 33C localizes the interface residual and 33A initiates discovery of a compatible adapter or framing method.

BU-04 proposes a candidate adapter; BU-05 tests it against labeled synthetic occurrences and negative cases. Only after passing the declared acceptance criteria may BU-06 retain the new path variant. If no adapter qualifies within budget, the system returns an unresolved residual rather than claiming a successful match.

This example is a proposed laboratory, not a reported market experiment or financial performance result.

## 13. Reference path-discovery algorithm

The following Python-style pseudocode specifies responsibilities rather than a runnable implementation. The environment supplies versioned registries, verifiers and resource accounting.

```python
def solve(seed, context, control):
    residual = localize_responsibility(seed, context)
    while control.can_start_round():
        control.charge_round()
        candidates = retrieve_paths(residual, context)
        if not any(prequalify(p, context, control) for p in candidates):
            echoes = bounded_discovery(residual, context, control)
            candidates += compose_compatible_paths(echoes, context, control)
        for path in rank_bounded(candidates, context, control):
            if not prequalify(path, context, control):
                continue
            if not control.reserve_execution(path):
                continue
            trace = execute_in_situ(path, context, control)
            verdict = independent_verify(seed, path, trace, control)
            if verdict.accepted:
                retain_if_authorized(path, trace, verdict, context)
                return qualified_result(trace, verdict)
            residual = localize_failure(path, trace, verdict)
            record_if_authorized(residual)
        residual = adapt_recalling(residual, context, control)
        if residual is None:
            break
    return unresolved_result(seed, residual)
```

Discovery, composition, execution and verification must each consume bounded resources. Execution adapters must enforce cancellation, authorization and side-effect policies. The pseudocode omits implementation-specific exception handling and transaction recovery; these are required before deployment.

## 14. Evaluation and controlled experiments

Use identical task distributions, capability sets, evidence requirements and comparable resource budgets across baselines.

| Baseline | Organization method |
|---|---|
| B0 | Single incumbent algorithm where applicable |
| B1 | Fixed expert-authored workflow |
| B2 | Registry-based dispatch without path learning |
| B3 | Prompt-based dynamic agent orchestration |
| B4 | Typed Mountain-Echo discovery without retention |
| B5 | Typed discovery with verified path retention and localized repair |
| B6 | B5 plus qualified FIU distillation |

Measure task success, false qualification, unresolved residual rate, discovery messages, visited nodes, token and byte usage, total latency, compute cost, path reuse, repair cost, version invalidation accuracy and organizational maintenance overhead. Report uncertainty across repeated trials and include failures in cost calculations.

Controlled delta experiments should vary capability availability, interface versions, task constraints, registry size and distribution shift separately. Ablate CPTU, historical path retrieval, independent verification and FIU retention. Include tasks for which a fixed workflow is already optimal, so dynamic overhead is not hidden.

## 15. Testable hypotheses

These local identifiers are provisional and should be reconciled with the repository-wide hypothesis registry.

| ID | Hypothesis | Falsification condition |
|---|---|---|
| H23-01 | Bounded discovery improves task coverage under changing capability availability relative to fixed workflows. | No coverage gain under matched constraints, or unacceptable false qualification. |
| H23-02 | Verified path retention reduces repeated-task total cost relative to rediscovery. | Maintenance and invalidation costs erase the savings. |
| H23-03 | Localized organizational repair reduces adaptation cost relative to full recomposition. | Repair costs or error rates are no better at comparable task success. |
| H23-04 | Qualified structural drivers reduce avoidable representation conversion relative to prompt-only orchestration. | Total cost does not decrease at matched outcome quality. |
| H23-05 | FIU distillation improves reuse economics for stable task families. | Distillation and maintenance costs exceed benefits, or reliability declines beyond tolerance. |

No hypothesis is asserted as an experimental finding.

## 16. Boundaries, related work and open residuals

Dynamic workflow planning, service discovery, contract-net protocols, capability registries, hierarchical task planning and multi-agent orchestration already address substantial portions of this problem. DSMEI proposes a particular integration of independently growing structures, qualified Mountain-Echo interaction, in-situ execution, residual-driven path learning and FIU retention. A systematic literature comparison remains necessary before any priority or comparative superiority claim.

Open residuals include distributed trust, conflicting capability advertisements, nonstationary dependencies, correlated verification failures, path explosion, stale templates, cross-system ownership and the economics of maintaining organizational intelligence. Safety-critical or irreversible actions require additional independent safeguards and explicit authorization; successful discovery alone is insufficient.

## 17. Engineering roadmap and repository connections

Start with deterministic Python modules and a small typed registry. Add fixed path templates, bounded discovery, version checks and independent synthetic-task verification. Introduce differential-tree variants only after baseline measurements. Add LLM-assisted proposals and offline learned rankings as separately evaluated components. Promote a candidate FIU only when repeated-task evidence justifies it.

Related repository assets:

- [DSMEI-021 — Mountain-Echo as an AI Brain Unit Interaction Primitive](DSMEI-021-Mountain-Echo-as-an-AI-Brain-Unit-Interaction-Primitive.md)
- [DSMEI-022 — Beyond Prompts](DSMEI-022-Beyond-Prompts-Generalized-Structural-Calling-Drivers.md)
- [DSMEI-024 — From Agentic Interaction to Growing FIU Ecology](DSMEI-024-From-Agentic-Interaction-to-Growing-FIU-Ecology.md)
- [SPEC-016-Recursive-Multi-System-Composition-and-Intelligence-Orchestration.md](../specs/SPEC-016-Recursive-Multi-System-Composition-and-Intelligence-Orchestration.md)
- [EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md](../examples/EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md)
- [EXT-011-Dynamic-Supply-Demand-Matching-and-Mutual-Intelligence-Evolution.md](../extensions/EXT-011-Dynamic-Supply-Demand-Matching-and-Mutual-Intelligence-Evolution.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

These relative references include forward references to planned assets.

## 18. Conclusion

Mountain-Echo can be investigated not only as a mechanism for finding information or individual capabilities, but also as a mechanism for discovering candidate intelligence organizations. The central transition is from learning individual nodes to learning qualified calling paths, and from retaining successful paths to evolving reusable organizational methods.

**Discover what is uncertain; directly invoke what is qualified; verify what is composed; retain what is justified; evolve only within controlled evidence and governance boundaries.**

A growing intelligence organization should learn both how to solve tasks and how to organize intelligence economically to solve them. Whether this architecture provides measurable advantages over existing approaches remains an open empirical question.
