# DSMEI Research Program

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
*From Cross-System Localization and Algorithm Refactoring to In-Situ Growth, Emergent Language, and Self-Evolving Intelligence Orchestration*  
**Research navigation · v0.1.0**

## 1. Purpose and research posture

This directory organizes the scientific and engineering research responsibilities of DSMEI. It connects architectural proposals to falsifiable claims, strong comparators, bottom-up implementation, reproducible experiments, and open research relay. It is not a report of a completed autonomous intelligence system.

The central question is whether independently growing intelligence systems can establish qualified interactions and subsequently learn better methods of interaction, cooperation, and organization. The research does not require identical internal representations or centralized ownership. Existing algorithms are intelligence assets to be reused or refactored when justified, not automatically replaced.

**Focused Core, Distributed Research, Open Relay, Collective Learning.**

## 2. Research directory map

The thirteen companion documents are organized into five divisions. This README is the fourteenth file and serves as the navigation layer.

| Division | Document | Primary research responsibility |
|---|---|---|
| I — Foundations | [GUIDING-PRINCIPLES.md](GUIDING-PRINCIPLES.md) | Fifteen principles governing interaction, responsibility, evidence and evolution. |
| I — Foundations | [HIGH-WATER-MARKS.md](HIGH-WATER-MARKS.md) | Fifteen conceptual advances, their engineering implications and qualification boundaries. |
| II — Scientific claims | [CLAIMS-AND-EVIDENCE.md](CLAIMS-AND-EVIDENCE.md) | Twenty-three claims, conditional formal properties and current evidence status. |
| II — Scientific claims | [TESTABLE-HYPOTHESES.md](TESTABLE-HYPOTHESES.md) | Twenty-three testable hypotheses, interventions, comparators and falsification conditions. |
| II — Scientific claims | [BASELINES-AND-RELATED-WORK.md](BASELINES-AND-RELATED-WORK.md) | Twelve related research families and five comparison roles; representative rather than exhaustive literature coverage. |
| II — Scientific claims | [COMPARATIVE-ADVANTAGES-AND-LIMITATIONS.md](COMPARATIVE-ADVANTAGES-AND-LIMITATIONS.md) | Fifteen comparative directions, four conditional formal properties and eight system-wide limitations. |
| III — Engineering | [MVP-VALIDATION-ROADMAP.md](MVP-VALIDATION-ROADMAP.md) | Five implementation stages and twenty-eight proposed acceptance criteria. |
| III — Engineering | [RESEARCH-PRIORITIES.md](RESEARCH-PRIORITIES.md) | Thirteen work packages, prerequisite relations and P0–P2 research priorities. |
| IV — Experiments | [BENCHMARK-DESIGN.md](BENCHMARK-DESIGN.md) | Ten benchmark suites and controlled workload construction. |
| IV — Experiments | [METRICS-AND-EVALUATION.md](METRICS-AND-EVALUATION.md) | Thirty candidate metrics, uncertainty and lifecycle evaluation. |
| IV — Experiments | [EXPERIMENT-PROTOCOL.md](EXPERIMENT-PROTOCOL.md) | Twelve experimental gates, preregistration, independent verification and evidence governance. |
| IV — Experiments | [ABLATION-AND-CONTROLLED-DELTA-EXPERIMENTS.md](ABLATION-AND-CONTROLLED-DELTA-EXPERIMENTS.md) | Four intervention families, fourteen experimental suites and factorial research programs. |
| V — Open research | [OPEN-RESIDUALS-AND-RELAY.md](OPEN-RESIDUALS-AND-RELAY.md) | Twenty-three open residuals and six candidate relay directions. |

These counts describe research design assets, not completed implementations or independent experimental confirmations. A claim, its hypothesis and its residual are related records, not three independent pieces of evidence.

## 3. Reading and working paths

| Reader | Recommended sequence |
|---|---|
| New researcher | Guiding Principles → High-Water Marks → Comparative Advantages and Limitations |
| Scientific reviewer | Claims and Evidence → Testable Hypotheses → Baselines and Related Work → Experiment Protocol |
| MVP engineer | MVP Validation Roadmap → Research Priorities → Benchmark Design → Metrics and Evaluation |
| Experimental researcher | Testable Hypotheses → Experiment Protocol → Ablation and Controlled Delta Experiments → Claims and Evidence |
| Relay contributor | Open Residuals and Relay → Research Priorities → relevant hypothesis and example → Experiment Protocol |
| Returning researcher or AI-assisted reader | High-Water Marks → original discussions → current evidence ledger → unresolved residuals |

The last path is intended to recover the context and limits of historical research understanding, rather than merely retrieve conclusions. An AI-assisted summary is not independent evidence and should be checked against the underlying records.

## 4. Research traceability and responsibility

```mermaid
flowchart TD
    GP[Guiding principles and high-water marks] --> CL[Claims and evidence]
    CL --> TH[Testable hypotheses]
    TH --> BM[Benchmark suites and strong baselines]
    BM --> ME[Metrics and evaluation]
    ME --> EP[Preregistered experiment protocol]
    EP --> AD[Controlled delta and ablation]
    AD --> EV[Independent evidence review]
    EV --> CL
    EV --> OR[Open residuals and relay]
    OR --> GP
    RP[Research priorities and MVP roadmap] --> EP
    OR --> RP
```

The diagram is a research dependency view, not a mandatory runtime execution graph. Experiments can reveal new hypotheses and require revision of the roadmap. Preserve the original claim revision and evidence before making changes.

Use the canonical identifiers defined by each source document. In particular, DSMEI-CL-001–023, DSMEI-TH-001–023 and DSMEI-OR-001–023 provide a primary claim–hypothesis–residual correspondence. Benchmark suites, work packages and ablation suites may cover multiple hypotheses; they do not establish additional independent evidence. Record exact metric definitions, revisions and acceptance criteria for each run. Do not confuse research work-package identifiers with independently packaged Relay Pieces.

The claims ledger is the primary home for evidence status. The roadmap owns stage acceptance requirements; the experiment protocol owns execution and evidence-admission procedure; the metrics document owns measurement definitions. Where documents disagree, record the conflict, resolve it through an explicit revision and do not silently select the more favorable interpretation.

## 5. Bottom-up engineering and research priorities

| Stage | Engineering responsibility | Hypotheses assigned | Proposed acceptance criteria |
|---|---|---:|---:|
| R0 | Reproducible local contracts | 3 | 4 |
| R1 | Independent-system interaction | 5 | 6 |
| R2 | Incremental intelligence maintenance | 5 | 6 |
| R3 | Hybrid method learning | 7 | 6 |
| R4 | Recursive collective learning | 3 | 6 |
| Total | | 23 | 28 |

P0–P2 express research priority, not maturity or fixed calendar dates. P0 establishes the interaction foundation; P1 addresses high-leverage growth mechanisms; P2 investigates open-ended evolution. The recommended first system-level increment is two independently maintained, read-only services with explicit versioned semantics, authenticated and authorized handshaking, caller-owned task-level mapping, qualified drivers and echoes, and bounded discovery. Physical translation may be delegated without transferring the caller's responsibility for task-level qualification.

The next increment adds persistent registry and dependency maintenance, followed by hybrid learning and recursive organization. Do not require all candidate registry records to be implemented before the first experiment. Each increment must be independently useful, reproducible and subject to scoped qualification.

Three priority comparative programs connect the stages:

- A (R1): caller versus responder responsibility, independently varying physical deployment while holding information, authority and budget comparable.
- B (R3): explicit-only, implicit-only, conventional hybrid and DSMEI hybrid, with F1–F4 ablations and held-out semantic classes rather than merely held-out instances.
- C (R4): repeated cooperation under changing partners, tasks, permissions and resources, comparing static routing, workflow reuse, local partner learning and shared cooperation learning.

## 6. Evidence discipline and current boundaries

Distinguish conditional formal properties, local engineering illustrations and unverified comparative hypotheses. The current examples do not establish a general DSMEI advantage. The integrated local example reports 18 predicate evaluations for full evaluation, 15 for conventional short-circuit evaluation and 13 for selective recall; a conventional incremental cache can also reach 13 analytically. These are scoped counts, not measured distributed-system speedups. No new run is performed by this README.

The formal claims require explicit assumptions: pure predicates and a common snapshot for decision-only short circuit; consistent lifecycle accounting for economic benefit; fixed linear weights and valid covariance for uncertainty propagation; complete dependency information and conservative propagation for sound invalidation. Diagnostic completeness, operational admission and decision equivalence remain distinct.

Functional qualification, comparative evidence and operational admission are separate outcomes. Mandatory correctness, authority, freshness and safety gates cannot be compensated by a high aggregate score. Use strong conventional baselines, preregister practical margins and quality guardrails, preserve failed runs, and report uncertainty and lifecycle costs. An inconclusive result is not proof of equivalence or superiority.

MET means **Method Evolution and Transfer**, separating method generation, execution and independent verification. MTE means **Minimal Threshold Evolution**, selecting the smallest justified intervention under qualification and economic constraints. Neither is a guarantee of autonomous improvement. Two-Ways CCC structural commonality is not automatically statistical independence or covariance.

## 7. Interfaces to the rest of the repository

| Research asset | Interface |
|---|---|
| [Reference architecture](../specs/SPEC-001-DSMEI-Reference-Architecture.md) | Normative architectural contracts; research proposals do not silently amend them. |
| [Caller-side mapping discussion](../discussions/DISC-008-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking.md) | Important amendment to responsibility ownership and digital handshaking. |
| [Registry navigation](../registry/README.md) | Candidate structures, methods, perspectives, protocols and evidence interfaces. |
| [Machine-readable registry](../registry/DSMEI-REGISTRY.json) | Candidate research records; registration does not imply qualification or operational admission. |
| [Minimal interaction example](../examples/EX-001-Minimal-Dual-System-Mountain-Echo-Lab.md) | Local starting point for engineering exploration. |
| [Integrated benchmark example](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md) | Scoped local illustration and candidate benchmark entry. |

The papers explain the research rationale; specifications define contracts; examples illustrate behavior; extensions expose further research directions; registry records organize candidate intelligence assets. The research directory governs how their claims are tested and revised. It does not replace any of those responsibilities.

Across DOI research programs, DSMEI primarily owns qualified cross-system interaction; SISL owns secondary structures and responsibility discovery; MET owns method learning and transfer; NCII owns conditional inheritance; FIU owns recursive flow composition; LMSI owns language-mediated intelligence; EFI owns open-ended evolution; BUSI owns growing partner, cooperation and organization intelligence. These are proposed research responsibility boundaries, not assertions about external repository publication status.

**One Primary Research Home, Multiple Qualified Research Links.**

## 8. Open relay and contribution contract

Select an open residual and identify its primary research home. Record the claim revision, scope, proposed intervention, strong baseline, workload, metric, authority requirements, budget and falsification condition. Register the experiment before confirmatory execution. Preserve environment and source revisions, seeds, raw observations, evidence roots, failures and independent review results. Record the resulting evidence status separately from any asset admission decision.

A relay may produce a qualified method, a counterexample, a narrower applicability boundary, a simpler organization, or a new residual. Negative results are valuable research assets. Keep lineage separate from executable dependency and retain only what is authorized and justified. Reopen a resolved residual when new evidence or dependency changes invalidate its scoped resolution.

## 9. Reconciliation with the original repository plan

The original [full repository structure](../DSMEI-v0.1.0-Full-Repository-Structure.md) planned twelve research files including README. The current directory has fourteen. The changes are intentional research-organization refinements:

| Original plan | Current realization | Change |
|---|---|---|
| RESEARCH-HIGH-WATER-MARKS.md | HIGH-WATER-MARKS.md | Filename shortened; research responsibility retained. |
| BENCHMARK-AND-EVALUATION-PROTOCOL.md | BENCHMARK-DESIGN.md; METRICS-AND-EVALUATION.md; EXPERIMENT-PROTOCOL.md | One planned responsibility separated into three complementary documents. |
| Remaining ten planned files | Same filenames | Retained, including this README. |

This yields a net increase of two files, not an expansion of the primary research scope. Update the repository plan, root navigation and any old filename references before release. The original plan is linked here for reconciliation; if it is not retained in the release tree, replace this link with an archived planning reference or remove the link. Figures, root publication assets and release-wide semantic consistency checks remain separate work.

## 10. Research commitment

Measure intelligence performance, growth and evolution separately. Prefer qualified direct execution where sufficient; use bounded Mountain-Echo discovery when uncertainty warrants it. Refactor before replacing, verify before retaining, and simplify when additional structure is not justified. Preserve research understanding together with its limitations so that future researchers can continue from the current frontier rather than repeat the same exploration.

*From qualified interaction to growing cooperation, and from growing cooperation to evidence-governed collective learning.*
