# DSMEI Registry

## From Research Knowledge Organization to Growing Intelligence Asset Organization

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
**Target release:** v0.1.0  
**Status:** Proposed research architecture and engineering contracts

## 1. Purpose

The DSMEI Registry organizes the concepts, perspectives, structures, methods, interaction primitives, contracts, evidence and dependencies needed for qualified interaction among independently growing intelligence systems. It connects the research repository to a prospective executable intelligence infrastructure.

A registry is not merely a bibliography, nor is registration proof that an asset works. Its long-term responsibility is to make intelligence discoverable, distinguishable, callable, verifiable, reusable and evolvable within explicit boundaries.

The initial release is a research registry. Runtime persistence, distributed synchronization, authorization enforcement and autonomous learning remain implementation objectives unless supported by separately recorded evidence.

## 2. Guiding principles

- **Research registration is not intelligence qualification.** A proposal may be recorded without being executable.
- **Identification is not semantic equivalence.** Shared names or UTN identifiers do not establish interchangeable semantics.
- **Method lineage is not executable dependency.** A child method may inherit an idea without retaining every dependency of its parent.
- **Qualification is scoped and versioned.** A result established for one task family does not automatically transfer to another.
- **Local autonomy is preserved.** Independent systems retain authority over their own capabilities, evidence and execution.
- **Direct calling when qualified; Mountain-Echo when uncertain.** Discovery is bounded by budgets, applicability and authority.
- **One primary research home, multiple qualified research links.** Cross-repository references should preserve ownership and avoid unnecessary duplication.

## 3. Registry organization

The following is a proposed twelve-file registry layout, including this README. File names are planning targets, not a claim that every file already exists.

| File | Primary responsibility |
|---|---|
| `README.md` | Architecture, navigation and governance |
| `CONCEPT-REGISTRY.md` | Definitions, distinctions and terminology |
| `INTELLIGENCE-STRUCTURE-REGISTRY.md` | Candidate structures and responsibility boundaries |
| `METHOD-REGISTRY.md` | Method identities, applicability and lifecycle |
| `PERSPECTIVE-REGISTRY.md` | Localization perspectives and semantic contracts |
| `INTERACTION-PRIMITIVE-REGISTRY.md` | Typed interaction operations |
| `IHP-REGISTRY.md` | Intelligence Handshaking Profile contracts |
| `CALLING-DRIVER-REGISTRY.md` | Driver families and dispatch interfaces |
| `ECHO-CONTRACT-REGISTRY.md` | Response semantics and qualification |
| `INTELLIGENCE-DEPENDENCY-GRAPH-REGISTRY.md` | Typed dependencies and change impact |
| `QUALIFICATION-AND-EVIDENCE-REGISTRY.md` | Claims, verification and evidence scope |
| `DSMEI-REGISTRY.json` | Machine-readable initial research inventory |

Markdown records are intended for human review. The JSON inventory should eventually provide stable identifiers and typed references to those records. Neither representation should silently override the other; disagreements must be recorded and reconciled before release.

## 4. Reference architecture

```mermaid
flowchart TD
    S[Seed / Delta / Residual] --> C[Calling Control Plane]
    C --> R[Registry Lookup]
    R --> P[Perspective and IHP Contracts]
    R --> M[Method and Structure Records]
    P --> D[Qualified Calling Driver]
    M --> D
    D --> E[Independent Responder]
    E --> Q[Echo Admission and Grouping]
    Q --> V[Verification and Residual Localization]
    V --> G[Candidate Method Generation]
    G --> A[Independent Qualification and Retention Gates]
    A -->|Authorized retention| R
    I[Dependency and Evidence Registry] --> A
    I --> C
```

The registry supplies knowledge to the control plane; it does not replace the control plane, execute methods by itself, or grant permissions. Responders independently enforce local admission and execution policy. A registry may be physically centralized, federated or replicated. Physical placement does not determine intelligence responsibility or ownership.

## 5. UTN-based identity

Universal Type and Name (UTN) provides a research direction for identifying intelligence objects across heterogeneous systems. An initial identifier may use the illustrative form `dsmei:method:travel-mass-check`. This syntax is a local proposal, not a universal UTN standard.

Every record should distinguish stable identity, revision, human-readable name, aliases, owner and semantic contract. A renamed method can retain its identity; a materially different responsibility may require a new identity. Cross-system aliases are candidate mappings until their semantic scope is qualified.

A reference should pin a revision when reproducibility matters. A mutable latest-version pointer is useful for discovery but is insufficient to reproduce a historical result.

## 6. Common record envelope

| Field | Meaning |
|---|---|
| `id`, `revision`, `kind` | Stable identity, version and asset category |
| `name`, `aliases`, `owner` | Human discovery and responsible authority |
| `responsibility`, `scope` | Intended function and applicability |
| `contract_refs` | Input, output and semantic contracts |
| `dependency_refs` | Actual typed dependencies |
| `lineage_refs` | Historical derivation and inheritance |
| `evidence_refs` | Evidence supporting specific claims |
| `qualification_refs` | Scoped verification records |
| `lifecycle` | Current operational lifecycle |
| `policy_ref` | Applicable authority and retention policy |
| `source_ref` | Primary research home and source revision |
| `residuals` | Known gaps and unresolved conditions |

This envelope is a logical contract, not a frozen wire schema. Unknown values should be represented explicitly rather than invented. References to external assets should identify their source and version where known; an unresolved reference must not be treated as a qualified dependency.

## 7. Evidence, qualification and lifecycle

Three independent axes are required.

| Axis | Illustrative states |
|---|---|
| Evidence maturity | PROPOSED, ILLUSTRATED, EXPERIMENTALLY_TESTED |
| Scoped qualification outcome | NOT_ASSESSED, PASS, FAIL, INCONCLUSIVE |
| Operational lifecycle | CANDIDATE, ISOLATED, QUALIFIED, ACTIVE, SUSPENDED, RETIRED, REJECTED |

Evidence maturity describes what has been observed. Qualification records describe whether a specified contract passed a specified verification procedure. Lifecycle describes operational eligibility. A synthetic example may be experimentally tested within its fixture scope while remaining a candidate for real deployment. ACTIVE requires current qualification and applicable authorization; it is not an evidence grade.

A qualification record should identify the asset revision, contract revision, task scope, verifier, procedure, evidence roots, dependency versions, outcome and expiry or invalidation conditions. Missing evidence is not negative evidence. Agreement among derived echoes is not independent corroboration.

## 8. Perspectives, handshaking and calling

The responder publishes an authorized Intelligence Handshaking Profile (IHP) describing its interaction-ready capabilities, perspectives, constraints and contracts. It need not expose its private internal structures.

The caller owns task-level perspective selection and mapping, consistent with the Caller-Side Perspective Mapping Principle. Translation computation may be delegated, but responsibility for using the result appropriately remains with the caller. Both systems verify their respective interaction boundaries.

Perspective records distinguish units, measurement conditions, subject scope, granularity and semantic version. For example, device mass and travel mass may share units while representing different quantities. An alias or embedding similarity cannot substitute for semantic qualification.

Calling-driver records describe driver type, input contract, applicability, budget and expected echo contract. Driver families may include language, CCC, SQL, delta, residual, method reference and composite drivers. A registered family is not necessarily an implemented driver.

## 9. Echoes and integration

Echo contracts distinguish POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED and DEFERRED. Silence and skipped computation must not be interpreted as negative evidence.

Echo records should carry correlation identity, subject, perspective, semantic revision, evidence provenance and applicable disclosure authority. Grouping should preserve conflicts and distinguish common evidence from directional evidence. Two-Ways CCC may assist structural evidence differentiation; statistical covariance requires separate estimation and assumptions.

Hard qualification gates remain separate from soft scoring. A high aggregate score cannot compensate for missing mandatory authority or a failed mandatory constraint.

## 10. Intelligence dependency graph (IDG)

Dependency edges should be directed from prerequisite to dependent for impact traversal. Suggested edge kinds include semantic contract, execution, evidence, resource, authorization and verification dependency. Lineage is stored separately.

An evidence update may require local recomputation without invalidating a method contract. A semantic change may invalidate a mapping and all dependent qualifications. Revocation may block execution without destroying historical evidence. Resource changes may invalidate composite feasibility without changing member semantics.

Impact traversal identifies candidates for review, not automatic proof that every reachable asset must be retired. The control plane applies edge-specific invalidation policy, handles cycles safely and requalifies affected responsibilities. Historical revisions remain auditable subject to retention policy.

## 11. Illustrative research records

The following records are synthetic examples of registry organization, not deployed intelligence assets.

| ID | Kind | Responsibility | Evidence maturity |
|---|---|---|---|
| `dsmei:perspective:travel-mass` | Perspective | Device plus required travel accessories | ILLUSTRATED |
| `dsmei:method:travel-mass-check` | Method | Compare travel mass against a threshold | ILLUSTRATED |
| `dsmei:structure:cptu` | Structure | Cross-system perspective translation | PROPOSED |
| `dsmei:primitive:recall` | Primitive | Request targeted missing or changed evidence | PROPOSED |

A possible dependency chain is travel-mass contract → mapping → threshold method → procurement composite. A separate device-mass method need not depend on the travel-mass contract. A travel-mass semantic delta therefore warrants targeted review rather than indiscriminate invalidation.

No entry above implies a verified implementation, real authorization, or independent empirical evidence.

## 12. Method learning and registry growth

The registry participates in three recursive loops:

1. **Interaction intelligence:** retain qualified perspective mappings, drivers and calling paths from verified interactions.
2. **Method intelligence:** separate generation, execution and verification under MET (Method Evolution and Transfer); retain methods only after applicable gates pass.
3. **Organization intelligence:** discover responsibility residuals, propose new structures or compositions, and independently qualify their joint behavior.

MTE (Minimal Threshold Evolution) motivates bounded, justified intervention. Repair, reuse, extraction, merging, simplification and retirement are all legitimate candidates. Registration volume is not a measure of intelligence growth.

A candidate must not rewrite its own acceptance criteria to obtain qualification. Failed and inconclusive trials should remain traceable when retention is authorized. The registry may learn better indexing, dispatch or maintenance methods, but those methods are themselves subject to qualification.

## 13. Governance and distributed ownership

Execution, disclosure, retention, training and transfer permissions are separate. A successful call does not imply permission to retain its payload or train on its evidence. A shared cooperation registry is a logical authorized site, not necessarily a central database.

Composite IHPs must preserve relevant joint constraints and resource dependencies. Member qualification does not establish edge qualification or composite qualification. A retained FIU candidate requires independent validation before activation.

Operational implementations should enforce access at use time, support revocation, maintain audit records and distinguish rollback of local registry state from compensation for external effects. Registry metadata itself may contain sensitive information and must be governed accordingly.

## 14. Cross-repository research interfaces

| Research home | Interface to DSMEI registry |
|---|---|
| SISL | Secondary structures, responsibility contracts and IDG |
| MET | Method generation, execution, verification and transfer |
| NCII | Partial and conditional intelligence inheritance |
| FIU | Recursive flow intelligence and mother–child lineage |
| EFI | Open-ended growth and evolution boundaries |
| BUSI | Partner intelligence, collective learning and organization |
| LMSI | UTN and language-mediated intelligence organization |

These are conceptual research links. External record identifiers and qualification status should be imported only after source verification. DSMEI remains the primary research home for qualified cross-system interaction.

## 15. Bottom-up implementation roadmap

| Phase | Deliverable | Acceptance boundary |
|---|---|---|
| R0 | Human-readable inventory and JSON snapshot | Unique IDs, consistent references, explicit proposed status |
| R1 | Local persistent registry and lookup API | Version-pinned retrieval, schema checks, audit and authorization tests |
| R2 | Dependency-aware delta processing | Targeted invalidation agrees with full recomputation oracle |
| R3 | Qualified cross-system exchange | Independent peers, semantic mismatch and revocation tests |
| R4 | Learning and recursive organization | Held-out tasks, independent verification, bounded evolution and lifecycle cost evaluation |

Strong baselines include typed service catalogs, schema registries, workflow engines, versioned caches, dependency-aware build systems and conventional knowledge graphs. Comparative advantage is a research hypothesis, not a property established by naming a registry DSMEI.

## 16. Release checklist and open residuals

Before release, check that identifiers are unique, references resolve or are explicitly marked unresolved, versions are consistent, MTE and MET are correctly distinguished, evidence claims match their scope, and no proposed asset is marked ACTIVE without qualification and authority. Check JSON parsing and agreement with human-readable records. Preserve the distinction between actual execution results and proposed acceptance tests.

Open residuals include UTN interoperability, distributed identity reconciliation, evidence independence, semantic mapping qualification, concurrent registry updates, revocation propagation, privacy-preserving capability discovery, and economically justified automated retention. These should become focused experiments or independent relay pieces rather than unbounded additions to the core registry.

**Research principle:** Register to discover; qualify to trust within scope; authorize to use; retain to learn; differentiate to evolve.

The DSMEI Registry is intended to grow from a research inventory into a qualified intelligence asset organization mechanism. That transition must be demonstrated through implementation and controlled experiments, not assumed from the existence of this documentation.
