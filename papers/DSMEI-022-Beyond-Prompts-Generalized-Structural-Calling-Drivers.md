# DSMEI-022 — Beyond Prompts: Generalized Structural Calling Drivers

*Typed Intelligence Interaction, Qualified Driver Selection, and Growing Calling Methods*

**Author:** Sizhe Tan  
**Version:** v0.1.0  
**Status:** Research proposal and candidate engineering architecture; not empirically validated.

## Abstract

Natural-language prompts provide a flexible interface for interaction among humans, language models, and artificial agents. They need not, however, be the exclusive medium of interaction among independently growing intelligence systems. Dual-System Mountain-Echo Intelligence (DSMEI) proposes a generalized Calling Driver as a qualified representation of an intelligence request. Such a driver may contain language, CCC, structural deltas, residuals, method references, constraints, event sequences, or combinations of these objects. The receiving system interprets the request relative to its own localization perspectives, capabilities, permissions, and evidence requirements. This paper separates seed formation, driver generation, perspective translation, local execution, and echo integration. It proposes a typed interface, an adaptive driver-selection method, and a lifecycle through which successful calling methods may be retained and evolved. The central hypothesis is that qualified structural calling can reduce avoidable representation conversion and improve reusable coordination without sacrificing the flexibility of language-mediated exploration. These advantages are conditional and require controlled evaluation.

**Keywords:** Mountain-Echo, Calling Driver, CCC, Delta, Residual, Brain Unit, CPTU, Method Learning, Intelligence Locality, FIU, MTE.

## 1. Motivation: Beyond an Exclusive Prompt Interface

A language model can interpret a request, translate unfamiliar terminology, propose a method, and explain an outcome. These capabilities make language an important interface for intelligence interaction. Yet a numerical solver receiving a typed matrix, a localization unit receiving a qualified structural descriptor, or a method registry receiving a versioned method reference may not benefit from converting its input into prose and reconstructing the original structure afterward.

The research question is not whether prompts should disappear. It is whether independently growing Brain Units can select and evolve the most appropriate calling representation for a particular intelligence responsibility.

A prompt is one implementation of a Calling Driver, not its definition. Structured messages themselves are not novel: typed APIs, remote procedure calls, agent messaging, database queries, and tool interfaces already provide important precedents. DSMEI investigates their integration into an outcome-linked, growing interaction architecture rather than claiming to invent structured communication.

## 2. Seed, Driver, and Method Are Distinct

A Seed expresses a reason for interaction: a demand, a new observation, a counterexample, an unresolved residual, or a capability gap. A Calling Driver expresses a candidate request that another system can interpret. A localization or execution method determines how that request is processed.

For example, a failed market-pattern match may generate a residual seed. One driver may contain an event sequence and an anchor-relative discrepancy; another may request a method capable of handling missing events. Neither driver specifies that the receiver must use a particular search algorithm unless that constraint is explicitly qualified.

Let

$$D_t \in G_A(s_t,H_A,K_A),$$

where $s_t$ is the seed, $H_A$ is the authorized historical experience, $K_A$ is the local capability and control context, and $G_A$ generates candidate drivers. Candidate generation is not execution authorization. Multiple representations may be generated for the same seed.

## 3. Generalized Driver Type Registry

The following is an extensible candidate taxonomy, not a closed universal ontology. Several entries are payload families rather than mutually exclusive wire types.

| Family | Candidate payload | Typical responsibility |
|---|---|---|
| Language | Text, phrase, prompt | Novel intent and semantic exploration |
| CCC | Qualified CCC descriptor | Structural comparison and localization |
| Delta | Baseline reference and change | Incremental computation |
| Residual | Unresolved discrepancy and evidence | Repair or method discovery |
| UTN reference | Typed, scoped identity reference | Entity or capability resolution |
| Query | SQL or restricted query representation | Data-local retrieval and computation |
| Method reference | Method ID, version, input contract | Direct qualified invocation |
| Method candidate | Proposed method and validation plan | Method-generation collaboration |
| Task graph | Dependencies and desired outputs | Coordinated execution |
| Constraint set | Bounds, predicates, priorities | Feasibility and qualification |
| Structural pattern | Graph, shape, or relational descriptor | Structural search |
| Event sequence | Ordered or partially ordered events | Temporal localization |
| Scoring tree | Criteria, weights, uncertainty references | Multi-perspective evaluation |
| Confidence representation | Calibrated estimates or intervals | Uncertainty-aware decision support |
| FIU reference | Versioned flow-intelligence interface | Reusable method composition |

The registry should specify schema versions, semantics, units where applicable, supported operations, validation requirements, and compatible adapters. CCC and UTN retain their meanings in the wider Structural Intelligence research program; this paper does not redefine them. A receiver must not assume that a familiar type name guarantees compatible semantics.

## 4. Composite Drivers and Open Interfaces

A request may combine a natural-language objective, a structural pattern, a constraint set, and an expected evidence contract. Composition should preserve the role of each component rather than flatten all components into an opaque prompt.

A candidate driver model is

$$D=(id, v, s, i, P, C, Q, B, E),$$

where $id$ and $v$ identify the driver and schema version, $s$ references the seed, $i$ specifies intent, $P$ is a typed payload collection, $C$ contains context and constraints, $Q$ contains qualification requirements, $B$ specifies resource limits, and $E$ specifies the expected echo contract.

This is a functional projection of the Calling Driver, not a replacement for the complete Calling Envelope in SPEC-005. Authentication, routing, authorization, and transport metadata belong to the enclosing protocol as appropriate.

```json
{
  "driver_id": "drv-022-001",
  "schema_version": "0.1.0",
  "seed_ref": "residual-017",
  "intent": "discover_qualified_method",
  "payloads": [
    {"type": "residual", "ref": "residual-017", "version": "1"},
    {"type": "event_sequence", "ref": "pattern-04", "version": "2"},
    {"type": "language", "value": "Handle an optional missing event."}
  ],
  "context": {"domain": "synthetic_time_series"},
  "constraints": {"read_only": true, "max_candidates": 3},
  "qualification": {"require_counterexample_test": true},
  "budget": {"max_calls": 5},
  "expected_echo": {"require": ["status", "evidence", "residual", "cost"]}
}
```

References are illustrative and require authorized resolution. A payload cannot grant itself permission, and an embedded query or method candidate must not be executed merely because it is syntactically valid.

## 5. Cross-System Perspective Translation

System A and System B may organize their intelligence using different perspectives. Structural calling does not eliminate this mismatch. A typed representation may still require translation of units, scope, granularity, identity, or operational meaning.

The Cross-System Perspective Translation Unit (CPTU) produces candidate receiver-side perspectives and drivers:

$$T_{A\rightarrow B}(D,C)=\{(p_j,d_j,w_j,u_j)\}_{j=1}^{k},$$

where $p_j$ is a receiver perspective, $d_j$ a candidate local driver, $w_j$ a qualification score, and $u_j$ an uncertainty descriptor. Scores must not be interpreted as calibrated probabilities without validation.

CPTU may use explicit mappings, differential-tree dispatch, ANN inference, Transformer-based translation, or LLM-assisted interpretation. The selected method should reflect available evidence, distribution shift, cost, and task risk. An exact qualified mapping can remain preferable even when large training datasets exist.

Translation may occur at the caller, receiver, or an authorized interaction layer. No universal placement is assumed.

## 6. Direct Calling and Mountain-Echo Discovery

**Direct Calling When Qualified; Mountain-Echo When Uncertain.**

When the receiver, method version, input contract, permissions, and applicability are known and current, a direct call may avoid discovery overhead. When capability, perspective, method, or destination remains uncertain, Mountain-Echo can discover candidate responses through bounded localization.

A method reference is not automatically a qualified direct call. Its applicability may have expired, its version may be incompatible, or the current input may be outside its validated scope. Such residuals can trigger requalification or discovery.

Discovery should use capability registries, differential trees, grouping, and low-cost exclusion where appropriate. Broadcasting to every Brain Unit is neither required nor presumed efficient. Unknown and unauthorized responses must not be interpreted as negative evidence of capability.

## 7. Driver Selection as Method Learning

Let $\mathcal D(s)$ denote the candidate drivers for a seed. Define a feasible set using schema validity, authorization, semantic compatibility, risk limits, and minimum evidence requirements. Within this set, a candidate policy may minimize

$$J(d)=C_{gen}+C_{trans}+C_{loc}+C_{exec}+C_{verify}+C_{retry}+\lambda L(d),$$

where the terms represent generation, translation, localization, execution, verification, and expected retry costs, and $L$ represents estimated task loss. Costs must be normalized or expressed in compatible units; $\lambda$ is a task-specific tradeoff parameter. Hard safety and authorization constraints are not tradable against cost.

A short structural driver may be expensive to translate. A long prompt may be cheaper for an unfamiliar task. A cached direct invocation may be optimal for a stable recurring task. The policy should learn these conditional distinctions rather than impose a universal preference for any representation.

The outcome of a driver includes downstream task success, not merely syntactic acceptance or semantic similarity. Historical selection data may be biased by earlier dispatch policies; controlled exploration and held-out evaluation are needed before generalization.

## 8. Echo Contracts and Residual Localization

A receiver should return an echo appropriate to the request and its authority. Candidate statuses include POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED, and DEFERRED. A transport failure or silence is recorded separately.

An echo may include evidence references, uncertainty, cost, provenance, and suggested corrections. It must not expose private assets simply to make the response more detailed. Echo ranking is not equivalent to truth qualification.

The caller's 33C responsibility distinguishes at least the following residual sources: invalid schema, unresolved reference, incompatible semantics, inappropriate granularity, missing capability, insufficient evidence, stale method version, and exhausted budget. Different residuals require different repairs. A missing capability should not automatically be treated as a language misunderstanding.

Adaptive recalling may change payload family, perspective, granularity, scope, evidence requirement, or objective within authorized bounds. A new objective requires explicit qualification rather than silent relaxation of constraints.

## 9. In-Situ Computation and Intelligence Locality

A driver should preferentially activate qualified local intelligence rather than transport entire datasets, method libraries, or internal representations. A reference to a local method can be sufficient if its inputs and evidence contract are understood.

However, locality is not a guarantee of privacy, correctness, or economy. Reference resolution can leak information, repeated queries can reveal sensitive properties, and remote computation can introduce latency. Centralized or hybrid execution remains a legitimate candidate when permitted and justified.

The placement of driver generation, translation, and execution is itself a method-learning problem. Local retention of successful mappings should respect ownership and retention policy.

## 10. Growing Calling Protocols

A possible progression is:

| Stage | Capability |
|---|---|
| G0 | Language-mediated exploration with manually defined interfaces |
| G1 | Candidate structured conversion assisted by an LLM |
| G2 | Retention of verified perspective and payload mappings |
| G3 | Stable typed calling and echo contracts |
| G4 | Low-cost direct invocation of qualified recurring paths |
| G5 | Controlled co-evolution of protocol, method, and responsibility |

These are capability stages, not a mandatory sequence. Language remains useful for novel residuals and explanation. Structural interfaces may be retained alongside language rather than replacing it.

MTE (Minimal Threshold Evolution) motivates introducing the smallest justified structural change. MET (Method Evolution and Transfer) addresses the evolution and transfer of methods. They are distinct research concepts. A candidate protocol change should be versioned, tested against counterexamples, and reversible when possible.

## 11. Three-Site Intelligence Growth and FIU

Successful interaction may produce local calling methods at A, local response methods at B, and compatible cross-system mappings or protocols at the logical interaction site X. The third site need not be a physical central service.

Repeated successful driver sequences may become candidates for FIU (Flow Intelligence Unit) distillation. Retention requires more than repetition: applicability, dependency versions, evidence, failure behavior, resource limits, and ownership must be documented. A distilled FIU can expose a new typed interface while preserving a fallback path for unresolved residuals.

This connects driver learning to the organizational learning described in DSMEI-014 and the dynamic path discovery developed in DSMEI-023.

## 12. Bottom-Up Laboratory: Optional Event Matching

Consider a synthetic event-pattern task with target sequence Peak–Valley–Peak. The caller observes a candidate sequence Peak–Peak and an unresolved missing-event residual. A language-only request asks for a suitable matching method. A structural request supplies the target sequence, observed sequence, residual type, and constraints. A composite request adds language explaining that the missing event may be optional only under a specified test condition.

The receiver has three candidate methods: exact sequence matching, optional-event matching, and an anchor-relative geometric check. The exact method rejects the observed sequence under its contract; the optional-event method proposes a candidate match; the geometric method supplies independent evidence when its required measurements are available. The caller must not accept the candidate solely because the optional-event method returns a positive echo.

A controlled counterexample uses a sequence with a missing event that is mandatory. A qualified driver must preserve that distinction. If the distinction cannot be represented, the resulting residual motivates a schema or perspective refinement rather than unrestricted relaxation.

The laboratory is synthetic. It does not assert market-prediction effectiveness or measured performance gains.

## 13. Reference Algorithm

The following Python-like pseudocode illustrates responsibility separation. It is not an executable implementation; the named interfaces require concrete adapters and tests.

```python
def interact(seed, context, registry, control):
    candidates = generate_drivers(seed, context)
    feasible = [d for d in candidates
                if control.admit(d) and schema_valid(d)]
    if not feasible:
        return unresolved(seed, "NO_ADMISSIBLE_DRIVER")
    for driver in rank_by_expected_utility(feasible):
        if not control.reserve_call_budget():
            break
        translations = translate_and_qualify(driver, context)
        for local in translations:
            if not control.reserve_execution_budget(local):
                continue
            path = registry.find_current_qualified_path(local)
            if path is None:
                path = bounded_mountain_echo(local, control)
            if path is None or not control.authorize(path, local):
                continue
            echo = execute_in_situ(path, local, control)
            result = verify_outcome(seed, echo, context)
            record_authorized_trace(driver, local, path, echo, result)
            if result.qualified:
                retain_candidate_method_if_permitted(result, control)
                return result
            preserve_residual(result)
    return unresolved(seed, "BUDGET_OR_QUALIFICATION_LIMIT")
```

Production implementations must account for nested discovery and execution costs, cancellation, timeouts, idempotency, authorization changes, and independent verification. Retention creates a candidate for promotion, not an automatic trusted method.

## 14. Controlled Comparisons

| Baseline | Configuration |
|---|---|
| B0 | Language-only interaction with the same available capabilities |
| B1 | Fixed typed interface with manual mapping |
| B2 | Fixed composite language and structural driver |
| B3 | Adaptive driver selection without historical learning |
| B4 | Outcome-linked driver learning with explicit differential-tree retention |
| B5 | Hybrid explicit and learned translation with qualified distillation |

Compare under matched task sets, capabilities, authorization, and resource budgets. Include familiar tasks, novel perspectives, incompatible versions, ambiguous requests, missing evidence, and counterexamples. Report end-to-end success, false qualification, abstention, conversion cost, transmitted bytes, tokens, latency, total computation, retry rounds, and maintenance cost. Report learning curves and held-out performance rather than only training success. Ablate translation, verification, and retention separately. No baseline is assumed inferior in advance.

## 15. Testable Hypotheses

- **H22-01:** For recurring tasks with compatible schemas, qualified structural calling reduces total conversion cost relative to language-only interaction at matched task success. Refuted if savings disappear after adapter and verification costs are included.
- **H22-02:** Composite drivers improve qualification for tasks combining unfamiliar intent and known structural constraints relative to either representation alone. Refuted if the added representation provides no reliable benefit.
- **H22-03:** Residual-specific driver repair reduces repeated failed calls relative to undifferentiated retries under matched budgets. Refuted if recovery or total cost does not improve.
- **H22-04:** Outcome-linked driver selection adapts to new capability or schema versions more effectively than a fixed policy. Refuted if held-out adaptation fails or maintenance overhead outweighs gains.
- **H22-05:** Qualified protocol retention reduces recurring interaction cost without increasing false qualification. Refuted if retained mappings become stale or degrade reliability beyond a predeclared tolerance.

These local identifiers are proposed for reconciliation with the repository-wide hypothesis registry. All hypotheses remain untested.

## 16. Limitations and Open Residuals

Typed interfaces can create schema proliferation, brittle dependencies, and expensive compatibility maintenance. Natural language may remain the more economical interface for rare or poorly understood tasks. Structural representations can conceal ambiguity rather than remove it. A learned translator can introduce silent false pruning. Confidence estimates require calibration; strategic or unreliable echoes require independent evidence. Endogenous calling requires budget, permission, deduplication, and termination controls to avoid runaway interaction.

Open research includes learning when to create a new driver type, discovering equivalent representations, retiring obsolete schemas, evaluating cross-system semantic compatibility, and measuring the lifecycle cost of adapters. Existing work in typed APIs, agent communication, service discovery, semantic interoperability, and emergent communication should be examined in the repository's related-work study. No literature-priority claim is made here.

## 17. Architecture Figure and Repository Connections

![Beyond Prompt-Based Brain Unit Interaction](../figures/Fig-018-Beyond-Prompt-Based-Brain-Unit-Interaction.png)

*Planned Figure 018. Conceptual architecture: seed generation, alternative driver families, qualified translation, direct calling or discovery, local execution, echo verification, and retention. The figure is a forward reference.*

Related planned repository assets:

- [DSMEI-006 — Seed to Calling Driver Generation](DSMEI-006-Seed-to-Calling-Driver-Generation.md)
- [DSMEI-007 — Cross-System Perspective Translation](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md)
- [DSMEI-019 — Language as an In-Situ Intelligence Calling Medium](DSMEI-019-Language-as-an-In-Situ-Intelligence-Calling-Medium.md)
- [DSMEI-021 — Brain Unit Interaction Primitive](DSMEI-021-Mountain-Echo-as-an-AI-Brain-Unit-Interaction-Primitive.md)
- [DSMEI-023 — Dynamic Calling Path Discovery](DSMEI-023-Dynamic-Calling-Path-Discovery-and-Intelligence-Organization.md)
- [SPEC-004 — Generalized Calling Driver Schema](../specs/SPEC-004-Generalized-Calling-Driver-Schema.md)
- [SPEC-005 — Calling Envelope and Echo Envelope](../specs/SPEC-005-Calling-Envelope-and-Echo-Envelope.md)
- [EX-017 — Prompt-Based versus Structural Interaction](../examples/EX-017-Prompt-Based-versus-Structural-Brain-Unit-Interaction.md)
- [Calling Driver Type Registry](../registry/CALLING-DRIVER-TYPE-REGISTRY.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)

## 18. Conclusion

Generalized Calling Drivers provide a candidate interface between independently growing intelligence responsibilities. Their purpose is not to eliminate language but to permit qualified interaction through the representation most appropriate to a task. The proposed architecture separates representation from execution, preserves local intelligence, and makes driver generation, selection, translation, and repair explicit method-learning objects.

The long-term research objective is an ecology in which language-mediated exploration and low-cost structural invocation reinforce one another, and verified interaction experience can generate reusable protocols, calling paths, and FIUs. This remains a research program rather than an established empirical result.

**Use language where interpretation is needed; use structure where compatibility is qualified; verify outcomes regardless of representation; retain only what evidence and authorization justify.**
