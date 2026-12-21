# DSMEI Intelligence Structure Registry

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
**Registry version:** 0.1.0 — proposed R0 research baseline  
**Status:** Candidate architecture; not operational certification

## 1. Purpose and responsibility

This registry organizes independently describable intelligence responsibilities rather than merely naming software modules. A structure may be implemented by a local function, a distributed service, a learned model, or a composition of these. Physical deployment does not determine responsibility ownership. A secondary structure is secondary relative to a particular primary task, not by permanent rank. The same structure may be primary in its own research or qualification process.

The objective is to make responsibility separation, independent method learning, qualified reuse and incremental evolution possible without unnecessary reconstruction of the whole system. The stable skeleton and pluggable intelligence principle applies only where interfaces and behavioral obligations remain qualified.

## 2. Record contract and identification

Each record has a stable local ID `DSMEI-S-xxx`, canonical name, concept references, responsibility, input/output contract, candidate methods, dependency requirements, qualification tests and evolution boundary. These are proposed local identifiers, not globally allocated UTNs or SISL identifiers. Version 0.1.0 applies to every record initially. The concept references resolve to [CONCEPT-REGISTRY.md](CONCEPT-REGISTRY.md). They are semantic associations, not executable dependency edges.

All records default to evidence maturity PROPOSED, qualification NOT_ASSESSED, lifecycle CANDIDATE. A successful synthetic example may later support a scoped evidence record but does not activate a structure. Candidate methods are descriptions, not assigned Method Registry IDs. Dependency requirements are contract categories, not verified runtime edges. Actual deployments must bind concrete asset identities, versions, scopes and dependency types.

## 3. Structure families and catalog

| Family | Local IDs | Responsibility |
|---|---|---|
| Interaction and semantic localization | S-001–S-006 | Handshake, mapping, driver, control and response |
| Evidence and adaptive computation | S-007–S-011 | Grouping, differentiation, scoring, recall and hybrid learning |
| Cooperation and recursive composition | S-012–S-016 | Paths, protocol, matching, allocation and composite systems |
| Learning and evolution infrastructure | S-017–S-021 | Dependency, responsibility discovery, refactoring, inheritance and governance |

## 4. Candidate structure records

### DSMEI-S-001 — Cross-System Interaction Skeleton

- **Concept references:** DSMEI-C-005, DSMEI-C-006, DSMEI-C-007.
- **Intelligence responsibility:** Organize bounded Calling–Echoing–Grouping across autonomous systems.
- **Input contract:** Seed, partner profiles, budget.
- **Output contract:** Correlated decisions, evidence and residuals.
- **Candidate methods:** Direct call; sequential or group Mountain-Echo.
- **Dependency requirements:** IHP, CPTU, driver, echo, integration and control contracts.
- **Proposed qualification:** Compare with typed RPC and workflow; preserve correlation and authority across failures.
- **Evolution boundary:** Primary in interaction tasks; replace internal methods without changing external semantics.

### DSMEI-S-002 — Intelligence Handshaking Structure

- **Concept references:** DSMEI-C-011, DSMEI-C-012, DSMEI-C-028.
- **Intelligence responsibility:** Publish and consume authorized capability projections and profile deltas.
- **Input contract:** Local capability descriptions, disclosure policy, version.
- **Output contract:** Scoped IHP and freshness metadata.
- **Candidate methods:** Versioned profile exchange; cached discovery.
- **Dependency requirements:** Local capability and authorization contracts.
- **Proposed qualification:** Reject stale profiles and unauthorized fields; distinguish self-description from verified capability.
- **Evolution boundary:** Responder owns projection; caller owns partner interpretation.

### DSMEI-S-003 — Cross-System Perspective Translation Unit (CPTU)

- **Concept references:** DSMEI-C-003, DSMEI-C-012, DSMEI-C-014, DSMEI-C-025.
- **Intelligence responsibility:** Select target perspective, translate driver and propose localization methods.
- **Input contract:** Task context, source perspective, target IHP.
- **Output contract:** Directional mapping candidates, scope and uncertainty.
- **Candidate methods:** Explicit differential dispatch; ANN proposal; qualified adapter.
- **Dependency requirements:** Perspective semantics and target profile versions.
- **Proposed qualification:** Discriminate device versus travel mass; reject same-unit semantic mismatch.
- **Evolution boundary:** Caller owns task mapping; computation may be delegated.

### DSMEI-S-004 — Calling Driver Intelligence Structure

- **Concept references:** DSMEI-C-008, DSMEI-C-013, DSMEI-C-016.
- **Intelligence responsibility:** Generate and select invocation representations from seed, delta or residual.
- **Input contract:** Seed, qualified mapping, echo contract, budget.
- **Output contract:** Typed driver with scope and provenance.
- **Candidate methods:** Language, CCC, SQL, residual or method-reference generation.
- **Dependency requirements:** Target mapping and invocation contract.
- **Proposed qualification:** Reject unsupported driver kinds and unauthorized scope; compare direct and exploratory dispatch.
- **Evolution boundary:** Driver instance is not its generation method.

### DSMEI-S-005 — Calling Control Plane

- **Concept references:** DSMEI-C-018, DSMEI-C-019, DSMEI-C-020.
- **Intelligence responsibility:** Select modes, allocate budget and stop bounded exploration.
- **Input contract:** Driver candidates, policies, residuals, resource state.
- **Output contract:** Dispatch decision, budget ledger, stop reason.
- **Candidate methods:** Rule dispatch; learned ranking with hard gates.
- **Dependency requirements:** Authority, budget and applicable driver contracts.
- **Proposed qualification:** Test loop limits, denial, timeout and direct-call eligibility.
- **Evolution boundary:** Distributed control allowed; no automatic authority over peers.

### DSMEI-S-006 — Per-Node Echo Intelligence Structure

- **Concept references:** DSMEI-C-015, DSMEI-C-017, DSMEI-C-020.
- **Intelligence responsibility:** Admit calls, localize, execute and qualify responses in situ.
- **Input contract:** Correlated call, local policy and method registry.
- **Output contract:** Qualified or bounded echo with status and provenance.
- **Candidate methods:** Local indexed search; domain procedure; abstention.
- **Dependency requirements:** Local execution and disclosure contracts.
- **Proposed qualification:** Test missing, denied, misunderstood and negative outcomes separately.
- **Evolution boundary:** Responder controls local execution; no compulsory internal disclosure.

### DSMEI-S-007 — Echo Integration and Grouping Structure

- **Concept references:** DSMEI-C-015, DSMEI-C-021, DSMEI-C-022.
- **Intelligence responsibility:** Admit, deduplicate and organize echoes; preserve conflicts.
- **Input contract:** Echoes, correlation and evidence roots.
- **Output contract:** Evidence groups, conflicts and residuals.
- **Candidate methods:** Root-key grouping; directional CCC comparison.
- **Dependency requirements:** Echo contracts and provenance semantics.
- **Proposed qualification:** Reject foreign/stale echoes; duplicates do not add independent evidence.
- **Evolution boundary:** Integration is not statistical independence estimation.

### DSMEI-S-008 — Differential Tree Localization Structure

- **Concept references:** DSMEI-C-004, DSMEI-C-010, DSMEI-C-023, DSMEI-C-025.
- **Intelligence responsibility:** Progressively localize candidates and residuals.
- **Input contract:** Qualified perspectives, partition index, query.
- **Output contract:** Candidate region, exclusions and unresolved boundary cases.
- **Candidate methods:** Sequential differentiation; indexed dispatch; boundary compensation.
- **Dependency requirements:** Metric or comparison contracts, index versions.
- **Proposed qualification:** Measure recall against exhaustive oracle including boundary cases.
- **Evolution boundary:** Partition skeleton and boundary compensation can evolve separately.

### DSMEI-S-009 — Scoring Tree with Uncertainty Structure

- **Concept references:** DSMEI-C-024, DSMEI-C-036.
- **Intelligence responsibility:** Organize multi-perspective evaluation and propagate qualified uncertainty.
- **Input contract:** Admitted evidence, gates, weights, dependency model.
- **Output contract:** Scores, uncertainty descriptors and ranking residuals.
- **Candidate methods:** Hard gates then weighted scoring; covariance-aware linear estimator.
- **Dependency requirements:** Evidence dependency and calibration contracts.
- **Proposed qualification:** Test noncompensation, missing evidence and correlated errors.
- **Evolution boundary:** Do not equate score with probability; covariance model is optional and scoped.

### DSMEI-S-010 — Adaptive Recalling Structure

- **Concept references:** DSMEI-C-009, DSMEI-C-010, DSMEI-C-018.
- **Intelligence responsibility:** Select targeted probes after evidence or semantic changes.
- **Input contract:** Residual, delta, prior evidence, budget.
- **Output contract:** Bounded follow-up call or defer decision.
- **Candidate methods:** Dependency-indexed recall; value-of-information heuristic.
- **Dependency requirements:** Residual and freshness contracts.
- **Proposed qualification:** Compare targeted updates to full oracle and incremental cache.
- **Evolution boundary:** Stop may leave residual unresolved.

### DSMEI-S-011 — Hybrid Explicit–Implicit Intelligence Structure

- **Concept references:** DSMEI-C-026, DSMEI-C-027, DSMEI-C-034.
- **Intelligence responsibility:** Coordinate explicit methods and learned proposals with bidirectional distillation.
- **Input contract:** Qualified examples, model version, explicit contracts.
- **Output contract:** Candidate rules, ranked proposals, qualified transfer records.
- **Candidate methods:** F1 experience distillation; F2 extraction; F3 qualification; F4 guidance.
- **Dependency requirements:** Training permissions, model and verification contracts.
- **Proposed qualification:** Held-out task families, leakage checks, independent verification.
- **Evolution boundary:** Transfer and assistance distinct; model agreement not independent evidence.

### DSMEI-S-012 — Calling Path Intelligence Structure

- **Concept references:** DSMEI-C-019, DSMEI-C-032, DSMEI-C-035.
- **Intelligence responsibility:** Discover and retain reusable invocation paths.
- **Input contract:** Task seed, qualified nodes and edges, resource constraints.
- **Output contract:** Path candidate, execution contract, path evidence.
- **Candidate methods:** Bounded graph search; retained path dispatch.
- **Dependency requirements:** Node, edge and path contracts.
- **Proposed qualification:** Test cycle handling, missing dependencies and path-level qualification.
- **Evolution boundary:** Temporary path is not automatically a qualified FIU.

### DSMEI-S-013 — Growing Interaction Protocol Structure

- **Concept references:** DSMEI-C-011, DSMEI-C-013, DSMEI-C-015, DSMEI-C-045.
- **Intelligence responsibility:** Maintain stable interaction envelope and evolving semantic operations.
- **Input contract:** Protocol version, semantic residuals, peer capabilities.
- **Output contract:** Compatible envelope, proposed extensions and migration rules.
- **Candidate methods:** Typed handshake; discriminating semantic probes.
- **Dependency requirements:** Transport, envelope and semantic contracts.
- **Proposed qualification:** Test version mismatch and ambiguous mappings; preserve fallback.
- **Evolution boundary:** Transport compatibility does not imply semantic compatibility.

### DSMEI-S-014 — Mutual Matching Structure

- **Concept references:** DSMEI-C-029, DSMEI-C-030.
- **Intelligence responsibility:** Qualify both directions of independent supply-demand relations.
- **Input contract:** Demand and supply profiles, directional constraints.
- **Output contract:** Versioned mutual matching graph.
- **Candidate methods:** Bidirectional predicates; incremental join.
- **Dependency requirements:** Both parties’ applicability and authority contracts.
- **Proposed qualification:** Check both directions against full oracle; preserve unknown edges.
- **Evolution boundary:** Mutual eligibility is not consent or global feasibility.

### DSMEI-S-015 — Collective Resource Allocation Structure

- **Concept references:** DSMEI-C-030, DSMEI-C-031.
- **Intelligence responsibility:** Select jointly feasible assignments under shared capacity.
- **Input contract:** Qualified edges, resource identities, objectives, capacity.
- **Output contract:** Feasible allocation candidate or infeasibility residual.
- **Candidate methods:** Constraint programming; bounded enumeration.
- **Dependency requirements:** Resource identity, capacity and commitment contracts.
- **Proposed qualification:** Check nested shared resources and compare optimizer baselines.
- **Evolution boundary:** Allocation proposal does not reserve or commit resources.

### DSMEI-S-016 — Recursive Composite Intelligence Structure

- **Concept references:** DSMEI-C-007, DSMEI-C-031, DSMEI-C-032.
- **Intelligence responsibility:** Encapsulate qualified joint responsibilities for higher-level interaction.
- **Input contract:** Members, edges, joint contract, resource footprint.
- **Output contract:** Composite IHP, composite method or FIU candidate.
- **Candidate methods:** Recursive composition; contract-based orchestration.
- **Dependency requirements:** Member, edge, joint and resource contracts.
- **Proposed qualification:** Independently qualify composition; reject hidden capacity conflict.
- **Evolution boundary:** Preserve local autonomy and bounded delegation.

### DSMEI-S-017 — Intelligence Dependency Graph (IDG)

- **Concept references:** DSMEI-C-009, DSMEI-C-036, DSMEI-C-039.
- **Intelligence responsibility:** Localize effects of typed changes on actual dependent assets.
- **Input contract:** Versioned dependency edges and delta.
- **Output contract:** Affected set and requalification obligations.
- **Candidate methods:** Reverse adjacency traversal; incremental invalidation.
- **Dependency requirements:** Dependency types, version and scope semantics.
- **Proposed qualification:** Compare affected sets with full recomputation; test cycles.
- **Evolution boundary:** Lineage and semantic association are not executable dependency.

### DSMEI-S-018 — Intelligence Responsibility Discovery Structure

- **Concept references:** DSMEI-C-025, DSMEI-C-037, DSMEI-C-038, DSMEI-C-042.
- **Intelligence responsibility:** Find gaps, overlaps and alternative responsibility allocations.
- **Input contract:** Responsibility residual, existing assets, lifecycle costs.
- **Output contract:** Repair, reuse, reallocate, extract, merge, retire or defer candidates.
- **Candidate methods:** Residual classification; threshold-based intervention selection.
- **Dependency requirements:** Responsibility contracts and qualification evidence.
- **Proposed qualification:** Compare against manual refactoring; reject unauthorized or unqualified options.
- **Evolution boundary:** New structure is only one possible response.

### DSMEI-S-019 — Algorithm Refactoring and IRA Structure

- **Concept references:** DSMEI-C-025, DSMEI-C-038, DSMEI-C-046, DSMEI-C-047.
- **Intelligence responsibility:** Expose legacy algorithm responsibilities as intelligence-ready assets.
- **Input contract:** Legacy procedure, behavior contract, regression fixtures.
- **Output contract:** Versioned IRA and adapter candidate.
- **Candidate methods:** Metadata registration; typed adapter; responsibility extraction.
- **Dependency requirements:** Legacy behavior and side-effect contracts.
- **Proposed qualification:** Regression equivalence within scope; verify idempotency where applicable.
- **Evolution boundary:** Preserve qualified solo execution when sufficient.

### DSMEI-S-020 — Method Learning and Conditional Inheritance Structure

- **Concept references:** DSMEI-C-033, DSMEI-C-035, DSMEI-C-039, DSMEI-C-041.
- **Intelligence responsibility:** Separate generation, execution, verification and authorized retention.
- **Input contract:** Residual, candidate methods, evidence, inheritance scope.
- **Output contract:** Qualified method candidate or rejection; lineage and dependency records.
- **Candidate methods:** Controlled experiments; component reuse; conditional transfer.
- **Dependency requirements:** Verification, provenance and authority contracts.
- **Proposed qualification:** Test changed dependencies, held-out scope and permission revocation.
- **Evolution boundary:** MET is Method Evolution and Transfer; inheritance does not transfer authority.

### DSMEI-S-021 — Registry and Evolution Governance Structure

- **Concept references:** DSMEI-C-036, DSMEI-C-038, DSMEI-C-042, DSMEI-C-043, DSMEI-C-044.
- **Intelligence responsibility:** Maintain identities, qualification states and bounded evolution decisions.
- **Input contract:** Asset records, evidence, delta, policy and budget.
- **Output contract:** Versioned records, review obligations and lifecycle transitions.
- **Candidate methods:** Versioned catalog; MTE threshold policy; audit ledger.
- **Dependency requirements:** Registry schema, authority and evidence contracts.
- **Proposed qualification:** Check referential integrity, noncompensatory gates and rollback scope.
- **Evolution boundary:** MTE is Minimal Threshold Evolution; registration never activates assets.

## 5. Primary and secondary responsibility composition

For a cross-system procurement task, S-001 may be the primary interaction skeleton, S-003 may translate travel-mass semantics, S-006 may execute the supplier's local method, and S-009 may evaluate qualified preferences. For a semantic translation research task, S-003 becomes the primary structure and S-008 and S-011 may support it. This role reversal does not require renaming the assets.

A proposed extraction should compare local repair, existing reuse, responsibility reallocation, separate extraction, merge or retirement, and deferral. A separately registered structure is justified only when its contract, qualification and lifecycle economics support separation. The catalog does not require all 21 structures to be instantiated in every application.

## 6. Candidate interaction and dependency interfaces

| Producer | Consumer | Candidate contract |
|---|---|---|
| S-002 | S-003 | Authorized target perspective projection |
| S-003 | S-004 | Qualified directional mapping |
| S-004 | S-005 | Scoped invocation candidate |
| S-005 | S-006 | Admitted dispatch |
| S-006 | S-007 | Correlated echo |
| S-007 | S-009 | Admitted evidence groups |
| S-007 | S-010 | Localized evidence residual |
| S-014 | S-015 | Mutual eligibility graph |
| S-015 | S-016 | Jointly feasible allocation candidate |
| S-017 | S-021 | Impact and review obligations |
| S-018 | S-020 | Candidate responsibility intervention |

These interfaces are illustrative producer-consumer relationships, not a complete execution graph. Optional paths must not become mandatory dependencies by default. Feedback through recall or learning is bounded by the Control Plane; a feedback loop is not proof of safe recursive execution. The future IDG registry must distinguish semantic, executable, evidence, resource and authorization dependencies from lineage and navigational links.

## 7. Independent qualification and replacement

Qualification must be scoped to the structure version, implementation, input distribution, semantic contract, resource assumptions and authority. A replacement method must satisfy the relevant regression contract and any changed nonfunctional obligations. A member PASS does not imply edge PASS; neither implies composite PASS. A structure that is qualified for read-only discovery is not thereby authorized to commit resources or train on received evidence.

Use independent verification appropriate to the claim. Separate generation, execution and verification responsibilities under MET. Preserve failures, inconclusive outcomes and evidence roots. A semantic delta can invalidate an adapter without invalidating the underlying domain algorithm. An evidence update can require only result recomputation rather than method requalification. An authority revocation must block affected use even when numerical outputs remain correct.

## 8. Illustrative responsibility separation

Consider a caller requiring travel mass at most 1400 g. A supplier reports device mass 1300 g and charger mass 400 g. S-002 exposes the meanings of both fields; S-003 proposes the qualified travel-mass mapping; S-004 constructs the invocation; S-006 computes 1700 g in situ; S-007 admits the result; S-009 applies the mandatory gate and rejects the candidate. A high preference score cannot compensate for the failed mass constraint. If charger mass is missing, the mass result is unknown, not zero. S-010 may request the missing evidence if authorized and economically justified.

This is a hand-worked illustration, not an executed distributed experiment. A typed adapter and ordinary predicate evaluator can produce the same result. The research question is whether learning and retaining mappings and responsibility allocations improves lifecycle performance across changing task families.

## 9. Cross-repository research links

| Research home | Candidate interface |
|---|---|
| SISL | Relative primary/secondary roles, S-003, S-008, S-009, S-017–S-019 |
| MET | S-020 generation, execution, verification and transfer |
| NCII | S-017 and S-020 conditional inheritance and actual dependencies |
| FIU | S-012 and S-016 qualified flow encapsulation |
| EFI | S-018 and S-021 bounded interventions and open-ended research |
| BUSI | S-014–S-016 collective power localization and organization |

These links identify research responsibilities, not certified interoperability. Do not assign SISL structure IDs until its canonical registry has been checked. One Primary Research Home, Multiple Qualified Research Links.

## 10. Bottom-up implementation priorities

R0: register stable identities, contracts and candidate tests. R1: implement the smallest read-only interaction using S-001–S-007, with explicit rules and no requirement for learned models. R2: add persistent dependency records and targeted recall; compare against ordinary incremental query and versioned cache. R3: introduce independently verified learned proposals, mutual matching and a third system with shared resource constraints. R4: evaluate responsibility discovery, conditional inheritance and long-horizon evolution. These are proposed milestones, not completed stages.

## 11. Release checks and open residuals

Check unique IDs, resolved concept references, explicit input/output and qualification fields, conservative status defaults, and correct MTE/MET terminology. Later registries should reference these IDs rather than silently redefine them. Review all candidate contracts against the corresponding specifications before implementation. Measure correctness, coverage, abstention, latency, total lifecycle cost, requalification effort and maintenance burden against strong baselines. Investigate whether responsibility separation improves transfer to unseen task families, whether learned dispatch preserves recall, and whether recursive composition can preserve resource and authority boundaries without excessive overhead.

The registry is a proposed research organization, not an implemented service catalog, dependency engine or evidence of autonomous intelligence evolution.

**Guiding principle:** Separate intelligence responsibilities where justified; qualify their contracts independently; compose under joint constraints; retain and evolve only within authorized and economically justified boundaries.
