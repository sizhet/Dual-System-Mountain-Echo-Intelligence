# DISC-008 — Caller-Side Perspective Mapping and Intelligence Handshaking

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Discussion date:** 2026-12-19  
**Consolidation date:** 2026-12-20  
**Status:** Research discussion and proposed architectural amendment; not experimentally validated.

## Abstract

This discussion refines the responsibility allocation of cross-system Perspective Mapping in Dual-System Mountain-Echo Intelligence. Rather than requiring a responding system to translate arbitrary requests into its own localization perspectives, the calling system should normally learn how to formulate requests using the responder's published, qualified interaction interfaces. Digital Intelligence Handshaking provides a low-cost starting point for this learning. Repeated interactions can subsequently produce partner-specific calling methods, verified capability knowledge, and reusable cooperation experience. The amendment preserves independent system evolution, in-situ computation, and open interaction while establishing a research interface to Brain Unit Society Intelligence (BUSI).

## 1. Triggering insight

The original discussion separated cross-system perspective translation into a learnable intelligence responsibility, represented by the Cross-System Perspective Translation Unit (CPTU). Its physical deployment was deliberately left open. The subsequent discussion identified a more specific question: which system should normally own the responsibility for mapping perspectives?

Five observations motivate the amendment:

1. Independent systems can exchange digital descriptions of their interaction-ready structures, much as people introduce their capabilities and professional backgrounds.
2. Blind calling, formulated entirely from the caller's internal perspectives, can impose avoidable interpretation and translation costs on the responder.
3. A caller can treat a potential responder as a specialized collaborator whose strengths should be used appropriately within the caller's larger problem-solving process.
4. Perspective Mapping therefore belongs, by default, to the caller's integrated calling, localization, and echo-collection workflow.
5. Dual-System Mountain-Echo is a bottom-up candidate primitive for autonomous interaction among Brain Units. Its interfaces should remain open, uniform where appropriate, and recursively composable.

The human collaboration analogy motivates the architecture; it is not proof that every human or machine interaction follows this allocation.

## 2. Caller-Side Perspective Mapping Principle

> The responder publishes its qualified capabilities; the caller learns how to use them; both sides verify the interaction.

The caller normally owns the task-relative mapping from its own localization perspectives to the responder's exposed perspectives. The caller knows the originating problem, its decomposition, the intended use of the echo, and the constraints governing the larger computation.

The responder owns the authoritative description of its exposed capabilities, local admission, execution, and qualification of its response. It does not need to reconstruct the caller's entire problem merely to perform a qualified local operation.

Responsibility ownership is distinct from physical deployment. A caller may execute CPTU locally, use a shared translation service, or explicitly delegate translation to the responder. Delegation does not remove the caller's responsibility for determining whether the resulting interaction serves its task.

This is a default allocation, not a prohibition against responder-side interpretation, clarification, or specialized translation.

## 3. Intelligence Handshaking Profile (IHP)

An Intelligence Handshaking Profile is a proposed versioned, selectively disclosed structural projection of an intelligence system. It exposes enough information to support qualified interaction without requiring disclosure of its entire differential tree, private data, internal methods, or proprietary intelligence assets.

| Profile component | Interaction responsibility |
|---|---|
| Identity and UTN | Identify the system and exposed capability types |
| Responsibility schema | Describe the responsibilities the system accepts |
| Perspective schema | Identify exposed localization perspectives, units, semantics, and constraints |
| Capability profile | Describe supported operations and applicability boundaries |
| Calling interface | Declare accepted driver types, schemas, and required context |
| Echo interface | Declare response types, evidence descriptors, and status semantics |
| Qualification profile | Describe available validation evidence and its scope |
| Resource profile | Declare relevant cost, latency, and resource constraints |
| Authorization profile | Describe permitted discovery, invocation, and disclosure |
| Version and delta | Identify changes and compatibility conditions |

The profile is an interaction contract and a source of candidate knowledge, not an unconditional guarantee of capability. Self-described capability must be distinguished from independently verified performance. Authentication, authorization, freshness, and provenance are separate concerns.

Profiles may be exchanged directly, discovered through a registry, or retrieved on demand. A common envelope and UTN-based identifiers can reduce negotiation costs without forcing independent systems to share identical internal ontologies.

## 4. Revised interaction skeleton

```mermaid
sequenceDiagram
    participant A as Caller A
    participant B as Responder B
    A->>B: Authorized profile discovery
    B-->>A: IHP and version
    Note over A: Task localization and caller-owned CPTU mapping
    A->>B: Target-qualified Calling Driver
    Note over B: Admission, local localization, execution and qualification
    B-->>A: Typed Echo with evidence and residuals
    Note over A: Echo integration, task verification and method retention
    opt Clarification or profile change
        B-->>A: Residual or authorized profile delta
        A->>B: Revised driver, subject to budget and permissions
    end
```

Handshaking need not precede every invocation. A compatible cached profile and previously qualified mapping may support direct calling. When the mapping is uncertain, bounded Mountain-Echo discovery or clarification may be more appropriate.

The responder retains the right to reject requests, restrict disclosure, defer execution, or report insufficient understanding. Neither silence nor lack of authorization should be interpreted as negative evidence about the underlying task.

## 5. Formal responsibility model

Let A and B be independently evolving systems. Let H_B^v denote the authorized profile of B at version v, s_A the caller's task seed, c_A its task context, and K_A its constraints.

The caller-owned translation operation proposes a set of candidates:

$$
T_{A\to B}(s_A,c_A,H_B^v,K_A)=\{(p_j,d_j,q_j,u_j)\}_{j=1}^{m}.
$$

Here p_j is a candidate target perspective, d_j a translated Calling Driver, q_j an applicability or qualification descriptor, and u_j an uncertainty descriptor. Neither descriptor is assumed to be a calibrated probability.

The caller selects or explores candidates subject to authorization, expected usefulness, uncertainty, and resource budgets. The responder independently admits and executes a driver under its local constraints:

$$
e_j=R_B(d_j,K_B).
$$

The caller integrates the admitted echoes and verifies their contribution to its original task:

$$
z_A=F_A(\{e_j\},s_A,c_A,K_A).
$$

Local response qualification and global task qualification are distinct. A locally correct echo can still be irrelevant to the caller's objective. Conversely, a caller's expectation cannot override the responder's local evidence or permissions.

## 6. CPTU learning and lifecycle

The amendment retains the earlier hybrid CPTU research direction:

- Explicit differential-tree dispatch can support known, inspectable mappings and small-data learning.
- Offline ANN or Transformer learning can propose mappings from qualified interaction histories where sufficient evidence exists.
- Neural proposals require independent applicability checks before operational retention.
- Verified explicit mappings may supply training examples; learned proposals may guide explicit structural growth.

The default owner of partner-specific mapping knowledge is the caller. A shared service may retain authorized, independently qualified generalizations. The responder retains its authoritative profile and local methods.

A mapping record should identify source and target perspectives, applicable task context, profile version, transformation method, qualification evidence, observed residuals, and invalidation conditions. Profile changes should trigger targeted compatibility checks rather than automatic wholesale rebuilding. Failed or stale mappings may be quarantined, repaired, or rolled back.

## 7. Computational economy

Caller-side mapping moves some work upstream; it does not eliminate translation cost. Its proposed advantage is that the caller can reuse knowledge of a partner and avoid repeatedly imposing task-specific interpretation on the responder.

For N comparable interactions, let C_setup be the initial handshake and mapping cost, C_update the cumulative maintenance cost, C_blind the mean total cost per blind interaction, and C_qualified the mean total cost per profile-informed interaction. A simplified break-even condition is:

$$
N(C_{blind}-C_{qualified})>C_{setup}+C_{update}.
$$

Costs must include both systems and any intermediary, including failed calls, clarification, verification, and communication. Quality and safety constraints must be satisfied separately; a cheaper but incorrect interaction is not an improvement.

One-off interactions, rapidly changing profiles, expensive disclosures, or responders with highly efficient translation services may favor other allocations. The Control Plane should therefore support alternative deployment policies rather than enforce a universal optimization claim.

## 8. Illustrative bottom-up example

Consider a synthetic caller A seeking a portable computer under a budget of USD 1,000, with mass at most 1.4 kg and battery life of at least 9 hours. Responder B exposes product localization perspectives using grams, USD cents, and battery minutes.

| Caller perspective | Responder perspective | Mapped constraint |
|---|---|---|
| Mass in kg | Mass in g | <= 1400 |
| Price in USD | Price in cents | <= 100000 |
| Battery life in hours | Battery life in minutes | >= 540 |

The caller uses the profile to construct a target-compatible driver. The responder executes its local search and returns typed evidence.

| Synthetic product | Mass | Price | Battery | Qualification |
|---|---:|---:|---:|---|
| P1 | 1200 g | 95000 cents | 600 min | Positive |
| P2 | 1700 g | 80000 cents | 840 min | Negative: mass |
| P3 | 1300 g | 85000 cents | Unknown | Partial/unknown battery evidence |

The caller can issue a targeted follow-up for P3 if useful. Unknown battery life must not be converted into a failed battery constraint. This example illustrates schema mapping and evidence handling only; it does not demonstrate empirical efficiency or solve harder semantic mismatches such as incompatible battery-test protocols.

## 9. Three-site intelligence growth

| Growth site | Primary retained intelligence |
|---|---|
| Caller A | Partner-specific mapping, calling methods, task-relative cooperation evidence |
| Responder B | Authoritative profile, local localization, execution and response qualification |
| Cross-system interaction layer X | Authorized shared mappings, interface conventions, and qualified cooperation methods |

X is a logical growth site, not necessarily a central server. Shared retention requires authorization and appropriate evidence. Local growth should precede generalization where possible; generalization should be independently qualified before reuse across partners.

Repeated interaction may produce Growing Partner Intelligence: knowledge of another system's capabilities, limitations, reliability, complementarity, and effective calling methods. This is a candidate secondary intelligence structure whose broader social and organizational research belongs primarily to BUSI.

## 10. Open and uniform interaction

The architecture should preserve a stable interaction envelope while allowing perspectives, methods, schemas, and protocols to evolve. A Brain Unit may be a caller in one interaction and a responder in another. The default responsibility follows the interaction role rather than a permanent hierarchy.

A qualified direct call should remain available when discovery is unnecessary. Mountain-Echo should be used when uncertainty warrants exploration. Multi-system composition should preserve provenance, authorization, resource limits, and local autonomy; recursive calling requires cycle detection and bounded budgets.

The team-member analogy does not imply ownership or unconditional obedience. Independent systems may have different objectives and legitimate reasons to decline cooperation.

## 11. Cross-DOI research responsibility

| Research home | Primary responsibility |
|---|---|
| DSMEI | Handshaking as an interaction interface; caller-owned mapping; qualified calling and echoing |
| SISL | Qualification of IHP, CPTU, and related mechanisms as candidate secondary intelligence structures |
| BUSI | Growing Partner Intelligence, collective power, cooperation methods, collective learning, and evolving organizations |

One Primary Research Home, Multiple Qualified Research Links. DSMEI should expose the necessary interfaces without duplicating the broader BUSI research program. This allocation follows the Focused Growing DOI Repository approach: a stable research core with open, specialized relays.

## 12. Testable hypotheses and open residuals

| ID | Proposed hypothesis | Suggested measurement |
|---|---|---|
| H-D08-01 | Profile-informed caller mapping reduces repeated interpretation overhead | Total compute, tokens, clarification rounds and latency at matched task quality |
| H-D08-02 | Qualified mapping reuse improves repeated interaction economics | Amortized cost across interaction counts and profile-change rates |
| H-D08-03 | Version-aware invalidation reduces stale mapping failures | Incorrect calls, missed invalidations and unnecessary rebuilds |
| H-D08-04 | Explicit uncertainty and typed echoes reduce erroneous rejection of unknown candidates | False exclusion rate and evidence completeness |

Compare blind calling, responder-owned translation, caller-owned translation, and shared CPTU deployment under matched tasks, permissions, resources, and verification requirements. Include one-off and repeated tasks, heterogeneous schemas, semantic ambiguity, and profile drift. Report failure cases and total system cost, not merely responder-side savings.

Open residuals include semantic alignment beyond syntactic conversion, profile authenticity and selective disclosure, strategic misrepresentation, evidence dependence, mapping transfer across partners, shared-service economics, and conflicting objectives. None of the hypotheses above has been validated by this discussion.

## 13. Integration guidance for subsequent DSMEI assets

This discussion proposes the following amendments for subsequent specifications, examples, registries, and figures:

- CPTU: caller-owned responsibility by default; deployment remains configurable.
- Calling Driver: include target perspective, applicable profile version, constraints, and necessary provenance.
- Handshaking: define a minimal profile envelope, selective disclosure, compatibility and delta handling.
- Control Plane: select direct calling, bounded discovery, clarification, or delegated translation according to qualification and cost.
- Echo integration: distinguish local response qualification from task-relative usefulness.
- Figures: show profile exchange and caller-side mapping before target-qualified calling; label alternative deployments explicitly.
- Research: include matched-quality economic comparisons and drift experiments.

Earlier papers remain historical research assets. During release review, check normative statements and diagrams for conflicts with this amendment and add targeted cross-references. This discussion does not itself modify those files.

## 14. Concluding research consensus

The significant change is not merely moving a translation component from one machine to another. It is recognizing that learning how to use another intelligence is itself an intelligence responsibility.

Digital handshaking provides a starting point. Caller-side Perspective Mapping turns that starting point into task-relative interaction. Qualified echoes and retained experience enable further learning. Together they provide a bottom-up bridge from Dual-System Mountain-Echo to Brain Unit Society Intelligence.

The proposed architecture preserves the DSMEI objective: independent systems that can interact economically, compute in situ, grow locally, and develop qualified cross-system intelligence without surrendering their autonomy.

## 15. An Author's Remark

This discussion document DISC-008-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking.md is written after all papers/DSMEI-### papers.
To preserve the integrity and research history of these papers, the Caller-Receiver communication style explanation is not injected into these papers.

---

**Terminology:** MTE = Minimal Threshold Evolution; MET = Method Evolution and Transfer.  
**Research status:** Conceptual amendment, illustrative example, and proposed validation program. No empirical performance claim is made.
