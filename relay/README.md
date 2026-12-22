# DSMEI Research Relay — From Open Residuals to Growing Collective Intelligence

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Release:** v0.1.0  
**Status:** Open research entry point; proposed Relay Pieces, not completed research packages

> **Focused Core, Distributed Research, Open Relay, Collective Learning.**

## 1. Purpose of this directory

The `relay/` directory is the starting point for continuing DSMEI beyond its initial research release.

DSMEI investigates how independently organized and growing intelligence systems can discover, activate, combine and improve one another's intelligence through qualified interaction. Its research is deliberately open-ended: a useful method, a counterexample, an unclosed semantic gap or a newly discovered intelligence responsibility can become the seed of an independently pursued research contribution.

This directory supports the development of **Relay Pieces (RPs)**: focused research packages that inherit a specific question, expose their assumptions and remaining residuals, and make their results available for subsequent independent evaluation and reuse.

A Relay Piece is not necessarily an extension of the software. It may be a mathematical correction, a falsification experiment, a qualified method, a stronger baseline, an engineering reference implementation, or the discovery of a more appropriate responsibility boundary.

The initial release provides this navigation and packaging guidance. It does not claim that the candidate relay families below have already been implemented, assigned to contributors, or qualified. Contributors are welcome to disagree with DSMEI and to demonstrate where simpler approaches work better.

For the broader invitation, see [RELAY-INVITATION.md](../RELAY-INVITATION.md). For the authoritative list of research questions, see [Open Residuals and Research Relay](../research/OPEN-RESIDUALS-AND-RELAY.md).

## 2. The research relay principle

A useful research contribution need not resolve the whole intelligence problem. It should advance a clearly identified responsibility with evidence that another researcher can inspect.

```mermaid
flowchart LR
    A["Existing qualified knowledge<br/>and prior evidence"] --> B["Open residual"]
    B --> C["Scoped research question"]
    C --> D["Candidate method or counterexample"]
    D --> E["Reproducible experiment"]
    E --> F["Independent review"]
    F --> G["Scoped result and limitations"]
    G --> H["Authorized retention<br/>or research revision"]
    G --> I["New or remaining residual"]
    I --> B
```

This is an organizational research model, not a claim that the repository already executes an autonomous learning loop.

A contribution may reduce uncertainty without increasing algorithmic complexity. A negative finding may resolve a narrow claim, expose a hidden assumption, or open a better research question. A useful correction can justify simplification, suspension or retirement of an existing method.

In the Structural Intelligence (SI) research program, MET means **Method Evolution and Transfer**, separating candidate generation, execution and independent verification. MTE means **Minimal Threshold Evolution**, seeking a minimal justified intervention under the relevant qualification, authority and economic constraints. Neither principle requires unlimited proliferation.

## 3. Where to start

| Contributor interest | Recommended entry | Initial research task |
|---|---|---|
| Formal methods and correctness | [EX-020](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md) | Independent oracles, decision equivalence and uncertainty-aware evidence |
| Distributed systems | [SPEC-001](../specs/SPEC-001-DSMEI-Reference-Architecture.md), [Implementation](../implementation/README.md) | Two independent processes, separate internal schemas and qualified read-only interaction |
| Semantic interoperability | [DISC-008](../discussions/DISC-008-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking.md), [EX-002](../examples/EX-002-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking-Lab.md) | Caller-owned mapping, authorized handshaking projections and independent translation verification |
| Algorithm engineering | [EX-007](../examples/EX-007-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Lab.md), [EX-013](../examples/EX-013-Intelligence-Responsibility-Discovery-and-Secondary-Structure-Evolution-Lab.md) | Preserve legacy behavior and test extraction of independently reusable intelligence |
| Learning and language | [EX-008](../examples/EX-008-Interaction-Driven-Language-Growth-and-Semantic-Qualification-Lab.md), [EX-011](../examples/EX-011-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation-Lab.md) | Held-out semantic classes, explicit–implicit transfer and verification |
| Brain Unit and collective intelligence | [EX-009](../examples/EX-009-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths-Lab.md), [EX-019](../examples/EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md) | Qualify reusable calling paths and measure cooperation learning over future episodes |
| Independent scientific review | [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md) | Challenge assumptions, reproduce evidence and strengthen competing baselines |

The best entry point is usually the smallest question whose answer would change the next research or engineering decision.

## 4. Six candidate relay families

The following navigation labels reproduce the grouping in the [open residual register](../research/OPEN-RESIDUALS-AND-RELAY.md). They cover all 23 existing residuals without creating new canonical IDs. In the table, OR abbreviates DSMEI-OR.

| Family | Existing residuals | Suggested first contribution | Strong control or rejection boundary |
|---|---|---|---|
| RP-A — Qualified interaction | OR-001–004, OR-015 | Independently launched caller and responder with IHP, mapping, typed drivers, qualified echoes and adversarial tests | Typed RPC and manual schema adapters; no hidden shared schema or unauthorized execution |
| RP-B — Incremental evidence | OR-005, OR-014, OR-017, OR-023 | Persistent evidence roots, dependency-aware selective recall, mutual matching and revocation | Conventional incremental cache and full-rebuild oracle; no missed required requalification |
| RP-C — Semantic and hybrid learning | OR-008, OR-010–011 | Discriminating probes, mixed-version protocols and held-out F1–F4 learning experiments | Fixed vocabulary, conventional schema learning and strong hybrid alternatives; no target-label leakage |
| RP-D — Responsibility and refactoring | OR-006–007, OR-013, OR-016 | Legacy method adapter, comparative placement study and reusable responsibility extraction | Unchanged algorithm, conventional adapter and alternative placement; behavior and lifecycle-cost comparison |
| RP-E — Cooperation and composition | OR-009, OR-012, OR-018–019 | Calling-path qualification, joint contracts and longitudinal cooperation tests | Workflow planner, constraint solver and adaptive reuse baseline; joint feasibility and future-episode improvement |
| RP-F — Formal and economic boundaries | OR-020–022 | Reference decision and diagnostic oracle, correlated-evidence exercise and cost sensitivity study | Exhaustive reference, covariance-aware scoring and transparent lifecycle accounting |

These labels are planning aliases, not existing subdirectories, assigned contributors or qualified Flow Intelligence Units (FIUs). They differ from the thirteen DSMEI-RP-001–013 work-package identifiers in [Research Priorities](../research/RESEARCH-PRIORITIES.md). Preserve both identity schemes and their meanings; the work packages organize research priorities, while the six families organize potential relay contributions. A reviewed Relay Piece should receive its own collision-free package identity.

### 4.1 Initial leverage

The proposed first engineering sequence is R0 local contracts, R1 independent-system interaction and R2 persistent maintenance, as defined in the [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md). RP-F, RP-A and appropriate portions of RP-B provide useful starting questions for that sequence.

R3 hybrid method learning and R4 collective learning remain important research horizons. Exploratory investigations can proceed in parallel where their assumptions and prerequisites are explicit. A later-stage conceptual experiment must not be reported as qualification of an earlier-stage distributed runtime or vice versa.

Prioritize by correctness and authority risk, uncertainty reduction, dependency leverage and feasibility. Do not replace mandatory gates with a weighted priority score.

## 5. Packaging a Relay Piece

A single well-documented counterexample or a small reproducible fixture can be sufficient for an initial contribution. Do not build a large package merely to match a directory template.

A mature, independently readable contribution may adopt the suggested organization from the Relay Invitation:

```text
relay/
├── README.md
└── RP-<assigned-id>-<short-title>/
    ├── README.md
    ├── RESEARCH-QUESTION.md
    ├── METHOD-AND-CONTRACT.md
    ├── examples/
    │   └── EX-001-Reproducible-Case.md
    ├── research/
    │   ├── CLAIMS-AND-EVIDENCE.md
    │   ├── EXPERIMENT-PROTOCOL.md
    │   └── OPEN-RESIDUALS-AND-RELAY.md
    └── evidence/
        └── RUN-MANIFEST.json
```

Add code, tests, contracts, authorized datasets and figures as warranted. This structure is a packaging suggestion, not a requirement to create all files. Approximately five to fifteen focused files may be convenient for a mature contribution, but quality and reproducibility matter more than size.

The package README should give enough context for a new reader to understand:

- The question inherited from DSMEI and the exact source revision.
- The contribution's scope and what is outside that scope.
- What was proposed, implemented, tested, disproved or left unresolved.
- The procedure for reproduction, independently authored oracle and baseline.
- Evidence, applicability, limitations, provenance and remaining residuals.
- Which result is safe to cite, and under what assumptions.

Use a versioned link to the source rather than copying the entire source repository.

## 6. Minimal contributor handoff

The following record can serve as a starter issue or the first section of a Relay Piece. It is illustrative; the complete contribution template is maintained in [Relay Invitation](../RELAY-INVITATION.md).

```yaml
relay_title: ""
source_release: "v0.1.0"
source_revision: ""
contributors: []
primary_research_home: ""
residual_ids: []
claim_ids: []
hypothesis_ids: []
research_question: ""
scope_and_assumptions: []
proposed_intervention: ""
baseline_methods: []
independent_verification: ""
permissions_and_data_provenance: ""
guardrails: []
primary_metrics: []
run_manifest: null
functional_result: NOT_ASSESSED
comparative_result: NOT_ASSESSED
limitations: []
remaining_residuals: []
requested_review: ""
```

Fill in actual revisions, assumptions and evidence. Do not invent a DOI, registry identifier, experiment outcome or qualification decision. A newly proposed package may leave experimental fields unassessed until evidence is available.

An independent result should be reproducible at the appropriate level, whether a proof, contract test, software fixture or empirical trial. Record the environment, data version, implementation revision, random seeds where relevant, raw or appropriately redacted results, failure cases and excluded runs with reasons.

## 7. Evidence discipline and lifecycle

Follow the residual lifecycle already defined by the research register:

```text
OPEN
  → SCOPED
  → EXPERIMENT_DESIGNED
  → EXECUTED
  → REVIEWED
  → RESOLVED_WITHIN_SCOPE
       ↘ REOPENED when a relevant assumption or dependency changes
```

A residual can reopen from an applicable prior state when new evidence requires reconsideration. The lifecycle concerns the research question; it does not authorize deployment.

Keep these independent distinctions:

| Record | Meaning |
|---|---|
| Evidence maturity | PROPOSED, ILLUSTRATED or EXPERIMENTALLY_TESTED within recorded scope |
| Functional result | PASS, FAIL, INCONCLUSIVE; NOT_ASSESSED before evaluation |
| Comparative finding | SUPPORTED, REJECTED, INCONCLUSIVE; NOT_ASSESSED before evaluation |
| Qualification and operational admission | Separate scoped decisions; dependent on current qualification, authority, lifecycle and resource feasibility |

Registration is not qualification. A reviewed paper or an accepted pull request is not authority to execute a method, disclose data, commit resources, train a model or retain another system's intellectual assets. Different permissions must be checked separately.

Use [Experiment Protocol](../research/EXPERIMENT-PROTOCOL.md), [Benchmark Design](../research/BENCHMARK-DESIGN.md), [Metrics and Evaluation](../research/METRICS-AND-EVALUATION.md) and [Controlled Delta Experiments](../research/ABLATION-AND-CONTROLLED-DELTA-EXPERIMENTS.md). Report costs of setup, verification, communication, maintenance and recovery as applicable, not just online operation counts. A local synthetic result is not a general distributed-system speedup.

Do not erase failed hypotheses. Keep their original scope, report the negative evidence, and version revised hypotheses explicitly. Consult the [Qualification and Evidence Registry](../registry/QUALIFICATION-AND-EVIDENCE-REGISTRY.md) and the [Intelligence Dependency Graph Registry](../registry/INTELLIGENCE-DEPENDENCY-GRAPH-REGISTRY.md) when proposing a reusable intelligence asset.

## 8. Cross-repository relay and research responsibilities

**One Primary Research Home, Multiple Qualified Research Links.**

DSMEI belongs to a broader Structural Intelligence research program. The following boundaries are proposed research coordination responsibilities, not software dependencies or declarations of implemented interoperability.

| Research home | Contribution to the research relay |
|---|---|
| MES-SI — Mountain-Echo Search and Structural Intelligence | Single-system localization, Calling–Echoing–Grouping foundations |
| DSMEI | Qualified cross-system discovery, handshaking, caller-side mapping, calling, echo integration, adaptive recall and evolution interfaces |
| SISL — Secondary Intelligence Structure Library | General responsibility isolation, reusable secondary structures and cross-structure qualification |
| MET — Method Evolution and Transfer | Candidate generation, execution, verification and qualified method transfer |
| NCII — Node CCC Intelligence Inheritance | Weak-evidence inheritance, scoped dependency maintenance and conditional reuse |
| FIU — Flow Intelligence Units | Reusable qualified calling paths, recursive flow composition and lineage |
| LMSI / CICWE | Language-mediated activation, semantic interoperability and encoding research |
| EFI — Evolutionary Freedom of Intelligence | Open-ended intelligence growth, evolutionary alternatives and retention boundaries |
| BUSI — Brain Unit Society Intelligence | Partner learning, negotiation, commitments, cooperation methods and organization intelligence |

See the [Research Map](../RESEARCH-MAP.md) for the wider program and the [Future Directions](../FUTURE-DIRECTIONS.md) for its proposed horizons.

### DSMEI and BUSI: a particularly close relay relationship

DSMEI and BUSI address complementary levels of a common problem.

DSMEI asks how one independent system can discover and use the qualified intelligence of another: a bounded, verifiable bilateral interaction primitive. BUSI asks how autonomous Brain Units can grow beyond isolated calls into sustained cooperation, structural contracts and organization intelligence.

A natural research relay is to combine qualified caller-side mapping and IHP handshaking with progressively richer cooperation protocols. A possible experiment traces:

```text
Qualified bilateral interaction
  → repeated interactions with changing partners
  → candidate cooperation method
  → independent joint qualification
  → authorized retention and reuse
  → evaluation on future cooperation episodes
```

This experiment must distinguish successful repeated cooperation from genuinely retained and transferable cooperation intelligence. A qualified member or pair of members does not by itself qualify the whole organization. Local eligibility is distinct from mutual consent, global resource feasibility and real commitments.

DSMEI is the primary home for the bilateral interaction mechanism; BUSI is the complementary home for the growing social and organizational intelligence. Cross-link versioned findings instead of duplicating the foundational research. Neither repository's conceptual proposals are proof of an already self-evolving society.

## 9. Review, inheritance and independent publication

A Relay Piece may remain a repository issue, become a versioned local research package, or mature into an independent research publication or DOI repository. A separate DOI is an option, not an acceptance requirement or a publication guarantee.

Before proposing an independent package:

1. Identify the originating residual and source revision.
2. Explain the research novelty and primary responsibility relative to existing work.
3. Preserve attribution and qualified research links.
4. Supply evidence, reproducibility instructions and explicit limitations.
5. Describe newly opened residuals so the research can continue.

For inherited methods, distinguish historical lineage from actual executable dependencies. Reuse remains conditional on the applicable scope, evidence, revisions, operation-specific authority and resource constraints. A change may require conservative review where dependency information is incomplete. A mother–child relation is not automatic permission or proof of transferable correctness.

Submit a focused issue or pull request where repository facilities are available, or propose a link to a versioned independent research package. A contributor need not endorse the entire SI framework. Follow the repository's actual licensing and publication policies, respect the rights of external authors and data owners, disclose material AI assistance as applicable, and never publish private evidence or unauthorized datasets.

## 10. End one release; begin the next research question

The first release is intended to preserve a coherent research foundation without pretending that every question has been answered.

The `implementation/` directory invites the engineering realization of qualified interaction. The `relay/` directory invites independently pursued research that can resolve residuals, discover new responsibilities, and prepare the next generation of research assets.

Together, they express a practical aspiration:

- **An algorithm solo** can remain valuable and independently useful.
- **An intelligence symphony** can combine complementary qualified capabilities.
- **A self-evolving intelligence symphony** may become possible if its methods of cooperation can themselves be discovered, independently verified, retained and improved.

The final transition is a research hypothesis and engineering horizon, not a result established by this release.

The most useful next contribution may be a single counterexample, one qualified interface, a better baseline, or a small independently verified method. Leave enough evidence and context for the next researcher to inherit the question without inheriting unsupported assumptions.

---

**Bring a question. Bring a counterexample. Bring a method. Bring independent evidence. Leave a clear residual for the next researcher.**

[Return to DSMEI](../README.md) · [Research Map](../RESEARCH-MAP.md) · [Implementation](../implementation/README.md) · [Relay Invitation](../RELAY-INVITATION.md)
