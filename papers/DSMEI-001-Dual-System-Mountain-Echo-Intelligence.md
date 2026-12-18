# DSMEI-001 — Dual-System Mountain-Echo Intelligence

## From Cross-System Localization and Algorithm Refactoring to In-Situ Growth, Emergent Language, and Self-Evolving Intelligence Orchestration

**Author:** Sizhe Tan  
**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Date:** December 18, 2026  
**Status:** Foundational research proposal; architecture and hypotheses, not experimentally validated results.

> From algorithm solos to coordinated intelligence symphonies, and ultimately to self-learning and self-evolving intelligence symphonies.

![Proposed DSMEI reference architecture](../figures/Fig-001-DSMEI-Overview.png)

## Abstract

Dual-System Mountain-Echo Intelligence (DSMEI) generalizes Mountain-Echo Search from localization within one intelligence system to interaction between independently organized and growing intelligence systems. Each system may maintain its own differential trees, localization perspectives, methods, evidence, resources, and control plane. A seed arising from behavioral intent, structural growth, a delta, or an unresolved residual generates a calling driver. The receiving system translates the driver into qualified local perspectives, performs in-situ localization and response generation, and returns echoes. The calling system integrates these echoes, qualifies candidate relationships, and may adapt its perspectives, granularity, or methods in subsequent calling rounds.

The primary objective is not to replace existing domain algorithms but to provide an open framework in which they can be refactored, qualified, composed, and progressively integrated into growing method-learning systems. Five research directions extend this architecture: algorithm inheritance and orchestration; in-situ computation and growth; interaction-driven language emergence; structured interaction among AI Brain Units and agents beyond natural-language prompts; and independently learnable cross-system perspective translation using differential-tree dispatch and offline ANN or Transformer learning. Repeated interactions may additionally produce reusable cross-system intelligence structures, including qualified links, shared vocabularies, protocols, methods, and calling paths. This paper defines the reference research architecture, its boundaries, testable propositions, and a staged validation program.

**Keywords:** Structural Intelligence; Mountain-Echo; cross-system localization; differential trees; perspective translation; method learning; in-situ intelligence; emergent communication; AI Brain Units; FIU; MTE.

## 1. Research motivation

Mountain-Echo Search provides a structural way to call into a search space, obtain qualified echoes, and organize responses. A natural MTE (the SI research concept of structural transfer and evolution) is to allow both the caller and responder to possess independently organized intelligence.

The resulting problem is no longer merely finding an object in a known index. It is discovering, qualifying, and potentially creating relationships between systems that need not share the same vocabulary, perspectives, granularity, objectives, or internal organization.

Consider product search and recommendation. A buyer organizes needs around intended use, constraints, and preferences; a seller organizes products around attributes, capabilities, inventory, and commercial conditions. Search and recommendation reverse the calling direction, but both can be studied through a common interaction skeleton. Their objectives, incentives, and algorithms remain distinct.

Other candidate domains include research collaboration, recruitment, supply-chain coordination, robotic task allocation, and interactions among specialist AI units. Human communication and cooperation motivate a biomimetic hypothesis: repeated interaction may contribute to the emergence of shared signals, language, and methods. This is not a claim that Mountain-Echo explains the historical origin of human language.

## 2. Foundational principles

| ID | Principle | Architectural consequence |
|---|---|---|
| GP-01 | Independent intelligence systems | Preserve local perspectives, ownership, methods and control. |
| GP-02 | Refactoring rather than replacement | Reuse existing algorithms through minimally necessary adapters. |
| GP-03 | In-situ computing and growth | Prefer qualified local execution and local retention where beneficial. |
| GP-04 | Interaction-driven language growth | Treat shared mappings and protocols as potentially growing assets. |
| GP-05 | Beyond prompt-based interaction | Permit structured calling drivers as well as natural language. |
| GP-06 | Explicit–implicit intelligence co-growth | Combine explicit dispatch and learned translation under verification. |

These principles are design commitments, not assertions of universal performance superiority.

## 3. Independent systems and localization perspectives

Represent a system at time t by

$$S_i(t)=(P_i,T_i,M_i,H_i,C_i,R_i),$$

where P denotes its perspective registry, T its localization structures, M its method registry, H its qualified interaction history, C its control plane, and R its resources and unresolved residuals. This is a conceptual interface, not a requirement that every implementation store identical fields.

A perspective defines a view under which objects can be differentiated, localized, compared, or qualified. A differential tree organizes distinctions relevant to such a view and may dispatch methods at qualified nodes. Systems A and B may use different perspectives and tree organizations. Neither a shared global tree nor a one-to-one perspective mapping is required by the architecture.

Independence does not imply absence of shared contracts. Identity, authorization, versioning, and sufficient message semantics must be established for meaningful interaction. UTN (Universal Type and Name) references may assist alignment but do not guarantee semantic equivalence.

## 4. Generalized Calling–Echo–Recalling loop

![Generalized interaction loop](../figures/Fig-005-Generalized-Calling-Echo-and-Recalling-Loop.png)

A reference interaction consists of the following stages:

1. **Seed formation:** A identifies an intent, delta, opportunity, counterexample, or residual.
2. **Calling-driver generation:** A selects or generates a method that expresses the seed as a qualified request.
3. **Perspective translation:** candidate B perspectives and local drivers are proposed, with uncertainty and applicability conditions.
4. **In-situ localization:** B dispatches authorized local methods and visits candidate nodes within budget.
5. **Per-node echo generation:** responding nodes return qualified evidence, confidence, cost, and residuals.
6. **Echo integration:** A groups, compares, and qualifies responses relative to its original objective.
7. **Adaptive recalling or termination:** A changes granularity, perspective, method, or objective, requests clarification, accepts a result, or stops.
8. **Retention and learning:** eligible experiences are verified, versioned, and retained locally or in a mutually authorized interaction structure.

A compact formalization is

$$D_t=G_A(s_t,H_A,C_A),$$
$$Q_t=T_{A\rightarrow B}(D_t,P_B,c_t),$$
$$E_t=\{R_{B,j}(q,D_t):q\in Q_t,\ j\in J_B(q)\},$$
$$Z_t=F_A(E_t,D_t,H_A),$$
$$ (s_{t+1},a_t)=K_A(Z_t,C_A).$$

Here Q is a set of candidate translated drivers, J denotes authorized and budget-qualified visited nodes, and a denotes an action such as accept, clarify, recall, defer, or stop. These functions are replaceable methods rather than fixed neural architectures. A new calling round need not occur after every echo.

### 4.1 Three original research responsibilities

| Original question | Responsibility | Primary follow-up |
|---|---|---|
| 33A | Seed-to-calling-driver method generation | DSMEI-006 |
| 33B | Cross-perspective localization and per-node response | DSMEI-007–010 |
| 33C | Echo integration and adaptive recalling | DSMEI-011 |

Perspective translation is isolated as a secondary intelligence responsibility within the broader response problem. It does not replace local response qualification or caller-side integration.

### 4.2 Echo semantics

An echo is not necessarily a positive match. It may be positive, negative, uncertain, not understood, not authorized, or deferred. Silence is not evidence of rejection. Echo scores must not be equated with truth scores: strategic incentives, stale data, measurement uncertainty, and incomplete evidence may affect a response.

## 5. Algorithm refactoring: from solo to symphony

![Algorithm orchestration concept](../figures/Fig-012-From-Algorithm-Solos-to-Self-Evolving-Symphonies.png)

Existing algorithms represent accumulated human and computational intelligence. DSMEI seeks to preserve their useful internal logic while changing how they participate in a larger intelligence system.

An intelligence-ready algorithm exposes a responsibility, input/output contract, applicability conditions, resource cost, evidence or diagnostic outputs, and verification criteria. An adapter may be sufficient; rewriting the algorithm is not inherently necessary. One algorithm may serve multiple responsibilities, and one responsibility may admit several competing methods.

Three stages describe the proposed progression:

- **Algorithm solo:** a domain algorithm executes independently.
- **Algorithm symphony:** qualified algorithms are composed and coordinated through explicit interfaces.
- **Self-evolving intelligence symphony:** method generation, selection, execution, verification, retention, and organizational evolution become learning responsibilities.

The control plane may be distributed or hierarchical. The metaphor does not require a permanent central conductor. Method learning may operate at parameter, method-selection, composition, responsibility-allocation, and organization-generation levels. Each level requires separate evidence of benefit.

The minimum necessary refactoring principle protects latency-sensitive and mature algorithms from needless abstraction overhead. Direct invocation remains preferable when an existing method and calling path are already qualified; Mountain-Echo is especially relevant when localization, capability discovery, or coordination remains uncertain.

## 6. In-situ computation and three-site intelligence growth

![Three-site growth](../figures/Fig-014-Three-Site-Intelligence-Growth.png)

The proposed default is to move qualified intelligence requests before moving intelligence assets, where this reduces cost and respects authorization. Local execution can exploit existing indexes, differential trees, domain methods, and historical familiarity. Centralized processing may still be preferable for some tasks; data locality alone does not prove computational efficiency or privacy.

Three sites of growth are distinguished:

| Site | Candidate retained intelligence |
|---|---|
| A | Calling methods, demand perspectives, echo integration, successful paths |
| B | Local response methods, perspective refinements, qualification rules |
| A–B | Qualified links, mappings, shared protocols, cooperation methods |

The third site is a logical interaction structure, not necessarily a centralized database or a third autonomous agent. Assets may be private, mutually shared, or distributed according to consent and ownership. Local growth can precede qualified generalization; not every experience should be globally propagated.

## 7. Language as an emerging interaction asset

Language may be studied as a low-cost medium for activating intelligence already present at a receiving system. A signal can become useful when its interpretation and resulting action are repeatedly qualified through interaction.

A proposed experimental progression is G0 pre-language interaction; G1 signal–response association; G2 semantic qualification through feedback; G3 growing shared vocabulary; G4 compositional expressions; and G5 method and meta-language. Residuals from misunderstanding may motivate differentiation or correction of expressions.

The research hypothesis is that local task-level alignment can support cooperation without identical internal representations. A controlled laboratory should begin with no shared task vocabulary, while explicitly documenting any shared environment, signaling channel, and learning assumptions. Success would demonstrate an engineered emergence mechanism, not establish a historical theory of human language evolution.

## 8. AI Brain Units and interaction beyond prompts

An AI Brain Unit or agent may be a caller, responder, or both. Calling drivers can include natural language, CCC expressions, deltas, residuals, UTN references, SQL, method references, task graphs, constraints, event sequences, scoring structures, or FIU references. These are candidate payload types, not mandatory protocol fields.

A calling envelope should identify intent, payload type, applicable constraints, budget, authorization, and expected response. An echo envelope should identify response status, evidence, confidence, residuals, and cost, where applicable. Versioning and correlation identifiers support traceability.

Dynamic calling-path discovery may assemble temporary organizations of specialist units. Verified paths may be retained and distilled into Flow Intelligence Units (FIUs), reducing repeated exploration when conditions remain applicable. New residuals can reopen discovery. An agentic exploration process may thus become a reusable structured method, without assuming that every successful path generalizes.

## 9. Cross-System Perspective Translation Unit (CPTU)

![Perspective translation responsibility](../figures/Fig-006-Cross-System-Perspective-Translation-Unit.png)

CPTU isolates translation from A's calling localization perspectives into B's executable localization perspectives. It may reside at A, B, or an authorized interaction layer. Its output is a candidate set of target perspectives, drivers, applicability conditions, confidence estimates, and residuals.

### 9.1 Small-data explicit dispatch

A differential tree can organize known mappings, qualified examples, conditions, counterexamples, and references to translation methods. New cases may inherit candidate methods from nearby nodes, subject to verification. Rules, domain algorithms, or LLM-assisted proposals may be dispatched when suitable. Sparse data does not guarantee that a tree will outperform a statistical model.

### 9.2 Offline learned translation

Historical interactions can support ANN or Transformer training. A training record may include the source driver, target perspective and local driver, context, echoes, verification outcome, and cost. Multi-label classification, retrieval, ranking, or structured generation may be appropriate depending on the task. Successful historical outcomes are imperfect labels and can reflect selection bias or missing alternatives.

### 9.3 Hybrid learning and dual timescales

Online differential-tree growth can retain qualified local changes while offline model training periodically consolidates eligible experience. Tree-to-model distillation and model-to-tree candidate extraction are complementary research directions. Extracted mappings require independent qualification before becoming authoritative rules.

Dispatch should consider coverage, uncertainty, novelty, latency, cost, and error consequences rather than sample count alone. High-recall candidate generation followed by fine qualification can reduce premature exclusion. The target is downstream localization utility, not merely top-one translation accuracy.

## 10. Method learning and cross-system intelligence structures

The architecture separates method proposal, execution, and verification. Candidate methods must not become qualified merely because they were generated by an LLM, a Transformer, or a previously successful system.

Four interaction-learning targets are proposed: matching experience; perspective mappings; calling and echo methods; and interaction structures. These targets complement, rather than replace, the five orchestration-learning levels in Section 5.

Repeated interactions may produce a third logical structure containing shared vocabulary, qualified links, interaction evidence, reusable cooperation methods, and calling paths. This is a candidate secondary intelligence structure whose independent value should be tested through reuse, transfer, and adaptation experiments.

## 11. Worked conceptual example

A buyer system calls for a laptop suitable for extended mobile work. Its perspectives include portability, workload, mobility, and budget. A seller system instead indexes mass, battery endurance, processor capability, connectivity, price, and stock.

CPTU proposes several mappings, including mobility to battery and connectivity, and workload to processor and memory. These are candidate interpretations; the caller has not yet specified a workload or numerical thresholds. The seller performs authorized local filtering and returns candidate products with evidence and missing attributes. The caller groups responses, discovers that workload is unresolved, and issues a refined request. A qualified mapping may be retained for future similar interactions.

The reverse direction begins with a seller-side seed, such as a new product, and calls into eligible demand perspectives. Consent, recommendation objectives, and relevance constraints differ from buyer-initiated search. The same skeleton can organize both directions without asserting that their optimization problems are identical.

## 12. Comparative positioning and limitations

Relevant existing research includes information retrieval, recommender systems, matching theory, ontology alignment, federated query processing, service discovery, contract-net protocols, multi-agent systems, emergent communication, and workflow optimization. DSMEI proposes an integration of independently growing structural localization, adaptive interaction, in-situ intelligence, and method learning. Novelty and comparative advantage require a systematic literature review and controlled experiments; this paper does not claim priority over these fields.

Key risks include expensive perspective alignment, broadcast-like search growth, false-negative pruning, unreliable echoes, strategic distortion, privacy leakage, incompatible objectives, stale mappings, and uncontrolled recursive calling. A naive pairwise interaction may require work proportional to the product of system sizes. Differential trees do not automatically establish logarithmic complexity.

Control planes should enforce authorization, budgets, loop detection, termination, provenance, and rollback. Conflicting objectives require explicit domain-specific policies. Shared intelligence must not be confused with unrestricted sharing of private data.

## 13. Foundational propositions

| ID | Proposed proposition | Evidence status |
|---|---|---|
| DSMEI-P01 | A common interaction skeleton can organize multiple domain-specific interaction methods. | Proposed |
| DSMEI-P02 | Independently growing systems can interact without global structural isomorphism. | Proposed |
| DSMEI-P03 | Seed-to-driver generation is an isolatable method-learning responsibility. | Proposed |
| DSMEI-P04 | Qualified cross-perspective translation and local echo generation can support non-isomorphic localization. | Proposed |
| DSMEI-P05 | Adaptive recalling can improve outcomes under bounded cost in suitable tasks. | Proposed |
| DSMEI-P06 | Verified interaction histories can support reusable method learning and distillation. | Proposed |
| DSMEI-P07 | Repeated interactions can generate reusable cross-system intelligence structures. | Proposed |
| DSMEI-P08 | Dual-system interaction can be extended to controlled multi-system composition. | Proposed |

These propositions are research commitments to investigation, not established findings. Negative results should be retained as evidence and used to refine applicability conditions.

## 14. MVP validation roadmap

| Stage | Experiment | Baselines and measurements |
|---|---|---|
| MVP-A | Bidirectional supply-demand matching and algorithm adapters | Exhaustive matching, index and vector retrieval; precision, recall, visited nodes, latency, orchestration overhead |
| MVP-B | Hybrid perspective translation | Mapping tables, rules, trees, ANN, Transformer; perspective recall, calibration, downstream utility, adaptation cost |
| MVP-C | Brain Unit interaction and path retention | Prompt-only, structured messaging, fixed routing; task success, tokens, messages, cost, path reuse, error propagation |
| Exploratory | Emergent vocabulary and shared methods | Fixed vocabulary and signaling-game baselines; task success, communication cost, stability, compositional transfer |

Use matched task sets and resource budgets, time-separated or held-out evaluation, and ablations for translation, adaptive recalling, and retention. Include novel perspectives, counterexamples, asymmetric objectives, and unsuccessful interactions. Report overhead and failure cases alongside gains. No experimental measurements are asserted in this release proposal.

## 15. Relationship to the SI research program

DSMEI builds on Mountain-Echo Search and Structural Intelligence (MES-SI), Method Evolution and Transfer (MET), Dynamic Growing Method Learning and Iterative Localization (DGML-IFL), Language-Mediated Structural Intelligence (LMSI), Residual and Directional Intelligence (RDI), Per-Node Intelligence and CCC encoding research, Flow Intelligence Units (FIU), Node CCC Intelligence Inheritance (NCII), Evolutionary Freedom of Intelligence (EFI), and General Structure Transformer research. It also provides a concrete application of the Secondary SI paradigm through independently learnable responsibilities such as CPTU.

Selected project entry points (repository identifiers supplied by the research program; availability and release metadata have not been independently checked for this paper):

- [Mountain-Echo Search and Structural Intelligence](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence)
- [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer)
- [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence)
- [Flow Intelligence Units](https://github.com/sizhet/Flow-Intelligence-Units)
- [Node CCC Intelligence Inheritance](https://github.com/sizhet/Node-CCC-Intelligence-Inheritance)
- [Evolutionary Freedom of Intelligence](https://github.com/sizhet/Evolutionary-Freedom-of-Intelligence)

## 16. Research relay and conclusion

The dual system is the smallest unit of investigation, not the ultimate architectural limit. Multi-system interaction, recursive organization, autonomous algorithm refactoring, learned protocols, and intergenerational intelligence inheritance remain open research directions.

The central contribution proposed here is a shift from isolated search to interaction, from interaction to organization, and from organization to the potential production of new intelligence. Existing algorithms can enter this framework without losing their professional identity. Independently growing systems can exploit their local intelligence while learning to communicate and cooperate across structural boundaries.

The guiding research sequence is:

**Historical algorithm intelligence → qualified refactoring → independent in-situ growth → cross-system Mountain-Echo → shared language and methods → growing intelligence organization.**

The intended outcome is an open research framework in which intelligence responsibilities can be discovered, isolated, implemented, verified, and progressively evolved. Whether this produces superior systems, and under which conditions, is the central empirical question for the subsequent Relay Pieces.

## Planned companion documents

- [DSMEI-002 — From Single-System Search to Cross-System Interaction](DSMEI-002-From-Single-System-Search-to-Cross-System-Interaction.md)
- [DSMEI-007 — Cross-System Perspective Translation Intelligence](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md)
- [DSMEI-012 — From Algorithm Replacement to Algorithm Refactoring](DSMEI-012-From-Algorithm-Replacement-to-Algorithm-Refactoring.md)
- [DSMEI-016 — In-Situ Growth and Three-Site Intelligence Growth](DSMEI-016-In-Situ-Growth-and-Three-Site-Intelligence-Growth.md)
- [DSMEI-018 — From Pre-Language Interaction to Emergent Language](DSMEI-018-From-Pre-Language-Interaction-to-Emergent-Language.md)
- [DSMEI-021 — Mountain-Echo as an AI Brain Unit Interaction Primitive](DSMEI-021-Mountain-Echo-as-an-AI-Brain-Unit-Interaction-Primitive.md)
- [DSMEI-026 — Online Differential Tree Growth and Offline ANN Learning](DSMEI-026-Online-Differential-Tree-Growth-and-Offline-ANN-Learning.md)
- [Reference architecture specification](../specs/SPEC-001-DSMEI-Reference-Architecture.md)
- [Claims and evidence](../research/CLAIMS-AND-EVIDENCE.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

*Repository preparation note: companion documents and figure links follow the fixed v0.1.0 repository plan. They are forward references until the corresponding assets are generated.*

