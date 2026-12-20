# SPEC-002 — Independent System and Subject Model

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; not an experimentally validated implementation  
**Dependencies:** [SPEC-001 — DSMEI Reference Architecture](SPEC-001-DSMEI-Reference-Architecture.md); [DISC-008 — Caller-Side Perspective Mapping and Intelligence Handshaking](../discussions/DISC-008-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking.md)

## 1. Purpose and scope

This specification establishes the logical objects, identities, ownership boundaries, and lifecycle semantics required for interaction between independently organized intelligence systems. It separates the system that owns intelligence, the subject of computation, the representation of that subject, and the temporary role played in an interaction.

The model supports heterogeneous systems, including differential-tree services, SQL-based computation, conventional algorithms, neural models, human-supervised services, and composite Brain Units. It does not require every system to implement every form of intelligence, nor does it imply that a software subject possesses consciousness or agency.

MUST, SHOULD, and MAY express requirements, recommendations, and permitted alternatives within this proposed specification. Field names below are logical contracts, not a frozen wire schema.

## 2. Foundational distinctions

| Object | Responsibility | Example |
|---|---|---|
| Independent System | Owns or governs local intelligence and execution | Product discovery service |
| Subject | Entity, event, problem, or other object of computation | A laptop, a purchase requirement |
| Subject representation | Local, versioned description of a subject | Product feature record |
| Perspective | Qualified view used to localize or compare subjects | Portability, battery endurance |
| Method | Procedure for computation under applicability conditions | Range filtering |
| Interaction role | Temporary responsibility within an exchange | Caller or Responder |
| Interaction | Correlated request, response, and qualification context | Product suitability inquiry |

A system can itself become a subject of another system's computation. This does not erase its authority boundary. A subject need not be executable, and an executable system need not expose its complete internal subject model.

## 3. Independent System model

A proposed logical representation of system $S_i$ at revision $v$ is:

$$S_i^v=(I_i,U_i,P_i,M_i,H_i,K_i,L_i).$$

- $I_i$: stable identity and version information.
- $U_i$: locally governed subject and representation space.
- $P_i$: local perspectives and localization structures.
- $M_i$: available methods and execution interfaces.
- $H_i$: authorized Intelligence Handshaking Profile (IHP).
- $K_i$: governance, authorization, resource and retention constraints.
- $L_i$: local evidence and learning state.

This tuple describes responsibilities, not mandatory physical modules. A read-only service can satisfy the interaction model without implementing autonomous learning. Independently growing systems additionally support qualified changes to one or more local intelligence assets.

Independence means authority over the local interface, assets, and admissible changes. It does not mean physical isolation, exclusive hardware, absence of dependencies, or unrestricted autonomy. Systems MAY share infrastructure, schemas, models, and authorized assets while retaining distinct logical authority.

## 4. Subject and representation model

A subject reference SHOULD contain a namespace, stable local identifier, type reference, and representation revision when required. A subject representation may be expressed as:

$$r_{i,p}^{v}(u)=\pi_{i,p}^{v}(u;c),$$

where $u$ is a subject reference, $p$ is a local perspective, $c$ is context, and $\pi$ is a representation operation. This notation does not assume access to an objective, complete description of the subject.

Representations MAY contain attributes, CCC encodings, relationships, event sequences, residuals, method references, or evidence. Subject-SOS representations, where used, remain governed by their own role and structural contracts; this specification does not redefine their internal organization.

A representation MUST distinguish known values from unknown, unavailable, withheld, and inapplicable values where these distinctions affect computation. Missing information MUST NOT silently become zero, false, or negative evidence.

A subject may participate in multiple perspectives without duplication of its identity. Conversely, two subjects with identical visible attributes MUST NOT be assumed to have identical identities.

## 5. Identity, UTN, and cross-system correspondence

Universal Type and Name (UTN) references SHOULD be used where qualified shared definitions exist. Local namespaces MUST remain available when no shared type has been established.

A type name alone does not establish semantic equivalence. A correspondence between local subject references MUST carry provenance, scope, and qualification state. Useful correspondence states include exact identity, qualified equivalence for a stated task, partial correspondence, candidate correspondence, and unresolved correspondence.

The same real-world entity may have multiple local identifiers. Conversely, matching identifiers in unrelated namespaces do not prove identity. Cross-system correspondence is therefore a learnable and verifiable asset rather than an automatic merge operation.

## 6. Perspective independence and mapping

Each system MAY organize its subjects through different differential trees, feature spaces, metric spaces, SQL views, event languages, or other structures. Even when two systems use the same perspective name, their units, granularity, boundaries, and applicability may differ.

For caller A and responder B, the caller-side CPTU proposes:

$$T_{A\to B}(s,c,H_B^v)=\{(p_j,d_j,q_j,u_j)\}_{j=1}^{m},$$

following SPEC-001: target perspective, translated driver, qualification descriptor, and uncertainty descriptor. The caller owns task-level mapping suitability; the responder owns the validity and admissibility of its exposed local interface.

Mapping need not be one-to-one, invertible, or lossless. A source perspective may require several target perspectives, and some distinctions may be unavailable. Mapping residuals SHOULD be retained explicitly. Unresolved mandatory constraints MUST prevent a claim of full qualification.

A caller MAY delegate translation computation, but MUST retain responsibility for using the result appropriately. A responder MAY offer clarification or mapping assistance without becoming responsible for reconstructing the caller's entire problem.

## 7. Interaction-ready structural projection

The IHP exposes only the information needed for authorized interaction. It SHOULD include stable system identity, profile revision, capability and perspective references, accepted interfaces, evidence conventions, validity, and access prerequisites.

```mermaid
flowchart LR
  subgraph A[Independent System A]
    AS[Local subjects and representations]
    AP[Local perspectives]
    AC[Caller-side CPTU]
    AS --> AP --> AC
  end
  subgraph B[Independent System B]
    BS[Local subjects and representations]
    BP[Local perspectives]
    BH[Authorized profile projection]
    BP --> BH
    BE[Local execution]
    BS --> BE
    BP --> BE
  end
  BH --> AC
  AC -->|Qualified driver| BE
  BE -->|Qualified echo| AC
```

The projection is not a full export of the responder's intelligence. Private tree nodes, training data, credentials, internal algorithms, and unauthorized subject records MUST remain outside the projection unless separately authorized.

A caller's profile cache is distinct from the responder's authoritative profile. Observed cooperation evidence is also distinct from self-described capability. Rich partner-learning and society-level organization are primarily BUSI research responsibilities.

## 8. Dynamic roles and nested interactions

Caller and Responder are roles relative to an interaction identifier, not permanent system classes. A system may be a responder in one interaction and a caller in another. Nested calls SHOULD preserve parent correlation, authorized scope, resource budget, and termination conditions.

```mermaid
sequenceDiagram
  participant A as System A
  participant B as System B
  participant C as System C
  A->>B: Driver for interaction i1
  B->>C: Derived driver for interaction i2
  C-->>B: Echo for i2
  B-->>A: Qualified echo for i1
```

B owns the caller-side mapping for i2 even though it is the responder for i1. B MUST NOT automatically forward A's private context or credentials to C. The derived request must satisfy both B's authority and applicable restrictions inherited from i1.

Recursive composition MUST enforce finite budgets, cancellation and cycle detection or equivalent termination safeguards. An internal function call does not need to become a separate DSMEI interaction unless an independent authority or interface boundary warrants it.

## 9. Subject scope and logical contracts

The following illustrative JSON describes a system and one locally governed subject representation. It is not a claim about a deployed service.

```json
{
  "system_id": "catalog.example",
  "system_revision": "3",
  "profile_version": "7",
  "subject": {
    "namespace": "catalog.example/products",
    "subject_id": "P3",
    "type_ref": "catalog.example/types/laptop@1",
    "representation_revision": "12",
    "perspective_ref": "catalog.example/perspectives/portability@2",
    "attributes": {
      "mass": {"value": 1.3, "unit": "kg", "state": "known"},
      "battery_endurance": {"state": "unknown"}
    },
    "provenance_ref": "catalog.example/evidence/P3-12"
  }
}
```

A subject reference in a driver SHOULD identify its intended interpretation and scope. A responder MUST validate references against the applicable interface and authorization policy. References are not credentials; possessing a subject identifier does not grant access.

For remote references, dereferencing MUST occur only through authorized interfaces. Where data cannot be disclosed, an authorized local method MAY return a qualified aggregate or predicate result instead of raw records.

## 10. In-situ computation and three-site growth

| Growth site | Typical retained assets | Authority |
|---|---|---|
| Caller A | Task decomposition, mapping methods, profile cache, echo integration experience | A |
| Responder B | Local subject representations, perspectives, methods, qualification evidence | B |
| Cross-system X | Agreed mappings, shared vocabulary, interface contracts, authorized interaction evidence | Defined by agreement |

X is a logical ownership domain, not necessarily a central database. Shared assets MAY be replicated or held by an agreed custodian. Their provenance and permitted uses MUST remain explicit.

Move intelligence requests before moving intelligence assets when this is feasible, authorized, and economically justified. Retain local computation where qualified; generalize and share only where justified by evidence and permission.

A successful interaction does not automatically authorize either system to train on the other's data or retain private context. Learning rights MUST be evaluated separately from execution rights.

## 11. Lifecycle and incremental evolution

Systems, subjects, representations, perspectives, and profiles have separate version lifecycles. A change in one does not necessarily require a change in all others.

| Change | Required treatment |
|---|---|
| Subject attribute update | Refresh affected representation and dependent results |
| Perspective semantics or unit change | Requalify dependent mappings |
| Profile revision | Inspect relevant delta or refresh the profile |
| Method replacement | Recheck applicable behavior and evidence contracts |
| Authorization revocation | Prevent further unauthorized use, including cached dispatch |
| Subject retirement | Preserve permitted historical references; prevent invalid current dispatch |

Dependency-aware invalidation SHOULD localize requalification to affected assets. When dependencies are unknown, conservative invalidation is required. Historical evidence MUST remain associated with the versions under which it was produced.

This provides an engineering path for Minimal Threshold Evolution (MTE): qualified local changes can be evaluated without requiring simultaneous redesign of both systems. The actual economy of incremental maintenance remains an empirical question.

## 12. Bottom-up illustrative example

System A manages a purchasing requirement: price at most USD 1,000, mass at most 1.4 kg, and battery endurance at least nine hours. System B manages a product catalog with independent local perspectives and methods.

| Product subject | Price (USD) | Mass (kg) | Battery (h) | Task qualification |
|---|---:|---:|---:|---|
| P1 | 950 | 1.2 | 10 | Positive |
| P2 | 800 | 1.7 | 14 | Negative: mass constraint |
| P3 | 850 | 1.3 | Unknown | Unknown: battery constraint |

All values are synthetic. A's purchasing requirement is not the same subject as B's product record. A learns B's published perspective semantics, maps its constraints to a suitable driver, and requests local filtering. B evaluates its own records and returns evidence-linked echoes. A integrates them against its original requirement.

If P3 later receives qualified evidence of eleven hours of battery endurance, B can update that representation and A can requalify the affected result. This hypothetical update does not require merging the two subject spaces or exporting the entire catalog. If B changes the battery test protocol instead, A must also reconsider whether the new measurement remains suitable for its requirement.

## 13. Computational economy

For N comparable interactions, a simplified accounting model is:

$$C_{total}=C_{profile}+C_{mapping}+C_{maintenance}+\sum_{k=1}^{N}(C_{dispatch,k}+C_{local,k}+C_{echo,k}+C_{verification,k}).$$

Compare this total against a baseline with repeated interpretation, or an authorized centralized alternative, under comparable quality, workload, and privacy constraints. Include unsuccessful calls, refreshes, and requalification costs. Reuse is economically justified only if its measured benefits exceed its construction and maintenance costs without unacceptable quality loss.

The model does not imply that every interaction needs a new handshake or that independent systems always outperform a centralized implementation. A known, current, qualified interface SHOULD permit direct calling.

## 14. MVP acceptance tests

| ID | Test | Expected behavior |
|---|---|---|
| AT-002-01 | Same local subject ID in two namespaces | No automatic identity merge |
| AT-002-02 | Same perspective label with different units | Mapping requires explicit semantic and unit qualification |
| AT-002-03 | Missing mandatory subject attribute | Unknown or partial response, not fabricated qualification |
| AT-002-04 | Stale profile with changed perspective | Affected mapping is refreshed or rejected |
| AT-002-05 | Unauthorized subject reference | Local access denied without disclosure |
| AT-002-06 | Reverse caller/responder roles | Mapping responsibility follows current caller |
| AT-002-07 | Nested A-to-B-to-C request | Parent correlation and authorization scope preserved |
| AT-002-08 | Local subject update | Only affected results requalified when dependencies are known |
| AT-002-09 | Delegated CPTU execution | Caller retains task-level suitability responsibility |
| AT-002-10 | Retention not authorized | Execution may succeed but prohibited learning retention does not occur |
| AT-002-11 | Cyclic or over-budget nested call | Controlled termination with explicit status |
| AT-002-12 | Non-learning legacy service | Qualified interaction remains possible without autonomous learning |

These are proposed acceptance criteria, not executed test results. The MVP SHOULD begin with two small heterogeneous services and deterministic fixtures before introducing neural translation or multi-system orchestration.

## 15. Open residuals and research boundaries

Open issues include cross-system identity resolution, partial semantic correspondence, profile freshness, distributed version consistency, evidence comparability, subject-level privacy, and the economic granularity of system boundaries. Future specifications should define concrete profile, driver, echo, and mapping schemas and their validation behavior.

SISL provides the broader research framework for secondary intelligence structures and responsibility decomposition. DSMEI owns the qualified cross-system interaction model. BUSI extends this primitive toward growing partner intelligence, collective learning, cooperation, and organization. Cross-project reuse should preserve one primary research home per responsibility.

## 16. Architectural invariant

**Independent systems do not need identical internal intelligence structures to cooperate. They need qualified, authorized, version-aware interfaces and explicit responsibility for the interpretation of exchanged intelligence.**

The responder governs its local subjects and capabilities; the caller learns how to use the exposed intelligence for its own task; both qualify the interaction within their respective authority. This invariant is the foundation for open and recursively composable Mountain-Echo interaction.
