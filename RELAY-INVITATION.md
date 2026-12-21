# Research Relay Invitation

**Dual-System Mountain-Echo Intelligence (DSMEI) — v0.1.0**  
*From Individual Research Contributions to Growing Collective Intelligence*

## 1. An invitation to participate, not a demand for agreement

DSMEI invites researchers, engineers, domain specialists, students, and human–AI research teams to investigate how independently growing intelligence systems can interact, learn methods, and reorganize their cooperation. The repository is a research starting point, not a completed universal intelligence system.

A contributor need not accept the entire Structural Intelligence (SI) framework. A counterexample to one localization method, a better conventional baseline, a reusable secondary intelligence structure, or a reproducible negative result may be more valuable than another broad architectural proposal.

Our preferred research organization is **Focused Core, Distributed Research, Open Relay, Collective Learning**. A focused contribution should remain understandable and independently assessable even when its author does not adopt the surrounding terminology.

Start with the [research map](RESEARCH-MAP.md), [open residual register](research/OPEN-RESIDUALS-AND-RELAY.md), or [future directions](FUTURE-DIRECTIONS.md), according to your interests.

## 2. Six candidate relay families

The following families reuse the grouping in the open residual register. They are proposed research entry points, not assigned projects or completed implementations. OR abbreviates DSMEI-OR in this table.

| Relay family | Open residuals | Suggested first deliverable |
|---|---|---|
| RP-A — Qualified interaction | OR-001–004, 015 | Two independent processes with typed handshaking, caller-owned mapping, bounded calls and adversarial response traces |
| RP-B — Incremental evidence | OR-005, 014, 017, 023 | Persistent evidence roots, typed dependencies and selective invalidation compared with full recomputation |
| RP-C — Semantic and hybrid learning | OR-008, 010–011 | Held-out semantic transfer and controlled F1–F4 experiments |
| RP-D — Responsibility and refactoring | OR-006–007, 013, 016 | A legacy algorithm adapter, responsibility extraction study and lifecycle-cost comparison |
| RP-E — Cooperation and composition | OR-009, 012, 018–019 | Joint-contract qualification, constrained allocation and repeated cooperation episodes |
| RP-F — Formal and economic boundaries | OR-020–022 | Reference decision oracle, diagnostic completeness, correlated evidence and cost sensitivity tests |

These six families are navigation labels, not reservations of authorship or new canonical registry identifiers. Contributors may combine or subdivide them when justified. Preserve the original residual identifiers and specify which part of each residual is addressed.

## 3. Seven ways to contribute

### 3.1 Counterexample-driven research

Find a case where a proposed method fails, loses recall, produces an incorrect decision, or becomes more expensive than a conventional alternative. Minimize the failing input while preserving the failure. Identify whether the residual belongs to the problem formulation, method, intelligence responsibility, or evidence.

For example, construct a cross-cell nearest-neighbor query for which localization misses an eligible responder. Compare exhaustive search, a strong conventional index, and a proposed boundary-aware structure. Report both recall and the offline/online maintenance costs. A failure under a particular distribution should not be generalized beyond the tested scope.

### 3.2 Secondary intelligence structures

Isolate a reusable responsibility such as perspective translation, echo qualification, evidence grouping, uncertainty-aware scoring, dependency maintenance, or calling-path discovery. Describe its inputs, outputs, applicability, dependencies, qualification procedure, and integration cost. Compare a separate structure against a local repair or existing component before proposing proliferation.

### 3.3 Existing algorithm refactoring

Bring a working algorithm from a real domain. Preserve its validated behavior through regression tests. Expose only the necessary responsibility, capability projection, calling contract, and echo contract. Evaluate whether the refactored algorithm becomes easier to reuse, combine, maintain, or improve. Replacement is not a prerequisite. A qualified conventional algorithm may remain the best solution.

### 3.4 Independent MVP implementation

Implement a narrow interaction between two independently versioned processes. Start with read-only operations and synthetic or authorized data. Exchange an Intelligence Handshaking Profile (IHP); let the caller own task-level perspective mapping; let the responder control capability disclosure, execution admission and local qualification. Test ambiguous, stale, missing, denied and conflicting responses. Do not silently substitute unknown for negative.

Physical translation may be delegated without transferring the caller's task-level responsibility. See [DISC-008](discussions/DISC-008-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking.md) for the architectural amendment.

### 3.5 Explicit–implicit intelligence co-growth

Compare explicit differential-tree dispatch, implicit ANN/Transformer translation, a strong conventional hybrid, and a DSMEI hybrid. Distinguish F1 explicit-to-implicit distillation, F2 implicit-to-explicit extraction, F3 explicit qualification of implicit proposals, and F4 implicit guidance of explicit growth. Evaluate transfer on unseen semantic families, not merely unseen records of familiar families. Agreement between methods derived from the same evidence is not independent verification.

### 3.6 Cross-domain method transfer

Investigate whether a qualified interaction or method can transfer between domains such as procurement, scientific data retrieval, software services, market informetrics, or engineering coordination. Specify the invariant responsibility and the domain-specific adapters. Test the transferred method independently in its target scope; historical qualification is not a universal guarantee.

### 3.7 Critical review and research communication

Improve definitions, challenge assumptions, identify prior work, repair diagrams, translate explanations, or develop teaching examples. Clearly distinguish explanatory improvements from empirical evidence. A useful AI-mediated explanation can help readers recover a research high-water mark, but the explanation is not itself experimental validation.

## 4. Recommended first experiments

| Entry experiment | Comparison | Critical guardrail |
|---|---|---|
| Caller-side mapping | Caller-owned versus responder-owned mapping; independently vary physical placement | Same information, authority and task scope |
| Incremental evidence | Selective maintenance versus full recomputation and conventional caching | No missed invalidation of required evidence |
| Hybrid translation | Explicit-only, implicit-only, conventional hybrid and DSMEI hybrid | Held-out semantic families; independent qualification |
| Refactoring | Original algorithm, conventional adapter and DSMEI adapter | Regression equivalence and lifecycle accounting |
| Collective learning | Static routing, workflow reuse, local partner learning and shared cooperation learning | Frozen future evaluation; joint qualification and resource feasibility |

Use the [testable hypotheses](research/TESTABLE-HYPOTHESES.md), [experiment protocol](research/EXPERIMENT-PROTOCOL.md), [benchmark design](research/BENCHMARK-DESIGN.md), [metrics](research/METRICS-AND-EVALUATION.md), and [controlled-delta experiments](research/ABLATION-AND-CONTROLLED-DELTA-EXPERIMENTS.md) to refine these proposals. Predefine practical margins and guardrails rather than selecting favorable thresholds after observing results.

## 5. A focused Relay Piece

A Relay Piece is a bounded research package that can be understood, reproduced, challenged and extended independently. A short issue or single counterexample file is sufficient for an initial contribution. A mature package may use the following suggested structure; it is not a mandatory directory contract.

```text
relay/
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

Add code, tests, datasets, figures or machine-readable contracts only where they serve the research question. Assign a stable package identifier through repository review to avoid collisions. The six candidate family labels above are not package identifiers. A focused package of roughly five to fifteen files is a useful organizational preference, not an acceptance threshold.

A contribution that develops an independent research question may mature into a separate DOI repository. Retain versioned links to its originating residuals and document what changed. Do not duplicate a whole repository merely to preserve context.

## 6. Copyable contribution record

```yaml
relay_title: ""
contributors: []
source_release: "v0.1.0"
source_revision: ""
residual_ids: []
claim_ids: []
hypothesis_ids: []
research_question: ""
responsibility_scope: ""
intervention: ""
baselines: []
applicability_and_assumptions: []
data_and_permissions: ""
verification_method: ""
primary_metric: ""
practical_margin: null
guardrails: []
run_manifest: null
functional_result: NOT_ASSESSED
comparative_result: NOT_ASSESSED
limitations: []
remaining_residuals: []
requested_review: ""
```

This is an illustrative submission template, not a registry schema. NOT_ASSESSED denotes a contribution without completed evaluation; use the actual research protocol's result vocabulary when reporting evaluated runs. Provide exact code revision, environment, data version, random seeds where relevant, and raw or appropriately redacted evidence. Record failures and excluded runs with reasons.

## 7. Evidence and acceptance discipline

A proposal can be valuable without being qualified for operational use. Keep functional results (PASS, FAIL, INCONCLUSIVE), comparative findings (SUPPORTED, REJECTED, INCONCLUSIVE), and operational admission separate. Registration is not qualification; qualification is not permission to execute, disclose, retain, train or transfer.

For a method-learning contribution, distinguish generation, execution and independent verification in the MET (Method Evolution and Transfer) sense. Independence concerns evidence and failure mechanisms, not merely different agent names. For an MTE (Minimal Threshold Evolution) intervention, seek the smallest justified feasible structural change under correctness, authority, resource and economic constraints; do not claim global minimality without proof.

Report offline preparation, online execution, communication, verification, maintenance and invalidation costs where relevant. Compare strong conventional baselines rather than only deliberately weak alternatives. A local predicate-count reduction is not automatically an end-to-end speedup. A successful illustrative example is not evidence of autonomous distributed learning.

Follow the [claims and evidence register](research/CLAIMS-AND-EVIDENCE.md) and [comparative advantages and limitations](research/COMPARATIVE-ADVANTAGES-AND-LIMITATIONS.md). Evidence promotion requires scoped review; contributors may propose a status change but should not silently rewrite a hypothesis as an established result.

## 8. Relay lifecycle and conditional inheritance

The residual register defines the research lifecycle:

`OPEN → SCOPED → EXPERIMENT_DESIGNED → EXECUTED → REVIEWED → RESOLVED_WITHIN_SCOPE`

A residual may reopen when assumptions, dependencies or counterexamples change. An inconclusive or negative experiment can narrow the residual without resolving it. Preserve earlier evidence and explain the revision rather than overwriting history.

For reusable methods, record applicability, qualification scope, consumed dependencies and authority separately from historical lineage. A mother method and its child may share a history without sharing all executable dependencies. Requalification should be localized only when dependency information supports sound localization; otherwise use conservative review.

Retain a contribution when its research value is established within scope. Operational reuse additionally requires current qualification, authority, freshness and feasible resources. Shared cooperation methods must respect each participating system's consent and disclosure boundaries.

## 9. Distributed research responsibility

**One Primary Research Home, Multiple Qualified Research Links.**

DSMEI is the primary research home for qualified cross-system interaction. MES-SI provides single-system Mountain-Echo foundations; SISL investigates secondary structures and responsibility sharing; MET investigates method evolution and transfer; NCII investigates conditional intelligence inheritance; FIU investigates flow intelligence and composition; EFI investigates open-ended evolution; LMSI and CICWE investigate language-mediated and encoding-related intelligence. BUSI is the proposed research home for deeper partner, cooperation and organization intelligence.

These are research responsibility boundaries, not mandatory software dependencies. Consult the [research map](RESEARCH-MAP.md) before creating a parallel research package. Link to the primary research home and contribute the novel residual, adapter, experiment or correction locally. A mature independent DOI is an option, not a requirement or a guarantee of publication.

## 10. How to submit and review

Use a repository issue or pull request where available, or publish a versioned independent research package and propose a link. Begin with the research question, affected residual, and smallest reproducible contribution. Request a review appropriate to the contribution: conceptual, mathematical, engineering, empirical, or editorial.

Review should examine scope, prior work, correctness, reproducibility, baseline strength, evidence independence, costs, authority, and remaining residuals. A proposed contribution may be accepted as a discussion or example without being accepted as a validated method. No review timetable, maintainer commitment, funding or operational deployment is implied by this invitation.

Credit contributors and cited work accurately. Disclose material AI assistance according to applicable publication and repository policies. Follow the repository's actual license and the terms of external data and software; this invitation does not grant additional rights. Do not submit confidential information, unauthorized datasets, credentials, or private interaction histories. Use synthetic fixtures or approved redaction where possible.

## 11. Research relay as collective learning

The long-term opportunity is not merely to assemble a collection of algorithms. It is to learn how different intelligence systems can discover each other's strengths, organize complementary responsibilities, qualify their interactions, and retain successful cooperation methods.

Research collaboration itself offers a modest setting in which to investigate this idea. A contributor brings a local capability; another supplies a counterexample; a third independently verifies a method; later contributors adapt it to another domain. The resulting research asset may support future work that none of the original contributors could have completed alone. This is an aspiration and a testable organizational direction, not proof that a self-evolving intelligence society already exists.

We welcome corrections as well as extensions, simplification as well as proliferation, and independent evidence as well as new ideas. The next useful research step may be a very small one.

**Bring a question. Bring a counterexample. Bring a method. Bring independent evidence. Leave a clear residual for the next researcher.**

---

Related reading: [Guiding Principles](research/GUIDING-PRINCIPLES.md) · [Research Priorities](research/RESEARCH-PRIORITIES.md) · [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md) · [Authors' Reflection](AUTHORS-REFLECTION.md) · [Repository README](README.md).
