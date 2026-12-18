# DSMEI-002 — From Single-System Search to Cross-System Interaction

## Minimal Threshold Evolution of Mountain-Echo Search into an Open Intelligence Interaction Framework

**Author:** Sizhe Tan  
**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Date:** December 18, 2026  
**Status:** Research proposal and reference architecture; proposed experiments, not validated performance results.

![From single-system to dual-system Mountain-Echo](../figures/Fig-002-From-Single-System-to-Dual-System-Mountain-Echo.png)

## Abstract

Mountain-Echo Search organizes localization through calling, echoing, and grouping. This paper investigates a Minimal Threshold Evolution (MTE) of that architecture: instead of treating the search target as a passive space within a single system, allow the caller and responder to be independently organized intelligence systems, each with its own localization perspectives, methods, evidence, resources, and growth processes. The transition preserves the useful calling–echoing skeleton while introducing explicit cross-system perspective translation, response qualification, adaptive re-calling, bilateral control, and retention of interaction experience. The result is a proposed framework for discovering and qualifying relationships, rather than merely retrieving objects. Product search and recommendation provide a minimal bidirectional example; collaboration, distributed computation, and AI Brain Unit interaction motivate further generalization. The objective is to refactor existing algorithms into an open method-learning architecture, not to replace them. The paper specifies the transition, its minimal engineering requirements, failure modes, and a controlled validation program.

**Keywords:** Mountain-Echo; Minimal Threshold Evolution; cross-system interaction; localization; differential trees; algorithm refactoring; in-situ intelligence; method learning.

## 1. The starting point: single-system Mountain-Echo

In the single-system formulation, a calling driver is directed into an organized search space. Nodes or groups respond according to local qualification methods. Echoes are collected and grouped, enabling further localization or termination. A differential tree can support hierarchical dispatch and exclusion where its organization and qualification rules justify such operations.

This formulation already permits sophisticated local intelligence. The distinction introduced here is not that single-system nodes are necessarily passive, but that the caller and responder now have independently governed structures, perspectives, objectives, and evolution histories.

A minimal abstraction of the original skeleton is:

```text
Calling driver → Local qualification and localization
               → Echoes → Grouping → Result or further calling
```

The search space may be static or growing. Its organization can include several perspectives and multiple methods. No particular indexing structure or complexity bound is required by the skeleton itself.

## 2. Minimal Threshold Evolution (MTE)

MTE means **Minimal Threshold Evolution**. It is distinct from MET, **Method Evolution and Transfer**. In this paper, MTE is used as a research design principle: seek a relatively small structural change that opens a qualitatively broader class of intelligence functions while preserving useful existing intelligence assets.

The proposed change is to grant both ends of Mountain-Echo the status of independent intelligence systems. The caller can possess its own localization servo structures, not merely a query generator; the responder can interpret, qualify, compute, and grow in situ, not merely return stored objects.

| Preserved asset | Minimal structural extension | New research opportunity |
|---|---|---|
| Calling driver | Driver crossing a system boundary | Cross-perspective translation |
| Node qualification | Locally governed response | Independent response intelligence |
| Echo grouping | Integration under caller objectives | Relationship qualification |
| Repeated localization | Adaptive interaction across systems | Shared method and protocol growth |
| Differential organization | Independently growing structures | Non-isomorphic localization |

Minimal does not mean zero implementation cost, nor does it assert a mathematically proven minimum. It means that the initial architectural change is deliberately limited; additional responsibilities are introduced only where the boundary makes them necessary.

## 3. From one search space to two independent systems

Let a system be represented abstractly as

\[
S_i=(X_i,P_i,T_i,M_i,H_i,K_i),
\]

where $X_i$ denotes local subjects and resources, $P_i$ localization perspectives, $T_i$ differential or other localization structures, $M_i$ available methods, $H_i$ retained experience, and $K_i$ local control policies. This is a conceptual interface model, not a mandatory internal data representation.

For systems A and B, neither $P_A=P_B$ nor $T_A\cong T_B$ is required. A may organize objects by intended use while B organizes them by capabilities and attributes. Even when names coincide, units, granularity, semantics, and qualification criteria may differ.

![Independent non-isomorphic localization structures](../figures/Fig-003-Independent-Non-Isomorphic-Localization-Structures.png)

Independence does not imply isolation. Systems can share standards, mappings, and selected evidence while retaining local ownership and control. Conversely, two software modules with identical objectives and a common schema can be modeled as separate systems when their operational boundaries warrant it; such a split alone does not establish a benefit.

## 4. The generalized interaction loop

A seed $s_t$ may arise from a behavioral intention, a newly added object, a structural delta, or an unresolved residual. The caller generates a driver:

\[
D_t=G_A(s_t,H_A,K_A).
\]

A translation responsibility proposes a set of qualified candidate local drivers:

\[
Q_t=T_{A\rightarrow B}(D_t,C_t),
\]

where $C_t$ contains authorized context and relevant perspective versions. B selects permitted local methods and nodes, producing echoes:

\[
E_t=\{R_{B,j}(Q_t,K_B):j\in J_t\}.
\]

The caller integrates the echoes and determines whether to accept a result, request clarification, change its perspective or granularity, or terminate:

\[
Z_t=F_A(E_t,D_t,H_A),\qquad
(s_{t+1},a_t)=C_A(Z_t,K_A).
\]

Here $a_t$ denotes an authorized next action, including termination. These functions specify separable responsibilities rather than prescribed learning models.

```text
A: Seed → Calling driver
          ↓ authorized cross-system interface
   Perspective translation and qualification
          ↓
B: Local dispatch → In-situ localization → Qualified echoes
          ↓ authorized response interface
A: Echo integration → Result / residual / adaptive re-calling
          ↓
   Verified retention at appropriate ownership sites
```

![Generalized calling, echoing and re-calling loop](../figures/Fig-005-Generalized-Calling-Echo-and-Recalling-Loop.png)

## 5. Three original engineering questions

The original proposal identifies three particularly important responsibilities.

| Question | Responsibility | Example output |
|---|---|---|
| 33A | Seed-to-calling-driver generation | Structured request with intent, constraints and budget |
| 33B | Cross-perspective response | Qualified local driver and evidence-bearing echo |
| 33C | Echo integration and adaptive re-calling | Candidate relationship, revised request or residual |

Cross-System Perspective Translation Unit (CPTU) is a separable upstream responsibility within the 33B problem. Its task is to translate a calling intention into executable candidate localization perspectives and drivers, not to decide the final interaction outcome.

A small-data implementation may dispatch explicit translation methods through differential trees. With sufficient qualified historical data, ANN or Transformer models may learn candidate mappings offline. Both approaches remain subject to local qualification, coverage checks, and version-aware validation. The translation unit can reside on either side or in an authorized intermediary; its logical separation does not prescribe physical placement.

## 6. Bidirectional example: product search and recommendation

Consider an illustrative buyer system A and supplier system B. A organizes requirements by use case, budget, portability, and working duration. B organizes products by category, price, weight, battery endurance, and inventory. Their perspectives overlap only partially.

A calls for a travel-work computer, with a maximum price of 1,200 currency units and a maximum weight of 1.5 kg. The translator proposes price and weight filters, plus battery and workload perspectives. The following synthetic catalog illustrates the local response; it is not market data.

| Product | Price | Weight (kg) | Battery estimate (h) | Available |
|---|---:|---:|---:|---|
| B1 | 1050 | 1.3 | 9 | Yes |
| B2 | 1150 | 1.4 | Unknown | Yes |
| B3 | 950 | 1.8 | 12 | Yes |
| B4 | 1100 | 1.2 | 10 | No |

B1 is a candidate, B2 has a battery-information residual, B3 fails the weight constraint, and B4 is unavailable. A may re-call specifically for B2 battery evidence or revise the request if no suitable candidate is established. Battery estimates are not guarantees of actual workload endurance.

Now reverse the calling direction. B receives a new inventory delta and wishes to discover potentially relevant demand groups. It calls with product capability and availability information. A translates these into local use-case and constraint perspectives and returns only authorized interest or qualification signals. It need not disclose individual buyer profiles.

The two directions share a structural skeleton but not an objective function. Buyer utility, supplier objectives, consent, and ranking policies remain separate. Reversing the direction does not imply that a learned translation is invertible.

## 7. From retrieval to relationship qualification

A conventional retrieval result identifies an object relevant to a request. A cross-system interaction may additionally produce a candidate relationship between independently governed subjects.

A relationship record may contain endpoint references, relationship type, applicable conditions, supporting evidence, uncertainty, provenance, validity period, and ownership permissions. Examples include supply–demand compatibility, task–capability suitability, and research collaboration potential.

A qualified match is not automatically a commitment. Discovery, qualification, mutual acceptance, and execution are distinct states. In particular, a positive echo does not establish consent or authorize a transaction.

Repeated interactions may yield reusable mappings, protocols, and calling paths. Their retention requires evidence and permission; a new shared structure is a possible outcome, not a necessary consequence of every interaction.

## 8. Algorithm refactoring rather than replacement

The framework should preserve useful domain algorithms. An inverted index can remain a local retrieval method; a recommender can propose candidates; a ranking algorithm can score echoes; a constraint solver can qualify feasibility. The architectural change is to expose their responsibilities and interfaces so that they can be selected, composed, evaluated, and eventually improved through method learning.

A minimum adapter should expose input and output schemas, applicability conditions, cost and failure information, version, and verification hooks. Existing algorithms need not be internally rewritten when a wrapper suffices.

The proposed evolution is from algorithm solos to coordinated algorithm symphonies, and ultimately to self-evolving intelligence symphonies. The last stage requires validated method generation, execution, verification, and controlled retention; it is not achieved merely by connecting services.

## 9. In-situ computation and three-site growth

A cross-system call should preferentially activate appropriate local intelligence before moving large intelligence assets, when authorization and economics support that choice. B can execute local filters and qualification against its own structures, returning selected evidence instead of exporting its entire database. A can integrate responses against its own private requirements.

The interaction creates three potential growth sites:

- A: improved seed generation, calling drivers, echo integration and re-calling methods.
- B: improved local translation, response qualification and localization methods.
- A–B: reusable mappings, shared vocabulary, qualified relationships and cooperation methods.

The third site is a logical ownership and retention category, not necessarily a centralized database. Shared assets can be distributed or retained only by one party under agreed conditions. Local growth should precede wider generalization when evidence remains narrow.

## 10. Language and AI Brain Unit interaction

A calling driver need not be a natural-language prompt. It may carry CCC expressions, deltas, residuals, UTN references, method identifiers, task graphs, constraints, or structured combinations of these. Natural language remains valuable where shared formal interfaces are unavailable.

Repeated interaction may stabilize mappings and create a shared vocabulary. This motivates a biomimetic hypothesis about how communication can develop from signals toward compositional language and shared methods. It does not establish the historical origin of human language.

For AI Brain Units, the same skeleton may support dynamic discovery of capabilities and calling paths. Known, qualified paths should generally use direct invocation rather than repeated broad discovery. Mountain-Echo is particularly relevant when the appropriate responder, perspective, or method is uncertain. A successful path may later be distilled into a reusable FIU, subject to verification and lifecycle control.

## 11. Failure modes and boundaries

| Failure mode | Proposed safeguard |
|---|---|
| Non-isomorphic perspectives produce wrong mappings | Preserve alternatives, explicit residuals and perspective versions |
| Upstream translation excludes relevant candidates | Measure recall; permit controlled expansion and fallback |
| Silence is mistaken for rejection | Distinguish negative, unknown, misunderstood, unauthorized and deferred echoes |
| Strategic or erroneous echoes distort decisions | Separate response score from evidence quality and calibrated uncertainty |
| Unbounded calling produces excessive cost | Budgets, correlation IDs, loop detection, deadlines and termination policies |
| Private information leaks through repeated calls | Local authorization, response minimization and disclosure accounting |
| Old mappings survive structural change | Versioned mappings, invalidation and regression testing |
| Orchestration adds more overhead than value | Compare against direct calls and existing standalone algorithms |

No logarithmic complexity or universal efficiency improvement follows from the architecture. Exhaustive cross-system comparison may require work proportional to the product of the candidate populations; hierarchical pruning helps only when the qualification structure is appropriate and its omissions are controlled.

## 12. Controlled validation program

The initial experiment should use synthetic or authorized data, with a known compatibility oracle independent of the translation methods. Construct two independently organized perspective sets and vary their overlap, data size, update frequency, and calling direction. Keep the domain algorithms and task distribution fixed when comparing orchestration alternatives.

| Experiment | Controlled change | Main evaluation |
|---|---|---|
| E1 | Single-system common-schema retrieval | Reference accuracy and cost |
| E2 | Two systems with explicit mapping | Boundary and adapter overhead |
| E3 | Non-isomorphic perspectives | Translation recall and end-to-end match quality |
| E4 | Reverse calling | Direction-specific qualification and privacy |
| E5 | Adaptive re-calling | Residual resolution versus additional cost |
| E6 | Incremental perspective or inventory change | Adaptation latency and regression |
| E7 | Retained interaction methods | Reuse benefit on held-out interactions |

Compare exhaustive matching, existing indexed retrieval, explicit mapping tables, and appropriate learned retrieval methods. Where possible, use identical candidate sets and comparable resource budgets. Separate translation errors from downstream localization errors through an oracle-translation ablation.

Report precision, recall, important-perspective omission rate, nodes visited, messages and bytes transferred, latency, compute cost, re-calling rounds, unresolved residuals, and method reuse. Evaluate both directions separately. Include negative results and cases where a direct method is preferable.

## 13. Testable propositions

| ID | Proposition | Evidence that would weaken it |
|---|---|---|
| P02-01 | Independent systems can interact effectively without global structural isomorphism. | Persistent inability to meet task quality without full schema unification. |
| P02-02 | Minimal adapters can preserve useful domain algorithms while enabling coordination. | Required internal rewrites or overhead outweighing measured coordination gains. |
| P02-03 | Adaptive re-calling can resolve selected translation and qualification residuals. | No meaningful improvement under comparable total budgets. |
| P02-04 | In-situ execution can reduce transfer cost in suitable workloads. | Local execution and communication overhead exceed the centralized baseline. |
| P02-05 | Verified interaction history can support reusable cross-system methods. | Retained methods fail to generalize or create unacceptable regression. |

These are proposed hypotheses. No experimental results are reported here.

## 14. Beyond two systems

A dual-system interaction is a minimal research unit, not a final topology. Multiple systems may form directed calling graphs, temporary cooperation groups, or recursively composed intelligence structures. Pairwise qualification is not sufficient to establish group-level compatibility: shared resource constraints, conflicting objectives, and accumulated uncertainty require additional methods.

Multi-system composition should therefore follow successful bilateral validation rather than be assumed to inherit its properties automatically. The open research question is how independently growing structures can discover and retain useful organizations under bounded resources and distributed control.

## 15. Research connections and conclusion

Related technical families include information retrieval, federated search, ontology alignment, recommender systems, service discovery, multi-agent coordination, and mechanism design. The proposed contribution is their possible organization within a growing structural intelligence framework, not a claim that calling, matching, distributed computation, or agent messaging are individually novel. A verified literature comparison is reserved for the research baseline document.

The MTE investigated here changes the status of the search boundary: both sides become independently organized participants. This small conceptual extension introduces substantial engineering questions, but also opens a path from object localization to relationship discovery, interaction learning, and intelligence organization. The intended framework inherits existing algorithms, exploits qualified in-situ intelligence, and permits new methods and structures to grow from verified interaction experience.

## Related repository documents

- [DSMEI-001 — Foundational paper](DSMEI-001-Dual-System-Mountain-Echo-Intelligence.md)
- [DSMEI-003 — Independent growing intelligence systems](DSMEI-003-Independent-Growing-Intelligence-Systems.md)
- [DSMEI-005 — Generalized calling, echo and re-calling](DSMEI-005-Generalized-Calling-Echo-and-Recalling-Architecture.md)
- [DSMEI-007 — Cross-system perspective translation](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md)
- [DSMEI-012 — Algorithm refactoring](DSMEI-012-From-Algorithm-Replacement-to-Algorithm-Refactoring.md)
- [SPEC-001 — Reference architecture](../specs/SPEC-001-DSMEI-Reference-Architecture.md)
- [EX-001 — Supply-demand matching](../examples/EX-001-Basic-Dual-System-Supply-Demand-Matching.md)
- [EX-002 — Reverse calling](../examples/EX-002-Reverse-Calling-Product-Search-and-Recommendation.md)
- [Research baselines](../research/BASELINES-AND-RELATED-WORK.md)

*Release note: figure and related-document links are planned repository-relative references; assets not yet generated must be checked before release.*
