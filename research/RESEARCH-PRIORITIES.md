# DSMEI — Research Priorities

**Version:** v0.1.0  
**Status:** Proposed research portfolio and engineering sequencing; no new empirical claims.  
**Research home:** Dual-System Mountain-Echo Intelligence (DSMEI)

## 1. Purpose

This document converts the research high-water marks into an actionable portfolio for SI-2027. It complements the [Guiding Principles](GUIDING-PRINCIPLES.md), [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md), [Open Residuals](OPEN-RESIDUALS-AND-RELAY.md), [High-Water Marks](HIGH-WATER-MARKS.md), and [Baselines](BASELINES-AND-RELATED-WORK.md). It does not replace their qualification contracts or change their evidence status.

Research importance is not implementation urgency. Collective learning may be a central long-term objective while a small, independently reproducible interaction contract is the highest-leverage immediate investment. Prioritize assets that resolve multiple downstream uncertainties without assuming the success of those downstream programs.

## 2. Priority policy

- **P0 — Foundational Engineering:** establish correctness, independent-system interaction, authority, provenance and measurement. Mandatory gates cannot be deferred merely because a more exciting experiment is available.
- **P1 — High-Leverage Intelligence Growth:** maintain qualified assets incrementally, learn mappings and methods, discover responsibility boundaries, and verify retention and transfer.
- **P2 — Open-Ended Intelligence Evolution:** investigate semantic and protocol growth, recursive composition, resource organization and collective learning. Small exploratory studies may proceed earlier in isolation; operational promotion remains gated.

Priority is a proposed allocation of attention, not a maturity grade, ranking of scientific worth, or fixed calendar. R0–R4 describe engineering stages; P0–P2 describe investment urgency. A stage may contain several priorities. A mandatory safety or correctness defect in any stage takes precedence over discretionary improvements.

## 3. Research work packages

Each package has a stable local identifier. Dependencies below are proposed research prerequisites, not executable IDG edges. A package can produce a negative result and still discharge its experimental responsibility.

### DSMEI-RP-001 — Local correctness and measurement

- **Priority:** P0; **status:** PROPOSED.
- **Hypotheses:** DSMEI-TH-020, DSMEI-TH-021, DSMEI-TH-022.
- **MVP stages:** R0.
- **Prerequisites:** None.
- **Deliverable:** Independent oracle, exhaustive finite logic checks, cost ledger and covariance fixtures.
- **Decision gate:** Reject any decision mismatch; distinguish diagnostic completeness from decision equivalence; record units and assumptions.

### DSMEI-RP-002 — Digital handshaking and caller-owned mapping

- **Priority:** P0; **status:** PROPOSED.
- **Hypotheses:** DSMEI-TH-001, DSMEI-TH-002.
- **MVP stages:** R1.
- **Prerequisites:** DSMEI-RP-001.
- **Deliverable:** Two independently maintained processes, distinct schemas, authorized IHP projection, explicit mapping candidates and held-out semantic cases.
- **Decision gate:** No silent shared semantics; compare caller-owned and responder-owned mapping at equal information and physical deployment.

### DSMEI-RP-003 — Qualified drivers and echoes

- **Priority:** P0; **status:** PROPOSED.
- **Hypotheses:** DSMEI-TH-003, DSMEI-TH-004.
- **MVP stages:** R1.
- **Prerequisites:** DSMEI-RP-001, DSMEI-RP-002.
- **Deliverable:** Typed request and echo contracts, correlation, freshness, bounded dispatch and operation-specific grants.
- **Decision gate:** Reject stale, foreign and unauthorized calls; timeout remains unknown; compare against typed RPC.

### DSMEI-RP-004 — In-situ interaction

- **Priority:** P0; **status:** PROPOSED.
- **Hypotheses:** DSMEI-TH-006.
- **MVP stages:** R1.
- **Prerequisites:** DSMEI-RP-002, DSMEI-RP-003.
- **Deliverable:** Read-only remote computation with local authority and measured disclosure and transfer costs.
- **Decision gate:** Compare moving requests with moving permitted data; retain only authorized results; no assumed universal savings.

### DSMEI-RP-005 — Incremental evidence and dependency maintenance

- **Priority:** P1; **status:** PROPOSED.
- **Hypotheses:** DSMEI-TH-005, DSMEI-TH-023.
- **MVP stages:** R2.
- **Prerequisites:** DSMEI-RP-001, DSMEI-RP-003.
- **Deliverable:** Persistent evidence roots, typed dependency edges, delta classification, selective recall and full-rebuild oracle.
- **Decision gate:** No missed affected consumer in tested scope; report false invalidations and maintenance overhead against incremental cache/build graph.

### DSMEI-RP-006 — Refactoring and integrated MVP

- **Priority:** P1; **status:** PROPOSED.
- **Hypotheses:** DSMEI-TH-007, DSMEI-TH-015.
- **MVP stages:** R2.
- **Prerequisites:** DSMEI-RP-004, DSMEI-RP-005.
- **Deliverable:** Wrap one existing algorithm with an IRA contract; integrate R1 interaction and R2 maintenance.
- **Decision gate:** Preserve regression behavior; compare minimal adapter with replacement and conventional composed architecture.

### DSMEI-RP-007 — Bidirectional matching

- **Priority:** P1; **status:** PROPOSED.
- **Hypotheses:** DSMEI-TH-017.
- **MVP stages:** R2.
- **Prerequisites:** DSMEI-RP-003, DSMEI-RP-005.
- **Deliverable:** Directional demand and supply predicates with changing evidence and explicit consent.
- **Decision gate:** Match exhaustive pair oracle; distinguish mutual eligibility from feasible allocation.

### DSMEI-RP-008 — Hybrid translation and method learning

- **Priority:** P1; **status:** PROPOSED.
- **Hypotheses:** DSMEI-TH-011, DSMEI-TH-014.
- **MVP stages:** R3.
- **Prerequisites:** DSMEI-RP-005, DSMEI-RP-006.
- **Deliverable:** Explicit-only, implicit-only and hybrid arms; F1–F4 ablations; isolated execution and independent verification.
- **Decision gate:** Hold out semantic families, not just instances; block stale or unauthorized retention; compare lifecycle cost.

### DSMEI-RP-009 — Calling paths and responsibility discovery

- **Priority:** P1; **status:** PROPOSED.
- **Hypotheses:** DSMEI-TH-009, DSMEI-TH-013.
- **MVP stages:** R3.
- **Prerequisites:** DSMEI-RP-006, DSMEI-RP-008.
- **Deliverable:** Candidate path generation, responsibility residual ledger, local repair versus extraction and reuse.
- **Decision gate:** Verify paths independently; compare against adaptive workflow planner; retain only justified interventions.

### DSMEI-RP-010 — Cross-domain transfer

- **Priority:** P1; **status:** PROPOSED.
- **Hypotheses:** DSMEI-TH-016.
- **MVP stages:** R3.
- **Prerequisites:** DSMEI-RP-008, DSMEI-RP-009.
- **Deliverable:** Transfer one qualified method to a distinct domain with an explicit adapter and independent oracle.
- **Decision gate:** Report adaptation cost, negative transfer and scope-specific qualification; compare transfer with training or building anew.

### DSMEI-RP-011 — Semantic and protocol growth

- **Priority:** P2; **status:** PROPOSED.
- **Hypotheses:** DSMEI-TH-008, DSMEI-TH-010.
- **MVP stages:** R3.
- **Prerequisites:** DSMEI-RP-003, DSMEI-RP-008.
- **Deliverable:** Discriminating probes, competing meanings, versioned vocabulary and protocol negotiation.
- **Decision gate:** Distinguish hand-coded association from learned semantics; test novel meanings, ambiguity and rollback.

### DSMEI-RP-012 — Recursive composition and allocation

- **Priority:** P2; **status:** PROPOSED.
- **Hypotheses:** DSMEI-TH-012, DSMEI-TH-018.
- **MVP stages:** R4.
- **Prerequisites:** DSMEI-RP-007, DSMEI-RP-009.
- **Deliverable:** Joint contracts, canonical resource identities, bounded recursive expansion and reservation semantics.
- **Decision gate:** Compare constraint solver and workflow baselines; prevent double allocation and unauthorized delegation.

### DSMEI-RP-013 — Collective method learning and inheritance

- **Priority:** P2; **status:** PROPOSED.
- **Hypotheses:** DSMEI-TH-019.
- **MVP stages:** R4.
- **Prerequisites:** DSMEI-RP-008, DSMEI-RP-010, DSMEI-RP-012.
- **Deliverable:** Repeated partner/task changes, retained cooperation methods, conditional inheritance and selective requalification.
- **Decision gate:** Measure later held-out cooperation gains attributable to retained assets; compare adaptive memory/workflow baseline; include maintenance and failed episodes.

## 4. Complete hypothesis allocation

The following table preserves the existing stage assignments. Each hypothesis has one primary work package; cross-package contributions are permitted. Residual and claim IDs retain their original numbering.

| Hypothesis | Research direction | Stage | Priority | Primary package | Residual |
|---|---|---|---|---|---|
| DSMEI-TH-001 | Cross-system localization | R1 | P0 | DSMEI-RP-002 | DSMEI-OR-001 |
| DSMEI-TH-002 | Caller-side mapping and handshaking | R1 | P0 | DSMEI-RP-002 | DSMEI-OR-002 |
| DSMEI-TH-003 | Generalized calling drivers | R1 | P0 | DSMEI-RP-003 | DSMEI-OR-003 |
| DSMEI-TH-004 | Per-node echo qualification | R1 | P0 | DSMEI-RP-003 | DSMEI-OR-004 |
| DSMEI-TH-005 | Evidence grouping and residual recall | R2 | P1 | DSMEI-RP-005 | DSMEI-OR-005 |
| DSMEI-TH-006 | In-situ computation and growth | R1 | P0 | DSMEI-RP-004 | DSMEI-OR-006 |
| DSMEI-TH-007 | Algorithm refactoring | R2 | P1 | DSMEI-RP-006 | DSMEI-OR-007 |
| DSMEI-TH-008 | Interaction-driven language growth | R3 | P2 | DSMEI-RP-011 | DSMEI-OR-008 |
| DSMEI-TH-009 | Calling path intelligence | R3 | P1 | DSMEI-RP-009 | DSMEI-OR-009 |
| DSMEI-TH-010 | Growing interaction protocols | R3 | P2 | DSMEI-RP-011 | DSMEI-OR-010 |
| DSMEI-TH-011 | Explicit–implicit co-growth | R3 | P1 | DSMEI-RP-008 | DSMEI-OR-011 |
| DSMEI-TH-012 | Recursive composition | R4 | P2 | DSMEI-RP-012 | DSMEI-OR-012 |
| DSMEI-TH-013 | Responsibility discovery | R3 | P1 | DSMEI-RP-009 | DSMEI-OR-013 |
| DSMEI-TH-014 | Evidence-governed retention | R3 | P1 | DSMEI-RP-008 | DSMEI-OR-014 |
| DSMEI-TH-015 | Integrated interaction | R2 | P1 | DSMEI-RP-006 | DSMEI-OR-015 |
| DSMEI-TH-016 | Cross-domain transfer | R3 | P1 | DSMEI-RP-010 | DSMEI-OR-016 |
| DSMEI-TH-017 | Mutual matching | R2 | P1 | DSMEI-RP-007 | DSMEI-OR-017 |
| DSMEI-TH-018 | Collective resource allocation | R4 | P2 | DSMEI-RP-012 | DSMEI-OR-018 |
| DSMEI-TH-019 | Collective learning and inheritance | R4 | P2 | DSMEI-RP-013 | DSMEI-OR-019 |
| DSMEI-TH-020 | Three-valued decision equivalence | R0 | P0 | DSMEI-RP-001 | DSMEI-OR-020 |
| DSMEI-TH-021 | Conditional computational economy | R0 | P0 | DSMEI-RP-001 | DSMEI-OR-021 |
| DSMEI-TH-022 | Uncertainty-aware linear scoring | R0 | P0 | DSMEI-RP-001 | DSMEI-OR-022 |
| DSMEI-TH-023 | Dependency-localized maintenance | R2 | P1 | DSMEI-RP-005 | DSMEI-OR-023 |

## 5. Research dependency and leverage

The immediate critical path is RP-001 → RP-002 → RP-003 → RP-004. RP-005 can begin after the qualified interaction contract exists; RP-006 integrates the two branches. This is a logical prerequisite chain, not a duration-based critical path calculation. Formal work, fixture preparation and baseline implementation can proceed concurrently where their inputs are stable.

Three high-leverage interfaces deserve special attention:

1. **Caller-side perspective mapping:** separate responsibility from physical deployment. A caller can delegate translation without surrendering responsibility for task-level semantics. A responder controls its published projection and local admission. Test both responsibility assignments under equal information budgets.
2. **Evidence and dependency infrastructure:** record exact versions, scope, provenance, authority and consumed projections. This supports both incremental maintenance and later method inheritance. A missing dependency is a correctness risk, not an optimization opportunity.
3. **Independent method qualification:** separate generation, execution and verification (MET — Method Evolution and Transfer). Preserve rejected candidates and counterexamples where authorized. Separate role identities do not by themselves guarantee independent evidence.

A small two-system experiment is preferable to a large simulated society if it resolves semantic and authority uncertainties more directly. Do not require all 206 candidate registry records to be instantiated before beginning R1. Use the [machine-readable registry](../registry/DSMEI-REGISTRY.json) as a research catalog, not an authorization service.

## 6. Research investment and Minimal Threshold Evolution

For an intervention j, estimate expected avoided lifecycle cost A_j, build and experiment cost B_j, and future maintenance and verification cost M_j, in consistent units. A simple conditional net benefit is A_j − B_j − M_j. Estimates are scenarios, not measured results. For research with uncertain future benefits, also record information value separately: which decision would change if the experiment succeeds or fails? Do not convert speculative scientific value into invented monetary precision.

Use mandatory gates first: legal and operational authority, feasible resources, adequate oracle, bounded risk and a reproducible experiment contract. Then compare eligible interventions by residual coverage, prerequisite leverage, information value, reversibility and lifecycle cost. Use Pareto comparison or explicitly justified weights; avoid an arbitrary aggregate score that hides a failed gate.

MTE means Minimal Threshold Evolution, not Method Evolution and Transfer. As a proposed research planning policy, choose the least disruptive feasible intervention that meets a justified research threshold. Minimality is relative to the candidate set and cost definition; it is not a proof of global optimality. A larger intervention may be justified when smaller ones cannot resolve the residual. Deferral is legitimate when no candidate meets the gate.

Illustrative decision: if a typed adapter resolves the immediate semantic residual, do not replace the entire legacy algorithm merely to demonstrate novelty. If the adapter cannot represent a required semantic distinction, test an expanded mapping contract before considering a learned translator. If both fail, retain the counterexample and reconsider the responsibility boundary. This is a proposed intervention ladder, not an empirical finding.

## 7. Cross-DOI research responsibility

| Research home | Primary responsibility | DSMEI interface |
|---|---|---|
| DSMEI | Qualified cross-system interaction | IHP, CPTU, driver, echo and interaction qualification |
| SISL | Secondary structure and responsibility discovery | Boundary coverage, reusable localization and extraction |
| MET | Method generation, execution and verification | Candidate methods and independent qualification |
| NCII | Conditional intelligence inheritance | Evidence and dependency snapshots |
| FIU | Recursive flow intelligence | Qualified calling paths and composite contracts |
| LMSI | Language-mediated structural intelligence | Semantic and vocabulary growth |
| EFI | Open-ended intelligence evolution | Retention, branching and retirement policies |
| BUSI | Growing partner and organization intelligence | Cooperation histories and collective learning |

One primary research home, multiple qualified research links. These are proposed ownership boundaries, not assertions about external repository release status. Cross-domain experiments should reference the original asset and preserve its version and scope rather than silently duplicating or renumbering it. A mature relay may become a focused independent DOI; a small residual should remain a focused relay instead of forcing a new repository.

## 8. SI-2027 execution sequence and review

**First engineering increment:** freeze a minimal task contract, create independent caller and responder processes, implement a versioned IHP and typed echo, and compare against a conventional typed service. Include a deliberately ambiguous mapping, stale profile, denied operation and missing evidence. Produce an executable test suite and evidence ledger before adding learning.

**Second increment:** persist mappings and evidence, introduce typed delta propagation, wrap a legacy method and compare selective maintenance with full rebuild and conventional incremental computation. Measure total cost, not only leaf evaluations. Test a boundary case in localization; reuse SISL ideas only after their coverage conditions are checked.

**Third increment:** introduce a bounded learning problem with explicit and implicit alternatives. Use held-out partner and semantic families, controlled deltas and independent verification. Retain methods only when scoped qualification and authority pass. A failure to improve the baseline remains a valid research result.

**Later increments:** explore protocol growth, recursive joint qualification, resource commitment and repeated cooperation. Distinguish successful cooperation from learning that improves future cooperation. Do not infer organizational growth from a single successful workflow.

At each review record package ID, experiment revision, prerequisite status, cost and resource estimates, evidence links, unresolved residuals, next decision and owner (unassigned until accepted). Reprioritize after counterexamples, semantic changes, resource changes or newly available qualified assets. Keep historical decisions; do not overwrite failed experiments. Use the existing MVP acceptance criteria and hypothesis-specific preregistration rather than inventing new universal effect thresholds.

## 9. Research boundaries

All packages remain proposed. No staffing, calendar commitment, performance improvement or completed MVP is implied. P0–P2 allocation and the prerequisite graph are design proposals. The research portfolio should be revised when evidence warrants it. The strongest long-term claim — that qualified interaction can become a means of collective intelligence production — requires longitudinal evidence beyond local algorithmic demonstrations.

**Focused Core, Distributed Research, Open Relay, Collective Learning.**
