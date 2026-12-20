# SPEC-018 — Integrated Validation, Governance, and Evolution Control

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; implementation and experimental validation pending  
**Dependencies:** SPEC-001 through SPEC-017; DISC-008 (Caller-Side Perspective Mapping and Intelligence Handshaking)

## 1. Purpose and scope

This specification closes the initial DSMEI engineering specification series by defining an integrated qualification, governance, and evolution-control framework. It connects cross-system interaction, in-situ computation, method learning, language growth, recursive composition, and secondary structure evolution to a common lifecycle of accountable change.

The objective is not to freeze intelligence structures. It is to preserve their freedom to evolve while preventing unqualified changes from silently becoming operational intelligence. The framework applies to explicit structures, implicit models, existing algorithms exposed as Intelligence-Ready Assets (IRAs), and composite Flow Intelligence Units (FIUs).

MUST, SHOULD, and MAY express requirements, recommendations, and permitted alternatives within this proposed specification. They do not imply that an implementation already conforms.

## 2. Guiding principles

- Independent systems MUST retain authority over their local assets, execution, and disclosure.
- Method generation, execution, and verification MUST be logically distinguishable responsibilities.
- Candidate intelligence MUST NOT be represented as qualified intelligence before the relevant gates pass.
- Local qualification MUST NOT substitute for interface or composite qualification.
- Unknown, unauthorized, deferred, and negative outcomes MUST remain distinguishable.
- Growth SHOULD include simplification, retirement, and responsibility reallocation as well as proliferation.
- Minimal Threshold Evolution (MTE) SHOULD guide the search for the smallest justified structural change. Method Evolution and Transfer (MET) governs the learning and transfer lifecycle; these concepts are distinct.

## 3. Integrated control architecture

```mermaid
flowchart TD
    A[Seed Delta Residual] --> B[Candidate Generation]
    B --> C[Authorization and Applicability]
    C --> D[Isolated Execution]
    D --> E[Independent Qualification]
    E --> F{All required gates pass?}
    F -->|Yes| G[Authorized Retention]
    F -->|No or unknown| H[Residual and Revision]
    G --> I[Monitored Reuse]
    I --> J[Dependency and Drift Monitoring]
    J --> K{Still qualified?}
    K -->|Yes| I
    K -->|No| L[Suspend Rollback or Retire]
    H --> B
    L --> H
```

Each transition MUST have an accountable owner, versioned input, decision record, and applicable resource limit. A control plane MAY delegate evaluation, but delegation does not remove its responsibility for selecting an appropriate evaluator or enforcing the result. No recursive learning loop may bypass these transitions.

## 4. Qualification dimensions

| Dimension | Required evidence or check |
|---|---|
| Identity and provenance | Stable asset identity, version, source and lineage |
| Authorization | Current permission for execution, disclosure and retention |
| Semantic alignment | Qualified interpretation of UTN, perspective and driver |
| Applicability | Preconditions and operating domain satisfied |
| Functional correctness | Task-specific oracle, invariant or independently assessed outcome |
| Evidence quality | Coverage, freshness, dependencies and uncertainty |
| Composition | Member, edge and whole-system contracts |
| Regression | Preservation of required previously qualified behavior |
| Economy | Resource consumption relative to appropriate baselines |
| Operational safety | Bounded execution, failure containment and recovery |

Qualification is scoped to a task class, environment, asset version and evidence set. A passing record does not confer unrestricted applicability. Mandatory gates are conjunctive; an aggregate score MUST NOT compensate for failed authorization or correctness requirements.

## 5. Separation of generation, execution and verification

The generator proposes a method or structural change. The executor produces observable outcomes under a controlled contract. The verifier assesses those outcomes against independently specified requirements. These roles MAY reside within one physical system, provided that their evidence and decision boundaries remain explicit.

A model judging its own proposal is useful as preliminary screening, not sufficient independent verification. Two models trained on the same evidence may share failure modes. Independence SHOULD be assessed through provenance, held-out cases, external oracles, adversarial examples, and separation of evaluation from training.

The verifier MUST be able to return PASS, FAIL, or INCONCLUSIVE, with reasons. Inconclusive mandatory gates prevent operational promotion. Verification methods themselves are versioned assets and changes to them require separate review.

## 6. Governance and authority

Every interaction MUST identify the requesting principal, responsible system, permitted operation, purpose, data scope, expiry, and delegation limits. Effective authority is the intersection of applicable grants, local policy, and task constraints. A caller cannot grant itself responder-side authority.

The responder publishes a qualified Intelligence Handshaking Profile (IHP), while the caller owns task-level perspective selection and mapping responsibility. Physical translation may be delegated under an explicit contract. Both parties verify the interaction within their respective responsibilities.

Execution, disclosure, training, retention, and onward transfer are separate permissions. A successful CALL does not authorize training on its ECHO. Revocation MUST prevent future unauthorized use and trigger dependency review. Previously disclosed copies cannot be assumed technically retractable; retention and deletion obligations must be handled explicitly.

## 7. Three-site evolution governance

| Site | Local authority | Typical growth assets |
|---|---|---|
| A | Caller | CPTU mappings, dispatch policies, partner observations, integration methods |
| B | Responder | Local methods, perspective contracts, echo qualification, IHP revisions |
| X | Authorized participants | Shared semantic contracts, qualified mappings, cooperation paths |

Site X is a logical shared growth location, not a mandatory central service. Shared assets require an agreed owner or stewardship arrangement, publication scope, qualification record, and revocation procedure. Local evidence remains local unless authorized for transfer.

For multiple systems, a shared site X_G is scoped to an authorized group G. Membership changes require review of access rights and affected shared contracts. Local growth first and qualified generalization later is the recommended default, not a prohibition on collaborative learning.

## 8. Evolution asset lifecycle

The proposed lifecycle is CANDIDATE → ISOLATED → QUALIFIED → ACTIVE → SUSPENDED or RETIRED. A rejected candidate remains REJECTED or returns to a new candidate version. Qualification and activation are separate: a qualified asset may not yet be authorized for production use.

Every asset MUST record its immutable version, parent versions, applicability, dependencies, evidence references, governance scope, and rollback strategy. Changes in model weights, rules, perspective definitions, calling paths, protocol semantics or verification criteria MUST create a new version when they affect behavior.

A previously qualified version MAY be restored only if its dependencies, permissions and operating conditions remain valid. External side effects require compensating actions or explicit acknowledgement of irreversibility; restoring a software version does not undo all effects.

## 9. Delta-aware dependency and regression control

Maintain an Intelligence Dependency Graph (IDG) whose directed edges identify which assets depend on which contracts, evidence, methods or versions. Given a change set D, compute the reachable dependent assets under the applicable dependency semantics. Mark them for review, suspension or requalification according to the impact classification.

Compatible metadata changes may require only lightweight checks. Semantic, authorization, behavioral or verification changes require stronger review. When the dependency index is incomplete, fall back to conservative broader validation. Incremental maintenance is an optimization, not permission to omit necessary tests.

Use idempotent change identifiers, base-version checks and atomic publication where feasible. Conflicting deltas MUST NOT silently overwrite qualified versions. Maintain reproducible test fixtures and an audit trail of invalidation decisions.

## 10. Controlled proliferation and MTE

Residuals can trigger new methods, new perspectives, new responsibilities or new secondary structures. Before creating an asset, evaluate local repair, existing asset reuse, reallocation, extraction, merger, retirement and deferral.

MTE is implemented here as a proposed search preference: choose a sufficiently qualified change with low migration and maintenance burden, subject to task requirements. It does not guarantee a globally minimal solution. Larger structural changes remain admissible when smaller alternatives fail qualification.

Set limits on candidate count, recursion depth, exploration time, compute, storage and retained branches. Repeated equivalent residuals SHOULD trigger deduplication or escalation rather than unbounded candidate generation. Changes to these limits require authorization and cannot be self-granted by a child process.

## 11. Computational economy and baseline comparison

For an evaluation horizon H, define total cost for a policy p as:

`C(p,H) = C_build + C_execution + C_communication + C_verification + C_maintenance + C_recovery`.

Compare policies under the same workload, quality constraints, permissions and accounting boundary. Report latency distributions, call counts, transferred bytes, compute usage, human review time, and failure or abstention rates separately when conversion to a common cost unit is unjustified.

Candidate baselines include direct API invocation, exhaustive eligible-node search, static workflow orchestration, full recomputation, explicit-only dispatch and implicit-only dispatch. Include a simple qualified algorithm solo when sufficient. Measure both cold-start and repeated-use performance; amortized gains MUST include construction and maintenance costs.

A lower cost is beneficial only when required quality and governance constraints remain satisfied. No universal efficiency or asymptotic advantage is asserted.

## 12. Logical qualification record

The following illustrative JSON is a logical contract, not a frozen wire schema. Identifiers and results are synthetic.

```json
{
  "qualification_id": "Q-demo-018-01",
  "asset_ref": {"id": "mapping-A-B", "version": "2.0"},
  "parent_version": "1.0",
  "site": "A",
  "scope": "read-only product matching",
  "generator_ref": "mapping-proposer-v1",
  "executor_ref": "sandbox-runner-v1",
  "verifier_ref": "held-out-fixture-checker-v1",
  "gates": {
    "authorization": "PASS",
    "semantic_alignment": "PASS",
    "correctness": "PASS",
    "regression": "INCONCLUSIVE",
    "economy": "NOT_EVALUATED"
  },
  "evidence_refs": ["synthetic-fixture-01"],
  "dependencies": ["IHP-B@3", "battery-contract@2"],
  "decision": "HOLD_CANDIDATE",
  "residuals": ["missing boundary regression cases"],
  "rollback_ref": "mapping-A-B@1.0",
  "retention_scope": "local-only"
}
```

The candidate is held because a mandatory gate is inconclusive. The apparent passes are illustrative and are not actual experimental findings.

## 13. Bottom-up integrated example

System A seeks a laptop costing at most USD 1,000, weighing at most 1.4 kg and providing at least nine hours of battery life under an agreed test protocol. System B publishes an IHP exposing product attributes and battery evidence. Synthetic products are P1 (USD 950, 1.2 kg, 10 hours), P2 (USD 800, 1.7 kg, 14 hours), and P3 (USD 850, 1.3 kg, unknown battery life).

A maps its constraints using CPTU and sends a qualified read-only driver. B returns positive evidence for P1, negative weight evidence for P2 and an unknown battery residual for P3. A groups the echoes, checks provenance, and retains P1 as a qualifying candidate under the agreed protocol. It does not treat P3 as negative or infer independent evidence from repeated copies of the same battery report.

Suppose B changes the battery test definition. A receives an IHP delta and invalidates dependent mappings. A candidate adapter is generated and tested on held-out cases, including exact threshold boundaries. Until regression passes, the new adapter remains inactive. A may use the previous mapping only if it is still applicable and authorized; otherwise it must clarify or defer.

This example demonstrates how the integrated framework preserves useful local intelligence without allowing a semantic change to silently alter task correctness.

## 14. Integration coverage across specifications

| Specification | Integration obligation |
|---|---|
| 001 | Reference architecture and caller/responder boundaries |
| 002 | Independent system identity and subject model |
| 003 | Seed, Delta and Residual provenance and lifecycle |
| 004 | IHP projection, authorization and version updates |
| 005 | Caller-side CPTU mapping qualification |
| 006 | Generalized driver validation and bounded composition |
| 007 | Dispatch budgets, stopping and recalling |
| 008 | Per-node admission, local execution and echo qualification |
| 009 | Evidence integration, dependency and residual handling |
| 010 | Computation placement and three-site growth ownership |
| 011 | IRA regression and minimal refactoring |
| 012 | Semantic growth and vocabulary qualification |
| 013 | Calling path qualification and FIU retention |
| 014 | Protocol compatibility and controlled extension |
| 015 | Explicit–implicit transfer and independent verification |
| 016 | Recursive member, edge and composite qualification |
| 017 | Responsibility discovery and secondary structure evolution |
| 018 | Integrated lifecycle gates, governance and evolution control |

This is a proposed traceability matrix; repository-wide conformance requires a separate review of actual implementations and artifacts.

## 15. MVP acceptance tests

All tests below are planned, not executed. Each test should record fixture version, expected outcome, actual outcome, evidence, resource usage and pass/fail/inconclusive status.

| ID | Test | Expected outcome |
|---|---|---|
| AT-01 | Unauthorized CALL | No protected execution or disclosure |
| AT-02 | Expired or revoked permission | Future use blocked; dependencies flagged |
| AT-03 | Stale IHP mapping | Requalification or explicit deferral |
| AT-04 | Unknown echo | Not interpreted as negative evidence |
| AT-05 | Duplicate evidence | No unjustified independent-evidence count |
| AT-06 | Candidate self-verification | No automatic operational promotion |
| AT-07 | Inconclusive mandatory gate | Candidate held inactive |
| AT-08 | Local pass, composite fail | Composite not qualified |
| AT-09 | Semantic boundary regression | Changed mapping held or rejected |
| AT-10 | Conflicting delta | No silent overwrite |
| AT-11 | Recursive budget exhaustion | Bounded stop with residual |
| AT-12 | Unauthorized training transfer | Experience excluded from training |
| AT-13 | Dependency invalidation | Affected assets reviewed or suspended |
| AT-14 | Rollback to stale version | Restore denied until applicability verified |
| AT-15 | Simpler qualified alternative | Compared without bias toward proliferation |
| AT-16 | Repeated workload benchmark | Quality-matched full lifecycle costs reported |
| AT-17 | Verifier modification | Independent review before activation |
| AT-18 | Shared-site membership change | Access and affected contracts reviewed |

## 16. MVP roadmap and research hypotheses

Phase 1: two read-only systems, explicit IHPs, deterministic CPTU, structured drivers, echo integration, synthetic ground truth and fixed budgets. Establish reproducible baseline results.

Phase 2: introduce profile deltas, dependency invalidation, candidate method generation, isolated execution, independent verification and rollback. Compare incremental maintenance with full recomputation.

Phase 3: add lightweight implicit candidate ranking, authorized experience ledgers and a third system with a nested FIU. Compare explicit-only, implicit-only and hybrid policies under matched quality constraints.

Phase 4: investigate semantic growth, secondary structure extraction and governance-policy learning under sandboxed conditions. Operational autonomy remains contingent on qualification and authorization.

Testable hypotheses include: (H1) caller-side mapping reduces repeated responder interpretation costs on recurring tasks; (H2) dependency-aware requalification reduces maintenance cost without increasing missed invalidations; (H3) hybrid learning improves quality-adjusted discovery cost on selected workloads; (H4) retained calling paths reduce repeated exploration cost; (H5) explicit governance gates reduce unauthorized or unqualified activation compared with a workflow lacking those gates. Each hypothesis requires a defined workload, baseline, metric and uncertainty analysis; counterexamples must be retained.

## 17. Open residuals and concluding principle

Open research includes distributed revocation under partial connectivity, independent verification of learned verification methods, calibration under correlated evidence, qualification transfer across non-isomorphic perspectives, economic evaluation of long-lived shared assets, and bounded autonomous organization evolution. The initial MVP does not claim to solve these problems.

DSMEI provides a proposed interaction and evolution framework; SISL provides a research home for reusable secondary structures; BUSI addresses growing partner, cooperation and organization intelligence; MET addresses method generation, execution, verification, evolution and transfer. Cross-project links do not establish experimental qualification.

**Concluding principle:** Preserve independent intelligence, qualify consequential changes, govern authorized transfer, and keep evolution open to verified growth as well as verified simplification.

The completion of this specification series establishes a proposed engineering skeleton, not proof of implementation readiness or superiority. The next research step is to exercise the contracts through bottom-up examples and reproducible experiments.
