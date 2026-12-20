# SPEC-010 — In-Situ Computation and Three-Site Intelligence Growth

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; experimental validation pending  
**Dependencies:** SPEC-001 through SPEC-009; DISC-008 — Caller-Side Perspective Mapping and Intelligence Handshaking

## 1. Purpose

DSMEI should enable independently governed intelligence systems to produce new intelligence through interaction, rather than merely exchange existing results. This specification defines computation placement, learning responsibility, asset ownership, qualification, and controlled transfer across three logical growth sites.

The terms MUST, SHOULD, and MAY denote requirements, recommendations, and permitted alternatives within this proposed specification. They do not imply conformance by an existing implementation.

## 2. Governing principles

- **Compute in situ where qualified.** Prefer execution near the relevant evidence, methods, and authority when it satisfies task requirements and is economically justified.
- **Retain where justified.** Retain learning assets at the site responsible for maintaining and validating them.
- **Generalize where verified.** Do not promote a local success into a general method without testing its applicability boundary.
- **Share where authorized.** Transfer only assets or projections permitted by their owners and applicable policies.
- **Local growth first, qualified generalization later.** This is a default strategy, not a prohibition against jointly designed methods.

Moving intelligence requests before moving intelligence assets is a conditional engineering preference, not an absolute rule. Remote execution, authorized data movement, and delegated computation remain legitimate alternatives.

## 3. Logical growth sites

| Site | Responsibility | Typical retained assets |
|---|---|---|
| A — Caller | Task-level localization, partner selection, mapping, dispatch, integration | CPTU mappings, calling drivers, dispatch policies, qualified calling paths |
| B — Responder | Admission, local perspective qualification, execution, evidence production | Local methods, response qualification rules, indexes, capability profile improvements |
| X — Cross-system | Jointly qualified interoperability and cooperation | Shared vocabulary, interface contracts, mappings, cooperation methods, reusable interaction patterns |

A and B are interaction roles, not permanent identities. X is a logical responsibility domain and MAY be implemented by replicated registries, bilateral contracts, federated services, or an authorized shared service. It does not require a central intelligence owner.

A system MAY participate in multiple X domains under different agreements. Membership in one domain grants no automatic access to another.

## 4. Computation placement contract

For a task t, define a candidate placement p by its execution site, method version, evidence location, required permissions, expected quality, latency, resource use, and disclosure exposure.

The control plane MUST first eliminate placements that violate hard authorization, safety, semantic, quality, or resource constraints. Among feasible placements, it MAY minimize an estimated cost:

`J(p|t) = C_exec + C_transfer + C_mapping + C_verify + C_maint + C_coord`

All terms must use a common cost unit or a declared normalization. Latency and privacy risk may instead remain separate constraints or objectives. Estimates MUST be identified as estimates; unknown quality must not be silently treated as adequate quality.

Candidate placements include responder-local execution, caller-local execution on authorized evidence, delegated execution, and split computation. The caller retains task-level mapping and selection responsibility even when physical computation is delegated. The responder retains admission and local execution authority.

## 5. In-situ computation lifecycle

1. Resolve the current Seed, Delta, or Residual and the relevant task constraints.
2. Consult the authorized Intelligence Handshaking Profile (IHP) and its version.
3. Generate candidate perspectives and Calling Drivers using caller-side CPTU.
4. Select a feasible placement and a bounded dispatch policy.
5. Perform responder admission and local method qualification.
6. Execute the method at the authorized location and construct a qualified Echo.
7. Integrate evidence at the responsible site and localize unresolved residuals.
8. Record permitted learning candidates and either terminate or initiate bounded recalling.

A placement decision MUST NOT override the responder's admission policy. Silence, refusal, and unavailable evidence are not negative factual findings. A change in profile or method version MUST trigger dependency-aware requalification when relevant.

## 6. Site A — Caller intelligence growth

Site A learns how to use other systems effectively. Its assets include perspective mappings, driver generation methods, partner-specific applicability boundaries, dispatch strategies, evidence integration rules, and qualified Calling Paths.

A caller SHOULD distinguish advertised capability from demonstrated capability. A successful interaction may support a scoped partner observation, but not unrestricted trust. Failed or incomplete interactions may reveal mapping defects, stale profiles, insufficient evidence, or resource limitations; attribution requires evidence.

Site A MUST NOT retain private responder evidence beyond authorized scope. It MAY retain an authorized abstract method or a non-sensitive outcome descriptor when permitted. Partner intelligence is maintained locally; deeper social organization and partner learning are research interfaces to BUSI rather than requirements of this specification.

## 7. Site B — Responder intelligence growth

Site B learns how to improve its own professional computation and qualified response production. It may improve local indexes, perspective interpretation, method dispatch, execution efficiency, evidence qualification, and profile projections.

The responder SHOULD distinguish a local method defect from a caller-side mapping defect. It MAY return a clarification residual or a profile correction instead of accepting an unsuitable task. It is not required to solve the caller's global problem.

Changes to advertised capability MUST be reflected in the IHP lifecycle when they affect external interaction. Internal improvements that preserve the external contract need not expose private implementation details.

## 8. Site X — Cross-system intelligence growth

Site X retains assets whose usefulness and validity depend on a relationship among systems. Examples include jointly qualified terminology, unit conversions, semantic mappings, interface adapters, shared evidence conventions, and cooperation methods.

A proposed X asset MUST identify participating authorities, applicability scope, evidence references, version dependencies, access rights, and maintenance responsibility. Joint qualification requires the relevant parties to accept the contract; it does not require identical internal representations.

Shared semantic agreement is task-scoped and revisable. Interaction-driven language growth is a research hypothesis: repeated residual-driven clarification may produce increasingly reusable vocabulary. This is not a claim about the established historical origin of human language.

## 9. Growth asset interface

A logical asset record SHOULD contain:

| Field | Meaning |
|---|---|
| asset_id, version | Stable identity and immutable revision |
| site, owner | Responsible growth domain and authority |
| kind | Mapping, method, driver, vocabulary, protocol, path, or other registered type |
| scope | Applicability, constraints, and excluded cases |
| provenance | Authorized references to interactions and evidence |
| qualification | Status, validation procedure, results, and uncertainty |
| dependencies | Profile, method, schema, evidence, and policy versions |
| permissions | Use, retention, disclosure, transfer, and expiry rules |
| lifecycle | Candidate, qualified, suspended, superseded, or retired |
| rollback_ref | Prior qualified revision where available |

These fields define a logical contract, not a frozen wire schema. Qualification is scoped to a version and an intended use.

## 10. Growth lifecycle and method learning

```mermaid
flowchart TD
    A[Caller Site A] -->|Qualified Driver| B[Responder Site B]
    B -->|Qualified Echo and Residual| A
    A --> LA[Caller Learning Candidate]
    B --> LB[Responder Learning Candidate]
    LA --> VA[Local Verification]
    LB --> VB[Local Verification]
    VA --> RA[Local Retention A]
    VB --> RB[Local Retention B]
    RA -->|Authorized Projection| X[Cross-System Candidate X]
    RB -->|Authorized Projection| X
    X --> VX[Joint Qualification]
    VX --> RX[Versioned Shared Asset]
    RX -->|Authorized Reuse| A
    RX -->|Authorized Reuse| B
```

Method generation, execution, and verification SHOULD be separated as intelligence responsibilities, even when deployed in the same process. Candidate generation may use explicit rules, differential trees, LLMs, or ANN/Transformer models. Candidate outputs MUST NOT become qualified solely because a model generated them or because one interaction succeeded.

Verification SHOULD include regression cases, counterexamples, boundary conditions, and comparison with a baseline. Rejected candidates MAY be retained as authorized negative learning evidence. The MTE (Minimal Threshold Evolution) perspective motivates small, controlled, verifiable changes; it does not guarantee that every small change improves intelligence.

## 11. Intelligence request versus asset transfer

| Transfer class | Example | Default treatment |
|---|---|---|
| Request | Calling Driver referencing a local method | Authorized execution request |
| Result | Qualified Echo with evidence summary | Scoped disclosure |
| Asset projection | IHP capability or mapping descriptor | Versioned, limited disclosure |
| Intelligence asset | Method implementation or training examples | Separate explicit transfer authorization |

Authorization to invoke a method does not imply authorization to copy it, train on its outputs, redistribute it, or retain underlying evidence. Derivative assets MUST be evaluated under applicable retention and transfer policies. Revocation MUST block future unauthorized use and trigger required invalidation or deletion procedures; it cannot guarantee erasure of information already lawfully disclosed outside the system's control.

## 12. Explicit–implicit co-growth

A site MAY use online explicit learning and offline implicit learning together. Qualified interaction histories may provide training examples for an ANN/Transformer when permitted. Neural proposals may generate explicit candidate mappings or methods for independent verification.

Four flows are distinguished: explicit-to-implicit distillation, implicit-to-explicit extraction, explicit qualification of implicit proposals, and implicit guidance of explicit growth. The first two transfer intelligence representations; the latter two assist intelligence activities.

Agreement between a model and a tree trained from the same evidence is not independent corroboration. Evaluation SHOULD use held-out interactions, temporal splits, and distribution-shift cases. Training and deployment permissions MUST be checked separately.

## 13. Incremental maintenance and rollback

Each site SHOULD maintain a dependency index from evidence, IHP versions, methods, and policies to affected assets. A Delta initiates targeted requalification rather than unconditional full recomputation.

An asset affected by an incompatible change MUST be suspended until requalified. Compatible changes MAY preserve qualification under a documented rule. If dependency information is missing, the system MUST conservatively invalidate or perform broader verification.

Updates SHOULD be idempotent, version-aware, and auditable. A rollback restores an earlier asset revision only if that revision remains authorized and compatible with current dependencies. Cross-system updates require an agreed activation protocol; temporary version disagreement MUST NOT silently produce mixed-contract execution.

## 14. Computational economy and growth control

For N comparable future interactions, a candidate reusable asset has an estimated economic benefit:

`B(N) = N(C_explore - C_reuse) - C_build - C_maint - C_coord`

Here C_maint and C_coord are total costs over the chosen horizon. The estimate is conditional on comparable quality, workload, and authorization. If these conditions fail, cost reduction alone does not justify retention.

Growth policies SHOULD compare local repair, reuse, shared generalization, and retirement. They MUST bound storage, learning compute, recursive calls, and validation effort. Simplification and retirement are legitimate intelligence growth outcomes. Avoid assuming logarithmic search complexity or universal savings without measured workload evidence.

## 15. Bottom-up example — laptop discovery

This synthetic example is illustrative, not an experimental result. A buyer system A seeks a laptop under $1,000, no heavier than 1.4 kg, with at least nine hours of battery life. Catalog system B owns product records and local qualification methods.

B returns P1 ($950, 1.2 kg, 10 h), P2 ($800, 1.7 kg, 14 h), and P3 ($850, 1.3 kg, unknown battery). Assuming comparable qualified battery measurements, P1 qualifies, P2 fails the weight constraint, and P3 remains unresolved. A must not infer a battery failure from missing evidence.

A learns a scoped mapping from buyer constraints to catalog perspectives and retains a qualified dispatch path after verification. B learns that missing battery evidence frequently produces residuals and may improve its local evidence index. A and B may jointly qualify a battery-test vocabulary and measurement contract at X. A later authorized update reporting 11 h for P3 triggers targeted requalification; it does not establish comparability unless the measurement protocol also qualifies.

```json
{
  "asset_id": "example-battery-contract",
  "version": "0.1.0",
  "site": "X",
  "owners": ["buyer-A", "catalog-B"],
  "kind": "perspective-contract",
  "scope": {"quantity": "battery_runtime", "unit": "h", "test_protocol": "example-protocol-v1"},
  "qualification": {"status": "candidate", "validation": "cross-system protocol compatibility"},
  "dependencies": ["ihp-B@1", "example-protocol@1"],
  "permissions": {"use": "bilateral", "redistribution": false},
  "provenance": ["synthetic-interaction-001"]
}
```

## 16. MVP acceptance tests

All tests below are proposed and unexecuted. Use deterministic fixtures, a full-recomputation reference, and auditable event logs before introducing learned policies.

| ID | Test | Acceptance condition |
|---|---|---|
| T01 | Local execution | Authorized local method returns qualified evidence |
| T02 | Placement fallback | Infeasible local placement is rejected; feasible alternative considered |
| T03 | Caller responsibility | Delegation does not remove caller task-level qualification |
| T04 | Responder autonomy | Unauthorized request produces no prohibited execution or disclosure |
| T05 | Site A retention | Qualified mapping reused within scope |
| T06 | Site B retention | Local improvement preserves external contract or updates IHP |
| T07 | Site X promotion | Shared candidate remains unqualified until required parties approve and validate |
| T08 | Unknown evidence | Missing battery evidence remains unknown |
| T09 | Delta propagation | Affected assets identified; results match full recomputation |
| T10 | Version mismatch | Incompatible contract blocked or explicitly renegotiated |
| T11 | Revocation | Future unauthorized reuse blocked |
| T12 | Rollback | Compatible authorized prior revision restored |
| T13 | Learning isolation | Candidate model output cannot bypass verification |
| T14 | Budget exhaustion | Loop terminates with explicit unresolved residuals |
| T15 | Economic comparison | Total cost and quality reported against no-retention and full-refresh baselines |

Report placement latency, bytes transferred, validation cost, reuse rate, stale-asset rate, residual resolution, and task quality. Economic superiority is a testable hypothesis, not an acceptance assumption.

## 17. Open residuals and research interfaces

Open questions include optimal growth-site allocation, federated qualification, conflicting ownership claims, semantic drift, cross-site credit assignment, uncertainty-aware placement, and the economics of shared asset maintenance. Research should compare centralized, bilateral, and federated implementations under matched constraints.

SISL provides the responsibility-separation and secondary-structure perspective; MET provides method-learning decomposition; FIU provides reusable flow composition; BUSI extends qualified interaction into partner and organization intelligence. These are conceptual research interfaces, not claims of implemented interoperability.

The next engineering step is to specify how existing algorithms can be refactored into independently qualified intelligence assets without unnecessarily replacing their proven internal computation.

**Core principle:** Compute where qualified; grow where responsible; generalize where verified; share where authorized.
