# DSMEI-018 — From Pre-Language Interaction to Emergent Language

*Interaction-Driven Semantic Growth, Compositional Calling, and the Emergence of Shared Method Intelligence*

**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Conceptual research paper and proposed experimental architecture; not an empirical result.

## Abstract

Dual-System Mountain-Echo Intelligence investigates interaction between independently organized and growing intelligence systems. Whereas conventional communication architectures often assume an established vocabulary or protocol, this paper treats the formation of that vocabulary or protocol as an intelligence-learning problem in its own right. Two systems may begin with different internal representations, a limited signal channel, observable environmental consequences, and no preassigned shared signal semantics. Repeated calling, response, verification, and adaptive recalling may establish task-qualified signal associations, differentiate ambiguous meanings, and eventually support compositional calls and reusable cooperation methods. We propose a six-stage G0–G5 research model, a three-site retention architecture, explicit method-learning responsibilities, and a controlled laboratory for evaluating emergence, generalization, and inheritance. The proposal is a biomimetic computational hypothesis, not a reconstruction of human linguistic prehistory. Its central question is whether interaction can produce progressively more capable communication intelligence rather than merely consume a predefined language.

**Keywords:** emergent communication, Mountain-Echo, language growth, semantic qualification, in-situ intelligence, differential trees, method learning, compositionality.

## 1. Research motivation

A conventional communication system begins with a specification of messages and their interpretation. Such a specification is useful, but it moves the origin of shared meaning outside the computational problem. DSMEI asks whether part of that specification can itself grow through interaction.

Consider two independently growing systems A and B. A detects a need that it cannot satisfy alone. B possesses relevant local capabilities, but its localization perspectives need not correspond to those of A. A sends a signal; B interprets it using its own available experience and produces an observable response. A evaluates the result and may call again. If the interaction succeeds repeatedly under varying conditions, both systems may retain a qualified association between the signal and its practical use.

The important transition is from an isolated successful event to a reusable interaction method. A signal need not encode the complete intelligence required for a response. It may instead activate intelligence already present at the receiving site.

This research extends [DSMEI-017](DSMEI-017-Human-Interaction-as-a-Biomimetic-Foundation.md) and prepares the study of language-mediated activation in [DSMEI-019](DSMEI-019-Language-as-an-In-Situ-Intelligence-Calling-Medium.md).

## 2. What pre-language means in this laboratory

Pre-language is an operational condition, not an assertion that the participants have no cognition, representation, or communication capacity. The laboratory supplies:

- independent local observations, representations, and action capabilities;
- a finite channel of initially unassigned symbols;
- turn-taking and observable task outcomes;
- a bounded interaction budget and a minimal transport protocol.

It does not supply a shared semantic dictionary, a hidden common concept identifier, or an oracle that translates one system's internal representation into the other's.

A common task environment and feedback mechanism are already substantial prerequisites. They must be documented as inductive biases. A system initialized with a pretrained language model is a separate experimental condition, not evidence of emergence from zero shared semantic knowledge. Likewise, an externally assigned reward may coordinate behavior without establishing human-like understanding.

## 3. Independent representations and interaction dynamics

Let A and B possess local states H_A and H_B, local observation functions, and distinct perspective registries P_A and P_B. At interaction t, A forms a seed s_t from its goal, delta, or residual. Its calling method produces a signal m_t from alphabet Sigma. B chooses a response r_t using m_t and its own observations. An outcome evaluator supplies evidence v_t, which may be incomplete or delayed.

```text
m_t = G_A(s_t, H_A, context_t)
r_t = R_B(m_t, H_B, observation_B,t)
v_t = V(context_t, r_t, observable_outcome_t)
H_A', H_B', X' = QualifiedUpdate(H_A, H_B, X, m_t, r_t, v_t)
```

X denotes cross-system interaction assets, not a mandatory central database. The update function represents separate authorized updates at the three logical sites. It does not imply that either participant can inspect or modify the other's private state.

A signal is qualified only relative to a context, an intended effect, evidence, and a version of the relevant response method. A single successful response is weak evidence; it may reflect chance, environmental cues, or an unrelated policy.

## 4. Six stages of language growth

![Proposed stages of emergent language](../figures/Fig-015-From-Pre-Language-Interaction-to-Emergent-Language.png)

*Figure 15. Planned conceptual illustration; stages are experimental capability levels, not established historical stages.*

| Stage | Candidate capability | Qualification gate |
|---|---|---|
| G0 | Pre-language interaction | Observable calling and response under a bounded channel |
| G1 | Signal–response association | Repeated success above chance and no-message controls |
| G2 | Shared semantic qualification | Context-sensitive correction and discrimination of alternatives |
| G3 | Growing shared vocabulary | Retained, distinguishable associations across episodes |
| G4 | Compositional language | Successful interpretation of held-out combinations |
| G5 | Method and meta-language | Reusable procedure calling and qualified protocol revision |

The stages are not a compulsory linear curriculum. A system may retain a stable G1 convention for a narrow task while developing G4 composition elsewhere. Progression requires evidence rather than merely increasing the number of symbols. Regression and rollback remain possible when environmental conditions change.

## 5. G0–G1: From interaction to association

At G0, A may choose a signal by bounded exploration, and B may select among its available actions. Neither side initially knows which signal-response pairing will be useful. The environment provides observable consequences. At G1, successful pairings become candidate methods for future episodes.

A simple implementation maintains counts of successes and failures for locally observable contexts and signal choices. B maintains its own response statistics. Exploration should be limited by cost and permissions. Random exploration is acceptable in a harmless simulated environment; it is not a default policy for consequential real-world actions.

A convention should be tested against shuffled messages, no-message episodes, and changed environmental configurations. If B succeeds equally well without receiving A's signal, the apparent association may not represent communication.

## 6. G2: Semantic qualification rather than mere association

A useful convention must discriminate relevant alternatives. A signal that sometimes produces the desired action and sometimes produces an incompatible action has a semantic residual. The systems can probe the conditions under which each interpretation works.

The proposed qualification record contains a signal reference, local interpretation reference, context predicate, observed effect, supporting and contradicting evidence, uncertainty, version, and permitted reuse scope. These records need not expose the underlying private representations.

A positive echo supports a specified interpretation. PARTIAL and UNKNOWN preserve incomplete evidence; NOT_UNDERSTOOD identifies a translation problem; NOT_AUTHORIZED and DEFERRED distinguish governance and resource limitations from semantic failure. Silence is not negative evidence.

The objective is practical, task-qualified alignment. It does not require identical internal representations or establish that the participants possess identical subjective meanings.

## 7. G3: Vocabulary as a growing structural asset

A vocabulary can be organized as a registry of qualified calling and response methods rather than a flat table of words. Each entry links a signal to context-dependent local methods and observed effects. Differential trees may organize distinctions between related interpretations, retaining common applicability conditions at parent nodes and qualified differences at child nodes.

A counterexample can trigger a new distinction, a narrower applicability condition, or a candidate signal. NCII-style weak evidence inheritance may initialize a related branch, but inherited evidence must not be counted as independent confirmation. Two-Ways CCC may help identify common and differing conditions where the comparison is qualified.

Vocabulary growth includes merging redundant signals, retiring obsolete associations, and reducing unnecessary distinctions. More vocabulary is not necessarily more intelligence. The relevant objective is improved task coverage and communication economy under controlled complexity.

## 8. G4: Compositional calling

A growing vocabulary may eventually become insufficient for expressing relations, constraints, sequences, and conditions. G4 investigates whether reusable components can be combined into calls whose interpretation generalizes beyond memorized messages.

For example, a laboratory may establish separate conventions for an object class, a destination, and an action. A compositional call combines these components to request a previously unseen object-destination pairing. The exact syntax may be learned or supplied as an experimental scaffold; these conditions must be reported separately.

A successful test requires held-out combinations, not simply held-out repetitions. Compare a compositional representation against a flat message lookup with comparable channel capacity and training experience. Evaluate systematic generalization, ambiguity, order sensitivity, and the cost of parsing. A compact but opaque code may be effective without being compositional.

## 9. G5: Method language and meta-language

A call can refer to a reusable procedure rather than enumerate every operation. If B has a qualified method for inspecting, transporting, or transforming an object, A may learn a compact signal that invokes that method under appropriate conditions.

Meta-language concerns communication about communication: requesting clarification, proposing a new convention, indicating uncertainty, or negotiating a protocol version. Such capabilities may reduce repeated interpretation costs, but they also introduce a new responsibility for validating protocol changes.

A protocol revision should be proposed, tested in a bounded scope, acknowledged by the affected participants, and versioned. Old conventions should remain available during migration where necessary. No participant should silently reinterpret a previously qualified signal in a way that changes its consequential effects.

## 10. Three-site intelligence growth

The same interaction may produce different assets at three logical sites:

| Site | Candidate retained intelligence |
|---|---|
| A | Seed-to-signal methods, expected responses, clarification and recalling policies |
| B | Signal interpretation, local perspective selection, response and qualification methods |
| X (A–B) | Compatible vocabulary references, mappings, protocol versions, qualified cooperation methods |

Site X can be implemented by compatible local records, a shared registry, or a separately governed service. It need not expose either party's private knowledge. Retention requires permission, provenance, and an applicability scope.

This is a concrete instance of [Three-Site Intelligence Growth](DSMEI-016-In-Situ-Growth-and-Three-Site-Intelligence-Growth.md). The communication channel becomes a possible source of reusable intelligence, rather than only a transport mechanism.

## 11. Language as a method-learning object

The three DSMEI responsibilities remain distinguishable:

- **33A:** learn which signal or composition is an appropriate calling driver for a qualified seed.
- **33B:** learn how to interpret that call and select an appropriate in-situ response method.
- **33C:** learn how to integrate outcomes, identify residuals, clarify, and recall.

CPTU may emerge as a specialized translation responsibility when mappings between local perspectives become reusable. In small-data settings, explicit registries and differential trees are candidate implementations. With sufficient qualified historical interactions, ANN or Transformer models may learn contextual mappings offline. Neither architecture is assumed superior.

Method generation, execution, and verification must remain separable. A generated signal convention is a candidate, not an accepted semantic fact. Repeated verified use can support retention; contradictory outcomes can trigger revision.

## 12. Bottom-up synthetic example

Suppose A observes which of two objects is needed, while B controls a simulated delivery mechanism. A sees object attributes using local codes a7 and a9. B uses unrelated codes b2 and b5. A may send one of two initially meaningless symbols, z1 and z2. Neither participant is given the mapping between their codes.

Through bounded trials and visible delivery outcomes, A and B may establish that z1 reliably leads to delivery of the first object in a particular context. A later change introduces a second destination. The old convention may become ambiguous because object selection alone no longer determines a successful action.

The systems can retain the original convention for its validated context, test a new distinction for destination, and explore a compositional message. If a previously unseen object-destination combination succeeds because the components are independently interpreted, that supports a limited G4 capability.

All names and outcomes in this example are illustrative. No experiment has been executed. The environment must prevent accidental leakage of object identity through timing, ordering, shared random seeds, or other side channels.

## 13. Reference experimental loop

```python
# Architecture-level pseudocode; not an executable implementation.
for episode in environment.episodes():
    obs_a, obs_b = episode.private_observations()
    seed = A.form_seed(obs_a)
    for step in range(max_rounds):
        call = A.propose_call(seed, budget=episode.remaining_budget())
        if not control_plane.authorize(call):
            break
        response = B.interpret_and_respond(call, obs_b)
        evidence = episode.evaluate(response)
        echo = B.release_authorized_echo(response, evidence)
        A.observe_local_outcome(echo, episode.public_feedback())
        B.observe_local_outcome(episode.public_feedback())
        for site in (A, B):
            site.propose_and_validate_local_updates()
        protocol.propose_compatible_updates(call, echo)
        protocol.commit_only_acknowledged_qualified_updates()
        decision = A.integrate_and_decide(echo)
        if decision.stop or episode.budget_exhausted():
            break
        seed = decision.revised_seed
```

Training, qualification, and final evaluation must use distinct episodes. The public feedback is a declared environmental resource; it must not contain a hidden translation oracle. Independent local updates and joint protocol commits are intentionally separated.

## 14. Controlled experimental design

The initial laboratory should use small discrete environments with known ground truth and independent local encodings. Progressively add contextual ambiguity, new attributes, changed response capabilities, and new participants. Run multiple independent seeds and report uncertainty intervals, failures, and computational costs.

| Experiment | Controlled change | Primary comparison |
|---|---|---|
| E1 | Enable or disable signal channel | Task success above no-message and shuffled controls |
| E2 | Introduce contextual ambiguity | Flat association versus residual-driven differentiation |
| E3 | Add novel attribute | Fixed vocabulary versus incremental vocabulary growth |
| E4 | Hold out combinations | Flat message lookup versus compositional calls |
| E5 | Change response capability | Fixed protocol versus versioned clarification and repair |
| E6 | Introduce a third participant | Learning from scratch versus authorized convention inheritance |
| E7 | Increase historical experience | Explicit, neural, and hybrid translation methods |

Baselines should include random signaling, independent policies, a fixed handcrafted protocol, a tabular learned protocol, and a learned emergent communication policy. The handcrafted protocol is an informative upper reference for some tasks, not necessarily an attainable bound for all environments. Match observation access, message capacity, training budgets, and evaluation tasks wherever possible.

## 15. Metrics and acceptance criteria

Measure task success, communication rounds, bits transmitted, computation and training cost, clarification rate, semantic stability, and recovery after change. For G4, measure held-out compositional generalization. For G5, measure successful method invocation and protocol migration. For third-system inheritance, measure the cost and episodes needed to reach a preregistered competence threshold.

Use causal message interventions to test whether the receiver actually relies on the signal. Mutual information between messages and environmental states can be diagnostic, but does not by itself establish semantics or causal usefulness. Report communication cost together with success: a shorter protocol that fails more often is not automatically better.

Predefine stage gates and acceptable error tolerances before evaluating test episodes. Avoid declaring emergence merely because a visualization of learned embeddings appears structured.

## 16. Testable hypotheses

| ID | Hypothesis | Potential falsification |
|---|---|---|
| H018-1 | Bounded interaction can establish useful conventions without preassigned shared signal semantics in specified tasks. | Performance remains indistinguishable from no-message or shuffled-message controls. |
| H018-2 | Residual-driven differentiation improves adaptation to contextual ambiguity. | It fails to improve held-out success at comparable cost, or proliferates unstable meanings. |
| H018-3 | Compositional calls improve generalization to novel combinations. | A capacity-matched flat code performs equally well or better. |
| H018-4 | Qualified method references reduce repeated communication cost. | Reference overhead or interpretation errors offset the expected savings. |
| H018-5 | Authorized convention inheritance accelerates third-system adaptation. | Transfer does not reduce learning cost, or negative transfer dominates. |

These hypotheses are local to declared experimental conditions. Failure is a useful research residual, not a reason to redefine success retrospectively.

## 17. Limitations and research boundaries

Emergent communication, signaling games, language games, multi-agent reinforcement learning, and cultural transmission are relevant established research areas. DSMEI proposes a structural integration with in-situ growth, explicit method responsibilities, differential-tree organization, and cross-system retention. A dedicated literature review is required before making novelty or priority claims.

Human language evolution involves biological, developmental, social, ecological, and cultural factors beyond this laboratory. The G0–G5 model does not establish historical chronology or explain consciousness, intentionality, or the full expressive power of natural language. Shared reward and task success may produce narrow conventions without richer semantics. Strategic participants may exploit ambiguity; privacy and trust require independent controls.

MTE means **Minimal Threshold Evolution**: a possible incremental structural transition from existing interaction capability toward richer communication capability. MET means **Method Evolution and Transfer**: the evolution and transfer of qualified calling, interpretation, and cooperation methods. These are related but distinct research responsibilities.

## 18. Conclusion and relay directions

Language need not be treated exclusively as a fixed prerequisite for intelligent interaction. Under suitable conditions, interaction may support the growth of qualified conventions, compositional calls, and reusable cooperation methods. The proposed research loop is:

**Independent intelligence → interaction → qualified association → semantic differentiation → growing language → shared methods → more capable interaction.**

The immediate engineering objective is a small, reproducible laboratory that tests this loop without hidden shared semantics. More ambitious language and organizational capabilities should be introduced only after earlier stages have been qualified.

Related repository assets:

- [DSMEI-019 — Language as an In-Situ Intelligence Calling Medium](DSMEI-019-Language-as-an-In-Situ-Intelligence-Calling-Medium.md)
- [DSMEI-020 — Residual-Driven Language Growth and Low-Cost Consensus](DSMEI-020-Residual-Driven-Language-Growth-and-Low-Cost-Consensus.md)
- [EX-014-Integrated-Validation-Governance-and-Evolution-Control-Lab.md](../examples/EX-014-Integrated-Validation-Governance-and-Evolution-Control-Lab.md)
- [EX-015-End-to-End-DSMEI-Integrated-MVP-Lab.md](../examples/EX-015-End-to-End-DSMEI-Integrated-MVP-Lab.md)
- [EX-016-Cross-Domain-DSMEI-Application-and-Algorithm-Refactoring-Lab.md](../examples/EX-016-Cross-Domain-DSMEI-Application-and-Algorithm-Refactoring-Lab.md)
- [EXT-008-Intelligence-Responsibility-Discovery-and-Adaptive-Secondary-Structure-Evolution.md](../extensions/EXT-008-Intelligence-Responsibility-Discovery-and-Adaptive-Secondary-Structure-Evolution.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)

All forward references identify planned assets in the v0.1.0 repository structure. Their existence and consistency must be checked before release.
