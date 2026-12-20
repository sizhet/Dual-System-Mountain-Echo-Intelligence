# SPEC-017 — Intelligence Responsibility Discovery and Secondary Structure Evolution

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; not experimentally validated  
**Dependencies:** SPEC-001, SPEC-003, SPEC-005, SPEC-009, SPEC-010, SPEC-011, SPEC-015, SPEC-016; DISC-008.  
**Cross-project research interface:** Secondary Intelligence Structure Library (SISL); Method Evolution and Transfer (MET); Brain Unit Society Intelligence (BUSI).

## 1. Purpose and scope

DSMEI shall support not only the execution and composition of existing intelligence but also the discovery of previously unallocated or poorly allocated intelligence responsibilities. Repeated interaction residuals, duplicated work, unstable interfaces and persistent computational bottlenecks may reveal opportunities for structural evolution.

This specification defines a controlled lifecycle from observation to candidate responsibility, structural separation, qualification, retention, reuse and retirement. It does not assert that every residual warrants a new structure, or that autonomous structural discovery has already been demonstrated.

MUST, SHOULD and MAY indicate proposed requirements, recommendations and permitted alternatives. Field names are logical contracts rather than a frozen wire schema.

## 2. Intelligence responsibility as a learning object

A responsibility is a bounded obligation to produce or qualify an intelligence outcome under stated conditions. It is distinct from an algorithm, a deployment process, a node and an organizational role. Several methods may satisfy one responsibility; one method may serve several responsibilities.

Represent a responsibility as

`R = (id, version, objective, inputs, outputs, applicability, verification, owner, governance)`.

The owner MUST be accountable for qualification and maintenance. Physical execution MAY be delegated. The caller retains task-level perspective selection and mapping responsibility under DISC-008; a delegated translation service does not automatically acquire that responsibility.

Primary and secondary are relative functional roles, not permanent ranks. A structure supporting a primary computation may itself become the primary object of a separate learning process.

## 3. Discovery signals and observation ledger

The discovery unit SHOULD collect authorized, versioned observations of:

- Recurring directional residuals, including semantic ambiguity and missing evidence.
- Repeated computations across different calling paths or systems.
- Excessive latency, data movement, resource consumption or maintenance effort.
- Repeated responsibility handoffs, duplicated validation and inconsistent outputs.
- Boundary distortion, stale mappings and failures caused by dependency changes.
- Opportunities to merge or remove structures whose obligations overlap.

Each observation MUST distinguish measured facts from inferred causes, identify its task and method versions, record provenance and indicate missing information. Silence, denial of authorization and lack of evidence MUST NOT be treated as evidence of incompetence. Repeated symptoms from a common source MUST NOT be counted as independent confirmation.

## 4. Residual-to-responsibility localization

For each residual, identify the unmet objective, affected perspective, evidence gap, current owner and dependencies. Group residuals by qualified perspectives rather than textual similarity alone. Differential trees MAY localize recurring patterns; scoring trees MAY prioritize candidate investigations, subject to uncertainty and evidence dependence.

A candidate responsibility is proposed when a coherent obligation can be stated and independently tested. The proposal MUST identify at least one alternative explanation and one simpler remedy. A residual caused by a temporary outage may require retry or repair rather than a new intelligence structure.

The discovery process SHOULD distinguish missing method, inadequate method, misplaced responsibility, inadequate interface, unavailable evidence and governance restriction. These categories are diagnostic hypotheses until verified.

## 5. Structural alternatives and selection

The control plane MUST compare feasible alternatives before promoting a candidate:

| Alternative | Typical applicability |
|---|---|
| Local repair | Existing owner and interface remain adequate |
| Existing structure reuse | A qualified responsibility already exists |
| Reallocation | Another owner can satisfy the obligation more appropriately |
| Secondary structure extraction | A separable recurring obligation benefits from independent maintenance |
| Merge or retirement | Redundant obligations or structures can be removed safely |
| Defer | Evidence, authorization or resources are insufficient |

Extraction SHOULD be considered when the responsibility has a stable boundary, independent qualification criteria, manageable dependencies and credible reuse or maintenance benefits. It MUST NOT be selected solely because it increases the number of intelligence units.

Minimal Threshold Evolution (MTE) motivates testing the smallest justified structural change first. This is distinct from MET, which concerns method evolution and transfer.

## 6. Candidate secondary structure contract

A candidate structure MUST expose its responsibility, input/output contracts, supported perspectives, applicability limits, evidence requirements, versioned dependencies, execution reference, owner, authorization and verification procedure. An IRA adapter under SPEC-011 MAY provide the executable interface; an IHP projection under SPEC-004 MAY expose authorized capabilities to callers.

Example logical record (synthetic):

```json
{
  "id": "candidate-cptu-battery-normalization",
  "version": "0.1.0-candidate",
  "status": "CANDIDATE",
  "responsibility": "qualify comparable battery-runtime evidence",
  "owner": "caller-A",
  "inputs": ["runtime_claim", "test_protocol", "target_perspective"],
  "outputs": ["qualified_mapping", "evidence_refs", "residuals"],
  "applicability": "compatible or validated test protocols only",
  "dependencies": ["profile-B@2", "runtime-perspective@1"],
  "verification": "held-out protocol comparison and regression suite",
  "authorization": "read-only; no private raw data export",
  "promotion_evidence": []
}
```

Candidate identifiers are local examples, not assigned SISL registry identifiers. A candidate MUST NOT be advertised as a qualified capability before promotion.

## 7. Intelligence Dependency Graph (IDG)

Define a typed, versioned graph `G = (V, E)` where vertices represent responsibilities, structures, perspectives, methods, evidence and interfaces. Edges express relations such as `implements`, `requires`, `qualifies`, `consumes`, `derived_from`, `delegates_to` and `supersedes`.

Every consequential dependency MUST identify its source and target versions, compatibility conditions and provenance. Evidence derivation edges support detection of common-source evidence. Authorization edges or equivalent policy records MUST constrain access and reuse.

A change to a vertex triggers traversal of affected reverse dependencies. Revalidation MAY be limited to affected obligations only when the dependency coverage is sufficient; otherwise broader validation is required. Recursive runtime paths require explicit cycle guards, even if the conceptual IDG permits cycles.

## 8. Discovery and evolution lifecycle

```mermaid
flowchart TD
 A[Observed residuals and costs] --> B[Localize candidate responsibility]
 B --> C[Compare repair reuse reallocation extraction]
 C --> D[Isolated candidate implementation]
 D --> E{Independent qualification}
 E -->|Pass| F[Authorized retention and registration]
 E -->|Fail| G[Preserve residual or rollback]
 F --> H[Monitored reuse]
 H --> I[Delta and dependency analysis]
 I --> C
 G --> B
```

Lifecycle states are OBSERVED, PROPOSED, CANDIDATE, QUALIFIED, ACTIVE, SUSPENDED and RETIRED. Rejected proposals retain only authorized diagnostic records. Promotion requires evidence and owner approval under applicable governance. Suspension MUST prevent new calls when a consequential qualification or authorization is invalidated.

## 9. Independent qualification and structural regression

Qualification MUST evaluate responsibility coverage, correctness, interface compatibility, evidence provenance, authorization, resource limits and failure behavior. It MUST compare against the existing arrangement and a simpler feasible alternative. Tests SHOULD include held-out tasks, negative cases, distribution shifts and dependency changes.

Local method qualification is insufficient to establish composite qualification. A replacement structure MUST also be tested at affected edges and composite task outcomes under SPEC-016. A candidate may pass correctness tests while failing the economic case for extraction; it may remain a research candidate without operational promotion.

Verification evidence SHOULD be independent of the proposal-generation process where feasible. Agreement between an explicit structure and a model trained on that structure is not independent corroboration.

## 10. Integration with explicit and implicit intelligence

Explicit differential trees MAY group residuals and locate reusable responsibility patterns. ANN/Transformer models MAY propose candidate boundaries, methods and dependency relations. Under SPEC-015, qualified explicit experience can support implicit learning (F1); implicit models can propose explicit candidates (F2); explicit checks can assist implicit qualification (F3); implicit models can guide explicit exploration (F4).

The control plane MUST separate proposal, execution and verification. Model confidence MUST NOT substitute for structural qualification. Training and transfer require authorization and provenance; local records SHOULD remain local unless sharing is justified.

## 11. Three-site growth and cross-system ownership

Site A may discover responsibilities in perspective mapping, dispatch, partner knowledge and echo integration. Site B may discover responsibilities in local localization, method execution and response qualification. Site X may retain jointly authorized mappings, semantic contracts and cooperation methods.

Site X is a logical growth location, not a required central repository. Sharing a contract does not transfer ownership of private implementations. For multiple systems, the same principles apply to authorized cooperation groups under SPEC-016. Responsibility reallocation requires explicit acceptance by the new owner and requalification of affected interfaces.

## 12. Computational economy and controlled proliferation

For a candidate extraction over a stated evaluation horizon, estimate

`Benefit = N * (C_baseline - C_new) - C_build - C_maintain - C_migrate - C_risk`.

Here per-task costs include dispatch, communication, validation and execution; maintenance includes expected requalification. Risk costs are optional estimates of measurable consequences, not substitutes for hard safety or authorization constraints. Use consistent units and avoid double counting. Report uncertainty and break-even sensitivity for expected reuse count N.

A positive estimated benefit is not sufficient for promotion. Correctness and governance are independent gates. A negative benefit may justify retaining a research prototype but not operational extraction on economic grounds. Control-plane budgets MUST bound candidate count, search depth, verification cost and recursive discovery. Simplification is a legitimate growth outcome.

## 13. Bottom-up example: cross-system product comparison

Consider a synthetic buyer system A and supplier systems B and C. The buyer requires a laptop below $1,000, at most 1.4 kg and at least nine hours of battery runtime under a defined workload. B reports ten hours under a light workload; C reports eleven hours under an unspecified workload. Neither claim is automatically comparable to the buyer's target.

Initially A's caller-side CPTU handles each mapping separately. Repeated runtime residuals across calls reveal a candidate responsibility: qualifying workload-specific runtime comparability. A compares local repair, reuse of an existing normalization method and extraction of a reusable secondary structure.

A candidate adapter is tested using synthetic paired workload measurements and held-out protocol combinations. It returns a qualified mapping only for supported combinations and UNKNOWN with a directional residual otherwise. B and C retain authority over their local evidence and may decline disclosure. A retains task-level decision responsibility.

If qualification and cost comparison support extraction, A registers the adapter locally. A shared semantic contract may later be retained at Site X with consent. If evidence remains inadequate, the candidate is deferred and the original uncertainty is preserved. No actual benchmark result is claimed.

## 14. Cross-primary reuse and SISL interface

The candidate structure SHOULD be described independently of the originating application. A transfer package includes responsibility contract, supported perspectives, applicability boundaries, dependency graph, verification suite, authorized examples and known residuals.

Reuse in a new primary structure requires target-context qualification, not merely a matching name. For example, a protocol-comparability structure may be investigated for sensor measurements or market-curve normalization, but domain-specific measurement assumptions MUST be checked.

SISL is the primary research home for general secondary-structure taxonomy and reusable qualification templates. DSMEI supplies interaction-derived candidates and evidence. BUSI owns deeper partner and organization learning questions. Cross-project links SHOULD avoid duplicating authoritative registries or assigning unverified library status.

## 15. Delta-aware maintenance and rollback

Profile, method, semantic and authorization deltas MUST invalidate affected qualification records when their assumptions change. Affected structures are suspended or restricted until revalidated. Versioned snapshots SHOULD support rollback to a previously qualified arrangement, provided its authorization and dependencies remain valid.

Revocation MUST stop unauthorized reuse, including cached mappings and derived assets where required by policy. Rollback cannot undo external side effects; such actions require separate compensation or reconciliation contracts. Retired structures retain only permitted audit information.

## 16. MVP acceptance tests

The initial MVP SHOULD use explicit observation records, deterministic grouping, a small IDG, read-only adapters and human-approved promotion. The following tests are planned, not executed:

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Repeated equivalent residuals | Propose a bounded responsibility |
| T02 | Common-source duplicates | Do not inflate independent evidence |
| T03 | Temporary outage | Prefer retry or repair where appropriate |
| T04 | Existing qualified adapter | Evaluate reuse before extraction |
| T05 | Missing authorization | Block unauthorized discovery or transfer |
| T06 | Candidate publication | Do not advertise as qualified |
| T07 | Held-out failure | Reject promotion and preserve residual |
| T08 | Local pass, composite failure | Block composite deployment |
| T09 | Dependency delta | Locate affected records and revalidate |
| T10 | Revocation | Stop affected reuse |
| T11 | Recursive discovery loop | Enforce depth and budget limits |
| T12 | Negative economic case | Prefer simpler qualified arrangement |
| T13 | Cross-domain transfer | Require target-context qualification |
| T14 | Rollback | Restore only still-qualified versions |
| T15 | Redundant structures | Evaluate safe merge or retirement |

Compare against static workflow, local repair only and reuse-first baselines using task quality, unresolved residual rate, discovery precision, total cost, maintenance effort and regression rate. Report negative results and confidence intervals where appropriate.

## 17. Research boundaries and outlook

Open questions include automatic responsibility boundary discovery, learnable IDG construction, cross-domain transfer qualification, long-term proliferation control and the economics of independent structure evolution. The hypothesis that interaction-derived responsibility discovery improves collective learning remains testable rather than established.

The next engineering step is an integrated validation and governance specification spanning the complete DSMEI lifecycle.

**Guiding principle:** Discover responsibilities from evidence, separate structures only where justified, qualify them independently and in composition, and preserve the freedom to simplify, reallocate or retire intelligence.
