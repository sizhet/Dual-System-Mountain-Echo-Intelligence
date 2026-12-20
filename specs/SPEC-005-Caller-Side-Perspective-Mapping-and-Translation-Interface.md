# SPEC-005 — Caller-Side Perspective Mapping and Translation Interface

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; not experimentally validated  
**Dependencies:** SPEC-001 through SPEC-004; DISC-008

## 1. Purpose and scope

This specification defines the Cross-System Perspective Translation Unit (CPTU) as a caller-owned intelligence responsibility. It transforms a caller's task-local Seed, Delta, or Residual into candidate localization perspectives and calling drivers compatible with an independent responder's published Intelligence Handshaking Profile (IHP).

The objective is not universal semantic equivalence between systems. It is qualified, economical, task-specific interoperability between independently growing intelligence structures. A mapping may be partial, conditional, directional, or unavailable. Internal differential trees need not be exposed or structurally aligned.

The normative terms MUST, SHOULD, and MAY describe proposed conformance requirements, not claims of implemented functionality. Field names below are illustrative and require reconciliation with the final shared wire schema.

## 2. Responsibility allocation

The responder publishes authorized, version-aware structural projections and validates incoming drivers against local contracts. The caller learns how to use those projections in the context of its own task. Both sides verify their respective portions of the interaction.

| Responsibility | Default owner |
|---|---|
| Task interpretation and decomposition | Caller |
| Published perspective semantics and capability contracts | Responder |
| Candidate perspective selection and translation | Caller |
| Local admission, execution and evidence construction | Responder |
| Task-level echo integration and acceptance | Caller |
| Shared mapping conventions | Jointly governed interaction layer |

Responsibility is distinct from physical deployment. A caller MAY delegate translation to a shared service or request responder clarification, but MUST retain responsibility for deciding whether the resulting mapping serves its task. Roles are transaction-relative and may reverse during reciprocal calling.

## 3. Translation levels

- **L1 — Perspective selection:** identify compatible target perspectives, including alternative or complementary perspectives.
- **L2 — Driver translation:** convert values, constraints, operators, units, granularity and contextual assumptions into the selected target contract.
- **L3 — Localization method proposal:** when existing mappings are insufficient, propose a new composition or localization method. Such proposals require independent qualification before routine execution.

An MVP SHOULD implement L1 and L2 using explicit methods before enabling L3. A perspective identifier or UTN is a discovery aid, not proof of semantic equivalence.

## 4. Formal model

Let `d` denote a caller-side driver seed, `c` the task context, `P_B^v` an authorized responder profile at version `v`, and `K_A` the caller's mapping knowledge.

```text
T_A→B(d, c, P_B^v, K_A) = { (p_j, d_j, q_j, u_j, r_j) }
```

Each candidate contains a target perspective `p_j`, translated driver `d_j`, qualification descriptor `q_j`, uncertainty descriptor `u_j`, and unresolved residual `r_j`. The output is a bounded candidate set, potentially empty. Uncertainty need not be a calibrated probability. Qualification is specific to the contract, task and evidence available.

Mappings are directional: `T_A→B` does not imply an inverse `T_B→A`. Lossy folding and many-to-one mappings MUST preserve a description of information lost whenever relevant to task acceptance.

## 5. Interface contract

Illustrative request:

```json
{
  "request_id": "map-001",
  "caller_system_id": "buyer-A",
  "responder_system_id": "catalog-B",
  "source": {"kind": "seed", "id": "seed-17", "version": 1},
  "target_profile": {"id": "catalog-public", "version": 3},
  "task_context": {"objective": "qualified laptop discovery"},
  "constraints": {"max_candidates": 4, "max_latency_ms": 200},
  "authorization_ref": "scope-catalog-read",
  "trace_id": "trace-17"
}
```

Illustrative result:

```json
{
  "request_id": "map-001",
  "status": "PARTIAL",
  "candidates": [{
    "perspective_id": "catalog.portability",
    "method_ref": {"id": "mass-conversion", "version": 2},
    "driver": {"max_mass_g": 1400},
    "qualification": {"state": "CONTRACT_CHECKED"},
    "uncertainty": {"kind": "semantic", "level": "low"},
    "residual_refs": ["res-battery-protocol"],
    "dependencies": ["catalog-public@3", "mass-conversion@2"]
  }],
  "trace_id": "trace-17"
}
```

The result MUST distinguish mapping qualification from responder execution qualification and final task acceptance. A translation result MUST NOT be interpreted as authorization to execute. Credentials are handled outside this illustrative payload; references do not themselves grant access.

## 6. Mapping lifecycle and qualification gates

```mermaid
flowchart TD
 A[Seed Delta or Residual] --> B[Resolve authorized profile]
 B --> C[Localize candidate mapping methods]
 C --> D[Generate translated drivers]
 D --> E{Contract and semantic checks}
 E -->|Qualified| F[Direct calling or bounded Mountain-Echo]
 E -->|Unresolved| G[Residual and clarification]
 G --> C
 F --> H[Responder admission and execution]
 H --> I[Echo and task-level verification]
 I --> J[Retain qualified experience]
```

Before dispatch, check profile freshness, target perspective existence, type compatibility, units, operator semantics, missing values, applicable constraints, authorization and budget. Semantic equivalence must be supported by a declared contract or relevant evidence. A syntactically valid driver may remain semantically unqualified.

Use explicit mapping states such as CANDIDATE, CONTRACT_CHECKED, OUTCOME_QUALIFIED, STALE, REJECTED and REVOKED. These are proposed mapping lifecycle states, not the DSMEI Echo status vocabulary. Outcome qualification MUST be scoped to the tested context; it is not universal certification.

## 7. Explicit differential-tree dispatch

A caller-side differential tree MAY organize mapping methods by source type, target profile family, perspective semantics, units, task constraints and residual class. Internal target-system partitions are not required.

```text
resolve profile and authorization
localize compatible mapping-method branches
apply deterministic applicability checks
retrieve qualified methods and bounded alternatives
translate and validate each candidate
return candidates with dependencies and residuals
```

Sequential differentiation can reduce unnecessary comparisons. Boundary-sensitive or uncertain branches SHOULD retain neighboring candidates or use a qualified fallback search. No logarithmic complexity or perfect recall is assumed. A small-data MVP can use a simple registry scan as the baseline and introduce differential trees only when justified by measurements.

## 8. Implicit ANN and Transformer translation

An ANN or Transformer MAY propose perspective correspondences, rank candidate methods, infer likely semantic conversions, or identify missing contextual information. Its input SHOULD be restricted to authorized profile projections and appropriately governed task histories.

Neural output is a proposal, not evidence of contract validity. Deterministic constraints, authorization and semantic checks remain outside the learned ranking function. Where a proposed mapping cannot be verified, the system MUST retain the uncertainty or request clarification rather than fabricate compatibility.

Offline training SHOULD use outcome-linked examples, including unsuccessful mappings, partial echoes and rejected proposals. Split evaluation data by partner, profile version or task family where appropriate to test generalization and avoid leakage.

## 9. Hybrid control plane

| Condition | Proposed default action |
|---|---|
| Fresh, applicable, qualified mapping | Reuse explicit method |
| Multiple plausible mappings | Bounded candidate search and qualification |
| Novel perspective with relevant learned experience | Neural proposal followed by explicit checks |
| Missing or ambiguous semantics | Request clarification or return residual |
| Stale profile dependency | Refresh and requalify affected mapping |
| Authorization denied or budget exhausted | Stop or defer; do not bypass |

Direct calling is preferred when qualified. Mountain-Echo is appropriate when discovery remains necessary. The control plane MUST impose candidate, latency, cost and recursion limits. Repeated unresolved calls SHOULD terminate with an actionable residual rather than loop indefinitely.

## 10. Bidirectional distillation and method learning

Four complementary flows connect explicit and implicit intelligence:

| Flow | Learning responsibility |
|---|---|
| F1: Explicit → Implicit | Train on qualified mapping histories and verified outcomes |
| F2: Implicit → Explicit | Extract candidate rules or mapping methods for independent validation |
| F3: Explicit qualifies Implicit | Check neural proposals against contracts and evidence |
| F4: Implicit guides Explicit | Suggest new branches, perspectives or residual-localization methods |

F1 and F2 concern intelligence transfer; F3 and F4 concern assistance. Agreement between methods trained on the same evidence is not independent corroboration.

Method generation, execution and verification SHOULD remain separable. Retain a proposed method only after relevant qualification and regression checks. Store failed cases as scoped counterexamples. A local change may be treated as a candidate Minimal Threshold Evolution (MTE), subject to verification; it is not automatically beneficial.

## 11. Mapping registry and incremental maintenance

A mapping record SHOULD contain source and target contract identifiers, versions, method identifier, applicability predicate, transformation description, evidence references, known loss, uncertainty, cost observations, lifecycle state and dependency references.

The caller maintains a reverse dependency index from profile fields and method versions to mapping records. On receipt of an authorized Profile Delta:

1. Verify the publisher, base version and update integrity.
2. Identify affected mapping records through dependencies.
3. Mark affected records stale and suspend unsafe reuse.
4. Revalidate or regenerate only affected mappings where possible.
5. Preserve unaffected mappings when compatibility is established.

Missing delta history requires a fresh snapshot or equivalent reconciliation. Revocation MUST override cached qualification. Updates SHOULD be atomic with respect to dispatch or checked again at dispatch time to avoid stale-version races.

## 12. Residual-driven adaptive recalling

Residuals SHOULD distinguish missing perspective, ambiguous semantics, incompatible units, unsupported operators, insufficient evidence, authorization constraints and execution failures. They SHOULD identify the unresolved responsibility and a possible next action without disclosing unauthorized information.

The caller may refine its seed, select another perspective, request a narrow clarification, seek another responder, or propose a new mapping method. The responder may publish a clarified contract or profile delta. UNKNOWN, NOT_UNDERSTOOD and NOT_AUTHORIZED echoes must not be collapsed into NEGATIVE evidence; silence is not a negative result.

## 13. Three-site intelligence growth

- **Caller site:** mapping methods, task-specific translation experience, dependency indexes and residual handling.
- **Responder site:** published capability projections, local execution methods and contract clarifications.
- **Cross-system site:** authorized shared vocabulary, qualified mapping conventions and reusable interaction protocols.

Local growth precedes qualified generalization. Sharing requires permission, provenance and evidence appropriate to the intended reuse. Broader partner selection, social cooperation and organization learning belong primarily to BUSI; this specification exposes their interaction-level prerequisites without duplicating their research responsibility.

## 14. Computational economy

For N comparable interactions, let H be initial handshake cost, B mapping construction and qualification cost, U maintenance cost over the observation window, R per-call reuse and validation cost, and D per-call ad hoc translation cost.

```text
C_reuse(N) = H + B + U + N R
C_ad_hoc(N) = N D
Reuse is cheaper when N(D - R) > H + B + U.
```

This simplified model assumes comparable task quality and includes costs on both sides. If D is not greater than R, the assumed reuse advantage does not arise. Real experiments must also account for discovery, retries, neural training and inference, stale mappings, communication, responder effort and failure costs. Caller-side responsibility is a design default, not a proven universal cost optimum.

## 15. Bottom-up example: laptop catalog

A buyer requests a laptop costing at most USD 1,000, weighing at most 1.4 kg, with battery life of at least nine hours. The responder publishes price in USD, mass in grams and battery duration in hours, with a specified test protocol.

The caller maps the mass threshold to 1,400 g and preserves inclusive inequalities. It must verify that the battery protocol satisfies the task's intended usage; identical units alone do not establish semantic compatibility.

| Synthetic item | Price USD | Mass g | Battery h | Outcome if protocol is compatible |
|---|---:|---:|---:|---|
| P1 | 950 | 1200 | 10 | Qualifies |
| P2 | 800 | 1700 | 14 | Fails mass constraint |
| P3 | 850 | 1300 | Unknown | Unresolved battery evidence |

The caller can issue a narrow residual-driven request for P3's battery evidence rather than repeat the complete search. If a later profile changes the battery test protocol, only dependent battery mappings require requalification when other contracts remain compatible. This is an illustrative synthetic scenario, not a measured experiment.

## 16. MVP acceptance tests

| ID | Test | Expected behavior |
|---|---|---|
| AT-01 | Heterogeneous perspective names | Qualified mapping without identical internal trees |
| AT-02 | kg-to-g conversion | Exact inclusive threshold conversion |
| AT-03 | Same unit, different semantics | Residual or rejection, not silent equivalence |
| AT-04 | Missing capability | No invented target perspective |
| AT-05 | Unauthorized profile field | No disclosure or unauthorized dispatch |
| AT-06 | Profile delta | Affected mappings marked stale |
| AT-07 | Revoked mapping | Cached method not reused |
| AT-08 | Neural invalid proposal | Explicit qualification rejects proposal |
| AT-09 | Partial evidence | Unknown preserved and narrow recall possible |
| AT-10 | Directional lossy mapping | No unsupported inverse inferred |
| AT-11 | Repeated unresolved recall | Budget termination with residual |
| AT-12 | Repeated qualified interactions | Measure total cost and task quality against baseline |

Compare blind responder-side translation, caller-side explicit mapping, and hybrid mapping under matched task and resource conditions. Report mapping precision, candidate recall, false exclusion, residual resolution, task success, total cost, latency, and maintenance overhead. Acceptance thresholds must be declared before evaluation; no test has been executed for this specification.

## 17. Open residuals and downstream contracts

Open research includes semantic equivalence across non-isomorphic perspectives, uncertainty calibration, shared mapping ownership, transfer across partner families, adversarial or inaccurate profiles, and economically justified mapping proliferation. Security and privacy require authenticated profiles, scoped authorization, auditability and data minimization; these mechanisms require implementation-specific design.

The next engineering responsibility is the Generalized Calling Driver interface: consuming qualified translation candidates and expressing executable or discoverable calls with explicit constraints, provenance and budgets. Subsequent echo and integration specifications should preserve the separation between mapping confidence, local evidence and final task qualification.

**Core principle:** The responder publishes its qualified capabilities; the caller learns how to use them; both sides verify the interaction.
