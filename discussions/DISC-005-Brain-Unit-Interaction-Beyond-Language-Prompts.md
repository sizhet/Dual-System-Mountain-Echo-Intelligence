# DISC-005 — Brain Unit Interaction Beyond Language Prompts

## Mountain-Echo as a Candidate Primitive for Growing AI Intelligence Organizations

**Research series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Author:** Sizhe Tan  
**Version:** v0.1.0  
**Discussion date:** 2026-12-18  
**Status:** Reconstructed research discussion; proposed architecture and untested hypotheses.

## 1. Original discussion and research motivation

The fourth major extension of the original dual-system Mountain-Echo proposal concerns the identity of the interacting subjects. If System A and System B are AI Brain Units, rather than a buyer and a seller or two human organizations, their calling and echoing relationship may provide a reusable primitive for AI-native intelligence interaction.

The original insight is not simply that agents can exchange messages. It is that independently organized intelligence units can discover, qualify, activate, and coordinate one another's intelligence through a growing structural interaction mechanism. The calling subject need not know the complete internal organization of the responding subject. Nor must their localization perspectives be identical.

This discussion reconstructs the conceptual progression rather than reproducing the conversation verbatim. It distinguishes the motivating proposal, its architectural extensions, critical qualifications, and the experimental work still required.

## 2. From agent communication to intelligence interaction

A conventional message exchange may specify a destination, a payload, and an expected response. DSMEI additionally asks how the destination is discovered, which local intelligence responsibility is qualified to respond, how the request is translated into local perspectives, and what reusable intelligence can be retained after verification.

A Brain Unit is a logical organization of intelligence responsibilities, not necessarily a separate neural network, process, machine, or autonomous agent. A database search service, a differential-tree localization module, a learned method generator, and a verification service can all participate as Brain Units if their interfaces and responsibilities are appropriately defined.

The proposed distinction is functional:

| Interaction concern | Intelligence responsibility |
|---|---|
| What should be called? | Seed interpretation and driver generation |
| Who can respond? | Capability discovery and qualification |
| How should the call be understood locally? | Perspective translation |
| What can be executed? | Local method dispatch and execution |
| What should happen next? | Echo integration and adaptive recalling |
| What should be learned? | Outcome-linked retention and method evolution |

These responsibilities are not exclusive to DSMEI. Existing distributed systems and multi-agent architectures implement many of them. The research question is whether their explicit integration with localization, residual-driven growth, and method learning produces useful additional capabilities.

## 3. A language prompt is one kind of Calling Driver

Natural language provides a flexible interface for unfamiliar tasks and heterogeneous systems. It should remain available. However, requiring every intelligence interaction to pass through natural-language generation and interpretation can introduce avoidable conversion cost and ambiguity when a qualified structural interface already exists.

The proposed driver family is open:

| Driver type | Illustrative responsibility |
|---|---|
| Natural language | Open-ended intent and unfamiliar requests |
| CCC | Qualified structural comparison or localization |
| Delta | Incremental change relative to a known state |
| Residual | Unresolved discrepancy requiring diagnosis |
| UTN reference | Identification of a type or named structural object |
| SQL or query expression | Qualified local data retrieval or computation |
| Method reference | Invocation of an existing qualified method |
| Method candidate | Request for evaluation of a proposed method |
| Task graph | Dependencies and cooperative execution |
| Constraint set | Feasibility and admissibility checks |
| Structural pattern | Pattern localization or matching |
| Event sequence | Temporal or behavioral localization |
| Scoring tree | Structured evaluation request |
| Confidence distribution | Uncertainty-sensitive decision support |
| FIU reference | Invocation of a qualified flow intelligence unit |

A composite driver may carry several representations, with explicit versions, applicability conditions, and evidence requirements. The receiving unit must still qualify their semantics. A structured representation is not automatically unambiguous, trustworthy, or executable.

The guiding proposition is: communicate through language when language is useful; use qualified structural interfaces when they are sufficient; combine them when their responsibilities are complementary.

![Beyond prompt-based Brain Unit interaction](../figures/Fig-018-Beyond-Prompt-Based-Brain-Unit-Interaction.png)

## 4. Growth-driven intelligence interaction

A user prompt is only one possible source of an interaction seed. A Brain Unit may also discover a need for cooperation through its own authorized computation and learning activities.

Candidate endogenous seeds include a new structural pattern, a localization residual, a confidence decrease, a counterexample, a newly available method, an incremental tree branch, a resource bottleneck, or a newly qualified capability.

For example, a pattern localization unit may detect that an existing event sequence method fails on a new granularity. Instead of merely reporting failure, it may generate a bounded request for a perspective translation method or an alternative matching method. The response may provide a qualified method reference, partial evidence, or a further residual.

The resulting loop is:

```text
Local computation or growth
    -> detected delta or residual
    -> candidate interaction seed
    -> authorized calling driver
    -> qualified echoes
    -> integration and verification
    -> local or cross-system retention
    -> new computation or growth
```

A residual is not an instruction to act. The Control Plane must determine whether the proposed interaction is authorized, useful, affordable, and within its stopping conditions. Endogenous interaction must not imply unrestricted autonomous action.

## 5. The four interaction responsibilities

The original 33A, 33B, and 33C responsibilities remain useful, with CPTU explicitly separated as a secondary intelligence responsibility.

- **33A — Seed-to-Calling-Driver Intelligence:** selects or generates an appropriate representation, scope, granularity, and expected evidence from a seed.
- **CPTU — Cross-System Perspective Translation Unit:** proposes target perspectives and local drivers when caller and responder representations differ.
- **33B — Per-Node Echo Intelligence:** admits authorized requests, qualifies local applicability, dispatches methods, executes in situ, and releases qualified evidence.
- **33C — Echo Integration and Adaptive Recalling:** groups responses, compares evidence, localizes residuals, and chooses action, recalling, or termination.

These are logical responsibilities. Their implementation can be distributed, combined in one service, or allocated dynamically. The same Brain Unit can act as caller in one interaction and responder in another.

## 6. Direct calling and Mountain-Echo discovery

A mature system should not rediscover every known capability for every request. If a method reference, interface version, authorization, and applicability condition are already qualified, direct invocation is often the economical choice.

Mountain-Echo discovery becomes relevant when the appropriate capability, perspective, method, or organization is uncertain. It should preferentially explore unresolved responsibilities rather than broadcast every request to every node.

A capability registry, grouped localization tree, cached qualified path, or inexpensive learned routing model may narrow the candidate set. Uncertain exclusions should remain reversible where the consequences of missing a capable responder are significant.

**Direct Calling When Qualified; Mountain-Echo When Uncertain.**

This principle is a dispatch heuristic, not a guarantee of lower complexity. Discovery costs, registry maintenance, communication latency, and missed candidates must all be measured.

## 7. Dynamic Calling Path discovery

A Calling Path is not merely an execution trace. It may be a candidate method for organizing intelligence responsibilities.

Consider a problem unit that requires a structural comparison, a method candidate, and independent verification. It may discover a localization unit, a method-generation unit, and a verification unit through separate qualified echoes. The resulting path is conditional on dependencies, evidence, permissions, and available resources.

A successful path can be retained with its applicability conditions, failure modes, interface versions, and measured costs. On a later task, a small delta may require only a local repair rather than complete rediscovery.

```text
Discovery -> Execution -> Verification -> Retention -> Evolution
```

Path learning must distinguish a coincidentally successful trace from a reusable organizational method. Repeated success alone does not establish causal necessity of every participating unit. Controlled removal, replacement, and reordering experiments can test whether a path should be simplified.

![Dynamic Calling Path discovery](../figures/Fig-019-Dynamic-Calling-Path-Discovery.png)

## 8. From temporary cooperation to FIU ecology

A temporary intelligence organization may be formed for a particular seed. After execution, it may be released, retained as an experience record, abstracted into a conditional path template, or proposed as a reusable Flow Intelligence Unit (FIU).

A candidate FIU requires a qualified interface, execution method, verification method, applicability conditions, dependency description, resource budget, and maintenance policy. It may also acquire a growth method that proposes and evaluates revisions.

This creates a potential transition from expensive agentic exploration to economical reuse of verified organizational methods. Agentic exploration remains useful for unfamiliar residuals; FIUs provide a candidate mechanism for retaining successful cooperation.

A simple economic screening condition is:

`N * (C_explore - C_reuse) > C_build + C_maintain`

Here N is the expected number of applicable future invocations over a specified horizon. Costs must be estimated under comparable quality and risk constraints. Uncertainty in future demand, maintenance, and failure costs may invalidate a proposed FIU even when the nominal inequality holds.

![From temporary intelligence organization to FIU](../figures/Fig-020-From-Temporary-Intelligence-Organization-to-FIU.png)

## 9. Growing interaction protocols

The interaction interface itself can become a learning object. A proposed progression is:

| Stage | Protocol development |
|---|---|
| G0 | Natural-language interaction or manually specified adapters |
| G1 | LLM-assisted structural translation |
| G2 | Retention of qualified perspective mappings |
| G3 | Stable, versioned structural calling and echo interfaces |
| G4 | Specialized low-cost direct invocation |
| G5 | Joint evolution of protocols, methods, and responsibility allocation |

These are optional engineering milestones, not mandatory sequential stages. A system may begin with a mature typed interface, retain language as a fallback, or return to exploratory interaction when a protocol becomes inadequate.

Protocol changes require compatibility tests, independent qualification, explicit authorization where needed, version negotiation, and rollback. Learned mappings should not silently redefine the meaning of an existing interface.

## 10. A proposed open Calling–Echo envelope

The envelope separates transport from intelligence semantics. An illustrative request is:

```json
{
  "request_id": "lab-017",
  "seed_ref": "residual-42",
  "intent": "evaluate_candidate_method",
  "payload_type": "method_reference",
  "payload": {"id": "matcher-v2", "version": "0.1"},
  "perspectives": ["event_sequence", "granularity"],
  "constraints": {"sandbox_only": true},
  "budget": {"max_calls": 3},
  "permission_ref": "lab-policy-v1",
  "expected_echo": ["qualification", "evidence", "residual", "cost"]
}
```

A response should identify the request, responder, method version, qualification status, evidence references, uncertainty, cost, residual, and any suggested next interaction. A retention reference may be included when authorized. These fields are illustrative, not a finalized wire specification.

Echo statuses distinguish POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED, and DEFERRED. Silence must not be interpreted as negative evidence. A suggested next call is a proposal, not an executable command. Permission references must be checked against actual policy rather than trusted as self-issued authorization.

## 11. LLM and structural intelligence cooperation

LLMs may assist with seed interpretation, candidate driver generation, heterogeneous perspective translation, method discovery, echo interpretation, protocol proposals, and distillation. Structural intelligence methods may provide explicit localization, typed dispatch, in-situ execution, evidence organization, incremental updates, and reproducible qualification.

This is a candidate responsibility allocation rather than an exclusive division of capabilities. An LLM can participate in structural processing, and explicit algorithms can generate methods. The dispatch decision should depend on task novelty, data availability, applicability, uncertainty, cost, and verification requirements.

The research aim is not to remove language models from interaction, but to avoid making language conversion the mandatory intermediate step for every qualified computation.

## 12. Three-site intelligence growth

A successful interaction may produce different intelligence assets at three logical sites:

- Site A: improved seed interpretation, driver selection, and echo integration methods.
- Site B: improved local translation, response qualification, execution, and exception handling methods.
- Site X: qualified perspective mappings, reusable protocols, cooperation methods, and organizational templates.

Site X need not be a central repository. Shared assets may be distributed, jointly governed, or represented by compatible private records. Local evidence and derived representations may contain sensitive information; retention and transfer require appropriate authorization.

Local growth should not wait unnecessarily for global retraining. Conversely, local exceptions should not be generalized to other units without evidence. This provides a direct connection to differential-tree growth, ANN learning, and bidirectional distillation.

## 13. Bottom-up Brain Unit Mountain-Echo laboratory

A minimal laboratory can contain six logical units: problem and residual generation, CCC localization, method retrieval, LLM-assisted method generation, execution and verification, and retention and distillation. Execution and verification should be independently controlled even if they share infrastructure.

Use synthetic event-sequence matching tasks with known expected outcomes, controlled representation differences, and injected method failures. A novel residual triggers discovery of a candidate matcher. The candidate is executed in a sandbox and evaluated on held-out cases. Only a qualified path may be retained.

Compare the following configurations under equivalent task and evidence requirements:

| Configuration | Experimental purpose |
|---|---|
| B0: language-only interaction | Baseline communication and conversion cost |
| B1: typed direct calling | Benefit of qualified structural interfaces |
| B2: delta and residual drivers | Incremental interaction efficiency |
| B3: dynamic capability discovery | Adaptation to unknown or changed responders |
| B4: dynamic paths with retention | Organizational method reuse |
| B5: FIU distillation and repair | Lifecycle benefit and adaptation |

Measure task success, false exclusion, evidence completeness, token use, total transmitted bytes, latency, compute cost, visited nodes, path reuse, adaptation cost, maintenance overhead, and unauthorized or runaway calls. Token reduction alone is not a sufficient success criterion.

## 14. Reference control logic

The following pseudocode is illustrative and has not been executed.

```python
def interact(seed, context, control):
    if not control.admit_seed(seed, context):
        return deferred("seed not admitted")
    driver = propose_driver(seed, context)
    path = find_qualified_path(driver, context)
    if path is None:
        candidates = bounded_discovery(driver, control)
        path = qualify_composition(candidates, driver, context)
    if path is None:
        return unresolved("no qualified path")
    result = execute_in_sandbox(path, driver, control)
    evidence = independent_verify(result, context)
    if evidence.qualifies and control.allow_retention(path):
        retain_scoped_experience(path, evidence)
    return integrate_echo(result, evidence, control)
```

The implementation must additionally enforce cumulative budgets, dependency checks, request identity, deduplication, recursion limits, and cancellation. Recalling must consume the same bounded interaction budget rather than reset it. Mandatory verification and authorization checks must remain active in every experimental configuration.

## 15. Critical qualifications and testable hypotheses

Existing agent communication, service discovery, actor systems, contract-net approaches, workflow engines, capability registries, and structured tool protocols provide important comparison points. This discussion does not establish novelty or priority over them; a formal literature review remains necessary.

Major risks include incompatible semantics, stale capability descriptions, correlated evidence, erroneous method distillation, excessive discovery traffic, recursive invocation cycles, and unauthorized cross-system retention. A qualified node does not guarantee a qualified composition. A successful echo does not establish the truth of every claim it contains.

The following local hypotheses are proposed for later reconciliation with the repository-wide hypothesis registry:

- **H-D05-01:** Qualified structural drivers reduce total interaction cost relative to language-only interaction without unacceptable loss of task success or evidence quality.
- **H-D05-02:** Delta and residual drivers reduce incremental adaptation cost on tasks with localized changes relative to full request reconstruction.
- **H-D05-03:** Bounded capability discovery improves adaptation to changed or previously unknown capabilities relative to fixed routing under comparable budgets.
- **H-D05-04:** Verified path retention and FIU distillation reduce lifecycle cost on repeated applicable tasks relative to repeated agentic exploration.
- **H-D05-05:** Hybrid language and structural dispatch improves the quality–cost tradeoff on mixed familiar and unfamiliar tasks relative to either fixed representation alone.

Each hypothesis may be rejected. Use matched tasks, chronological or entity-disjoint evaluation where appropriate, multiple random seeds, controlled changes, and uncertainty estimates. Ablations should isolate driver representation, discovery, retention, and distillation without removing mandatory safety checks.

## 16. Research consensus and open relay

The central research direction is to move from exchanging messages to discovering and organizing intelligence responsibilities. The organization itself may become a learning object, and a verified organization may become a callable intelligence unit at a higher granularity.

The discussion leaves open how to select driver representations, discover capable responders without excessive traffic, verify composite paths, distinguish reusable cooperation from accidental success, and govern shared intelligence assets. These are opportunities for independent research relays rather than solved problems.

MTE means **Minimal Threshold Evolution**: pursue justified, bounded structural changes rather than unnecessary proliferation. MET means **Method Evolution and Transfer**: the study of method generation, execution, verification, evolution, and transfer. The two concepts are complementary but distinct.

**Research high-water mark:** A prompt is one possible calling driver; a Brain Unit interaction may discover a path; a verified path may become a reusable organizational method; and a qualified organizational method may become a growing FIU. Every transition requires its own evidence and economic justification.

### Related repository materials

- [DSMEI-021 — Mountain-Echo as an AI Brain Unit Interaction Primitive](../papers/DSMEI-021-Mountain-Echo-as-an-AI-Brain-Unit-Interaction-Primitive.md)
- [DSMEI-022 — Beyond Prompts](../papers/DSMEI-022-Beyond-Prompts-Generalized-Structural-Calling-Drivers.md)
- [DSMEI-023 — Dynamic Calling Path Discovery](../papers/DSMEI-023-Dynamic-Calling-Path-Discovery-and-Intelligence-Organization.md)
- [DSMEI-024 — Growing FIU Ecology](../papers/DSMEI-024-From-Agentic-Interaction-to-Growing-FIU-Ecology.md)
- [DSMEI-025 — Growing Interaction Protocols](../papers/DSMEI-025-Growing-Interaction-Protocols-and-Shared-Intelligence.md)
- [SPEC-015-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation.md](../specs/SPEC-015-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation.md)
- [EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab.md](../examples/EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab.md)
- [EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md](../examples/EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md)
- [Flow Intelligence Units](https://github.com/sizhet/Flow-Intelligence-Units)
- [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer)
- [Evolutionary Freedom of Intelligence](https://github.com/sizhet/Evolutionary-Freedom-of-Intelligence)

*Release note: figures and planned companion documents are forward references. Their existence and consistency, external references, and hypothesis identifiers require repository-level release checking. No experiment or performance result is claimed.*
