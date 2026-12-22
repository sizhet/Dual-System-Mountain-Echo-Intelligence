# DSMEI Implementation — From a Minimal Interaction Seed to Growing Intelligence Systems

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Release:** v0.1.0  
**Status:** Implementation entry point and proposed development plan; not a released software package

> Build small, qualify independently, retain selectively, and grow recursively.

## 1. Purpose

This directory is the engineering entry point for converting DSMEI's research architecture into reproducible, independently verifiable software.

The first objective is not to implement the entire intelligence ecology. It is to demonstrate a modest but significant capability: **two independently organized systems can discover and use one another's qualified intelligence without first merging their internal structures or adopting a common internal localization tree.**

Once this interaction seed is qualified, subsequent experiments can investigate whether the interactions themselves produce reusable translation intelligence, calling methods, localized computation, shared semantics, secondary structures and cooperation methods.

The implementation program follows the [reference architecture](../specs/SPEC-001-DSMEI-Reference-Architecture.md), the [caller-side responsibility amendment](../discussions/DISC-008-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking.md), and the [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md).

At v0.1.0, the repository provides proposed specifications, illustrative laboratories, research registries and an evidence ledger. This README does not announce an installed runtime, a tested network service, a supported SDK, or autonomous method learning. Code fragments in the examples are starting fixtures; the evidence ledger describes the scope of the local experiments actually reported. The directory layout and interfaces below are proposals.

## 2. Engineering principles

1. **Independence first.** Each system owns its internal representation, local intelligence, resources and authority. An agreed interface does not require identical internal schemas.
2. **The caller learns how to call.** The caller owns task-level perspective selection, mapping qualification and driver choice. It may delegate translation execution, but not accountability for task-level suitability.
3. **The responder owns local execution.** It publishes authorized capability projections through an Intelligence Handshaking Profile (IHP), admits requests, selects local methods, qualifies echoes and controls disclosure.
4. **Direct when qualified; discover when uncertain.** Prefer known, applicable drivers. Use bounded Mountain-Echo exploration when discovery is needed.
5. **Refactor before replacing.** Preserve established algorithms behind explicit, qualified contracts when their behavior remains suitable.
6. **Compute and grow in situ.** Preserve local intelligence and move only authorized information needed by the interaction. Placement is an engineering choice, not a mandatory physical topology.
7. **Separate generation, execution and verification.** MET (Method Evolution and Transfer) requires independently auditable candidate generation, isolated execution and verification. Use MTE (Minimal Threshold Evolution) to prefer a minimal justified intervention that meets capability, cost and governance requirements.
8. **No automatic progression from candidate to active.** Evidence maturity, qualification, lifecycle and operation-specific authority are distinct. A successful call does not automatically qualify a reusable method.

## 3. The smallest implementable architecture

```mermaid
flowchart LR
  subgraph A["System A — caller"]
    S["Task seed"] --> C["Calling control plane"]
    P["Versioned IHP cache"] --> T["Caller-owned CPTU"]
    C --> T
    T --> D["Qualified driver"]
    E["Echo admission and grouping"] --> R["Decision and residual"]
    R -->|Bounded recall| C
  end
  subgraph B["System B — responder"]
    H["Authorized IHP projection"]
    G["Local admission"] --> L["Local localization and dispatch"]
    L --> X["In-situ execution"]
    X --> Q["Qualified echo"]
  end
  H --> P
  D --> G
  Q --> E
  R -. "Candidate learning evidence" .-> V["Independent qualification"]
  V -. "Authorized retention only" .-> J["Versioned interaction assets"]
```

A and B are roles in one interaction, not permanent system types. Either system may initiate a subsequent call. The interaction asset site is a logical ownership domain and need not be a third server.

The first implementation should launch two processes with independent namespaces and local stores. The caller must not read the responder's private store or import its internal schema merely to bypass perspective translation. A monolithic simulation may be a useful R0 fixture but is not evidence of R1 independence.

### 3.1 Contract boundaries

| Logical boundary | Minimum responsibility | Owner | Specification |
|---|---|---|---|
| Subject and seed | Identity, objective, constraints, delta and unresolved residuals | Caller | [SPEC-002](../specs/SPEC-002-Independent-System-and-Subject-Model.md), [SPEC-003](../specs/SPEC-003-Seed-Delta-and-Residual-Interface.md) |
| IHP | Versioned authorized projection of capabilities, semantics and interfaces | Responder | [SPEC-004](../specs/SPEC-004-Intelligence-Handshaking-Profile.md) |
| Cross-System Perspective Translation Unit (CPTU) | Select target perspective, preserve constraints, qualify mappings | Caller | [SPEC-005](../specs/SPEC-005-Caller-Side-Perspective-Mapping-and-Translation-Interface.md) |
| Generalized Calling Driver | Typed operation and context against an accepted target interface | Caller | [SPEC-006](../specs/SPEC-006-Generalized-Calling-Driver-Interface.md) |
| Calling control plane | Direct dispatch, bounded discovery, fallback, budgets, termination | Caller | [SPEC-007](../specs/SPEC-007-Calling-Control-Plane-and-Adaptive-Dispatch.md) |
| Per-node echo | Local applicability, authorization, execution result, limitations and evidence | Responder | [SPEC-008](../specs/SPEC-008-Per-Node-Echo-Intelligence-and-Response-Qualification.md) |
| Echo integration | Verify correlation and applicability, group evidence, locate residuals | Caller | [SPEC-009](../specs/SPEC-009-Echo-Integration-Grouping-and-Residual-Localization.md) |
| Growth and retention | Attribute learning to the responsible site; maintain scoped qualification | Relevant owners | [SPEC-010](../specs/SPEC-010-In-Situ-Computation-and-Three-Site-Intelligence-Growth.md), [SPEC-018](../specs/SPEC-018-Integrated-Validation-Governance-and-Evolution-Control.md) |

The parties share an interaction contract, not necessarily a common implementation language, persistence engine or localization algorithm.

## 4. Proposed implementation organization

The following layout is an optional development scaffold. Only this README is intended as the initial implementation-directory asset; the listed modules are **not existing files or installable packages**.

```text
implementation/
├── README.md
├── contracts/              # Typed records and versioned interface schemas
├── core/                   # Pure decision, evidence, residual and cost semantics
├── caller/                 # IHP cache, CPTU, driver generation, control plane
├── responder/              # IHP publisher, admission, local execution, echoes
├── adapters/               # Existing domain algorithms and independent schemas
├── cooperation/            # Qualified paths and shared interaction assets
├── registry_runtime/       # Operational registry, IDG, revisions and invalidation
├── learning/               # Isolated candidate generation and extraction
├── verification/           # Independent oracles and admission gates
├── baselines/              # Conventional reference implementations
├── fixtures/               # Synthetic, boundary and controlled-delta cases
├── tests/                  # Unit, contract, integration and failure tests
├── experiments/            # Frozen run manifests and benchmark harnesses
└── results/                # Raw results, decisions and residual records
```

A small Python reference implementation, standard serialization, a local process transport and simple deterministic stores are reasonable engineering starting choices. They are suggestions, not normative technology requirements. Select the smallest stack that permits independent process boundaries, authenticated read-only exchanges, reproducibility and explicit failure testing. No neural runtime is required at R0 or R1.

Avoid duplicating stable conceptual identifiers in code. The [machine-readable research registry](../registry/DSMEI-REGISTRY.json) contains candidate research assets; its records are not a runtime service-discovery catalog. The operational registry should maintain the applicable revision, qualification evidence, dependencies, lifecycle and grants separately.

## 5. First vertical slice: two independent procurement systems

Use the workload defined in the MVP roadmap, rather than inventing a new incompatible benchmark.

### Caller A

- Travel mass no greater than 1400 g.
- Price no greater than 100000 cents.
- Measured runtime no less than 540 minutes.

### Responder B

- Maintains device mass and charger mass as separate observations.
- Maintains price and measured runtime under its own field names and units.
- Publishes an authorized capability and semantic projection through its IHP.
- Executes admitted operations against local observations.

### Interaction trace

1. A obtains and validates B's current IHP projection.
2. A proposes the mapping `travel_mass = device_mass + charger_mass` and preserves the original hard constraint.
3. An independent fixture qualifies the mapping, including equality at the boundary, absent charger mass, incompatible units and differing meanings.
4. A selects a qualified direct driver, or performs bounded discovery if a suitable mapping has not been established.
5. B checks request identity, scope, revision, execution authority and disclosure authority before local execution.
6. B returns a typed echo with correlation, subject identity, evidence reference, version, response status and relevant limitations.
7. A admits only valid echoes and evaluates the task. A missing charger mass remains UNKNOWN for that predicate; another independently decisive FAIL may determine the conjunction.
8. A retains a residual for unresolved predicates and recalls only as justified by budgets, relevance and qualification.
9. If an interaction method appears reusable, register it as a candidate for independent verification and authorized retention.

Do not treat silence, timeout, transport failure, NOT_UNDERSTOOD or NOT_AUTHORIZED as a qualified negative echo. Decision-only evaluation may short-circuit; complete diagnostic mode must preserve relevant missing or conflicting evidence.

**Starting laboratories:** [EX-001](../examples/EX-001-Minimal-Dual-System-Mountain-Echo-Lab.md), [EX-002](../examples/EX-002-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking-Lab.md), [EX-003](../examples/EX-003-Generalized-Calling-Driver-and-Adaptive-Dispatch-Lab.md), [EX-004](../examples/EX-004-Per-Node-Echo-Intelligence-and-Response-Qualification-Lab.md), and [EX-006](../examples/EX-006-In-Situ-Computation-and-Three-Site-Intelligence-Growth-Lab.md).

## 6. Milestone-driven implementation sequence

The authoritative gate definitions and hypothesis assignments remain in the [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md). The table below is a development-oriented index, not a new qualification system.

| Stage | Primary implementation deliverable | Minimum verification scope | Roadmap gates |
|---|---|---|---|
| R0 — Local contracts | Deterministic decision oracle, evidence grouping, covariance-aware scoring and cost ledger | 27 three-valued conjunction cases; duplicate evidence, covariance and reproducible replay | MVP-AT-001–004 |
| R1 — Independent interaction | Separate processes, IHP, qualified caller-side translation, driver, admission and echoes | Schema mismatch, malformed profile, stale revision, timeout, authorization, termination and independent restarts | MVP-AT-005–010 |
| R2 — Persistent maintenance | Operational registry, IDG, delta journal, selective recall and legacy adapters | Restart recovery, reconciliation, conservative impact coverage, revocation, behavioral equivalence and indexed localization | MVP-AT-011–016 |
| R3 — Hybrid method learning | Isolated generator and executor, independent verifier, semantic residuals and optional neural proposals | Leakage controls, held-out classes and partners, ablations, retention and responsibility extraction | MVP-AT-017–022 |
| R4 — Collective learning | Composite IHP, joint contracts, bounded delegation, allocation and cooperation-method retention | Shared resource identity, reservation semantics, conditional inheritance, revocation and future-episode improvement | MVP-AT-023–028 |

Stages are capability and evidence milestones, not scheduled releases. Implementations may investigate later stages in isolation, but must not describe later capabilities as operationally qualified through earlier-stage evidence.

### 6.1 R2: grow intelligence without unnecessary reconstruction

Introduce differential-tree dispatch only after establishing a simple indexed or exhaustive baseline. Test adjacent-cell boundaries, incomplete dependencies, stale records and index maintenance costs.

Use the Intelligence Dependency Graph (IDG) to propose a conservative review set for semantic, evidence, capability, resource, authority and metadata deltas. Lineage is not equivalent to executable dependency. Missing or uncertain dependencies require conservative review. Reconcile duplicated, missed and out-of-order change events against authoritative versions.

A qualified method may be reused only when scope, revision, dependencies, lifecycle and authority still support the operation.

### 6.2 R3: grow methods, not just parameters

Implement the learning pipeline as independently auditable roles:

```text
Observed residual
  → candidate generation
  → isolated candidate execution
  → independent verification
  → scoped qualification or rejection
  → authorized retention
  → future-episode evaluation
```

The four explicit–implicit intelligence flows are:

- F1: explicit-to-implicit distillation from qualified experience.
- F2: implicit-to-explicit extraction of candidate methods or mappings.
- F3: explicit qualification of implicit proposals.
- F4: implicit guidance of explicit structural growth.

F1 and F2 are transfer mechanisms; F3 and F4 are assistance mechanisms. Neither model confidence nor agreement among models sharing evidence replaces independent verification.

### 6.3 R4: from temporary calling paths to qualified FIUs

A discovered calling path may nominate a Flow Intelligence Unit (FIU). Extraction, behavioral verification, dependency tracking and authorized retention are required before reuse. Qualification of every member and edge is necessary but insufficient for joint qualification. A feasible allocation is not a resource reservation; commitments require a separately qualified transactional or compensation contract.

BUSI is a complementary research home for evolving partner, cooperation and organization intelligence. DSMEI provides the underlying qualified interaction and composition mechanisms.

## 7. Verification and operational admission

For each operation, enforce independently applicable gates before reuse or execution:

- Technical qualification of the method for the actual input class.
- Compatible task scope, interface and revision.
- Fresh evidence and dependency versions.
- Operation-specific execution, disclosure, training, transfer and retention authority as applicable.
- Admissible lifecycle state and resource feasibility.
- Joint qualification for composite operations.

Hard gates are noncompensatory. A higher similarity, confidence or utility score cannot compensate for a failed mandatory gate. Unknown applicability must not silently become PASS.

Record failures as explicit outcomes. A rejected candidate, suspended asset or retired method is a legitimate result of controlled evolution. Permission withdrawal restricts affected future operations; invalidating a record does not undo completed external effects.

The [qualification registry](../registry/QUALIFICATION-AND-EVIDENCE-REGISTRY.md) and [integrated governance specification](../specs/SPEC-018-Integrated-Validation-Governance-and-Evolution-Control.md) provide the vocabulary and governing requirements.

## 8. Baselines and reproducible experiments

Start with conventional baselines that solve the same task at the same required quality:

- Exhaustive decision oracle and equivalent short-circuit evaluation.
- Typed RPC with manually authored schema adapters and ordinary service discovery.
- Versioned incremental cache, indexed joins and dependency/build graphs.
- Fixed workflow orchestration, conventional hybrid learning and constraint solvers at the appropriate later stages.

[EX-020](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md) illustrates why comparison with a weak baseline is insufficient. Its reported local synthetic run evaluates 15 predicates initially and 3 on update under full evaluation, versus 12 and 1 under the DSMEI reference skeleton. Ordinary short circuit uses 12 and 3; an equivalent conventional cache can also reach 12 and 1 analytically. These are bounded predicate counts, not wall-clock speedups or evidence of a unique architecture-specific advantage.

Every experimental run should retain:

- Code and fixture revisions, environment, seeds and configuration.
- The independently authored oracle and baseline definitions.
- Available information, authority and computation budgets.
- Raw outputs, evidence roots, trace identifiers and failure cases.
- Correctness, communication, latency, maintenance, verification and recovery costs as applicable.
- Qualification decisions with scope and limitations; open residuals.
- Distinct labels for observed measurements, analytical counts and hypothetical values.

Use [Benchmark Design](../research/BENCHMARK-DESIGN.md), [Metrics and Evaluation](../research/METRICS-AND-EVALUATION.md), [Experiment Protocol](../research/EXPERIMENT-PROTOCOL.md), and [Controlled Delta Experiments](../research/ABLATION-AND-CONTROLLED-DELTA-EXPERIMENTS.md) as the experimental contract. The [Claims and Evidence ledger](../research/CLAIMS-AND-EVIDENCE.md) governs what a result supports.

## 9. How to begin contributing

1. Choose one bounded research residual from the [open residuals ledger](../research/OPEN-RESIDUALS-AND-RELAY.md).
2. Select the applicable specification, hypothesis, baseline and acceptance gates.
3. Freeze an independently defined oracle and a small, inspectable fixture.
4. Implement the simplest correct approach before adding a more sophisticated intelligence structure.
5. Run positive, negative, boundary, missing-data, dependency and authority tests as relevant.
6. Compare with a strong conventional alternative including construction and maintenance effort.
7. Publish the reproducible trace, evidence status, limitations and unclosed residuals.
8. Propose retention or promotion only after scoped independent qualification.

Contributors need not adopt the entire DSMEI framework. A verified counterexample, a useful adapter, a simpler solution, or a rigorous negative result can improve the research program.

## 10. Navigation

| Need | Start with |
|---|---|
| Architectural context | [Root README](../README.md), [Research Map](../RESEARCH-MAP.md), [Glossary](../GLOSSARY.md) |
| Responsibility boundary | [DISC-008](../discussions/DISC-008-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking.md) |
| Integrated implementation seed | [EX-015](../examples/EX-015-End-to-End-DSMEI-Integrated-MVP-Lab.md), [EX-020](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md) |
| Method-asset refactoring | [SPEC-011](../specs/SPEC-011-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Interface.md), [EX-007](../examples/EX-007-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Lab.md) |
| Validation priorities | [MVP Roadmap](../research/MVP-VALIDATION-ROADMAP.md), [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md), [Research Priorities](../research/RESEARCH-PRIORITIES.md) |
| Research relay | [Relay Invitation](../RELAY-INVITATION.md), [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md) |

---

**The first implementation is a qualified seed, not a finished intelligence society. Its success is measured by what it makes reproducible, what it can safely reuse, and what new research questions it makes possible.**
