# DSMEI-006 — Seed-to-Calling-Driver Generation

## From Endogenous Intelligence Seeds to Qualified Cross-System Calling Methods

**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Research proposal and reference architecture; empirical validation pending

## Abstract

Dual-System Mountain-Echo Intelligence (DSMEI) extends Mountain-Echo search into interaction between independently organized and growing intelligence systems. This paper isolates the first major intelligence responsibility (33A): transforming a seed originating in a calling system into a qualified calling driver. A seed may arise from an external request, behavioral intention, structural delta, unresolved residual, counterexample, newly acquired capability, or an opportunity discovered during local growth. It need not be a query, and its representation need not correspond to the localization perspectives of the receiving system. Calling-driver generation is therefore proposed as an independently learnable secondary intelligence structure, with explicit method generation, execution, verification, and retention responsibilities. The architecture supports existing algorithms through minimal refactoring, explicit differential-tree methods, learned models, and LLM-assisted generation. It distinguishes caller-side intent formation from cross-system perspective translation, receiver-side echo generation, and subsequent echo integration. A synthetic supply–demand example, reference algorithm, and falsifiable experimental program establish an engineering starting point rather than evidence of demonstrated superiority.

**Keywords:** Mountain-Echo, seed, calling driver, method learning, residual, delta, structural intelligence, in-situ growth, CPTU, FIU

## 1. Research position

The original dual-system proposal identifies three research openings:

- **33A:** seed-to-calling-driver generation;
- **33B:** cross-perspective localization and per-node echo intelligence;
- **33C:** echo integration and adaptive re-calling.

The present paper concentrates on 33A. It inherits the interaction architecture of [DSMEI-005](DSMEI-005-Generalized-Calling-Echo-and-Recalling-Architecture.md) and the endogenous seed model of [DSMEI-004](DSMEI-004-Seed-Driven-and-Growth-Driven-Mountain-Echo.md).

The central proposition is that a system may know why it needs interaction without knowing how to formulate that interaction. Learning the transformation between these two states is a distinct intelligence responsibility. A successful historical search algorithm may already contain part of this intelligence implicitly; DSMEI seeks to expose, qualify, and reuse it rather than replace it.

## 2. Seed, driver, and localization method

| Object | Responsibility | Illustrative representation |
|---|---|---|
| Seed | Express why interaction may be useful | Capability delta, residual, intention |
| Calling driver | Express what is to be communicated or requested | Typed CCC, constraints, language, method reference |
| Translated driver | Express the request in a qualified receiving perspective | Receiver-local predicate or structural pattern |
| Localization method | Determine how candidate nodes or groups are located | Index lookup, differential-tree traversal, learned retrieval |
| Echo | Report qualified response, evidence, or residual | Candidate reference, status, uncertainty |

A seed can generate several drivers; several seeds may support a single driver. Neither relation is necessarily one-to-one. A driver is not necessarily executable at the receiving system without translation. Conversely, an already qualified driver may require no additional translation.

This separation prevents the caller's interpretation of a need from being silently equated with the receiver's internal organization.

## 3. Seed origins and qualification

| Seed family | Example | Qualification question |
|---|---|---|
| External request | Find a compatible component | Is the requested outcome sufficiently specified? |
| Behavioral intention | Explore a new partnership | Is the proposed interaction authorized? |
| Structural delta | A product acquires a new capability | Does the change affect external relevance? |
| Residual | No method meets an error bound | Can external intelligence plausibly resolve it? |
| Counterexample | A retained mapping fails | Is the failure reproducible and contextualized? |
| Capability growth | A new local method becomes available | Is its applicability established? |
| Confidence change | Evidence invalidates a prior belief | Is re-evaluation warranted? |
| Opportunity | Two local patterns suggest a new relation | Is exploration worth its cost? |

Seed qualification precedes driver generation. It may reject, defer, merge, split, or accept a seed. A local resolution should be preferred when it is qualified and cheaper than external interaction. Not every local change warrants a call.

A seed record should carry identity, provenance, subject, intent, relevant delta or residual, context, authorization, priority, and expiration where applicable. Sensitive evidence can remain local behind a reference.

## 4. Reference architecture

![Seed-to-Calling-Driver Generation](../figures/Fig-004-Seed-to-Calling-Driver-Generation.png)

*Figure 4 (planned): independent generation, qualification, and learning of calling drivers.*

The proposed 33A structure contains six logical responsibilities:

1. Seed interpretation and qualification.
2. Historical method retrieval and applicability assessment.
3. Candidate calling-method generation or adaptation.
4. Driver construction and local validation.
5. Controlled dispatch through the calling interface.
6. Outcome-linked verification and method retention.

These are logical responsibilities, not a mandatory six-service deployment. An existing algorithm may satisfy several responsibilities; a difficult responsibility may itself require multiple intelligence units.

The calling system retains its own control plane. The receiving system retains authority over acceptance, translation, local execution, and disclosure. A caller-side validation result cannot override receiver-side permissions.

## 5. Formal model

Let a calling system A hold local intelligence assets H_A, method registry M_A, and control policy K_A. Let s_t be a qualified seed and c_t the interaction context at time t.

A generation method g proposes a finite candidate set:

$$D_t = g(s_t,c_t,H_A;M_A).$$

Each candidate d has a payload, intended outcome, constraints, applicability assumptions, provenance, and an estimated cost. A qualification function Q_A(d,s_t,c_t,K_A) determines whether it is admissible. Hard policy violations cannot be compensated by a high relevance score.

Among admissible candidates, a control method may choose a subset maximizing estimated utility under a budget:

$$D_t^* = \arg\max_{S\subseteq D_t} \widehat{U}(S\mid s_t,c_t) \quad \text{subject to}\quad \widehat{C}(S)\le B_t.$$

This is an abstract decision objective, not a claim that exhaustive subset optimization is practical. Greedy selection, bounded beam search, direct rules, or a learned dispatch method may implement it. If no candidate qualifies, the result is a deferred or unresolved seed, not a fabricated driver.

Actual interaction outcomes later supply evidence about the generation method. Estimated utility and observed utility must remain distinguishable.

## 6. Generalized calling-driver representations

Natural language is one driver representation, not the universal internal interface. Candidate types include:

- Language requests and structured intent records.
- CCC (using the established SI representation), delta and residual objects.
- UTN references and typed capability requirements.
- SQL predicates, structural patterns, event sequences and task graphs.
- Constraint sets, scoring trees and confidence distributions.
- Method references, candidate methods and FIU references.

A driver may combine representations. For example, a typed constraint set can carry hard requirements while a language field explains the unresolved intent. A receiver should not be required to interpret unsupported payload types. Capability negotiation or a qualified adapter can resolve incompatibility.

The following illustrative record is not a normative wire schema; the formal interface is reserved for SPEC-004 and SPEC-005.

```json
{
  "driver_id": "D-101",
  "seed_ref": "S-101",
  "intent": "discover compatible demand",
  "payload_type": "typed_constraints",
  "payload": {"capability": "portable_computing", "battery_hours_min": 12},
  "perspective_hints": ["mobility", "runtime"],
  "hard_constraints": ["authorized_catalog_only"],
  "expected_echo": ["qualification", "evidence", "residual"],
  "budget": {"max_groups": 4, "max_rounds": 2},
  "method_ref": "M-33A-01@0.1.0"
}
```

Perspective hints are proposals rather than assertions about the receiver's actual perspectives. Units, measurement conditions, and evidence requirements must accompany numerical constraints where they affect meaning.

## 7. Boundary with CPTU and downstream intelligence

The Cross-System Perspective Translation Unit (CPTU) translates or adapts a driver into one or more receiver-qualified localization perspectives and local drivers. Its responsibility is developed in [DSMEI-007](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md).

33A owns the calling intent and its faithful expression. CPTU owns cross-perspective adaptation. Receiver nodes own local evidence and response qualification. 33C owns integration, decision support, and adaptive re-calling.

CPTU may reside at A, B, or a mutually authorized interface. Physical placement does not erase logical boundaries. When A has a validated mapping to B, generation and translation may execute in a fused implementation, provided their provenance and failure modes remain distinguishable.

A translation failure must not automatically be labeled a seed-generation failure. Likewise, a valid driver can produce no useful echo because the target lacks relevant assets. Method-learning credit assignment should distinguish these cases.

## 8. Explicit methods and differential-tree organization

A small-data implementation can organize generation methods in a differential tree indexed by qualified seed properties: intent, delta type, target capability, available evidence, and context. The tree stores or references methods, not merely historical answers.

A root method may generate a generic capability request. A child method can add a domain-specific constraint when a discriminating condition is established. A further child may adapt the driver for a validated target interface. Inheritance is conditional; a child must not inherit permissions or unsupported assumptions automatically.

A counterexample can motivate a localized branch, revision, or rollback. New branches should be retained only when their incremental benefit and applicability justify maintenance. This is a candidate application of Minimal Threshold Evolution (MTE): change the smallest qualified part of the structure when sufficient, rather than rebuild the whole generator.

Method Evolution and Transfer (MET) is distinct: it concerns the evolution and transfer of the generation methods themselves, including qualified adaptation to new contexts.

## 9. LLM-assisted and learned generation

An LLM may interpret an ambiguous seed, propose candidate representations, identify missing constraints, or synthesize a new generation method. A learned classifier may select driver families; a structured decoder may produce typed payloads. Historical verified interactions may support offline training.

These approaches do not remove the need for local qualification. Generated payloads must be checked against schema, authorization, semantic fidelity, and budget. Untrusted content must be treated as data, not as authority to modify control policies. Generated executable methods require sandboxed evaluation and explicit promotion criteria.

A practical hybrid architecture uses direct methods for familiar cases, bounded model-assisted generation for unresolved cases, and local differential-tree growth for newly verified distinctions. Periodic offline learning can consolidate sufficiently representative experience. No particular model family is presumed superior.

## 10. Method learning: generation, execution, verification

The learning object is the reusable transformation from a seed class and context to a driver or driver-generation procedure, not merely a successful output string.

| Stage | Input | Output |
|---|---|---|
| Method generation | Seed, residual, historical methods | Candidate generation method |
| Method execution | Qualified seed and candidate method | Candidate driver set |
| Local verification | Driver, seed, policy | Admissibility and fidelity evidence |
| Interaction verification | Echoes, downstream outcome, cost | Contextual effectiveness evidence |
| Retention | Evidence and applicability boundaries | Versioned method or unresolved residual |

A method registry should retain identity, version, applicability, input/output types, dependencies, evidence, cost, failure modes, and rollback reference. Promotion from candidate to qualified method is an explicit transition. Successful interaction alone is insufficient if it depended on an unrelated downstream correction or violated constraints.

Method selection, composition, and even the allocation of generation responsibilities may become learning objects at higher levels. This is an open research direction, not an implemented autonomous capability.

## 11. Bottom-up example: a capability delta

Consider two synthetic systems. A is a supplier with a product capability tree; B is a demand organization with a task-requirement tree. A's product runtime improves from 8 to 12 hours under a specified test condition. A local delta detector produces a seed: discover newly relevant demand without broadcasting the entire catalog.

A retrieves a previously qualified capability-delta generation method. It produces a driver containing the changed capability, test condition, availability reference, and requested demand qualification. The driver does not assert that B uses a battery-runtime perspective.

CPTU maps the request to candidate B perspectives such as field-shift duration and access to charging. B executes local methods and returns synthetic echoes:

| Demand group | Local requirement | Echo |
|---|---|---|
| B1 | 10-hour shift, comparable workload | Candidate; compatibility check required |
| B2 | 14-hour continuous operation | Negative under current evidence |
| B3 | Outdoor workload, unknown power draw | Unknown; workload evidence requested |

A may re-call with a workload-specific driver for B3, or defer if the cost exceeds the opportunity. It must not relax a hard requirement merely to obtain a positive echo. The example illustrates driver generation and residual-driven adaptation; it does not establish product suitability or measured efficiency.

A controlled comparison can hold B's localization and echo methods fixed while varying only A's generator. This isolates the contribution of 33A more effectively than comparing entire heterogeneous systems.

## 12. Reference algorithm

```python
def generate_calling_drivers(seed, context, registry, control):
    if not control.qualify_seed(seed, context):
        return Deferred(seed.id, reason="seed_not_qualified")
    methods = registry.retrieve_applicable(seed, context)
    if not methods or control.requires_exploration(seed, methods):
        methods = methods + control.propose_bounded_methods(seed, context)
    candidates = []
    for method in control.limit_methods(methods):
        for driver in control.execute_bounded(method, seed, context):
            result = control.validate_driver(driver, seed, context)
            control.record_candidate(method, driver, result)
            if result.admissible:
                candidates.append((driver, method, result))
    selected = control.select_within_budget(candidates)
    if not selected:
        return Deferred(seed.id, reason="no_admissible_driver")
    return selected
```

The pseudocode is architectural and unexecuted. Dispatch, echo integration, and outcome verification occur outside this function. A production implementation must account for generation costs, timeouts, duplicate calls, concurrency, schema versions, and policy changes. Verification must link delayed outcomes to the original seed, driver, method version, and downstream execution trace.

## 13. In-situ growth and cross-system retention

33A grows primarily at the caller: seed classifiers, generation methods, target-interface knowledge, and historical qualifications can remain local. B grows its own response methods. Mutually authorized interaction history may support shared mappings or protocols.

This three-site organization does not require a centralized training corpus. Shared retention requires explicit ownership and disclosure policies. A's private intent or B's private evidence should not become a shared asset merely because an interaction succeeded.

A retained driver-generation method may later be encapsulated as an FIU component when its responsibilities, interfaces, evidence, and lifecycle are sufficiently stable. The transition from exploratory interaction to reusable FIU is conditional on verification, not automatic.

## 14. Failure modes and control

| Failure mode | Mitigation |
|---|---|
| Intent distortion | Compare driver semantics with the original seed |
| Premature perspective commitment | Preserve alternatives and explicit uncertainty |
| Over-broad calling | Bound scope and prefer qualified direct paths |
| Over-specific calling | Test coverage and permit controlled recovery |
| Unauthorized disclosure | Minimize payload; enforce both control planes |
| False credit assignment | Separate generation, translation, and echo evidence |
| Stale method reuse | Check version, context, drift and applicability |
| Recursive proliferation | Bound rounds, costs, depth and repeated seeds |
| Reward gaming | Evaluate actual outcomes, not echo volume alone |

Silence, rejection, unknown status, and negative evidence are distinct. A generator must not learn that all unanswered calls were semantically invalid. Conversely, a large number of echoes is not evidence that the driver was effective.

## 15. Testable hypotheses and evaluation

The following local hypotheses are proposed for 33A; identifiers are paper-local and do not replace the repository-wide hypothesis registry.

| ID | Hypothesis | Falsification condition |
|---|---|---|
| 006-H1 | Explicit seed/driver separation improves adaptation to novel seed types | No improvement over direct generation under matched budgets |
| 006-H2 | Qualified method reuse reduces repeated generation cost | Savings disappear after maintenance and validation costs |
| 006-H3 | Residual-driven tree growth improves long-tail coverage | Held-out residual resolution fails to improve or regression increases |
| 006-H4 | Typed drivers reduce avoidable representation conversion | End-to-end cost or fidelity is no better than language baseline |
| 006-H5 | Outcome-linked verification improves generation-method selection | No improvement on temporally held-out interactions |

Compare direct query templates, language-only LLM generation, explicit rule/tree methods, learned generation, and hybrid dispatch. Give all baselines equivalent available information and permissions. Freeze downstream components for the first experiment, then repeat with independently evolving receiver perspectives.

Measure intent fidelity, valid-driver rate, relevant candidate coverage, false exclusion, end-to-end task success, generation and interaction cost, number of rounds, unauthorized disclosure attempts, reuse rate, and adaptation cost. Report uncertainty, failures, and maintenance overhead. Use temporal or grouped splits to avoid leakage from repeated seed families. Include no-call and direct-call baselines where appropriate.

Ablate seed qualification, method retrieval, typed payloads, residual branching, and outcome feedback separately. Predefine success thresholds and resource budgets before evaluation. Synthetic examples establish testability, not external validity.

## 16. MVP and open research

The first MVP can use a small typed seed registry, deterministic templates, a differential-tree method dispatcher, a schema validator, and a simulated receiving system. Add an LLM generator only after the deterministic baseline and evidence trace are functioning. The next phase can introduce heterogeneous perspectives, learned selection, and offline consolidation.

Open questions include how to represent ambiguous intent without premature commitment, how to learn the appropriate granularity of a call, how to estimate the value of exploration, how to distinguish generator failures from translation failures, and how to transfer a generation method without transferring private history.

A further research opening is the autonomous discovery of new driver types and generation responsibilities. Such discoveries require controlled experimentation, compatibility management, and evidence of incremental utility before retention.

## 17. Conclusion

Seed-to-calling-driver generation is proposed as an independently growing intelligence responsibility between local intelligence and cross-system interaction. Its purpose is not to replace established query, recommendation, planning, or retrieval algorithms, but to provide a qualified structural interface through which they can participate in method learning and coordinated intelligence.

**A seed expresses a reason to interact; a calling driver expresses a qualified way to initiate that interaction. Learning the transformation is itself an intelligence responsibility.**

Stable responsibility boundaries, open methods, local growth, and outcome-linked verification provide a practical starting point for DSMEI. The comparative advantages remain hypotheses until controlled experiments establish their conditions and limits.

## Related repository assets

- [DSMEI-001 — Dual-System Mountain-Echo Intelligence](DSMEI-001-Dual-System-Mountain-Echo-Intelligence.md)
- [DSMEI-003 — Independent Growing Intelligence Systems](DSMEI-003-Independent-Growing-Intelligence-Systems.md)
- [DSMEI-007 — Cross-System Perspective Translation Intelligence](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md)
- [SPEC-003 — Seed, Delta, and Residual Interface](../specs/SPEC-003-Seed-Delta-and-Residual-Interface.md)
- [SPEC-004 — Generalized Calling Driver Schema](../specs/SPEC-004-Generalized-Calling-Driver-Schema.md)
- [SPEC-017 — Method Learning, Distillation, and Versioning](../specs/SPEC-017-Method-Learning-Distillation-and-Versioning.md)
- [EX-018 — Delta and Residual Driven Brain Unit Mountain-Echo](../examples/EX-018-Delta-and-Residual-Driven-Brain-Unit-Mountain-Echo.md)

Planned assets are forward references and may not yet exist in the repository. Related-work comparisons and empirical claims require separate literature review and validation.
