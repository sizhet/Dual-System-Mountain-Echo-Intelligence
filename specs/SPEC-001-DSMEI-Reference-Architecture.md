# SPEC-001 — DSMEI Reference Architecture

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; not an experimentally validated implementation  
**Normative amendment:** `../discussions/DISC-008-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking.md`

## 1. Purpose and scope

DSMEI provides a reference architecture for qualified interaction between independently organized and independently growing intelligence systems. It generalizes Mountain-Echo from localization within one system to discovery, calling, response, grouping, and adaptive recalling across system boundaries. Its objective is to reuse existing intelligence in situ, learn better interaction methods, and enable cooperation without requiring a shared internal representation or a monolithic intelligence model.

This specification defines architectural responsibilities, logical interfaces, execution semantics, growth boundaries, and minimum acceptance tests. It does not prescribe a transport, database, neural architecture, or universal similarity metric. Multi-system cooperation is supported through composition of the dual-system primitive; society-level organization is primarily a BUSI research responsibility.

## 2. Architectural principles

The terms MUST, SHOULD, and MAY denote requirements, recommendations, and permitted alternatives within this proposed specification.

- **Independent systems:** Each system MUST retain authority over its local structures, methods, resources, and authorization policies.
- **Caller-side mapping:** The caller MUST own the task-level responsibility for selecting and qualifying the target perspective and constructing a suitable calling driver. Physical execution of translation MAY be delegated.
- **Qualified publication:** The responder MUST control the capability and perspective projection it exposes; it need not expose its complete differential trees or private assets.
- **In-situ computation:** Computation SHOULD occur where the necessary intelligence is already qualified, subject to cost, privacy, and resource constraints.
- **Refactoring before replacement:** Existing algorithms SHOULD be retained behind qualified interfaces where their behavior remains suitable.
- **Direct calling when qualified; Mountain-Echo when uncertain:** Discovery is a bounded alternative to known qualified dispatch, not mandatory overhead for every request.
- **Growth through evidence:** Candidate mappings, methods, and links MUST be distinguished from qualified assets.
- **Open composition:** Interfaces SHOULD permit different internal representations and independently evolving implementations.

## 3. Logical architecture

```mermaid
flowchart LR
  subgraph A[System A — Caller]
    S[Task Seed] --> C[Calling Control Plane]
    C --> P[Partner Profile Cache]
    P --> T[CPTU: Perspective Mapping]
    C --> T
    T --> D[Qualified Calling Driver]
    E[Echo Admission and Grouping] --> R[Residual and Decision]
    R --> C
    R --> L[Local Method Learning]
  end
  subgraph B[System B — Responder]
    H[Published Handshaking Profile]
    G[Admission and Authorization] --> X[Local Localization and Dispatch]
    X --> M[In-Situ Method Execution]
    M --> Q[Response Qualification]
  end
  H --> P
  D --> G
  Q --> E
  L -. qualified shared assets .-> J[Cross-System Interaction Assets]
  Q -. authorized evidence .-> J
```

A and B are roles, not permanent classes of system. Either system can initiate another interaction. The cross-system asset site is a logical ownership domain, not a mandatory central server.

## 4. Responsibility allocation

| Component | Primary responsibility | Owner |
|---|---|---|
| Seed interpreter | Identify task objective, constraints and residual | Caller |
| Intelligence Handshaking Profile (IHP) publisher | Publish permitted capabilities, interfaces and version information | Responder |
| Profile cache | Retrieve, validate and refresh partner projections | Caller |
| Cross-System Perspective Translation Unit (CPTU) | Select target perspectives and translate task-specific drivers | Caller |
| Calling Control Plane | Choose direct dispatch, bounded discovery, fallback and termination | Caller |
| Admission and authorization | Validate incoming request and enforce local policy | Responder |
| Local localization and dispatch | Select qualified local nodes and methods | Responder |
| In-situ execution | Execute authorized computation against local assets | Responder |
| Response qualification | Report evidence, limitations and response status | Responder |
| Echo integration | Compare, group and evaluate echoes against the original task | Caller |
| Interaction qualification | Establish whether the exchange meets agreed requirements | Both, within their respective authority |
| Learning and retention | Retain authorized, evidence-supported improvements | Relevant asset owner |

The caller's responsibility for mapping does not eliminate the responder's responsibility for interpreting its own interface, validating requests, and correcting stale or unsupported assumptions. A delegated CPTU does not transfer accountability for task-level suitability.

## 5. Intelligence Handshaking Profile

The IHP is a versioned interaction-ready projection, not a complete export of internal intelligence. A minimal profile SHOULD contain:

| Field | Meaning |
|---|---|
| `system_id`, `profile_version` | Stable identity and revision |
| `capabilities` | Declared capabilities and qualification references |
| `perspectives` | Exposed perspective identifiers, semantics, units and constraints |
| `calling_interfaces` | Accepted driver types and input contracts |
| `echo_interfaces` | Response types and evidence conventions |
| `authorization_requirements` | Access prerequisites; not secret credentials |
| `resource_constraints` | Published limits and optional cost estimates |
| `validity` | Expiry or refresh policy |
| `delta_reference` | Optional reference to incremental profile changes |

A self-described capability is not equivalent to independently verified capability. The caller SHOULD record provenance, version and qualification state separately from its experience of the partner. Unknown or inaccessible capabilities MUST NOT be interpreted as absent capabilities.

Profile changes SHOULD invalidate only affected mappings where dependencies are known. Otherwise the caller MUST conservatively requalify affected requests before reuse.

## 6. CPTU and perspective mapping

Let the caller's task descriptor be $s$, its context $c$, and the responder's published profile $H_B^v$. A proposed mapping interface is:

$$T_{A\to B}(s,c,H_B^v)=\{(p_j,d_j,q_j,u_j)\}_{j=1}^{m}.$$

Here $p_j$ is an exposed target perspective, $d_j$ a translated driver, $q_j$ its qualification descriptor, and $u_j$ an uncertainty descriptor. Uncertainty need not be a calibrated probability. An empty candidate set is a valid outcome.

Mapping includes perspective selection, semantic and unit translation, constraint preservation, and, where justified, generation of a candidate localization method. The caller MUST NOT silently discard hard constraints. Unsupported semantics MUST be represented as residuals or trigger clarification.

Explicit differential-tree dispatch, rule-based adapters, ANN/Transformer translation, and hybrid implementations are permitted. Learned mappings MUST undergo independent task-appropriate qualification before being promoted to reusable qualified methods. Agreement between models trained on the same evidence is not independent verification.

## 7. Logical interface contracts

The following fields are illustrative minimum contracts, not finalized wire schemas.

### 7.1 Calling driver

```json
{
  "interaction_id": "i-001",
  "caller_id": "A",
  "target_system_id": "B",
  "target_profile_version": "v3",
  "perspective_id": "product.search",
  "driver_type": "structured_constraints",
  "payload": {"max_price_usd": 1000, "max_mass_kg": 1.4, "min_battery_hours": 9},
  "required_evidence": ["price", "mass", "battery"],
  "budget": {"max_candidates": 20, "max_rounds": 2},
  "mapping_status": "candidate",
  "authorization_context_ref": "auth-context-001"
}
```

The authorization reference is opaque and MUST be resolved under the responder's policy. A caller-provided mapping status does not grant execution permission. Driver payloads MAY use language, CCC, Delta, Residual, UTN, SQL, method references, structural patterns, or other qualified types.

### 7.2 Echo envelope

```json
{
  "interaction_id": "i-001",
  "responder_id": "B",
  "profile_version": "v3",
  "status": "PARTIAL",
  "results": [{"object_id": "P3", "price_usd": 850, "mass_kg": 1.3}],
  "residuals": ["battery_hours_unknown"],
  "evidence_refs": ["local-record-P3"],
  "qualification_scope": "price_and_mass_only"
}
```

Supported semantic statuses are POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED, and DEFERRED. A negative echo MUST be scoped to the evaluated condition and available evidence. Silence, timeout, and authorization failure MUST NOT be converted into negative evidence. Echo scores are not automatically truth scores.

## 8. Execution lifecycle

```mermaid
sequenceDiagram
  participant A as Caller
  participant B as Responder
  A->>B: Request permitted profile or delta
  B-->>A: Versioned IHP
  Note over A: Select perspective and qualify driver
  A->>B: Calling driver with scope and budget
  Note over B: Admission, local dispatch and execution
  B-->>A: Qualified echo and residuals
  Note over A: Group, compare and assess task residual
  opt Residual remains and budget permits
    A->>B: Refined or alternative driver
    B-->>A: Further echo
  end
  Note over A,B: Retain authorized evidence and qualified improvements
```

The caller SHOULD reuse a valid profile and mapping rather than handshake on every call. The responder MUST independently validate the requested operation. Echo integration MUST preserve provenance and unresolved constraints. Recalling MUST terminate on success, exhausted budget, cancellation, deadline, or lack of justified progress.

A possible control formulation is $D_t=G_A(s_t,H_A,K_A,H_B^v)$, followed by qualified responses $E_t$, integration $Z_t=F_A(E_t,D_t,H_A)$, and decision $(s_{t+1},a_t)=C_A(Z_t,K_A)$. Here $H_A$ denotes caller-local interaction history and $K_A$ its local knowledge and constraints. These are abstract interfaces, not a claimed universal algorithm.

## 9. Control Plane and computational economy

| Condition | Recommended action |
|---|---|
| Valid qualified mapping and known target | Direct calling |
| Multiple plausible perspectives | Bounded Mountain-Echo discovery |
| Profile stale or incompatible | Refresh profile or request delta |
| Missing semantic correspondence | Clarification or candidate CPTU mapping |
| Hard constraint unsupported | Reject mapping or return explicit residual |
| Echo incomplete | Refine driver if expected benefit justifies cost |
| Budget exhausted | Terminate with partial result and residuals |

For $N$ comparable interactions, a simplified comparison is:

$$C_{aware}(N)=C_{handshake}+C_{build}+C_{maintain}(N)+N(C_{map}+C_{call}+C_{execute}+C_{integrate}).$$

Compare this with the measured total cost of blind calling, including responder translation, retries and failed execution. Caller-side mapping is economically preferable only when total cost is lower at comparable task quality, authorization compliance and latency requirements. Report caller and responder costs separately to detect cost shifting. No universal complexity or speedup is asserted.

## 10. Three-site intelligence growth

| Site | Candidate growth assets |
|---|---|
| Caller A | Partner profile cache, qualified mappings, driver generation and echo integration methods |
| Responder B | Local methods, response qualification, published capability projections |
| Cross-system X | Authorized shared vocabularies, qualified mappings, protocols and cooperation methods |

Local growth SHOULD precede broader generalization when evidence is limited. Shared retention requires permission and provenance. A successful interaction may yield a candidate reusable method, but promotion requires applicability conditions, validation evidence, versioning and rollback support.

Online explicit learning MAY update local differential-tree dispatch using qualified outcomes. Offline ANN/Transformer learning MAY use authorized interaction histories. Bidirectional distillation is permitted, provided candidate outputs are independently qualified. The architecture supports both fast local adaptation and slower generalized learning without requiring either.

## 11. Algorithm refactoring interface

An existing algorithm may be exposed as an intelligence-ready asset with identity, version, responsibility, input contract, applicability, implementation reference, output contract, verification and governance. Internal replacement is unnecessary when the existing method satisfies the contract.

Refactoring SHOULD preserve regression behavior within the original applicability domain. New coordination methods may select, compose or reallocate such assets. A single qualified algorithm remains preferable when additional organization adds no justified benefit.

## 12. Bottom-up illustrative example

A buyer system seeks a laptop priced at most USD 1,000, weighing at most 1.4 kg, and providing at least nine hours of battery life. A seller system exposes a product-search perspective and its field semantics through an IHP. The buyer maps its constraints into that interface before calling.

| Synthetic product | Price (USD) | Mass (kg) | Battery (h) | Qualification |
|---|---:|---:|---:|---|
| P1 | 950 | 1.2 | 10 | Meets all stated constraints |
| P2 | 800 | 1.7 | 14 | Fails mass constraint |
| P3 | 850 | 1.3 | Unknown | Partial; battery residual |

The responder performs local filtering and reports evidence. The caller retains P1 as qualified under the synthetic data, excludes P2 for the stated task, and preserves P3 as unresolved rather than rejecting it. If further evidence is available and the budget permits, the caller issues a targeted recall for P3's battery field. This example demonstrates interface semantics only; it is not a benchmark or a real product recommendation.

## 13. Security, governance and failure boundaries

Profiles and echoes MUST be treated as untrusted external data. Implementations MUST enforce authorization locally, validate schemas, constrain execution budgets, and prevent unauthorized asset disclosure. Profile identity and integrity SHOULD be authenticated by the selected transport. Sensitive data SHOULD be minimized. External instructions embedded in profiles or echoes MUST NOT override local policy.

Use interaction identifiers, deadlines and bounded recursion to prevent uncontrolled calling cycles. Side-effecting operations require explicit authorization and suitable idempotency or compensation semantics; automatic retry is not universally safe. Retention policies MUST distinguish transient interaction state from durable authorized learning assets.

## 14. MVP and acceptance criteria

The minimum demonstrator uses two independent local systems, different perspective schemas, deterministic mapping, a versioned IHP, bounded calling, qualified echoes and an audit log. Neural translation and autonomous organization are optional later extensions.

| Test | Expected behavior |
|---|---|
| T01: Different field names and units | Caller translates without losing hard constraints |
| T02: Known qualified mapping | Direct calling avoids unnecessary discovery |
| T03: Unknown perspective | Bounded discovery or explicit clarification |
| T04: Missing evidence | Partial or unknown echo; residual preserved |
| T05: Stale profile | Refresh or requalification before reuse |
| T06: Unauthorized request | Responder denies without leaking protected data |
| T07: Recalling loop | Terminates within configured budget |
| T08: Mapping regression | Invalid candidate is not promoted; previous qualified version remains available |
| T09: Cost comparison | Caller, responder and total costs recorded against blind-calling baseline |
| T10: Role reversal | Either system can become caller without changing the core protocol |

Measure constraint satisfaction, qualified result recall, false exclusions, mapping errors, latency, computation and communication cost, retry counts, and maintenance cost. Compare at matched task quality and permissions. These are proposed tests, not completed experiments.

## 15. Cross-specification and research boundaries

Subsequent specifications should refine IHP, CPTU, calling drivers, response qualification, echo integration, adaptive recalling, control policy, hybrid learning, and asset lifecycle contracts. Their exact filenames and identifiers should follow the repository's established registry rather than being assigned here.

DISC-008 governs the caller-side responsibility amendment for subsequent engineering design. Earlier papers should be checked for consistency before release. SISL provides the broader secondary-structure and intelligence-responsibility framework. BUSI is the primary research home for growing partner intelligence, collective learning, and society-level organization; DSMEI retains only the interaction interfaces necessary to support those directions.

## 16. Open residuals

Open questions include profile interoperability, semantic drift, mapping qualification under sparse evidence, cross-system uncertainty, cost allocation, conflicting objectives, and the limits of recursive composition. The architecture intentionally leaves these as research and engineering opportunities rather than asserting their resolution.

## 17. Architectural invariant

> The responder publishes its qualified capabilities; the caller learns how to use them; both sides verify the interaction.

DSMEI is a proposed reusable interaction skeleton for independently growing intelligence systems. Its value must ultimately be established through qualified implementation, comparative evaluation, and evidence-supported method learning.
