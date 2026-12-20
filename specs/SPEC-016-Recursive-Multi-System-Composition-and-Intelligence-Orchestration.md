# SPEC-016 — Recursive Multi-System Composition and Intelligence Orchestration

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; not an experimentally validated implementation  
**Dependencies:** SPEC-001–015, especially SPEC-007 (dispatch), SPEC-009 (integration), SPEC-010 (three-site growth), SPEC-011 (IRA), SPEC-013 (calling paths), SPEC-014 (protocol), and SPEC-015 (hybrid intelligence). DISC-008 governs caller-side mapping responsibility.

## 1. Purpose and scope

Extend qualified dual-system interaction to recursively composed multi-system intelligence without requiring a universal internal representation or a central owner of all intelligence. A composite may expose a qualified external responsibility while preserving the autonomy of its members. Composition is a candidate method, not evidence of superior intelligence. A qualified standalone algorithm remains a valid and often preferable baseline.

MUST, SHOULD and MAY denote requirements, recommendations and permitted alternatives within this proposed specification. Field names are logical contracts, not a frozen wire schema.

## 2. Recursive composition model

Let S_i denote an independent, versioned intelligence system. Define a composite C = (id, version, R, V, E, P, Q, K), where R is its external responsibility, V its member references, E its typed dependency and calling edges, P its orchestration policy, Q its qualification contract and K its governance constraints.

A member may itself be a qualified composite. The external interface of C MAY be exposed through an Intelligence Handshaking Profile (IHP) and an Intelligence-Ready Asset (IRA) adapter. Internal membership and topology need not be disclosed unless required for qualification or governance. Recursive closure is conditional on interface compatibility, authorization, bounded execution and end-to-end verification; it is not a claim that arbitrary systems compose correctly.

A composite identity MUST distinguish the logical responsibility from the particular execution instance. Member versions, mappings and policies MUST be pinned or explicitly negotiated for each execution.

## 3. Responsibility allocation

| Role | Responsibility |
|---|---|
| Initiating caller | Own task objectives, constraints, target selection and final decision |
| Composite coordinator | Own the delegated composite objective, dispatch and integration |
| Member responder | Own local admission, execution and evidence qualification |
| Verifier | Evaluate the composite contract using appropriate independent evidence |
| Governance authority | Enforce permissions, retention, revocation and resource boundaries |

Roles are temporary and may be implemented by different units or by isolated functions of one unit. The coordinator becomes a caller when invoking members and MUST own the corresponding perspective selection and mapping qualification. Physical translation MAY be delegated. Delegation does not transfer accountability for the parent objective. Each responder retains its right to reject, defer or constrain a call.

## 4. Multi-system Calling–Echoing–Grouping

For a task seed s, a coordinator generates qualified drivers d_i using available IHPs and caller-side CPTU. A dispatch policy selects a bounded subset J of eligible members. Each member returns a locally qualified echo e_i or an explicit non-success status. Integration produces Z = F({e_i : i in J}, s, dependencies), together with directional residuals and coverage information.

The policy SHOULD prefer direct calls when a qualified route exists; otherwise it MAY use local, group or sequential Mountain-Echo discovery. A residual may initiate another bounded call, a clarification or a delegated subtask. The coordinator MUST preserve the seven echo statuses defined in SPEC-008. Missing responses are not negative evidence. A positive member echo does not imply a positive composite outcome.

```mermaid
flowchart TD
    A[Parent seed and constraints] --> B[Composite control plane]
    B --> C[Caller-side mapping and drivers]
    C --> D[Independent member A]
    C --> E[Independent member B]
    C --> F[Nested composite C]
    F --> G[Child members]
    G --> F
    D --> H[Qualified echo integration]
    E --> H
    F --> H
    H --> I[Composite qualification]
    I --> J[Result and residuals]
    I --> K[Bounded adaptive recalling]
    K --> B
```

## 5. Hierarchical and distributed control planes

The parent control plane allocates responsibilities and resource envelopes; child control planes choose local methods within those envelopes. A flat peer-to-peer topology, a hierarchy, or a hybrid MAY be used. Hierarchy is a coordination option, not a requirement of intelligence ownership.

Each execution MUST identify the authority for final task decisions, budget allocation, cancellation and conflict resolution. Distributed coordinators MUST avoid duplicate ownership of the same exclusive action. For state-changing operations, use explicit authorization, idempotency keys and an appropriate commit or compensation strategy. An echo alone is not permission to execute an external action.

## 6. Composition graph and recursion control

Edges SHOULD be typed as CALL, DATA_DEPENDENCY, VERIFY, DELEGATE or FEEDBACK. A finite acyclic dependency graph is the recommended first MVP. Feedback edges MAY support learning or iterative computation, but MUST have a termination predicate, iteration cap and measurable progress criterion.

Every call carries a root correlation identifier, parent call identifier, ancestry or equivalent cycle-detection context, remaining depth, deadline and resource allowance. A repeated responsibility with unchanged relevant state SHOULD be rejected or served from a valid cache. Legitimate revisits require a changed state or an explicitly qualified iterative method. Depth limits alone are insufficient to control fan-out.

## 7. Resource accounting and stopping

For each resource dimension r, the coordinator MUST enforce consumed_r + reserved_r <= authorized_r. Child reservations are deducted from the parent allowance before dispatch and unused reservations are released on settlement. Track compute, monetary cost, communication, latency and calls separately rather than summing incompatible units.

Parallel execution may reduce wall-clock latency without reducing total compute. Cancellation and deadline expiry MUST propagate to outstanding descendants where supported; late echoes are admitted only under an explicit policy. Stop when the objective is qualified, the budget is exhausted, further progress is not justified, or a safety or authorization constraint prevents continuation. Preserve unresolved residuals and the reason for stopping.

## 8. Composite qualification and evidence lineage

Qualification has three distinct levels: member applicability, edge compatibility, and composite outcome. All three MUST be addressed. Local success is insufficient if units, timing, subject identities or assumptions differ across edges. Use Two-Ways CCC to compare qualified common and directional components where appropriate, and differential trees for localization and exclusion. Scoring trees MAY support comparison with uncertainty; dependent evidence MUST NOT be counted as independent corroboration.

Composite echoes SHOULD include member and method versions, authorized evidence references, coverage, uncertainty, dependency lineage and residual ownership. Verification SHOULD include held-out cases or an external reference where available. Agreement among models trained on the same data does not establish independent verification.

## 9. Recursive FIU formation

A temporary calling graph becomes a candidate reusable Calling Path after execution. It becomes a qualified path only after applicability, correctness, costs and failure behavior are verified. Abstraction into a Flow Intelligence Unit (FIU) additionally requires a stable external contract, dependency declarations and qualified reuse conditions.

A mother FIU MAY compose child FIUs and IRAs. Its qualification is not automatically inherited from its children. Child replacement, version changes or policy changes trigger dependency-aware requalification. The parent SHOULD preserve a known-good version and a rollback path. Reuse of a FIU MUST respect current permissions and input applicability.

## 10. Orchestration as method learning

Separate generation, execution and verification of orchestration methods. Generation proposes member selection, edge structure, phase ordering, resource allocation or responsibility reassignment. Execution runs a candidate under a bounded, isolated policy. Verification compares it with a qualified baseline under matched tasks and constraints.

Retain only justified changes. Learning may add a member, replace an edge, merge responsibilities, remove unnecessary calls or return to a standalone algorithm. Explicit graph policies support fast local growth; offline ANN/Transformer models MAY propose alternative paths using authorized outcome-linked histories. Neural proposals are candidates until independently qualified, following SPEC-015. Avoid automatic promotion based solely on historical selection frequency.

## 11. Multi-system growth and ownership

Generalize the three-site model to local sites S_1 ... S_n and logical shared sites X_G for authorized groups G. Each local site owns its local methods, profiles and partner knowledge. Shared sites may retain qualified mappings, common vocabulary, composite contracts and cooperation methods. They need not correspond to centralized infrastructure.

A composite coordinator may retain its own orchestration intelligence without obtaining ownership of member assets. Sharing MUST specify scope, purpose, provenance, access and revocation. Private traces SHOULD remain local where possible. Local growth first, qualified generalization later. Cross-group reuse requires fresh applicability and authorization checks.

## 12. Logical interface example

The following synthetic descriptor illustrates a candidate composite, not a deployed service.

```json
{
  "composite_id": "procurement-check",
  "version": "0.1.0",
  "status": "candidate",
  "responsibility": "qualify a product against buyer constraints",
  "members": [
    {"id": "catalog", "profile_version": "1.2"},
    {"id": "battery-verification-fiu", "profile_version": "0.3"},
    {"id": "delivery", "profile_version": "2.0"}
  ],
  "edges": [
    {"from": "catalog", "to": "battery-verification-fiu", "type": "DATA_DEPENDENCY"},
    {"from": "catalog", "to": "delivery", "type": "DATA_DEPENDENCY"}
  ],
  "policy": {"max_depth": 3, "max_calls": 12, "deadline_ms": 5000},
  "qualification": {"required": ["price", "weight", "battery", "delivery"], "unknown_is_failure": false},
  "governance": {"mode": "read_only", "retention": "authorized_evidence_only"}
}
```

An execution envelope adds root and parent call IDs, remaining resource reservations, mapping versions and authorization context. The result envelope includes qualification state, member echo references, residuals, resource consumption and termination reason. Unknown is not a verified failure, but cannot satisfy a mandatory constraint.

## 13. Bottom-up example: distributed procurement

A buyer seeks a laptop under $1,000, at most 1.4 kg, with at least nine hours of battery life and delivery by a specified date. The catalog unit reports P1 at $950 and 1.2 kg, P2 at $800 and 1.7 kg, and P3 at $850 and 1.3 kg. These are synthetic records. The coordinator excludes P2 using qualified weight evidence. It calls a nested battery-verification FIU for P1 and P3 and a delivery unit for the remaining candidates.

Suppose P1 has qualified ten-hour battery evidence and timely delivery. P3 has unknown battery life and timely delivery. P1 is eligible under the stated evidence; P3 remains unresolved rather than rejected as a proven mismatch. A bounded recall may obtain an independently qualified eleven-hour result for P3, making it eligible as well. Selection among eligible products requires a separate buyer preference policy; price alone need not determine the final decision.

The battery FIU may internally combine specification lookup and test-evidence assessment. It returns a qualified external echo without exposing private methods. If a direct battery source later satisfies the same contract at lower cost, the coordinator may propose removing the nested path and verify the simpler alternative.

## 14. Computational economy

For N expected comparable executions, a retained composition is economically justified when N(C_explore - C_reuse) > C_build + C_maintain, with all costs expressed in consistent units over the same horizon. Include profile negotiation, translation, verification, coordination, invalidation and failed calls. Compare against standalone algorithms, static workflows and bounded broadcast discovery. Report quality and risk separately; savings cannot excuse a failed mandatory constraint.

No logarithmic search complexity or universal scaling advantage is assumed. Measure fan-out, depth, cache validity, total compute, wall-clock latency, coverage and verification cost. Group filtering must preserve required recall or explicitly report its approximation boundary.

## 15. Failure handling and incremental maintenance

A member failure produces a typed residual, not a fabricated substitute. Alternate members require qualification and budget. Profile or method deltas invalidate dependent edges and paths; revalidate affected components and end-to-end invariants. Unknown dependency impact requires conservative broader requalification. Preserve audit trails and support rollback. Revoked permissions block new reuse and trigger applicable retention restrictions. A partial result MUST be labeled partial even if the execution has terminated successfully at the transport level.

## 16. MVP acceptance tests

These tests are proposed and have not been executed.

| ID | Test | Expected result |
|---|---|---|
| T01 | Qualified standalone route | No unnecessary composition |
| T02 | Two-level nested composite | Correct external echo and lineage |
| T03 | Incompatible perspective | Reject or qualify translation |
| T04 | Unauthorized member | No prohibited call or disclosure |
| T05 | Recursive cycle | Bounded termination |
| T06 | Parallel budget reservations | No oversubscription |
| T07 | Deadline expiry | Cancel or isolate late work |
| T08 | Missing member echo | Unknown or partial, not negative |
| T09 | Duplicate evidence | No independent double counting |
| T10 | Locally correct, globally incompatible outputs | Composite qualification fails |
| T11 | Member profile delta | Affected dependencies requalified |
| T12 | Revoked access | Reuse blocked |
| T13 | Candidate path promotion | Requires independent verification |
| T14 | Simpler equivalent route | Retain only after comparison |
| T15 | Failed policy update | Restore known-good version |

## 17. Research boundaries and relay

Test whether recursive encapsulation reduces repeated coordination costs without losing qualification coverage; whether dependency-aware updates reduce revalidation costs; and whether learned orchestration outperforms static workflows under controlled distribution shifts. Include negative results and ablations. The first MVP SHOULD use three or four read-only systems, one nested FIU, explicit graphs and deterministic policies. Autonomous organization generation and large-scale distributed consensus remain open research.

DSMEI owns the qualified interaction and composition mechanism. FIU research owns reusable flow-intelligence abstraction; SISL owns secondary-structure qualification and responsibility decomposition; BUSI owns the broader evolution of partner, cooperation and organization intelligence. These are research boundaries, not claims of exclusive novelty.

**Guiding principle:** Compose where qualified, delegate within explicit boundaries, verify the whole as well as its parts, and simplify whenever a qualified simpler organization is preferable.
