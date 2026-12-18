# DSMEI-025 — Growing Interaction Protocols and Shared Intelligence

**From Fixed Communication Interfaces to Qualified, Reusable, and Co-Evolving Cross-System Intelligence**

Author: Sizhe Tan  
Series: Dual-System Mountain-Echo Intelligence (DSMEI)  
Version: v0.1.0  
Status: Research proposal and engineering design; empirical validation pending.

## Abstract

An interaction protocol is conventionally treated as an established contract through which independently implemented systems exchange messages. Dual-System Mountain-Echo Intelligence (DSMEI) retains the value of such contracts while investigating whether their application-level semantics, mappings, calling methods, and cooperation procedures can themselves become objects of method learning. Two independently growing systems may discover useful interaction patterns through calling, perspective translation, per-node echo generation, adaptive recalling, and outcome verification. Qualified abstractions of these patterns may subsequently be retained as shared or mutually compatible intelligence assets. This paper proposes a layered protocol architecture, a controlled lifecycle for protocol evolution, a distinction between shared intelligence and shared internal representations, and an experimental program for evaluating protocol learning. The design combines explicit differential-tree growth with optional offline ANN and Transformer learning, while preserving local ownership, authorization, compatibility, and independent verification. It does not assume that learned protocols are universally preferable to fixed interfaces or that communication success establishes factual truth.

**Keywords:** Mountain-Echo, interaction protocol, shared intelligence, method learning, CPTU, FIU, intelligence locality, residual, MTE, MET.

## 1. Motivation and research question

The previous DSMEI papers established a progression from independent intelligence systems to cross-system localization, generalized calling drivers, dynamic calling paths, and reusable Flow Intelligence Units (FIUs). The present paper investigates the interface that makes repeated interaction possible.

A fixed protocol can support a highly adaptive system. Conversely, a dynamically changing protocol can support very little useful intelligence. Protocol growth must therefore be evaluated through improved task capability, reliability, adaptation, and total cost rather than the number of message types or protocol versions.

The research question is: under what conditions can verified interaction experience generate reusable protocol intelligence without undermining the independence or safety of participating systems?

The proposed answer is incremental. Preserve a stable minimum interaction substrate, permit controlled growth in qualified application-level contracts, and retain only changes supported by evidence and authorization. Existing typed APIs, service discovery, messaging standards, and domain algorithms are historical intelligence assets to inherit rather than discard.

## 2. Protocol as interface and intelligence asset

A protocol has at least two distinguishable roles:

- **Interface role:** establish how a request, response, status, or evidence object is exchanged and interpreted.
- **Intelligence-asset role:** retain qualified experience about which expressions, mappings, methods, and interaction sequences work under particular conditions.

The second role is the principal research focus. A protocol may contain a reference to a local method without exposing that method's implementation. It may describe the conditions under which a compact CCC driver is sufficient without requiring the participants to adopt identical CCC trees.

A growing protocol is not unrestricted self-modification. It is a versioned collection of candidate and qualified interaction contracts, with explicit admission, validation, activation, and retirement responsibilities.

## 3. Layered interaction protocol architecture

| Layer | Responsibility | Evolution boundary |
|---|---|---|
| L0 — Transport and identity | Delivery, identity, authentication, integrity | Governed infrastructure; no autonomous bypass |
| L1 — Envelope | Calling and Echo fields, correlation, status | Compatible, explicitly negotiated revisions |
| L2 — Representation | Payload types, schema versions, units, UTN references | Qualified adapters and schema mappings |
| L3 — Semantics | Perspective, granularity, context, interpretation | Evidence-linked mapping and semantic differentiation |
| L4 — Method | Calling, response, verification, recalling procedures | Controlled method generation and testing |
| L5 — Organization | Multi-unit paths, cooperation contracts, FIU references | Qualified composition and lifecycle management |

The layers are functional responsibilities, not a mandatory network stack. A single implementation may realize several layers. Learning at L3–L5 must not silently alter L0 authorization or L1 status semantics. A candidate generated by an LLM has no authority to change a live contract.

![Beyond prompt-based Brain Unit interaction](../figures/Fig-018-Beyond-Prompt-Based-Brain-Unit-Interaction.png)

*Figure 018 (planned): heterogeneous calling representations and qualified interaction among Brain Units.*

## 4. A functional protocol model

Define an interaction contract as

$$P=(id,v,S,Q,M,E,G,H).$$

Here `id` identifies the contract; `v` is its version; `S` specifies supported schemas and message semantics; `Q` specifies applicability and compatibility conditions; `M` references calling, translation, response, and verification methods; `E` specifies evidence and outcome requirements; `G` defines governance, permissions, and resource limits; and `H` references qualified history and lineage.

This eight-component model is a functional projection for protocol learning, not a replacement for the Calling Envelope or Echo Envelope defined elsewhere in DSMEI.

For systems A and B, compatibility is a contextual relation rather than equality:

$$Compatible(P_A,P_B,c)=1$$

only when a mutually supported contract or a qualified adapter exists for context `c`, required permissions hold, and the expected response can be interpreted and verified. Unknown compatibility is not positive compatibility. A negotiated version must be pinned for the duration of an interaction unless an explicit restart or transition is agreed.

## 5. Mountain-Echo responsibilities

**33A — Calling Driver Generation.** Select a supported driver, attach the required context and expected echo contract, and identify unresolved capability or semantic needs.

**CPTU — Cross-System Perspective Translation.** Discover or retrieve a qualified mapping from the caller's perspective to a target perspective. Generate a local driver with explicit units, constraints, and uncertainty. CPTU can reside at A, B, or an authorized intermediary.

**33B — Per-Node Echo Intelligence.** Admit the request, localize and execute qualified methods in situ, and release evidence and response status according to the negotiated contract.

**33C — Echo Integration and Adaptive Recalling.** Interpret qualified echoes, distinguish unresolved semantics from negative evidence, verify task outcomes, and initiate bounded recalling or candidate protocol repair.

Protocol learning is a secondary intelligence responsibility spanning these four functions. It may be implemented by a separate unit or distributed among the participating units.

## 6. From interaction residuals to protocol growth

A residual should be localized before a protocol change is proposed. A failed request can arise from missing data, incompatible units, an unknown perspective, unsupported capability, stale schema, ambiguous semantics, unauthorized access, execution failure, or an insufficient verification method. These causes require different repairs.

| Residual | Candidate repair | What must not be inferred |
|---|---|---|
| Unknown term | Contextual mapping or clarification | Shared meaning already exists |
| Unit mismatch | Qualified conversion adapter | Numeric equality implies equivalence |
| Missing evidence | Evidence request or explicit UNKNOWN | Missing evidence implies negative result |
| Unsupported driver | Alternative driver or capability discovery | Target has no relevant intelligence |
| Stale version | Compatible version negotiation | Latest version is automatically suitable |
| Permission denial | Stop or authorized alternative | Authorization can be learned away |
| Repeated costly interaction | Candidate reusable method or FIU | Recurrence alone establishes correctness |

A residual is a potential seed, not an instruction to modify a protocol. Minimal Threshold Evolution (MTE) motivates testing the smallest justified change before broader restructuring. Method Evolution and Transfer (MET) concerns the generation, validation, adaptation, and transfer of methods that may realize such changes.

## 7. Controlled protocol lifecycle

The proposed lifecycle consists of eight responsibilities:

1. **Observe:** retain authorized interaction evidence and costs.
2. **Localize:** identify the residual and its relevant context.
3. **Propose:** generate a bounded candidate mapping, schema adapter, or method.
4. **Sandbox:** test the candidate without changing active contracts.
5. **Qualify:** evaluate held-out cases, counterexamples, compatibility, and governance.
6. **Negotiate:** obtain explicit acceptance from affected parties or their authorized policies.
7. **Activate:** publish a versioned contract, with monitoring and rollback conditions.
8. **Maintain:** requalify, specialize, merge, deprecate, or retire as evidence changes.

A candidate can be rejected or deferred at any stage. A unilateral local implementation improvement need not require shared negotiation if its external contract remains unchanged. A change in shared semantics or obligations does require the relevant parties' acceptance.

## 8. G0–G5 protocol capability growth

| Stage | Candidate capability |
|---|---|
| G0 | Language-mediated exploration using a minimum established substrate |
| G1 | LLM-assisted conversion into candidate structured expressions |
| G2 | Verified perspective and payload mappings |
| G3 | Qualified typed Calling–Echo contracts |
| G4 | Low-cost direct structural calling and method reuse |
| G5 | Controlled co-evolution of protocols, methods, and intelligence responsibilities |

These are engineering capability stages, not a mandatory sequence. G0 remains useful for novel tasks after G4 is reached. Direct calling is appropriate when qualified; Mountain-Echo is appropriate when uncertainty justifies discovery. The stages are distinct from the G0–G5 emergent-language experiment in DSMEI-018, although both concern interaction-driven growth.

## 9. Three-site shared intelligence growth

![Three-site intelligence growth](../figures/Fig-014-Three-Site-Intelligence-Growth.png)

*Figure 014 (planned): local and cross-system retention sites.*

System A may retain improved calling strategies and echo integration methods. System B may retain improved local interpretation, localization, and response methods. Site X, the logical cross-system growth site, may retain mutually qualified vocabulary, perspective mappings, links, protocol versions, cooperation methods, and organizational templates.

Site X need not be a central server or a third legal owner. Its assets can be distributed as compatible local records, a jointly governed registry, or a qualified intermediary. Shared intelligence is not identical to public intelligence. A shared method reference does not grant access to private data or implementation details.

Each retained asset should identify its owner or steward, authorized users, evidence references, scope, version, expiry or review condition, and revocation mechanism. Retention should be purpose-limited. A local trace is not automatically eligible for cross-system sharing or model training.

## 10. Explicit and implicit protocol learning

Differential trees can organize mappings by context, schema, perspective, granularity, and residual. A counterexample can create a narrow branch without invalidating every inherited mapping. Weak-evidence inheritance under NCII can guide candidate discovery, but inherited confidence must not substitute for qualification.

Offline ANN or Transformer learning may extract recurring mapping patterns from authorized historical interactions. Training targets should include downstream task outcomes and compatibility evidence, not merely imitation of historical messages. A learned model may suggest candidate mappings, driver types, or repair methods. Explicit constraints and independent verification remain responsible for admission.

The proposed hybrid loop is fast local growth plus slower aggregate learning. Verified explicit mappings may provide training examples; implicit models may propose new explicit branches. Distribution shift, correlated evidence, and model uncertainty must be monitored. Neither representation is assumed universally superior.

## 11. Protocol growth and FIU ecology

A protocol defines how intelligence responsibilities interact; an FIU organizes a reusable flow of those responsibilities. A protocol may expose an FIU reference, and an FIU may depend on several protocol contracts. They are not interchangeable.

Repeated successful interactions may justify a path template, then a reusable organizational method, and finally a candidate FIU. Qualification must cover dependencies, variation points, expected outputs, and failure handling. A change to an underlying protocol may invalidate an FIU's applicability even if its internal algorithm is unchanged.

Mother–child FIU inheritance can preserve qualified common contracts while specializing local adapters. Child discoveries may propose improvements to the mother contract, but upward transfer requires independent evidence and approval. Recursive composition must preserve budget, permission, and version boundaries.

![From temporary organization to FIU](../figures/Fig-020-From-Temporary-Intelligence-Organization-to-FIU.png)

*Figure 020 (planned): verified interaction experience and reusable flow intelligence.*

## 12. Bottom-up example: travel laptop matching

Consider a synthetic buyer system A and supplier system B. A requests a laptop costing at most USD 1,000, weighing at most 1.4 kg, and supporting at least nine hours of battery operation under a specified workload. B organizes its catalog using price, mass in grams, and workload-specific battery test records.

Initially A sends a natural-language driver. B interprets “light” ambiguously and returns a 1,700 g laptop. A localizes the mismatch and proposes a typed mass constraint. The parties qualify the mapping `mass_g = 1000 * mass_kg` and test boundary cases at 1,399, 1,400, and 1,401 g. A separate residual arises when a battery claim lacks a workload description. The appropriate repair is an evidence requirement, not a numeric conversion.

The resulting contract supports `max_mass_g`, `max_price_usd`, and `min_battery_hours` with a workload identifier and evidence requirement. Missing battery evidence yields UNKNOWN rather than a failed battery test. A later request can use the typed driver directly, provided the schema, workload, and version remain qualified.

A retains a better calling method; B retains a qualified adapter and response method; Site X retains the mutually accepted mapping and evidence contract. Neither party needs to disclose its full internal tree or commercial decision policy. All values and outcomes in this example are illustrative, not measured results.

## 13. Reference contract and algorithm

The following illustrative descriptor is not a finalized SPEC-005 schema.

```json
{
  "protocol_id": "travel-laptop-matching",
  "version": "0.2.0-candidate",
  "parent_version": "0.1.0",
  "payload_type": "typed_constraints",
  "mapping": {"mass_kg_to_g": "multiply_by_1000"},
  "applicability": {"currency": "USD", "mass_unit": "g"},
  "required_evidence": ["battery_workload", "battery_test_reference"],
  "missing_evidence_status": "UNKNOWN",
  "qualification_status": "CANDIDATE",
  "activation_requires": ["compatibility_tests", "independent_verification", "authorized_acceptance"]
}
```

```python
def interact(seed, context, registry, control):
    contract = registry.find_qualified(seed, context)
    if contract is None:
        contract = control.discover_bounded(seed, context)
    if contract is None or not control.authorized(contract, context):
        return control.defer(seed, reason="no authorized qualified contract")
    echo = control.execute_pinned(contract, seed, context)
    verdict = control.verify_independently(echo, contract, context)
    residual = control.localize_residual(seed, echo, verdict)
    if residual and control.may_propose(residual, context):
        candidate = control.propose_minimal_repair(contract, residual)
        report = control.sandbox_and_test(candidate, context)
        if report.passed and control.accepted_by_affected_parties(candidate):
            registry.publish_version(candidate, report)
    return verdict
```

The pseudocode specifies responsibilities rather than a runnable implementation. Publication must be atomic, and existing interactions remain pinned to their negotiated versions. External side effects require separate authorization and appropriate idempotency or compensation mechanisms.

## 14. Computational economy and qualification

For a fixed evaluation horizon, compare the total costs of the incumbent and candidate contracts, including translation, execution, verification, retries, migration, training, maintenance, and failure recovery. A candidate is economically attractive only if its expected benefit exceeds its lifecycle cost under the required quality and governance constraints.

For a simplified repeated-task case, the break-even condition is

$$N(c_0-c_1)>C_{build}+C_{migration}+C_{maintenance}.$$

Here N is expected qualified reuse count, and c0 and c1 are comparable per-interaction costs including verification and retries. This condition is not sufficient for admission: reliability, compatibility, permissions, and uncertainty remain independent constraints. Costs should be measured in consistent units or reported as a multi-objective vector. Low-frequency or rapidly changing tasks may favor continued exploration rather than protocol specialization.

## 15. Baselines and controlled experiments

Compare fixed natural-language interaction, fixed typed APIs, manually maintained adapters, differential-tree protocol growth, offline learned translation, hybrid growth, and hybrid growth with FIU retention. Hold task distributions, available information, permissions, and verification criteria constant where possible.

| Experiment | Controlled change | Primary measurements |
|---|---|---|
| E1 | Repeated stable tasks | Success, bytes, tokens, latency, total cost |
| E2 | New unit or schema version | Adaptation cost, compatibility errors |
| E3 | New perspective and ambiguous term | Mapping recall, semantic error, recovery |
| E4 | Missing or misleading evidence | False acceptance, UNKNOWN handling |
| E5 | Capability removal or permission revocation | Stale-contract use, unauthorized actions |
| E6 | New participant with different local encoding | Transfer cost, retained utility |
| E7 | Increasing protocol and FIU population | Maintenance cost, reuse, proliferation |

Use disjoint interaction histories and held-out task families, report failed runs, and count all discovery and training costs. Compare at matched task quality rather than message length alone. Include ablations for CPTU, explicit qualification, residual localization, and retention. A fixed typed API may be the strongest baseline for stable tasks.

## 16. Testable hypotheses

- **H25-01:** Under recurring heterogeneous tasks, qualified protocol retention reduces total interaction cost relative to repeated exploration at matched outcome quality.
- **H25-02:** Residual-localized repair requires fewer adaptation resources than full contract reconstruction under localized schema or perspective changes.
- **H25-03:** Explicit qualification of learned mappings reduces false acceptance under distribution shift relative to unqualified model-generated mappings.
- **H25-04:** Three-site retention enables useful cooperation-method transfer without requiring full internal representation sharing.
- **H25-05:** Version pinning, controlled activation, and retirement reduce compatibility failures and maintenance burden relative to unconstrained protocol growth.

These are local paper identifiers to be reconciled with the repository-wide hypothesis registry. Each hypothesis can fail. No experimental results are claimed.

## 17. Limitations and open research residuals

Protocol learning faces semantic drift, correlated or strategically distorted evidence, incompatible incentives, privacy leakage, migration costs, and combinatorial proliferation. Shared agreement does not establish factual truth. A valid schema does not establish semantic equivalence. Authentication does not establish correctness of a response. Successful execution does not justify unrestricted retention.

The stable substrate itself may require human-governed evolution. This paper does not propose autonomous modification of security policy or unrestricted self-generated executable protocols. Existing protocol negotiation, schema evolution, service discovery, multi-agent communication, ontology alignment, emergent communication, and workflow learning provide important comparison points. Their literature and standards require dedicated review before any novelty or priority claim.

Open questions include how to identify the smallest sufficient semantic repair, how to evaluate distributed shared assets under conflicting objectives, how to transfer protocols to new systems with minimal supervision, and when protocol growth should be consolidated rather than extended.

## 18. Conclusion and research relay

Interaction protocols can be investigated as growing intelligence assets rather than exclusively fixed communication prerequisites. DSMEI provides a candidate framework in which independent systems discover qualified interaction, retain useful mappings and methods, and evolve shared contracts under explicit governance. Its objective is not to replace established interfaces, but to extend their participation in outcome-linked method learning.

**Preserve the stable substrate; learn the unresolved interaction; qualify the candidate contract; negotiate shared change; retain verified intelligence; retire what no longer justifies its cost.**

The next research step is to examine the complementary timescales of online differential-tree growth and offline ANN learning.

### Internal research links

- [DSMEI-016 — Three-Site Intelligence Growth](DSMEI-016-In-Situ-Growth-and-Three-Site-Intelligence-Growth.md)
- [DSMEI-020 — Residual-Driven Language Growth](DSMEI-020-Residual-Driven-Language-Growth-and-Low-Cost-Consensus.md)
- [DSMEI-022 — Generalized Structural Calling Drivers](DSMEI-022-Beyond-Prompts-Generalized-Structural-Calling-Drivers.md)
- [DSMEI-023 — Dynamic Calling Path Discovery](DSMEI-023-Dynamic-Calling-Path-Discovery-and-Intelligence-Organization.md)
- [DSMEI-024 — Growing FIU Ecology](DSMEI-024-From-Agentic-Interaction-to-Growing-FIU-Ecology.md)
- [DSMEI-026 — Online Differential Tree Growth and Offline ANN Learning](DSMEI-026-Online-Differential-Tree-Growth-and-Offline-ANN-Learning.md)
- [SPEC-005 — Calling and Echo Envelopes](../specs/SPEC-005-Calling-Envelope-and-Echo-Envelope.md)
- [SPEC-014 — Retention and Ownership](../specs/SPEC-014-Cross-System-Intelligence-Retention-and-Ownership.md)
- [SPEC-015 — Brain Unit and FIU Interaction Protocol](../specs/SPEC-015-Brain-Unit-and-FIU-Interaction-Protocol.md)
- [Interaction Protocol Registry](../registry/INTERACTION-PROTOCOL-REGISTRY.md)
- [Benchmark and Evaluation Protocol](../research/BENCHMARK-AND-EVALUATION-PROTOCOL.md)

Related research lineage: [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence), [Flow Intelligence Units](https://github.com/sizhet/Flow-Intelligence-Units), [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer), and [Node CCC Intelligence Inheritance](https://github.com/sizhet/Node-CCC-Intelligence-Inheritance). These links identify research lineage, not empirical evidence for the hypotheses above. Planned figures and forward references require repository-wide release checking.
