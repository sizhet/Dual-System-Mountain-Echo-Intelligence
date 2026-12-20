# SPEC-014 — Growing Interaction Protocol and Intelligence Interoperability

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; not an experimentally validated implementation  
**Dependencies:** SPEC-003–SPEC-013; DISC-008 — Caller-Side Perspective Mapping and Intelligence Handshaking

## 1. Purpose and scope

This specification defines a growing interaction protocol for independently evolving intelligence systems. Its purpose is not merely to exchange messages, but to preserve the ability to activate, qualify, compose, and reuse another system's intelligence as both systems change.

The central architectural decision is to separate a stable protocol skeleton from independently versioned intelligence semantics. Transport compatibility alone does not establish semantic compatibility, method applicability, or permission to execute.

MUST, SHOULD, and MAY designate requirements, recommendations, and permitted alternatives within this proposed specification. Field names are logical contracts rather than a frozen wire schema.

## 2. Guiding principles

- Independent systems MUST retain local authority over execution, disclosure, and learning.
- The responder publishes its qualified capabilities; the caller learns how to use them; both sides verify the interaction.
- Stable envelopes SHOULD permit new semantic objects without requiring wholesale transport replacement.
- Protocol evolution MUST be qualified, bounded, versioned, and reversible where feasible.
- Unknown semantics MUST NOT be silently interpreted as known semantics.
- Growth includes retirement, consolidation, and simplification, not merely proliferation.

## 3. Layered protocol architecture

| Layer | Responsibility | Evolution boundary |
|---|---|---|
| L0 Transport | Delivery, integrity, authentication | Replaceable transport adapter |
| L1 Envelope | Identity, correlation, version, budget | Stable major-version contract |
| L2 Interaction primitives | HANDSHAKE, CALL, ECHO and related operations | Negotiated extensions |
| L3 Intelligence semantics | UTN, Perspective, Driver, Echo contracts | Independently versioned objects |
| L4 Cooperation methods | Qualified paths, mappings, FIU references | Method learning lifecycle |
| L5 Governance | Authorization, retention, revocation, audit | Local authority and negotiated policy |

L5 constrains every layer rather than acting only as a final processing stage. A compatible transport MUST NOT bypass semantic or authorization gates. The protocol does not prescribe HTTP, RPC, messaging middleware, or a particular serialization format.

```mermaid
flowchart TD
    A[Caller: Seed and Control Plane] --> B[Cached IHP and CPTU]
    B --> C[Negotiated Driver and Envelope]
    C --> D[Stable Transport Adapter]
    D --> E[Responder Admission and Local Qualification]
    E --> F[In-Situ Execution]
    F --> G[Qualified Echo and Residual]
    G --> H[Caller Integration]
    H --> I[Protocol or Mapping Candidate]
    I --> J[Independent Qualification]
    J -->|Accepted and authorized| B
    J -->|Rejected or deferred| K[Open Residual]
```

## 4. Logical protocol model

For a system i, define its protocol state as

`P_i = (E_i, O_i, S_i, M_i, K_i, V_i)`

where E denotes envelope contracts, O interaction operations, S semantic objects, M qualified mappings and cooperation methods, K governance constraints, and V version and dependency records.

For a task t, the negotiated interaction contract is a scoped selection `C_AB(t)` from compatible or qualified-translatable elements of the two protocol states. It is not their complete intersection and does not imply identical internal representations.

Admission requires all applicable predicates to hold:

`Admit = TransportOK AND EnvelopeOK AND SemanticOK AND Applicable AND Authorized AND BudgetOK`.

An unresolved predicate yields a typed residual or a controlled rejection; it MUST NOT be treated as true by default.

## 5. Stable envelope

Every interaction SHOULD carry the following logical information:

| Field | Meaning |
|---|---|
| message_id | Unique message identity within its declared scope |
| interaction_id | Correlation across a calling episode |
| parent_id | Causal predecessor, when applicable |
| operation | Interaction primitive and operation version |
| sender / recipient | Authenticated system or Brain Unit references |
| contract_ref | Negotiated contract identity and version |
| profile_refs | Relevant IHP versions |
| semantic_refs | Versioned UTN, Perspective, Driver or Echo contracts |
| payload | Typed data or authorized asset reference |
| constraints | Deadline, resource budget and permitted scope |
| provenance | Evidence and dependency references |

Implementations MUST distinguish authenticated identity from a claimed identity in payload data. A receiver SHOULD deduplicate retries using message identity and operation semantics. Non-idempotent operations require explicit execution identifiers and reconciliation before retrying an uncertain outcome.

## 6. Interaction primitives and extension points

The baseline operations follow SPEC-013: HANDSHAKE, CALL, ECHO, GROUP, CLARIFY, RECALL, DELEGATE, QUALIFY, RETAIN, and REVOKE. These are logical operations, not mandatory remote endpoints. GROUP and RETAIN may execute entirely locally.

An extension MUST declare its purpose, input and output contracts, side effects, authorization requirements, failure semantics, version compatibility, and verification procedure. Unknown required extensions MUST block execution. Unknown optional metadata MAY be ignored only when doing so cannot alter task meaning or security.

## 7. Intelligence handshaking and negotiation

The responder exposes an authorized IHP projection, not its complete intelligence structure. The caller selects target capabilities and performs task-level Perspective Mapping, optionally delegating translation computation under an explicit contract.

A negotiation episode SHOULD proceed as follows:

1. Obtain or refresh relevant IHP versions.
2. Identify compatible envelope and operation versions.
3. Select required semantic contracts and candidate mappings.
4. Check scope, applicability, permissions, and resource limits.
5. Qualify translation where direct semantic compatibility is absent.
6. Establish a scoped contract with expiry and dependency references.
7. Execute and verify the resulting interaction.

Self-described capability and observed qualified cooperation MUST remain distinct. Cached contracts MUST be checked for expiry and relevant revocation before reuse.

## 8. Semantic interoperability

UTN references identify declared types and names within explicit namespaces. A shared identifier alone does not prove shared meaning. A semantic contract SHOULD describe units, reference frames, admissible values, constraints, missing-value semantics, and evidence requirements.

Three interoperability modes are proposed:

- Direct: a current, qualified shared contract is available.
- Translated: a qualified CPTU mapping bridges different local contracts.
- Exploratory: meaning or applicability is uncertain; bounded CLARIFY or Mountain-Echo discovery is required before consequential execution.

Mappings may be directional, lossy, or conditional. Reverse translation MUST be separately qualified when needed. Semantic similarity is not sufficient evidence of operational equivalence.

## 9. Driver and Echo interoperability

A new Driver type MUST specify how the receiver interprets the requested intelligence responsibility, including constraints and expected evidence. A new Echo contract MUST preserve the seven status categories of SPEC-008 or supply an explicitly qualified mapping to them.

POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED, and DEFERRED MUST remain distinguishable. Transport timeout or silence is not NEGATIVE. A protocol-level success acknowledgment does not establish a qualified task result.

## 10. Protocol Delta and dependency maintenance

Protocol Delta extends the change-aware interface of SPEC-003. Each delta SHOULD identify the base version, target version, changed objects, compatibility impact, provenance, and effective scope.

A dependency index links protocol objects to cached contracts, CPTU mappings, Driver generators, Echo integrators, calling paths, and FIUs. On change, affected assets are marked for requalification rather than automatically discarded or trusted.

A missing base version, inconsistent delta chain, or failed integrity check requires an authorized snapshot refresh. Updates SHOULD be applied atomically within their declared scope. Authorization revocation MUST take precedence over cached compatibility. Rollback MUST NOT restore revoked permissions.

## 11. Compatibility and evolution policy

| Change class | Example | Required treatment |
|---|---|---|
| Additive optional | New descriptive metadata | Preserve prior semantics |
| Conditional | New optional Driver | Negotiate support before use |
| Semantic | Changed unit or threshold meaning | Requalify affected mappings |
| Breaking | Removed required operation | New major contract or adapter |
| Governance | Revoked access | Invalidate affected authorization immediately when received |

Version labels are useful signals, not proof of compatibility. A compatibility matrix SHOULD be backed by contract tests. Mixed-version operation MUST preserve the semantics and permissions actually negotiated. Downgrade to a weaker security policy MUST NOT occur silently.

## 12. Growing protocol intelligence

Protocol evolution is itself a method learning problem. Candidate changes may originate from repeated semantic residuals, unnecessary round trips, recurrent translation errors, or newly qualified cooperation methods.

The proposed lifecycle is:

`Observed Residual -> Candidate Extension -> Isolated Execution -> Independent Verification -> Authorized Retention -> Monitored Reuse -> Revision or Retirement`.

Generation, execution, and verification SHOULD be separated. A candidate generated by an LLM or learned from interaction history has no automatic qualification. Tests SHOULD include held-out interactions, adversarial or ambiguous inputs, backward compatibility, and regression against previously qualified behavior.

Explicit differential-tree dispatch can support fast local adaptation; offline ANN or Transformer learning can propose generalized mappings or protocol improvements. Neither route may bypass local governance or independent qualification.

## 13. Three-site growth and ownership

Site A retains caller-side mapping, dispatch, and partner-specific interaction knowledge. Site B retains local methods, admission rules, and authorized profile evolution. Site X retains jointly qualified semantic contracts, mappings, and cooperation protocols where sharing is authorized.

Site X is logical, not necessarily a centralized registry. Shared assets require declared ownership, provenance, permitted use, version control, and withdrawal procedures. Private evidence and internal differential trees need not be exported. Revocation may prevent future use without guaranteeing deletion of every previously disclosed copy; retention obligations must be explicit.

## 14. Bottom-up synthetic example

A buyer system requests laptops costing at most USD 1,000, weighing at most 1.4 kg, and offering at least nine hours of battery life under a specified test procedure. A supplier publishes mass in grams and battery duration in minutes. The caller qualifies unit conversions and discovers that the battery test procedure is not yet aligned.

```json
{
  "message_id": "msg-014-01",
  "interaction_id": "laptop-demo-01",
  "operation": "CLARIFY",
  "contract_ref": "buyer-supplier:1.0",
  "profile_refs": ["buyer:1.0", "supplier:2.1"],
  "semantic_refs": ["demo:mass:g:1", "demo:battery-test:2"],
  "payload": {
    "residual_ref": "battery-test-alignment-01",
    "requested_evidence": "test-procedure-and-duration"
  },
  "constraints": {"max_additional_calls": 1, "read_only": true}
}
```

If the supplier provides a qualified equivalent test procedure, the caller can retain a scoped mapping. If not, battery qualification remains UNKNOWN. A subsequent supplier profile delta changing the test procedure invalidates only dependent battery mappings, not the independent mass conversion. These identifiers and values are synthetic, not established UTN registry entries or measured results.

## 15. Computational economy and evaluation

For N comparable interactions, a candidate reusable contract is economically favorable when

`N * (C_baseline - C_reuse) > C_negotiate + C_qualify + C_maintain`.

All terms must use comparable cost units and include relevant latency, computation, network, and human verification costs. Quality, privacy, and authorization are independent gates, not quantities that savings can override.

Compare against fixed API contracts, conventional schema negotiation, and static adapters. Measure qualified task completion, semantic error rate, unnecessary calls, bytes transferred, latency, requalification scope, and maintenance effort. Include stable workloads and controlled semantic drift. Report negative results and cases where a static contract is preferable.

## 16. MVP acceptance tests

The following tests are planned, not executed:

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Compatible direct call | Qualified contract reused |
| T02 | Unknown required extension | Execution blocked |
| T03 | Optional metadata addition | Prior meaning preserved |
| T04 | Unit conversion | Correct scoped translation |
| T05 | Ambiguous test procedure | Typed residual, no fabricated equivalence |
| T06 | Directional mapping | Unqualified reverse mapping rejected |
| T07 | Profile delta | Only affected dependencies requalified |
| T08 | Missing delta base | Snapshot refresh requested |
| T09 | Duplicate message | No duplicate side effect |
| T10 | Timeout | No false NEGATIVE echo |
| T11 | Authorization revocation | Affected cached contract denied |
| T12 | Incompatible major version | Adapter negotiation or rejection |
| T13 | Failed extension regression | Candidate not promoted |
| T14 | Rollback after revocation | Revoked permissions remain unavailable |
| T15 | Repeated interaction | Cost and quality compared with baseline |

The first MVP SHOULD use a stable envelope, two independent systems, a small explicit semantic registry, deterministic negotiation, and one controlled protocol delta. Learned protocol generation and distributed registry synchronization remain subsequent research tasks.

## 17. Research boundaries and outlook

This specification proposes growing intelligence interoperability rather than claiming a new universal transport protocol. Conventional API versioning, schema registries, capability negotiation, semantic web techniques, and multi-agent protocols are relevant baselines. Comparative novelty and performance require further investigation.

Open residuals include cross-domain semantic qualification, distributed revocation under network partition, privacy-preserving evidence sharing, conflicting semantic evolution, and the economics of autonomous protocol generation.

DSMEI owns the qualified interaction contract; BUSI extends the study of partner, cooperation, and organization intelligence; SISL provides the responsibility-separation and secondary-structure perspective; FIU provides reusable flow intelligence interfaces.

**Core principle:** Keep the interaction skeleton stable where possible, grow intelligence semantics where justified, and qualify every consequential change before reuse.
