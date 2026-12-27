# Dual-System Mountain-Echo Intelligence (DSMEI)

*From Cross-System Localization and Algorithm Refactoring to In-Situ Growth, Emergent Language, and Self-Evolving Intelligence Orchestration.*

**Structural Intelligence (SI) research repository | v0.1.0 release preparation**

![DSMEI overview — conceptual research architecture](figures/Fig-001-DSMEI-Overview.png)

## 1. Abstract

DSMEI generalizes Mountain-Echo from localization within a single intelligence system to qualified interaction among independently organized and growing intelligence systems. The systems need not share identical localization perspectives, internal representations, methods, or organizational structures. A caller must discover how to use the qualified capabilities of another system, while the responder retains responsibility for its local admission, computation and evidence disclosure.

The research proposes a common interaction skeleton for supply and demand, cooperation, competition, cross-domain method transfer and Brain Unit interaction. Calling–Echoing–Grouping, generalized calling drivers, perspective translation, per-node echo qualification and adaptive recalling form the computational foundation. Algorithm refactoring, three-site intelligence growth, explicit–implicit co-growth, responsibility discovery and recursive composition extend this foundation toward growing cooperation intelligence.

The objective is not to replace mature algorithms indiscriminately, but to investigate whether their capabilities, interfaces, cooperation methods and organization can become independently qualified, reusable and evolving intelligence assets.

## 2. Start here

| Reader | Entry point |
|---|---|
| New researcher | [Foundational paper](papers/DSMEI-001-Dual-System-Mountain-Echo-Intelligence.md) |
| Architect | [Reference architecture](specs/SPEC-001-DSMEI-Reference-Architecture.md) |
| Engineer | [Minimal laboratory](examples/EX-001-Minimal-Dual-System-Mountain-Echo-Lab.md) and [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) |
| Scientific reviewer | [Claims and evidence](research/CLAIMS-AND-EVIDENCE.md), [hypotheses](research/TESTABLE-HYPOTHESES.md), [baselines](research/BASELINES-AND-RELATED-WORK.md) |
| Returning researcher | [High-water marks](research/HIGH-WATER-MARKS.md) and [DISC-008 amendment](discussions/DISC-008-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking.md) |
| Contributor | [Open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md) |

## 3. The architectural transition

**From searching within a structure to discovering qualified interactions between structures.**

```mermaid
flowchart LR
 A[Caller A: task and seed] --> M[Caller-owned perspective mapping]
 B[Responder B: qualified capability projection] -->|IHP and delta| M
 M --> D[Generalized calling driver]
 D --> C[Bounded dispatch]
 C --> E[Responder admission and local execution]
 E --> Q[Qualified echo]
 Q --> G[Caller grouping and residual localization]
 G -->|Adaptive recall| M
 G --> V[Independent method verification]
 V --> R[Authorized retention or research residual]
```

The Intelligence Handshaking Profile (IHP) exposes authorized, versioned capability and perspective projections, not the entire private intelligence structure. The caller owns task-level mapping and driver selection; physical translation may be delegated. The responder owns local capability declarations, admission and execution. Both sides verify the interaction within their respective responsibilities. This is the clarified architecture established in DISC-008; earlier papers should be read in light of that amendment and the current specifications.

**The responder publishes its qualified capabilities; the caller learns how to use them; both sides verify the interaction.**

Direct calling is preferred when qualified. Mountain-Echo discovery is used when uncertainty warrants bounded exploration. A seed is not necessarily a query, a prompt is only one possible calling driver, and silence is not negative evidence. Echoes distinguish positive, partial, negative, unknown, not understood, not authorized and deferred outcomes.

## 4. Five research directions

1. **Algorithm refactoring rather than replacement.** Preserve useful historical intelligence, expose qualified interfaces and separate responsibilities only where justified. An algorithm solo may remain sufficient; a symphony becomes useful when cooperation creates additional value.
2. **In-situ computation and growth.** Execute near qualified local evidence and capabilities when cost, authority and correctness permit. Growth may occur at the caller, responder and cross-system cooperation sites; these are logical responsibilities, not mandatory physical deployments.
3. **Interaction-driven language growth.** Repeated calling, echoing, discriminating probes and qualified shared reference may produce reusable semantics. The proposed pre-language-to-language pathway is a biomimetic research hypothesis, not an established account of human language origins. Consensus is not proof.
4. **Beyond prompt-based Brain Unit interaction.** Typed interaction primitives, dynamic calling paths and qualified cooperation methods can supplement language prompts. Temporary organizations may become FIUs after extraction, verification and authorized retention; this is not an automatic transition.
5. **Explicit–implicit intelligence co-growth.** Differential-tree dispatch and ANN/Transformer translation learning may complement each other. Four flows are distinguished: F1 explicit-to-implicit distillation, F2 implicit-to-explicit extraction, F3 explicit qualification of model proposals, F4 implicit guidance of explicit growth. F3/F4 are assistance, not necessarily distillation. Agreement from shared evidence does not establish independence.

## 5. Intelligence growth and governance

Three interacting loops organize the research: (a) calling, echoing, grouping and residual-driven recall; (b) method generation, execution, independent verification and retention; (c) responsibility discovery, reorganization and requalification. MET means **Method Evolution and Transfer**. MTE means **Minimal Threshold Evolution**: seek the smallest justified intervention meeting the required capability and governance thresholds, not a guaranteed global optimum.

An Intelligence Dependency Graph (IDG) supports selective invalidation under complete or conservatively maintained dependencies. Lineage is distinct from executable dependency. Conditional inheritance requires compatible scope, revision, evidence and authority. Joint qualification is separate from member and edge qualification; a feasible allocation plan is not a resource reservation.

Mandatory gates are noncompensatory: technical qualification, scope/revision compatibility, dependency freshness, operation-specific authority, lifecycle and resource feasibility. Scores cannot override failed gates. Evidence maturity, qualification and operational admission remain distinct. Simplification, suspension and retirement are legitimate evolutionary outcomes.

## 6. Research and engineering status

The repository is a research design and reference-laboratory collection, not a production distributed system. The [evidence ledger](research/CLAIMS-AND-EVIDENCE.md) distinguishes 19 architectural/engineering claims and four conditional formal properties. Local synthetic examples illustrate bounded mechanisms; they do not establish system-level superiority, autonomous method learning or a self-evolving intelligence society. Conventional incremental caches, typed RPC, schema adapters, workflow engines and constraint solvers are strong comparison baselines, not straw men.

The five proposed research stages are:

| Stage | Scope | Hypotheses | Acceptance criteria |
|---|---|---:|---:|
| R0 | Local formal correctness and measurement | 3 | 4 |
| R1 | Independent read-only systems, IHP and qualified interaction | 5 | 6 |
| R2 | Persistent evidence, incremental maintenance and refactoring | 5 | 6 |
| R3 | Hybrid learning, semantic growth and held-out transfer | 7 | 6 |
| R4 | Recursive cooperation, allocation and collective learning | 3 | 6 |

These are qualification stages, not calendar commitments. See [research priorities](research/RESEARCH-PRIORITIES.md), [benchmark design](research/BENCHMARK-DESIGN.md), [metrics](research/METRICS-AND-EVALUATION.md), [experiment protocol](research/EXPERIMENT-PROTOCOL.md) and [controlled delta experiments](research/ABLATION-AND-CONTROLLED-DELTA-EXPERIMENTS.md). The 23 hypotheses, 10 benchmark suites, 30 candidate metrics and 14 ablation suites are research designs, not completed experiments. No universal weights, sample sizes or performance thresholds are asserted.

## 7. Repository organization and release scope

The initial planning manifest proposed 153 files. The revised target is 159, excluding the planning manifest itself: one additional discussion and two net additional research documents. The following inventory reflects actual generated text filenames, rather than obsolete planned names. Figures use the intended canonical filenames; final assembly, renaming, image review and release metadata remain release tasks.

| Directory | Revised count | Responsibility |
|---|---:|---|
| papers/ | 30 | Conceptual research series |
| specs/ | 18 | Engineering contracts |
| examples/ | 20 | Reference laboratories |
| extensions/ | 14 | Research extensions |
| registry/ | 12 | Stable research identifiers and structured catalog |
| research/ | 16 | Evidence, experiments and roadmap |
| discussions/ | 8 | Research provenance and amendments |
| figures/ | 24 | Conceptual visual assets |
| root | 14 | Navigation and release assets |
| implementation/ | 1 | Implementation entry |
| relay/ | 1 | Contribution entry |
| **Total target** | **159** | Not a completed release count |

The specifications, examples, extensions and registry were reorganized without increasing their counts. Numeric IDs alone must not be used to resolve links from the original plan: several IDs now designate different responsibilities. Research changes include `HIGH-WATER-MARKS.md` replacing `RESEARCH-HIGH-WATER-MARKS.md`, and the original combined benchmark protocol being separated into benchmark design, metrics and experiment protocol. DISC-008 records the caller-side responsibility amendment.

## 8. Actual text asset index

### `papers/` — 30 files

- [DSMEI-001-Dual-System-Mountain-Echo-Intelligence.md](papers/DSMEI-001-Dual-System-Mountain-Echo-Intelligence.md)
- [DSMEI-002-From-Single-System-Search-to-Cross-System-Interaction.md](papers/DSMEI-002-From-Single-System-Search-to-Cross-System-Interaction.md)
- [DSMEI-003-Independent-Growing-Intelligence-Systems.md](papers/DSMEI-003-Independent-Growing-Intelligence-Systems.md)
- [DSMEI-004-Seed-Driven-and-Growth-Driven-Mountain-Echo.md](papers/DSMEI-004-Seed-Driven-and-Growth-Driven-Mountain-Echo.md)
- [DSMEI-005-Generalized-Calling-Echo-and-Recalling-Architecture.md](papers/DSMEI-005-Generalized-Calling-Echo-and-Recalling-Architecture.md)
- [DSMEI-006-Seed-to-Calling-Driver-Generation.md](papers/DSMEI-006-Seed-to-Calling-Driver-Generation.md)
- [DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md](papers/DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md)
- [DSMEI-008-Differential-Tree-Based-Translation-and-Method-Dispatch.md](papers/DSMEI-008-Differential-Tree-Based-Translation-and-Method-Dispatch.md)
- [DSMEI-009-ANN-and-Transformer-Based-Perspective-Translation.md](papers/DSMEI-009-ANN-and-Transformer-Based-Perspective-Translation.md)
- [DSMEI-010-Per-Node-Echo-Intelligence-and-Response-Qualification.md](papers/DSMEI-010-Per-Node-Echo-Intelligence-and-Response-Qualification.md)
- [DSMEI-011-Echo-Integration-Grouping-and-Adaptive-Recalling.md](papers/DSMEI-011-Echo-Integration-Grouping-and-Adaptive-Recalling.md)
- [DSMEI-012-From-Algorithm-Replacement-to-Algorithm-Refactoring.md](papers/DSMEI-012-From-Algorithm-Replacement-to-Algorithm-Refactoring.md)
- [DSMEI-013-Intelligence-Ready-Algorithms-and-Open-Method-Interfaces.md](papers/DSMEI-013-Intelligence-Ready-Algorithms-and-Open-Method-Interfaces.md)
- [DSMEI-014-From-Algorithm-Solos-to-Self-Evolving-Intelligence-Symphonies.md](papers/DSMEI-014-From-Algorithm-Solos-to-Self-Evolving-Intelligence-Symphonies.md)
- [DSMEI-015-In-Situ-Computation-and-Intelligence-Locality.md](papers/DSMEI-015-In-Situ-Computation-and-Intelligence-Locality.md)
- [DSMEI-016-In-Situ-Growth-and-Three-Site-Intelligence-Growth.md](papers/DSMEI-016-In-Situ-Growth-and-Three-Site-Intelligence-Growth.md)
- [DSMEI-017-Human-Interaction-as-a-Biomimetic-Foundation.md](papers/DSMEI-017-Human-Interaction-as-a-Biomimetic-Foundation.md)
- [DSMEI-018-From-Pre-Language-Interaction-to-Emergent-Language.md](papers/DSMEI-018-From-Pre-Language-Interaction-to-Emergent-Language.md)
- [DSMEI-019-Language-as-an-In-Situ-Intelligence-Calling-Medium.md](papers/DSMEI-019-Language-as-an-In-Situ-Intelligence-Calling-Medium.md)
- [DSMEI-020-Residual-Driven-Language-Growth-and-Low-Cost-Consensus.md](papers/DSMEI-020-Residual-Driven-Language-Growth-and-Low-Cost-Consensus.md)
- [DSMEI-021-Mountain-Echo-as-an-AI-Brain-Unit-Interaction-Primitive.md](papers/DSMEI-021-Mountain-Echo-as-an-AI-Brain-Unit-Interaction-Primitive.md)
- [DSMEI-022-Beyond-Prompts-Generalized-Structural-Calling-Drivers.md](papers/DSMEI-022-Beyond-Prompts-Generalized-Structural-Calling-Drivers.md)
- [DSMEI-023-Dynamic-Calling-Path-Discovery-and-Intelligence-Organization.md](papers/DSMEI-023-Dynamic-Calling-Path-Discovery-and-Intelligence-Organization.md)
- [DSMEI-024-From-Agentic-Interaction-to-Growing-FIU-Ecology.md](papers/DSMEI-024-From-Agentic-Interaction-to-Growing-FIU-Ecology.md)
- [DSMEI-025-Growing-Interaction-Protocols-and-Shared-Intelligence.md](papers/DSMEI-025-Growing-Interaction-Protocols-and-Shared-Intelligence.md)
- [DSMEI-026-Online-Differential-Tree-Growth-and-Offline-ANN-Learning.md](papers/DSMEI-026-Online-Differential-Tree-Growth-and-Offline-ANN-Learning.md)
- [DSMEI-027-Bidirectional-Distillation-and-Hybrid-Translation-Intelligence.md](papers/DSMEI-027-Bidirectional-Distillation-and-Hybrid-Translation-Intelligence.md)
- [DSMEI-028-Cross-System-Method-Learning-and-Secondary-Intelligence-Structures.md](papers/DSMEI-028-Cross-System-Method-Learning-and-Secondary-Intelligence-Structures.md)
- [DSMEI-029-Multi-System-Mountain-Echo-and-Recursive-Intelligence-Composition.md](papers/DSMEI-029-Multi-System-Mountain-Echo-and-Recursive-Intelligence-Composition.md)
- [DSMEI-030-Comparative-Advantages-Open-Residuals-and-Research-Outlook.md](papers/DSMEI-030-Comparative-Advantages-Open-Residuals-and-Research-Outlook.md)

### `specs/` — 18 files

- [SPEC-001-DSMEI-Reference-Architecture.md](specs/SPEC-001-DSMEI-Reference-Architecture.md)
- [SPEC-002-Independent-System-and-Subject-Model.md](specs/SPEC-002-Independent-System-and-Subject-Model.md)
- [SPEC-003-Seed-Delta-and-Residual-Interface.md](specs/SPEC-003-Seed-Delta-and-Residual-Interface.md)
- [SPEC-004-Intelligence-Handshaking-Profile.md](specs/SPEC-004-Intelligence-Handshaking-Profile.md)
- [SPEC-005-Caller-Side-Perspective-Mapping-and-Translation-Interface.md](specs/SPEC-005-Caller-Side-Perspective-Mapping-and-Translation-Interface.md)
- [SPEC-006-Generalized-Calling-Driver-Interface.md](specs/SPEC-006-Generalized-Calling-Driver-Interface.md)
- [SPEC-007-Calling-Control-Plane-and-Adaptive-Dispatch.md](specs/SPEC-007-Calling-Control-Plane-and-Adaptive-Dispatch.md)
- [SPEC-008-Per-Node-Echo-Intelligence-and-Response-Qualification.md](specs/SPEC-008-Per-Node-Echo-Intelligence-and-Response-Qualification.md)
- [SPEC-009-Echo-Integration-Grouping-and-Residual-Localization.md](specs/SPEC-009-Echo-Integration-Grouping-and-Residual-Localization.md)
- [SPEC-010-In-Situ-Computation-and-Three-Site-Intelligence-Growth.md](specs/SPEC-010-In-Situ-Computation-and-Three-Site-Intelligence-Growth.md)
- [SPEC-011-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Interface.md](specs/SPEC-011-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Interface.md)
- [SPEC-012-Interaction-Driven-Language-Growth-and-Semantic-Qualification.md](specs/SPEC-012-Interaction-Driven-Language-Growth-and-Semantic-Qualification.md)
- [SPEC-013-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths.md](specs/SPEC-013-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths.md)
- [SPEC-014-Growing-Interaction-Protocol-and-Intelligence-Interoperability.md](specs/SPEC-014-Growing-Interaction-Protocol-and-Intelligence-Interoperability.md)
- [SPEC-015-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation.md](specs/SPEC-015-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation.md)
- [SPEC-016-Recursive-Multi-System-Composition-and-Intelligence-Orchestration.md](specs/SPEC-016-Recursive-Multi-System-Composition-and-Intelligence-Orchestration.md)
- [SPEC-017-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution.md](specs/SPEC-017-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution.md)
- [SPEC-018-Integrated-Validation-Governance-and-Evolution-Control.md](specs/SPEC-018-Integrated-Validation-Governance-and-Evolution-Control.md)

### `examples/` — 20 files

- [EX-001-Minimal-Dual-System-Mountain-Echo-Lab.md](examples/EX-001-Minimal-Dual-System-Mountain-Echo-Lab.md)
- [EX-002-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking-Lab.md](examples/EX-002-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking-Lab.md)
- [EX-003-Generalized-Calling-Driver-and-Adaptive-Dispatch-Lab.md](examples/EX-003-Generalized-Calling-Driver-and-Adaptive-Dispatch-Lab.md)
- [EX-004-Per-Node-Echo-Intelligence-and-Response-Qualification-Lab.md](examples/EX-004-Per-Node-Echo-Intelligence-and-Response-Qualification-Lab.md)
- [EX-005-Echo-Integration-Grouping-and-Residual-Localization-Lab.md](examples/EX-005-Echo-Integration-Grouping-and-Residual-Localization-Lab.md)
- [EX-006-In-Situ-Computation-and-Three-Site-Intelligence-Growth-Lab.md](examples/EX-006-In-Situ-Computation-and-Three-Site-Intelligence-Growth-Lab.md)
- [EX-007-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Lab.md](examples/EX-007-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Lab.md)
- [EX-008-Interaction-Driven-Language-Growth-and-Semantic-Qualification-Lab.md](examples/EX-008-Interaction-Driven-Language-Growth-and-Semantic-Qualification-Lab.md)
- [EX-009-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths-Lab.md](examples/EX-009-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths-Lab.md)
- [EX-010-Growing-Interaction-Protocol-and-Intelligence-Interoperability-Lab.md](examples/EX-010-Growing-Interaction-Protocol-and-Intelligence-Interoperability-Lab.md)
- [EX-011-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation-Lab.md](examples/EX-011-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation-Lab.md)
- [EX-012-Recursive-Multi-System-Composition-and-Intelligence-Orchestration-Lab.md](examples/EX-012-Recursive-Multi-System-Composition-and-Intelligence-Orchestration-Lab.md)
- [EX-013-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution-Lab.md](examples/EX-013-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution-Lab.md)
- [EX-014-Integrated-Validation-Governance-and-Evolution-Control-Lab.md](examples/EX-014-Integrated-Validation-Governance-and-Evolution-Control-Lab.md)
- [EX-015-End-to-End-DSMEI-Integrated-MVP-Lab.md](examples/EX-015-End-to-End-DSMEI-Integrated-MVP-Lab.md)
- [EX-016-Cross-Domain-DSMEI-Application-and-Algorithm-Refactoring-Lab.md](examples/EX-016-Cross-Domain-DSMEI-Application-and-Algorithm-Refactoring-Lab.md)
- [EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab.md](examples/EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab.md)
- [EX-018-Multi-System-Competition-Cooperation-and-Collective-Intelligence-Lab.md](examples/EX-018-Multi-System-Competition-Cooperation-and-Collective-Intelligence-Lab.md)
- [EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md](examples/EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md)
- [EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md](examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md)

### `extensions/` — 14 files

- [EXT-001-Generalized-Multi-System-Mountain-Echo-Intelligence.md](extensions/EXT-001-Generalized-Multi-System-Mountain-Echo-Intelligence.md)
- [EXT-002-Growing-Cross-System-Perspective-Translation-Intelligence.md](extensions/EXT-002-Growing-Cross-System-Perspective-Translation-Intelligence.md)
- [EXT-003-Generalized-Calling-Driver-Intelligence-and-Method-Learning.md](extensions/EXT-003-Generalized-Calling-Driver-Intelligence-and-Method-Learning.md)
- [EXT-004-Growing-Calling-Path-Intelligence-and-Recursive-Method-Composition.md](extensions/EXT-004-Growing-Calling-Path-Intelligence-and-Recursive-Method-Composition.md)
- [EXT-005-Growing-Interaction-Protocol-and-Emergent-Language-Intelligence.md](extensions/EXT-005-Growing-Interaction-Protocol-and-Emergent-Language-Intelligence.md)
- [EXT-006-In-Situ-Computation-and-Multi-Site-Intelligence-Growth.md](extensions/EXT-006-In-Situ-Computation-and-Multi-Site-Intelligence-Growth.md)
- [EXT-007-Algorithm-Refactoring-and-Growing-Intelligence-Ready-Assets.md](extensions/EXT-007-Algorithm-Refactoring-and-Growing-Intelligence-Ready-Assets.md)
- [EXT-008-Intelligence-Responsibility-Discovery-and-Adaptive-Secondary-Structure-Evolution.md](extensions/EXT-008-Intelligence-Responsibility-Discovery-and-Adaptive-Secondary-Structure-Evolution.md)
- [EXT-009-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation.md](extensions/EXT-009-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation.md)
- [EXT-010-Echo-Integration-Scoring-Trees-and-Uncertainty-Aware-Intelligence.md](extensions/EXT-010-Echo-Integration-Scoring-Trees-and-Uncertainty-Aware-Intelligence.md)
- [EXT-011-Dynamic-Supply-Demand-Matching-and-Mutual-Intelligence-Evolution.md](extensions/EXT-011-Dynamic-Supply-Demand-Matching-and-Mutual-Intelligence-Evolution.md)
- [EXT-012-Recursive-Multi-System-Composition-and-Collective-Intelligence-Orchestration.md](extensions/EXT-012-Recursive-Multi-System-Composition-and-Collective-Intelligence-Orchestration.md)
- [EXT-013-Cross-System-Method-Learning-and-Collective-Intelligence-Inheritance.md](extensions/EXT-013-Cross-System-Method-Learning-and-Collective-Intelligence-Inheritance.md)
- [EXT-014-Open-Ended-Intelligence-Evolution-and-DSMEI-Research-Outlook.md](extensions/EXT-014-Open-Ended-Intelligence-Evolution-and-DSMEI-Research-Outlook.md)

### `registry/` — 12 files

- [CALLING-DRIVER-REGISTRY.md](registry/CALLING-DRIVER-REGISTRY.md)
- [CONCEPT-REGISTRY.md](registry/CONCEPT-REGISTRY.md)
- [DSMEI-REGISTRY.json](registry/DSMEI-REGISTRY.json)
- [ECHO-CONTRACT-REGISTRY.md](registry/ECHO-CONTRACT-REGISTRY.md)
- [IHP-REGISTRY.md](registry/IHP-REGISTRY.md)
- [INTELLIGENCE-DEPENDENCY-GRAPH-REGISTRY.md](registry/INTELLIGENCE-DEPENDENCY-GRAPH-REGISTRY.md)
- [INTELLIGENCE-STRUCTURE-REGISTRY.md](registry/INTELLIGENCE-STRUCTURE-REGISTRY.md)
- [INTERACTION-PRIMITIVE-REGISTRY.md](registry/INTERACTION-PRIMITIVE-REGISTRY.md)
- [METHOD-REGISTRY.md](registry/METHOD-REGISTRY.md)
- [PERSPECTIVE-REGISTRY.md](registry/PERSPECTIVE-REGISTRY.md)
- [QUALIFICATION-AND-EVIDENCE-REGISTRY.md](registry/QUALIFICATION-AND-EVIDENCE-REGISTRY.md)
- [README.md](registry/README.md)

### `research/` — 16 files

- [ABLATION-AND-CONTROLLED-DELTA-EXPERIMENTS.md](research/ABLATION-AND-CONTROLLED-DELTA-EXPERIMENTS.md)
- [BASELINES-AND-RELATED-WORK.md](research/BASELINES-AND-RELATED-WORK.md)
- [BENCHMARK-DESIGN.md](research/BENCHMARK-DESIGN.md)
- [CLAIMS-AND-EVIDENCE.md](research/CLAIMS-AND-EVIDENCE.md)
- [COMPARATIVE-ADVANTAGES-AND-LIMITATIONS.md](research/COMPARATIVE-ADVANTAGES-AND-LIMITATIONS.md)
- [EXPERIMENT-PROTOCOL.md](research/EXPERIMENT-PROTOCOL.md)
- [GUIDING-PRINCIPLES.md](research/GUIDING-PRINCIPLES.md)
- [HIGH-WATER-MARKS.md](research/HIGH-WATER-MARKS.md)
- [METRICS-AND-EVALUATION.md](research/METRICS-AND-EVALUATION.md)
- [MVP-VALIDATION-ROADMAP.md](research/MVP-VALIDATION-ROADMAP.md)
- [OPEN-RESIDUALS-AND-RELAY.md](research/OPEN-RESIDUALS-AND-RELAY.md)
- [RESEARCH-PRIORITIES.md](research/RESEARCH-PRIORITIES.md)
- [TESTABLE-HYPOTHESES.md](research/TESTABLE-HYPOTHESES.md)
- [DBM-SI-Series-of-gitHub-Repositories.md](research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)
- [DBM-SI-Series-of-gitHub-Repositories.pdf](research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.pdf)
- [README.md](research/README.md)

### `discussions/` — 8 files

- [DISC-001-Original-Dual-System-Mountain-Echo-Proposal.md](discussions/DISC-001-Original-Dual-System-Mountain-Echo-Proposal.md)
- [DISC-002-From-Algorithm-Solos-to-Intelligence-Symphonies.md](discussions/DISC-002-From-Algorithm-Solos-to-Intelligence-Symphonies.md)
- [DISC-003-In-Situ-Computation-and-In-Situ-Growth.md](discussions/DISC-003-In-Situ-Computation-and-In-Situ-Growth.md)
- [DISC-004-Did-Human-Language-Grow-through-Mountain-Echo.md](discussions/DISC-004-Did-Human-Language-Grow-through-Mountain-Echo.md)
- [DISC-005-Brain-Unit-Interaction-Beyond-Language-Prompts.md](discussions/DISC-005-Brain-Unit-Interaction-Beyond-Language-Prompts.md)
- [DISC-006-Perspective-Translation-as-an-Isolated-Learning-Problem.md](discussions/DISC-006-Perspective-Translation-as-an-Isolated-Learning-Problem.md)
- [DISC-007-Integrated-Consensus-and-Research-Reflections.md](discussions/DISC-007-Integrated-Consensus-and-Research-Reflections.md)
- [DISC-008-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking.md](discussions/DISC-008-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking.md)

## 9. Figure inventory

The following 24 conceptual figures are intended for the `figures/` directory. They illustrate proposed mechanisms and research horizons rather than independently validated performance. Review all labels, numerical illustrations, responsibility assignments and roadmap stages against the current specifications before publication. In particular, the roadmap is R0–R4 and has no committed week-by-week schedule.

- `Fig-001-DSMEI-Overview.png`
- `Fig-002-From-Single-System-to-Dual-System-Mountain-Echo.png`
- `Fig-003-Independent-Non-Isomorphic-Localization-Structures.png`
- `Fig-004-Seed-to-Calling-Driver-Generation.png`
- `Fig-005-Generalized-Calling-Echo-and-Recalling-Loop.png`
- `Fig-006-Cross-System-Perspective-Translation-Unit.png`
- `Fig-007-Small-Data-Differential-Tree-Dispatch.png`
- `Fig-008-Offline-ANN-and-Transformer-Translation-Learning.png`
- `Fig-009-Per-Node-Echo-Intelligence-and-Qualification.png`
- `Fig-010-Echo-Integration-and-Adaptive-Recalling.png`
- `Fig-011-Existing-Algorithm-Refactoring-Architecture.png`
- `Fig-012-From-Algorithm-Solos-to-Self-Evolving-Symphonies.png`
- `Fig-013-Centralized-versus-In-Situ-Computation.png`
- `Fig-014-Three-Site-Intelligence-Growth.png`
- `Fig-015-From-Pre-Language-Interaction-to-Emergent-Language.png`
- `Fig-016-Language-Mediated-In-Situ-Intelligence-Activation.png`
- `Fig-017-Residual-Driven-Language-and-Consensus-Growth.png`
- `Fig-018-Beyond-Prompt-Based-Brain-Unit-Interaction.png`
- `Fig-019-Dynamic-Calling-Path-Discovery.png`
- `Fig-020-From-Temporary-Intelligence-Organization-to-FIU.png`
- `Fig-021-Online-Tree-Growth-and-Offline-ANN-Learning.png`
- `Fig-022-Bidirectional-Distillation-and-Hybrid-Control-Plane.png`
- `Fig-023-Recursive-Multi-System-Intelligence-Ecology.png`
- `Fig-024-DSMEI-MVP-Roadmap-and-Research-Horizons.png`

## 10. Research relationships and open horizons

DSMEI is the primary research home for qualified cross-system interaction. Related SI directions provide complementary responsibilities: Mountain-Echo Search for localization; SISL for secondary structures and responsibility separation; NCII for conditional inheritance; MET for method learning; FIU for reusable flow intelligence; EFI for open-ended evolution; LMSI for language-mediated intelligence; and Brain Unit Society Intelligence (BUSI) for growing partner intelligence and organizational cooperation. These relationships are research interfaces, not claims of completed interoperability.

Potential application domains include supply–demand matching, search and recommendation, market informetrics, geoscience, robotics and engineering coordination. Each requires domain-specific evidence, permissions, baselines and qualification. Cross-domain applicability remains a hypothesis until tested.

## 11. Reproduction and contribution

Begin with the minimal laboratory and the corresponding specifications. Run reference snippets in an isolated environment with their stated dependencies. Record exact revisions, workload, oracle, baseline, random seeds, raw outputs, failures and resource costs. Do not infer successful execution from the presence of code in a Markdown document. No package installation or production deployment command is promised by this release preparation.

Contributions should identify a stable claim or residual, propose a bounded intervention, specify a strong baseline and independent verification, and retain negative as well as positive evidence. The preferred organization is **Focused Core, Distributed Research, Open Relay, Collective Learning**. One primary research home may have multiple qualified research links.

## 12. Release assets and citation

**Human Author and Research Lead:** Sizhe Tan  
**AI Research Collaborator:** GPT-Obot (ChatGPT, OpenAI)  
**Version:** v0.1.0  
**License:** [Apache-2.0](LICENSE)  
**DOI:** 10.5281/zenodo.25698329 

**Repository:** [Dual-System-Mountain-Echo-Intelligence](https://github.com/sizhet/Dual-System-Mountain-Echo-Intelligence)

The remaining root assets in the revised plan are `RESEARCH-MAP.md`, `GLOSSARY.md`, `FIGURE-INDEX.md`, `AUTHORS-REFLECTION.md`, `FUTURE-DIRECTIONS.md`, `RELAY-INVITATION.md`, `CHANGELOG.md`, `CITATION.cff`, `zenodo.json`, `LICENSE`, `GitHub-Release-Notes-v0.1.0.md`, `ResearchGate-Description.txt` and `DSMEI-v0.1.0-ResearchGate-Overview.pdf`. The implementation and relay directories each have a planned README. These filenames are listed as planned assets rather than active links until assembled.

Suggested provisional citation: *Dual-System Mountain-Echo Intelligence (DSMEI): From Cross-System Localization and Algorithm Refactoring to In-Situ Growth, Emergent Language, and Self-Evolving Intelligence Orchestration*, v0.1.0 research repository. Use the final citation metadata and license when published. No DOI, license terms or release date are invented here. `zenodo.json` is the non-hidden delivery filename; configure the final archive integration as required.

---

## DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

**From intelligence interaction to growing cooperation; from algorithm solos to evidence-governed, self-evolving intelligence organization.**
