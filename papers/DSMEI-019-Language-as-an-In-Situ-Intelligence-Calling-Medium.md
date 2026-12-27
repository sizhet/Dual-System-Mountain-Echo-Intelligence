# DSMEI-019 — Language as an In-Situ Intelligence Calling Medium

**Subtitle:** From Information Transmission to Qualified Cross-System Intelligence Activation and Language Scaling

**Author:** Sizhe Tan  
**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Conceptual research paper and proposed experimental architecture; not an empirical report.

## Abstract

Language is commonly understood as a medium of communication, representation, and coordination. This paper investigates a complementary computational interpretation: language as a low-cost calling medium for intelligence already organized within another independently growing system. A linguistic expression need not contain all the knowledge, methods, or computational structures required to produce its intended response. Instead, it may initiate qualified localization, method selection, and in-situ execution in the receiving system. Dual-System Mountain-Echo Intelligence (DSMEI) provides a proposed architecture for separating calling-driver generation, cross-system perspective translation, per-node response intelligence, and adaptive recalling. This separation makes language-mediated activation an explicit method-learning problem. The paper introduces an outcome-linked model of calling effectiveness, a distinction between message compression and intelligence activation, a qualified interpretation of Language Scaling, and a controlled experimental roadmap. The central hypothesis is that reusable calling and response methods can improve interaction capability without requiring globally identical internal representations or repeated transfer of complete intelligence assets. The hypothesis is conditional on receiver competence, semantic alignment, authorization, and verification.

**Keywords:** Language Scaling; Intelligence Locality; Mountain-Echo; CCC; UTN; Perspective Translation; Method Learning; In-Situ Growth; Emergent Communication.

## 1. Research position

This paper continues [DSMEI-018](DSMEI-018-From-Pre-Language-Interaction-to-Emergent-Language.md), which considers language as a possible product of repeated interaction. Here the focus shifts from how language grows to what computational responsibility a qualified language can perform.

The proposed interpretation complements rather than replaces information-theoretic, linguistic, cognitive, and pragmatic accounts. It does not claim that all language use is a request or that human cognition implements DSMEI. Assertions about historical language origins remain biomimetic hypotheses.

> A linguistic expression may carry a compact request while the intelligence required to interpret and execute that request remains organized in situ.

The important engineering distinction is between transmitting a description of intelligence and activating intelligence already available at the destination. Both operations can be necessary in the same interaction.

## 2. Message content versus activated intelligence

Consider a speaker saying “fire.” Depending on context, a receiver may identify a hazard, retrieve a safety procedure, request clarification, or interpret the expression as a metaphor. The token alone does not determine the response. The receiver's context, experience, available methods, and permissions contribute to the result.

A software analogy is a qualified method reference. A short invocation can initiate an extensive computation without transmitting its implementation. Natural language differs from a typed invocation because its interpretation is often ambiguous, context-sensitive, and negotiated.

Three quantities must therefore remain distinct:

- Message size: the bytes, symbols, or tokens actually communicated.
- Activated computation: the local resources and methods used to respond.
- Verified utility: the improvement in task outcome attributable to the interaction.

A small message can trigger expensive or incorrect computation. Large activation is not inherently valuable. Calling economy must be evaluated against verified utility and total resource cost.

## 3. DSMEI functional decomposition

![Language-mediated in-situ intelligence activation](../figures/Fig-016-Language-Mediated-In-Situ-Intelligence-Activation.png)

*Figure 16. A compact calling expression activates qualified local intelligence through perspective translation and response methods. Evidence and residuals return to the caller. The diagram is a conceptual architecture, not a measured performance result.*

System A possesses its own perspectives, objectives, methods, and historical experience. System B possesses independently organized assets. Their representations need not be isomorphic.

| Responsibility | Language-mediated operation |
|---|---|
| Seed formation | Identify a need, opportunity, delta, or residual. |
| 33A | Generate a linguistic or hybrid calling driver. |
| CPTU | Translate the driver into candidate receiver perspectives and local drivers. |
| 33B | Qualify, localize, execute, and construct a permitted echo. |
| 33C | Integrate echoes, verify outcomes, and decide whether to recall. |
| Retention | Preserve qualified mappings, methods, and interaction experience. |

The Cross-System Perspective Translation Unit (CPTU) is a logical responsibility, not a mandatory centralized service. It may be implemented on either side or within a governed interaction layer. See [DSMEI-007](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md).

## 4. A formal calling model

Let `I_A` and `I_B` denote independently organized intelligence assets. Let `s` be a seed, `c_A` the caller context, and `c_B` the receiver context. A proposed decomposition is:

```text
m = G_A(s, c_A, I_A)
P = T_AB(m, c_A_public, c_B)
E = { R_B,j(p_j, d_j, c_B, I_B) : (p_j, d_j) in P }
z = F_A(E, s, c_A, I_A)
(s_next, action) = C_A(z, budget, policy)
```

`G_A` generates the calling message; `T_AB` produces qualified candidate perspectives and drivers; `R_B,j` performs receiver-side response; `F_A` integrates echoes; `C_A` determines subsequent action or recalling. Only authorized caller context is made available to translation. Receiver internals are not assumed accessible to A.

Each candidate translation can include a perspective identifier, local driver, applicability conditions, uncertainty, provenance, and estimated cost. Candidate weights are not necessarily calibrated probabilities.

The decomposition permits existing search, translation, classification, numerical, and planning algorithms to be refactored as Intelligence-Ready Algorithms rather than replaced. See [DSMEI-013](DSMEI-013-Intelligence-Ready-Algorithms-and-Open-Method-Interfaces.md).

## 5. Words as qualified localization triggers

A word or expression can serve as a localization trigger within a receiving intelligence system. A useful engineering representation is a versioned association between an expression, a context, a target perspective, and a response method.

```text
CallingAssociation = (
    expression, context_predicate, perspective_ref,
    local_driver_template, response_method_ref,
    applicability, evidence_refs, version
)
```

This is not a general definition of a word. It is a proposed representation of one functional aspect of language use. Expressions may be descriptive, expressive, interrogative, or performative, and may participate in several calling associations simultaneously.

A differential tree can organize these associations by context and residual. A previously qualified branch can be reused when its applicability conditions hold. A counterexample may motivate a local split, a revised condition, or a new candidate method. A split must be tested against retained cases to avoid damaging previously successful interactions.

UTN (Universal Type and Name) references may support stable identifiers for qualified types and methods. They do not establish semantic equivalence by themselves. CCC-based structural comparisons can complement linguistic interpretation when the relevant perspective and comparison contract are available.

## 6. Information compression and intelligence activation

Compression reduces the representation size of a message under a specified coding model. Activation uses a message to select or invoke resources at the destination. A short method reference may achieve both, but the mechanisms are different.

For a task distribution D, define an illustrative total cost:

```text
C_total = C_encode + C_transport + C_translate
        + C_localize + C_execute + C_verify + C_recall
        + C_maintenance_amortized
```

Costs must be measured in compatible units or reported as a vector. Maintenance includes learning, validating, versioning, and retaining calling associations. The cost of establishing a shared convention must not be hidden when comparing it with a verbose one-shot message.

A candidate efficiency measure is verified task utility divided by total cost, when the cost is positive and the utility scale supports such a ratio. Otherwise report a utility-cost Pareto frontier. Compare methods at equivalent task quality and authorization constraints.

The relevant research question is whether repeated qualified activation can reduce total cost relative to repeated transmission or reconstruction of the same intelligence assets.

## 7. Language Scaling as calling capability scaling

Language Scaling is used here as a proposed research perspective, not as a replacement for established model scaling laws. Vocabulary size, context length, and parameter count are insufficient by themselves to measure the ability of a language-mediated system to coordinate intelligence.

A calling capability profile may include:

| Dimension | Candidate measurement |
|---|---|
| Coverage | Fraction of authorized task families successfully callable. |
| Precision | Fraction of admitted calls that select suitable responses. |
| Compositionality | Success on held-out combinations of known constraints. |
| Adaptability | Recovery cost after perspective or capability changes. |
| Economy | Total cost at a specified verified outcome quality. |
| Transferability | Cost of qualifying a convention with a new receiver. |
| Reliability | Calibration, residual detection, and failure recovery. |

These dimensions need not improve together. More expressive calling languages can increase ambiguity, interpretation cost, or attack surface. A narrower structured protocol may outperform natural language on a stable specialized task. Language Scaling should therefore be evaluated across tasks and constraints, not by a single universal scalar.

## 8. Beyond natural-language prompts

Natural language is one calling-driver type within DSMEI. Other types include CCC descriptors, typed method references, SQL expressions, event sequences, constraint sets, deltas, residuals, and task graphs.

A hybrid envelope can carry a natural-language intent together with typed constraints and evidence requirements. The language component supports flexible interpretation; the structural component can reduce ambiguity and enable direct execution when qualified.

The guiding rule is:

> Direct calling when qualified; Mountain-Echo when uncertain.

A known, authorized, version-compatible method should not require repeated exploratory broadcasting. Conversely, a short familiar expression must not bypass qualification when its context or receiver capability has changed.

## 9. Explicit and implicit calling intelligence

A differential tree can preserve explicit context-dependent associations, qualification rules, and counterexamples. ANN and Transformer models can propose candidate translations or local drivers from historical interactions. LLMs may assist with novel interpretation and candidate method generation.

The explicit structure can qualify or reject model proposals. Verified model-generated associations may be distilled into reusable explicit branches. Conversely, qualified explicit trajectories may become training examples for offline learning, subject to permissions and data quality.

This suggests a hybrid lifecycle: fast local growth and slow aggregate learning. A model output remains a candidate until the relevant response and outcome are verified. No architecture is presumed superior across all data regimes.

## 10. Three-site language-mediated growth

The calling system may learn more effective expressions, better context selection, and better echo integration. The receiving system may learn new interpretation branches, response methods, and local capability descriptions. The interaction layer may retain shared vocabulary, qualified mappings, and cooperation protocols.

These are the three logical growth sites described in [DSMEI-016](DSMEI-016-In-Situ-Growth-and-Three-Site-Intelligence-Growth.md). Shared conventions do not require sharing all private assets or building a central repository. Retention, reuse, and cross-system distillation require appropriate authorization.

A successful interaction is evidence for a context-bound calling method, not proof of universal semantic equivalence. Repeated interactions may support broader qualification, while residuals may narrow previously overgeneralized associations.

## 11. Bottom-up example: a compact procurement request

Consider a synthetic buyer system A and supplier system B. A asks for a “travel-ready laptop.” B organizes its catalog by weight, battery evidence, price, and hardware attributes. The phrase has no guaranteed numerical meaning.

| Item | Weight | Battery evidence | Price |
|---|---:|---|---:|
| P1 | 1.2 kg | 10 h | $950 |
| P2 | 1.7 kg | 14 h | $800 |
| P3 | 1.3 kg | Unknown | $850 |

A's current qualified constraints are weight at most 1.4 kg, verified battery life at least 9 h, and price at most $1,000. CPTU proposes these receiver-side constraints only if the mapping is supported by an authorized profile or clarification. Otherwise B returns a clarification request rather than silently assuming thresholds.

B performs local catalog search and evidence qualification. P1 is positive under the synthetic evidence contract; P2 is negative for weight; P3 is unknown for battery life. A may request additional evidence for P3. Unknown is not negative, and silence is not an echo.

After repeated verified interactions, the parties may retain a versioned convention such as `travel_ready_v1` with explicit applicability and evidence requirements. Future calls can use this compact reference. If A changes its weight threshold, the old convention must not silently override the new intent.

The example illustrates the difference between transmitting the entire catalog and activating B's existing search and qualification intelligence. It does not establish measured savings.

## 12. Reference calling algorithm

The following unexecuted Python-style pseudocode specifies responsibilities rather than a complete implementation.

```python
def language_call(seed, caller, receiver, budget):
    driver = caller.generate_driver(seed)
    candidates = receiver.translate_authorized(driver)
    echoes = []
    for candidate in candidates:
        if not budget.can_admit(candidate.estimated_cost):
            break
        if not receiver.authorized(candidate):
            echoes.append(receiver.denied_echo(candidate))
            continue
        if not receiver.qualifies(candidate):
            echoes.append(receiver.uncertain_echo(candidate))
            continue
        reservation = budget.reserve(candidate.estimated_cost)
        try:
            echo = receiver.execute_bounded(candidate, reservation)
            echoes.append(receiver.qualify_echo(echo))
        finally:
            budget.reconcile(reservation)
    decision = caller.integrate_and_verify(seed, echoes)
    if decision.verified and decision.retention_authorized:
        caller.retain_candidate_experience(decision)
    return decision
```

A production implementation needs bounded execution, actual-cost accounting, typed failures, evidence provenance, version checks, and independent verification. Candidate experience retention is distinct from promotion to a qualified reusable method. Recalling must be separately admitted under round and resource limits.

## 13. Controlled experimental design

Construct two systems with different internal representations, a shared task environment, and a controlled communication channel. Use synthetic tasks before introducing real datasets. Hold receiver capability, task distribution, and evaluation criteria constant across communication baselines.

| Baseline | Communication method |
|---|---|
| B0 | Full authorized task description and fixed receiver procedure. |
| B1 | Natural-language prompt with fixed interpretation. |
| B2 | Typed method invocation with manually qualified mapping. |
| B3 | Learned differential-tree calling associations. |
| B4 | Learned ANN or Transformer translation. |
| B5 | Hybrid translation, qualification, and adaptive recalling. |

Controlled deltas should include a new synonym, a changed constraint, a receiver capability removal, an unseen attribute combination, an ambiguous context, and a new receiver. Separate training and evaluation by interaction episode and, where appropriate, by task family. Audit hidden semantic alignment and information leakage.

Report task success, false activation, missed activation, clarification rate, bytes and tokens, local compute, latency, maintenance cost, and adaptation cost. Include unsuccessful and deferred interactions in denominators. Use repeated trials and uncertainty intervals where appropriate.

## 14. Testable hypotheses

The following local identifiers are proposed for later reconciliation with the canonical hypothesis registry.

| ID | Hypothesis | Falsification condition |
|---|---|---|
| H19-01 | Qualified compact calls reduce repeated communication cost at matched task quality. | No reduction after including convention establishment and maintenance. |
| H19-02 | Context-qualified associations reduce incorrect activation compared with context-free mappings. | Error rates do not improve under matched coverage and cost. |
| H19-03 | Hybrid structural and linguistic drivers improve robustness to ambiguous requests. | No improvement on held-out ambiguity tests or excessive overhead. |
| H19-04 | Residual-driven local updates improve adaptation to changed receiver capabilities. | Recovery is no faster or damages retained task performance. |
| H19-05 | Qualified conventions can improve third-system onboarding under controlled conditions. | Transfer offers no advantage over learning from scratch after qualification costs. |

No hypothesis is reported as validated. Negative findings should be retained as evidence for narrowing applicability or revising the architecture.

## 15. Governance and limitations

Language-mediated activation can expose sensitive capabilities, trigger unauthorized actions, or amplify erroneous interpretation. A message is not authorization. Receiver-side policy, least privilege, bounded execution, and explicit evidence-release rules remain necessary even when a convention is familiar.

A qualified echo is not necessarily true: provenance, freshness, independence, and verification matter. Strategic or mistaken receivers may return misleading claims. Repeated correlated echoes must not be counted as independent evidence.

In-situ execution does not automatically guarantee privacy. Requests, echoes, timing, and repeated probes may reveal information. Retention and model training require separate governance decisions.

The model is not a complete theory of natural language, cognition, or social interaction. It focuses on a computational responsibility useful for engineering independently growing intelligence systems. Related areas include pragmatics, speech-act theory, distributed cognition, emergent communication, semantic parsing, service invocation, and distributed query processing. A dedicated literature review is required before making novelty or priority claims.

## 16. MTE, MET, and open research

Minimal Threshold Evolution (MTE) suggests beginning with the smallest qualified change: retain an effective calling association, introduce a context condition, or replace a verbose repeated request with a verified reference. More extensive language or protocol restructuring is justified only by evidence.

Method Evolution and Transfer (MET) concerns the evolution and transfer of methods, including calling, translation, response, and verification methods. MTE and MET are distinct concepts. Their interaction provides a possible route from local improvements to reusable cross-system intelligence.

Open questions include how to estimate activation utility before execution, how to discover appropriate granularity, how to detect semantic drift, how to qualify compositional calls, and how to transfer conventions without transferring unnecessary private assets. These questions are suitable for independent secondary intelligence structures and future Relay Pieces.

## 17. Conclusion

Language can be investigated not only as a carrier of information but also as a medium for qualified activation of independently organized intelligence. This interpretation connects Language Scaling with perspective translation, per-node intelligence, in-situ computation, and method learning.

The objective is not to maximize the amount of computation triggered by a word. It is to improve the verified capability and economy of interaction while preserving autonomy, qualification, and controlled growth.

> Communicate what is necessary, activate what is qualified, verify what is produced, and retain what is justified.

## 18. Repository connections

- [DSMEI-015 — In-Situ Computation](DSMEI-015-In-Situ-Computation-and-Intelligence-Locality.md)
- [DSMEI-016 — Three-Site Intelligence Growth](DSMEI-016-In-Situ-Growth-and-Three-Site-Intelligence-Growth.md)
- [DSMEI-018 — Emergent Language](DSMEI-018-From-Pre-Language-Interaction-to-Emergent-Language.md)
- [DSMEI-020 — Residual-Driven Language Growth](DSMEI-020-Residual-Driven-Language-Growth-and-Low-Cost-Consensus.md)
- [DSMEI-022 — Generalized Calling Drivers](DSMEI-022-Beyond-Prompts-Generalized-Structural-Calling-Drivers.md)
- [SPEC-004-Intelligence-Handshaking-Profile.md](../specs/SPEC-004-Intelligence-Handshaking-Profile.md)
- [SPEC-006-Generalized-Calling-Driver-Interface.md](../specs/SPEC-006-Generalized-Calling-Driver-Interface.md)
- [EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab.md](../examples/EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab.md)
- [EXT-008-Intelligence-Responsibility-Discovery-and-Adaptive-Secondary-Structure-Evolution.md](../extensions/EXT-008-Intelligence-Responsibility-Discovery-and-Adaptive-Secondary-Structure-Evolution.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)

Some linked assets are planned for v0.1.0 and may not yet exist. This paper is a research proposal; examples are synthetic and pseudocode has not been executed.
