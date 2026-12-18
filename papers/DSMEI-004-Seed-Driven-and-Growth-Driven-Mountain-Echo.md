# DSMEI-004 — Seed-Driven and Growth-Driven Mountain-Echo

*From External Requests to Endogenous Intelligence Interaction and Growing Calling Methods*

**Research series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Proposed architecture and testable research hypotheses

## Abstract

Mountain-Echo interaction need not begin with a human query or a natural-language prompt. An independently growing intelligence system may discover a new capability, encounter a residual, observe a structural delta, or formulate an intention that makes interaction with another system worthwhile. This paper proposes a seed-driven architecture in which such changes become qualified candidates for cross-system calling. It separates seed formation, calling-driver generation, perspective translation, local response, echo integration, and subsequent growth. The architecture preserves existing domain algorithms through minimum necessary refactoring and supports structured calling beyond language prompts. It also distinguishes the generation, execution, and verification of calling methods. The central hypothesis is that qualified endogenous calling can improve the discovery and reuse of complementary intelligence without requiring indiscriminate broadcasting or centralized ownership of local intelligence assets. A synthetic supply-demand example and a controlled evaluation plan are provided. No empirical superiority is claimed.

**Keywords:** Mountain-Echo, Seed, Delta, Residual, Growth-Driven Interaction, Calling Driver, Differential Tree, Method Learning, In-Situ Growth, Control Plane.

## 1. Research Motivation

A conventional search system is commonly activated by an explicit request. A growing intelligence system, however, may encounter reasons to interact before a user formulates a query. A supplier may acquire a new capability; a research unit may discover a counterexample; a planning unit may find that an existing method no longer satisfies a constraint. Each event may expose a useful relationship with intelligence located elsewhere.

The proposed transition is not from passive software to unrestricted autonomous action. It is from exclusively externally initiated requests to a controlled architecture that can also recognize internally arising opportunities for interaction.

Minimal Threshold Evolution (MTE) motivates preserving the existing Mountain-Echo skeleton while extending its trigger conditions and interfaces. Method Evolution and Transfer (MET) is a distinct research direction concerned with method evolution and transfer. Both may contribute to the architecture, but their meanings must not be conflated.

![Seed-to-Calling-Driver Generation](../figures/Fig-004-Seed-to-Calling-Driver-Generation.png)

*Figure 004. Proposed separation of seed formation and calling-driver generation. Planned illustration.*

## 2. Seed, Driver, and Method Are Different Objects

A **Seed** records a reason or opportunity for interaction. It is not necessarily a query, a method, or an instruction to execute an action.

A **Calling Driver** is a qualified representation of an interaction request. It may contain natural language, CCC, a delta, a residual, a structural pattern, a method reference, or a combination of these objects.

A **Localization Method** determines how a receiving system searches or computes within its own perspectives. The caller need not know the receiver's complete internal organization.

| Object | Responsibility | Example |
|---|---|---|
| Seed | Explain why interaction may be useful | New battery capability |
| Calling Driver | Express what response is sought | Capability and compatibility constraints |
| Translation candidate | Map the driver to local perspectives | Runtime, mass, workload |
| Localization method | Determine how to obtain local evidence | Differential-tree dispatch |
| Echo | Return qualified response and evidence | Compatible demand group with uncertainty |
| Growth record | Retain verified learning | Reusable capability-to-demand mapping |

The distinction permits each responsibility to be implemented, evaluated, and evolved independently. It also prevents the mistaken assumption that every observed change must become an external call.

## 3. Sources of Seeds

| Seed class | Origin | Typical interaction purpose |
|---|---|---|
| Request seed | Authorized external request | Obtain information or service |
| Intention seed | Local goal or proposed behavior | Discover complementary capability |
| Delta seed | Change in an object, method, or structure | Find affected relationships |
| Residual seed | Unresolved discrepancy or unmet constraint | Seek evidence or alternative methods |
| Counterexample seed | Failure of an existing rule or method | Refine applicability boundaries |
| Capability seed | Newly available resource or method | Discover qualified demand |
| Confidence seed | Material decline in confidence | Seek independent qualification |
| Opportunity seed | Candidate relationship discovered locally | Evaluate potential cooperation |

These classes may overlap. A new capability may create a delta and expose an opportunity simultaneously. Classification is useful for method dispatch, not a requirement that every seed have exactly one type.

A seed should retain provenance, affected objects, context, uncertainty, and the reason for considering interaction. Its priority should reflect task relevance rather than novelty alone.

## 4. Formal Working Model

Let the local state of system A at time t be X_A(t), including its perspectives, differential trees, method registry, interaction history, and control state. Define a typed structural delta:

    Delta_A(t) = diff(X_A(t), X_A(t-1))

The operator `diff` is domain-specific; it is not necessarily arithmetic subtraction. Let R_A(t) denote unresolved residuals and I_A(t) authorized intentions. Candidate seed formation is represented by:

    S_t = SeedGen(Delta_A(t), R_A(t), I_A(t), H_A(t))

where H_A is qualified historical experience. A policy gate selects a subset Q_t of S_t for calling, deferral, local resolution, or rejection.

For a selected seed s, a calling method m produces:

    D_A = Generate(m, s, X_A(t), constraints)

A receiving system B may translate D_A into multiple local perspective-driver pairs, with applicability conditions and uncertainty. It then evaluates these candidates using local methods. The caller integrates the returned echoes and determines whether to terminate, refine the call, retain an experience, or request a separately authorized action.

This is an interface-level model, not a claim that a universal SeedGen or diff algorithm already exists.

## 5. Seed Qualification and Control Plane

Seed detection should be separated from authorization to communicate. The control plane evaluates relevance, permissions, privacy, expected information value, resource budget, duplicate calls, and potential side effects. It may choose local computation instead of cross-system interaction.

A possible decision criterion is expected task improvement minus communication, computation, and risk costs. Such a score is only a decision aid; hard permission and safety constraints take precedence. Where expected improvement cannot be reliably estimated, bounded exploratory calls or human review may be appropriate.

Recommended seed lifecycle states are `candidate`, `qualified`, `deferred`, `dispatched`, `resolved`, `expired`, and `rejected`. A seed may be revisited when its context changes. Deduplication should consider semantic equivalence, not only exact identifiers.

## 6. Seed-to-Calling-Driver Generation (33A)

The first major intelligence responsibility of DSMEI is to transform a qualified seed into an appropriate calling driver. A residual may require an evidence request, a capability delta may require demand discovery, and an intention may require a search for cooperating units.

Candidate implementations include explicit domain rules, differential-tree method dispatch, existing query-generation algorithms, LLM-assisted generation, and learned structured decoders. Existing algorithms should be adapted through stable interfaces rather than replaced merely to conform to DSMEI.

A calling method should declare its supported seed types, applicability conditions, output schema, estimated cost, validation procedure, and known failure cases. A generated driver must preserve hard constraints and distinguish explicit requirements from inferred preferences. Inferred requirements should carry uncertainty and remain open to correction.

## 7. Generalized Calling Envelope

A proposed minimal example is shown below. Field names are illustrative and subject to the normative specifications.

```json
{
  "seed_id": "S-004-01",
  "seed_type": "capability_delta",
  "intent": "discover_compatible_demand",
  "payload_type": "structured_capability",
  "payload": {"runtime_hours": 12, "mass_kg": 1.3},
  "constraints": {"disclose_customer_identity": false},
  "expected_echo": "qualified_demand_group",
  "budget": {"max_rounds": 2, "max_candidates": 10},
  "provenance": "synthetic_example"
}
```

Production envelopes should additionally support versioned schemas, units, authorization references, expiry, correlation identifiers, and explicit treatment of unknown fields. A method reference is not authorization to execute that method. A receiver must independently validate its permissions and applicable constraints.

## 8. Cross-System Translation and Local Echo (33B)

System A's calling perspectives need not coincide with B's localization perspectives. The Cross-System Perspective Translation Unit (CPTU) is a separable intelligence responsibility that maps calling drivers into candidate local drivers. Its deployment may be in A, B, or an authorized interaction layer.

Small-data and newly emerging regions may benefit from explicit differential-tree dispatch. Historical data may support offline ANN or Transformer learning. A hybrid control plane should select methods based on coverage, uncertainty, applicability, and cost, not sample size alone. Learned outputs require qualification; missing perspectives can cause irreversible downstream omissions unless recovery is supported.

System B's per-node intelligence evaluates candidates in situ and returns qualified echoes. Echoes may report positive evidence, negative evidence, uncertainty, lack of understanding, lack of authorization, or deferred evaluation. Silence must not be interpreted as negative evidence.

## 9. Echo Integration and Adaptive Recalling (33C)

System A integrates echoes by grouping compatible evidence, identifying conflicts, evaluating relevance, and detecting residuals. A further call may alter perspective, granularity, scope, or method. A change in the actual goal requires appropriate authorization rather than silent goal substitution.

![Generalized Calling-Echo and Recalling Loop](../figures/Fig-005-Generalized-Calling-Echo-and-Recalling-Loop.png)

*Figure 005. Proposed iterative interaction architecture. Planned illustration.*

A stopping decision may follow sufficient evidence, exhausted budget, declining expected information value, repeated equivalent responses, or an unresolved permission boundary. A successful search is not equivalent to a successful transaction or verified cooperation outcome.

## 10. Growth-Driven Interaction and Three-Site Growth

A qualified interaction can produce intelligence at three sites:

- **System A:** improved seed qualification, calling methods, echo integration, and demand or capability models.
- **System B:** improved response methods, local perspectives, qualification rules, and evidence organization.
- **A-B relationship:** reusable mappings, interaction protocols, qualified links, and shared or separately retained cooperation methods.

Growth at one site need not require copying all assets from another. In-situ computation and in-situ growth preserve local specialization, subject to interoperability and authorization requirements. Shared assets may be distributed, selectively disclosed, or jointly governed.

The proposed feedback loop is local growth → candidate seed → qualified interaction → verified experience → local or cross-system growth. Not every echo should be retained as knowledge; retention depends on evidence quality, provenance, and ownership rules.

## 11. Method Learning: Generation, Execution, Verification

Calling intelligence should itself become a learning object. Three responsibilities are separated:

1. **Generation:** propose a calling method or adapt an existing one to a seed class.
2. **Execution:** apply the method within a declared budget and collect a trace.
3. **Verification:** evaluate whether the resulting interaction actually improved the authorized task.

A successful trace may be retained as a candidate method, then generalized only after qualification across appropriate cases. Counterexamples should refine applicability conditions or generate new differential-tree branches. Repeated success may support offline distillation into a learned model; learned candidate mappings may also be extracted and verified for explicit retention.

This produces a possible dual-timescale architecture: fast local growth of qualified explicit methods and slower offline learning of implicit mappings. Neither path is assumed to dominate universally.

## 12. Bottom-Up Synthetic Example: Capability-Driven Reverse Calling

Consider a supplier system A and a demand system B. A new laptop design increases measured runtime from 8 to 12 hours while mass remains 1.3 kg. These values are synthetic. B organizes demand by work context, budget, portability, and minimum runtime rather than by supplier product families.

A capability delta creates a candidate seed. The control plane authorizes a limited demand-discovery call. A generates a structured driver containing runtime, mass, and an explicit unknown price. B's CPTU maps the driver to its runtime and portability perspectives, leaving budget qualification unresolved.

| Synthetic demand group | Minimum runtime | Maximum mass | Initial echo |
|---|---:|---:|---|
| Mobile work | 10 h | 1.5 kg | Candidate match; price unknown |
| Field work | 14 h | 2.0 kg | Negative on runtime |
| Light travel | 8 h | 1.2 kg | Negative on mass |

A integrates the echoes and identifies the missing price as a residual. It may resolve that residual locally before recalling B. It should not infer that a sale has occurred or that the mobile-work group will necessarily purchase the product.

If subsequent verified outcomes support the mapping, A may retain a capability-to-demand calling method; B may retain an improved response method. A-B may retain a versioned mapping without exposing individual customer records.

## 13. AI Brain Units and Structural Calling

The same skeleton can be instantiated by AI Brain Units. A verification unit detecting a counterexample may issue a structured residual to method-generation units. A localization unit may request a missing perspective mapping. A planning unit may discover a capability needed to satisfy an unmet constraint.

Natural language is one possible calling medium, not a mandatory intermediate representation. Direct CCC, delta, residual, or method-reference calls may be more appropriate where interfaces are qualified. When a reliable calling path already exists, direct invocation may be preferable to discovery. Mountain-Echo is particularly relevant when the appropriate responder or method is uncertain.

A successful multi-unit path may become a candidate Flow Intelligence Unit (FIU) after verification. Dynamic discovery, execution, and retention should remain distinct, and temporary organizations should release resources when their task ends.

## 14. Reference Execution Skeleton

```text
observe local change or authorized intention
form candidate seeds with provenance
for each seed selected within the local budget:
    qualify seed and check whether local resolution is preferable
    dispatch an applicable calling-generation method
    generate and validate calling driver
    send to authorized candidate systems
    collect typed, qualified echoes within deadline
    integrate evidence and identify residuals
    if further calling is justified and permitted:
        generate a revised seed or driver within remaining budget
    verify outcome against the original authorized objective
    retain only qualified experience under ownership policy
```

This skeleton deliberately leaves domain algorithms open. It does not imply that every seed should be sent to every system or that every interaction should generate a new method.

## 15. Failure Modes and Research Boundaries

| Failure mode | Proposed mitigation |
|---|---|
| Seed explosion | Deduplication, priority queues, budgets, expiry |
| Unproductive recursive calls | Correlation IDs, cycle detection, stopping rules |
| Incorrect inferred intention | Explicit uncertainty, clarification, constraint preservation |
| Translation-induced omission | Candidate recall evaluation and recovery calls |
| Strategic or unreliable echo | Provenance, independent evidence, calibrated qualification |
| Stale methods or perspectives | Version checks and local requalification |
| Privacy leakage | Minimum necessary disclosure and local computation |
| False learning from successful-looking echoes | Outcome verification and negative-case retention |

The architecture does not establish logarithmic search complexity or guaranteed cost savings. Broad discovery can become expensive, particularly when many systems have incompatible perspectives. Any comparative advantage must be measured against appropriate baselines, including direct invocation and existing event-driven systems.

## 16. Testable Hypotheses and Controlled Experiments

| Hypothesis | Controlled comparison | Primary measurements |
|---|---|---|
| H-004-1: Qualified endogenous seeds improve discovery | External-request-only vs. qualified growth-driven calls | Verified opportunities, false calls, total cost |
| H-004-2: Separating seed and driver improves adaptation | Fixed query generator vs. independently dispatched methods | Constraint preservation, adaptation effort |
| H-004-3: Residual-driven recalling improves task completion | Single round vs. bounded adaptive rounds | Completion, additional cost, unresolved residuals |
| H-004-4: Verified retention improves repeated interactions | No retention vs. qualified method retention | Reuse, latency, held-out success |
| H-004-5: Structured calls can reduce unnecessary conversion | Prompt-only vs. qualified structured interface | Tokens, latency, semantic errors, task success |

Use reproducible synthetic datasets first, then authorized domain data. Hold objectives, candidate populations, permissions, and total resource budgets comparable. Split historical data chronologically when evaluating adaptation to growth. Report failures, confidence intervals where appropriate, and overhead introduced by qualification and orchestration. Include event-driven rule systems and fixed workflows as baselines, rather than attributing all improvements to Mountain-Echo itself.

## 17. Open Residuals and Relay Directions

Important unresolved questions include how to discover useful seed types automatically, how to estimate the value of interaction before calling, how to prevent correlated seed cascades, and how to qualify transfer of calling methods across different systems. Another research direction is whether repeated interactions can produce new shared vocabulary or protocols, rather than merely reuse existing ones.

The distinction between ordinary event-driven automation and growing intelligence should be evaluated through evidence of method adaptation, verified retention, and improved future task performance. Endogenous triggering alone is not sufficient evidence of learning or autonomy.

## 18. Conclusion

Seed-driven Mountain-Echo extends the interaction skeleton without requiring replacement of existing domain algorithms. Growth-driven interaction adds the possibility that local changes and unresolved problems become qualified reasons to discover complementary intelligence. The central engineering contribution proposed here is the separation of seed formation, calling-driver generation, cross-system translation, response, integration, and verified growth.

**Local growth may create reasons to interact; qualified interaction may create opportunities for further growth.** This is a research hypothesis and an architectural direction, not an established guarantee of self-evolving intelligence.

## Related Repository Assets

The following are planned or existing repository-relative assets; their presence should be checked before release.

- [DSMEI-003 — Independent Growing Intelligence Systems](DSMEI-003-Independent-Growing-Intelligence-Systems.md)
- [DSMEI-005 — Generalized Calling-Echo and Recalling Architecture](DSMEI-005-Generalized-Calling-Echo-and-Recalling-Architecture.md)
- [DSMEI-006 — Seed-to-Calling-Driver Generation](DSMEI-006-Seed-to-Calling-Driver-Generation.md)
- [SPEC-003 — Seed, Delta and Residual Interface](../specs/SPEC-003-Seed-Delta-and-Residual-Interface.md)
- [SPEC-004 — Generalized Calling Driver Schema](../specs/SPEC-004-Generalized-Calling-Driver-Schema.md)
- [SPEC-018 — Permissions, Budgets, Trust and Controlled Proliferation](../specs/SPEC-018-Permissions-Budgets-Trust-and-Controlled-Proliferation.md)
- [EX-018 — Delta and Residual Driven Brain Unit Mountain-Echo](../examples/EX-018-Delta-and-Residual-Driven-Brain-Unit-Mountain-Echo.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)

Related technical traditions for subsequent literature review include event-driven architectures, active learning, service discovery, multi-agent coordination, and adaptive workflow systems. This paper does not assert novelty over those traditions without a dedicated literature comparison.
