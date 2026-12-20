# SPEC-007 — Calling Control Plane and Adaptive Dispatch

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and validation pending.  
**Dependencies:** SPEC-001 through SPEC-006; DISC-008.  
**Related research:** SISL multi-perspective sequential differentiation; FIU; BUSI partner intelligence.

## 1. Purpose

The Calling Control Plane (CCP) organizes the activation of intelligence across independent systems. It determines which qualified interfaces to invoke, which discovery groups to explore, how to allocate resources, and when to stop or revise a calling path. It does not replace local execution intelligence or assume ownership of a responder's internal structures.

The objective is not maximal calling coverage at any cost, but task-qualified coverage under explicit economic, evidential, and governance constraints.

## 2. Architectural principles

- Direct Calling when qualified; Mountain-Echo Calling when uncertain.
- Localize before expanding; expand when residual evidence justifies expansion.
- Caller-side perspective mapping is the default responsibility, consistent with DISC-008.
- Responders retain local admission, execution, and echo qualification authority.
- Prefer reversible filtering where evidence is weak; never silently discard unresolved candidates.
- Separate method generation, execution, and verification.
- Learn dispatch policies from qualified outcomes, not merely historical choices.

A control plane is a logical responsibility, not necessarily a centralized service. Independent systems may maintain distinct policies and negotiate compatible calling contracts.

## 3. Control state and inputs

At iteration t, define the caller state as

$$C_t=(D_t,H_t,M_t,E_t,R_t,B_t,K_t,P_t).$$

Here D is the qualified driver, H the available versioned handshaking profiles, M the mapping candidates and their qualification evidence, E accumulated echoes, R unresolved residuals, B remaining budget, K governance constraints, and P the current calling path. The state is scoped to a task and a caller; it is not a universal shared world model.

The dispatch policy proposes an action from this state. A separate admission gate verifies the action against current permissions, interface versions, budget and termination rules before execution. A policy proposal is not authorization.

## 4. Responsibility boundaries

| Component | Responsibility |
|---|---|
| Caller CCP | Task-level dispatch, budgets, stopping and path selection |
| CPTU | Perspective selection, driver translation and mapping qualification |
| IHP registry | Authorized capability projections and version references |
| Localization index | Candidate retrieval and group-level summaries |
| Responder | Local admission, method dispatch, execution and qualified echo |
| Echo integration | Evidence grouping, conflict handling and residual production |
| Method-learning unit | Candidate policy generation and independent validation |

A delegated routing service may execute caller-side responsibilities under a scoped contract. Delegation does not transfer ultimate task-level responsibility or expand permissions.

## 5. Dispatch modes

| Mode | Admission condition | Intended use |
|---|---|---|
| DIRECT | Current qualified mapping and target; sufficient task coverage | Reuse known intelligence |
| LOCAL_ECHO | Bounded uncertainty within a known neighborhood | Resolve local ambiguity |
| GROUP_ECHO | Qualified group summaries and admissible group access | Reduce candidate-level work |
| SEQUENTIAL_ECHO | Multiple relevant perspectives with safe staged filters | Progressive localization |
| EXPANDED_ECHO | Material residual and justified expansion budget | Discover alternatives |
| DEFER | Missing evidence, resources or authorization | Preserve unresolved work |
| STOP | Sufficient evidence, exhausted budget or terminal constraint | Close with explicit outcome |

These are proposed policy actions, not mandatory network message types. Modes can be composed. A direct call may produce a residual that initiates a bounded echo search; discovery may subsequently qualify a direct route.

## 6. Multi-perspective sequential localization

Let U be the authorized candidate universe and p1 through pk an ordered set of qualified localization perspectives. Each stage partitions its input into retained, safely excluded, and unresolved candidates. The unresolved set is preserved for clarification, secondary structures or later expansion.

For stage i:

$$U_{i-1}=A_i\mathbin{\dot\cup}X_i\mathbin{\dot\cup}Q_i.$$

A denotes retained candidates, X exclusions supported by sound task-relative evidence, and Q unresolved candidates. Subsequent stages process A and any Q selected for further investigation. Missing data is not a sound exclusion unless the task explicitly requires verified evidence and the outcome is labeled accordingly.

Perspective ordering may depend on selectivity, evaluation cost, evidence quality, dependencies and the consequences of false exclusion. The cheapest perspective is not always the best first perspective. Joint evaluation is an admissible alternative when interactions make sequential filtering unsafe.

SISL secondary structures may compensate for partition-boundary distortion, including offline impacting-point indexes where applicable. Such indexes must be qualified for the metric, partition version and query class; their existence alone does not establish completeness.

## 7. Group-level filtering and progressive calling

A group summary may contain capability bounds, supported perspectives, validity intervals, coverage metadata and references to qualified aggregate evidence. Group exclusion is allowed only when a conservative bound proves that no eligible member can satisfy a mandatory condition under the current contract.

Heuristic summaries can prioritize groups but cannot certify exclusion. Stale or incomplete summaries produce unresolved status. Group overlap requires deduplication by scoped identity and evidence provenance, rather than treating repeated echoes as independent support.

A progressive calling plan may evaluate group summaries, then selected group members, then expensive fine qualification. Maintain an auditable frontier of unvisited groups. Report whether coverage is exhaustive, bounded, sampled or unknown.

## 8. Adaptive dispatch policy

A candidate action a may be ranked by an estimated utility:

$$J(a\mid C_t)=\widehat{V}(a\mid C_t)-\lambda\widehat{Cost}(a\mid C_t)-\rho\widehat{Risk}(a\mid C_t).$$

V represents expected task-relative information or decision value; Cost includes execution, communication and maintenance where relevant; Risk represents explicitly modeled error or uncertainty penalties. Units must be normalized or converted into a common utility scale. Estimates may be intervals or ordinal scores rather than calibrated probabilities. Hard governance constraints are gates, not soft penalties.

The initial MVP may use deterministic rules and explicit thresholds. A later learned policy must be compared against this baseline, including on unseen tasks and changed profile versions. A high utility score does not certify correctness.

## 9. Budget, recursion and termination

A task budget may include elapsed time, compute units, network calls, monetary cost, maximum fan-out, depth and iterations. Reserve resources before dispatch and reconcile actual consumption after completion. Child budgets must be bounded by the parent allocation; concurrent calls require atomic reservation or equivalent accounting.

Each nested call carries a correlation ID, parent ID, remaining deadline and scoped authority. Detect cycles using path identity and task-state fingerprints; repeated calls are permitted only for a material delta or explicitly bounded retry. Use idempotency keys where supported; do not assume exactly-once delivery.

Stop when task acceptance criteria are satisfied, no admissible action remains, the budget is exhausted, or marginal value is below a qualified threshold. Distinguish SATISFIED, PARTIAL, BUDGET_EXHAUSTED, BLOCKED and CANCELLED outcomes. Silence, timeout and denied access are not negative evidence.

## 10. Residual-driven adaptive recalling

Echo integration returns residuals with affected subject, perspective, evidence gap, uncertainty, dependency references and suggested direction. The CCP classifies each residual as mapping, coverage, execution, evidence, conflict or governance related. This taxonomy is extensible.

A mapping residual may trigger CPTU requalification; a coverage residual may expand the frontier; an evidence residual may request a targeted local measurement. Governance residuals require appropriate authorization or deferral, not circumvention.

Recompute only affected dependencies when validity permits. Compare the expected value of a targeted recall with full rediscovery. Retain the original evidence and the causal link to each new call.

## 11. Proposed dispatch contract

```json
{
  "dispatch_id": "dispatch-007-01",
  "task_id": "task-laptop-01",
  "caller_system_id": "buyer-A",
  "driver_ref": "driver-006-01@1",
  "profile_refs": ["supplier-B@3"],
  "mapping_refs": ["mapping-weight@2", "mapping-battery@1"],
  "mode": "SEQUENTIAL_ECHO",
  "perspective_order": ["price", "mass", "battery_duration"],
  "budget": {"max_calls": 8, "max_depth": 2, "deadline_ms": 5000},
  "coverage_requirement": "bounded_with_unresolved_report",
  "authorization_ref": "grant-01",
  "policy_ref": "dispatch-rule@1",
  "parent_dispatch_id": null,
  "residual_refs": [],
  "idempotency_key": "task-laptop-01-stage-1"
}
```

References are illustrative and not credentials. The responder independently validates the actual grant. The deadline field is an illustrative relative duration; a production contract must define clock semantics, expiration and propagation explicitly. A dispatch result should record actual cost, visited frontier, exclusions with reasons, echo references, residuals and termination status.

## 12. Reference execution loop

```text
initialize task state and authorized frontier
while not terminal:
    refresh affected profile and mapping dependencies
    propose direct or discovery actions
    gate actions by qualification, authority and budget
    if no admissible action: close with explicit residuals
    reserve budget and execute bounded actions
    reconcile consumption and collect qualified echoes
    integrate evidence and update residuals and frontier
    evaluate task acceptance and termination
record trace, policy version and outcome
propose reusable path only after separate qualification
```

```mermaid
flowchart TD
  A[Qualified Driver and IHP] --> B[Calling Control Plane]
  B --> C{Known qualified route?}
  C -->|Yes| D[Direct Calling]
  C -->|No| E[Bounded Group and Perspective Localization]
  E --> F[Progressive Mountain-Echo]
  D --> G[Responder Admission and Execution]
  F --> G
  G --> H[Echo Integration and Residuals]
  H --> I{Stop criteria met?}
  I -->|No| B
  I -->|Yes| J[Outcome and Trace]
  J --> K[Independent Path Qualification]
```

## 13. Calling path intelligence and three-site growth

A calling path is a versioned graph of task-relative invocations, conditions, dependencies and verification steps. A successful trace is a candidate path, not automatically a reusable method. Retention requires an applicability contract, evidence, regression checks and rollback capability. Reusable paths may later be encapsulated as FIUs with explicit interfaces.

Caller-side growth includes partner experience, perspective ordering, dispatch methods and reusable paths. Responder-side growth includes local admission, execution and echo methods. Cross-system growth includes mutually qualified mappings, shared protocol conventions and authorized reusable cooperation methods. The third site is a logical responsibility domain, not a mandatory shared database.

BUSI is the primary research home for broader growing partner and organizational intelligence. DSMEI exposes interaction traces and qualified calling contracts without duplicating that research.

## 14. Computational economy and evaluation

Compare exhaustive authorized search, direct-only dispatch, fixed sequential filtering and adaptive dispatch under identical task criteria and comparable resource budgets. Measure task success, false exclusion, unresolved coverage, calls, compute, latency, communication volume and maintenance cost. Report distributions and tail behavior rather than only averages.

For N comparable tasks, path retention is economically justified when

$$N(C_{explore}-C_{reuse})>C_{build}+C_{maintain},$$

provided task quality and governance remain acceptable. Include invalidation, profile refresh and verification in maintenance. No asymptotic complexity improvement is asserted without assumptions and evidence.

## 15. Bottom-up example

Use the synthetic laptop task from earlier specifications: price at most $1,000, mass at most 1.4 kg, battery duration at least 9 hours. Supplier B exposes qualified price and mass perspectives and a battery measurement interface.

| Product | Price | Mass | Battery |
|---|---:|---:|---:|
| P1 | $950 | 1.2 kg | 10 h |
| P2 | $800 | 1.7 kg | 14 h |
| P3 | $850 | 1.3 kg | Unknown |

Price filtering retains all three. Mass excludes P2 under the qualified unit contract. Battery qualification accepts P1 and preserves P3 as unresolved. If the task asks for one verified match, P1 may satisfy the stop criterion. If the task requires comparison of all potentially eligible products, the CCP should consider a targeted battery call for P3. A hypothetical qualified response of 11 hours would make P3 eligible. The same initial echoes thus justify different dispatch decisions under different coverage requirements.

This is an illustrative trace, not an executed benchmark.

## 16. MVP acceptance tests

| ID | Test | Expected result |
|---|---|---|
| AT-01 | Current qualified target | Direct call selected under direct-mode policy |
| AT-02 | Unknown target | Bounded discovery with recorded frontier |
| AT-03 | Sound group bound | Exclusion justified and reproducible |
| AT-04 | Heuristic group score | Prioritization only, no certified exclusion |
| AT-05 | Missing perspective value | Unresolved status preserved |
| AT-06 | Changed profile version | Affected mapping requalified before reuse |
| AT-07 | Unauthorized target | Dispatch blocked without bypass |
| AT-08 | Concurrent fan-out | Reserved cost stays within budget |
| AT-09 | Recursive cycle | Bounded termination with trace |
| AT-10 | Timeout or silence | No fabricated negative echo |
| AT-11 | Local evidence residual | Targeted recall proposed and gated |
| AT-12 | Duplicate echo | Deduplicated with provenance retained |
| AT-13 | Different coverage goals | Different justified stopping decisions |
| AT-14 | Candidate path reuse | Independent qualification and rollback supported |
| AT-15 | Baseline comparison | Quality and cost reported together |

All tests are proposed; none are represented as executed.

## 17. Open residuals and normative invariant

Research remains open on learnable perspective ordering, interaction-aware filtering, calibrated value-of-information estimation, distributed budget reconciliation, dynamic responsibility discovery and cross-domain policy transfer. The initial implementation should favor deterministic auditable dispatch over premature policy complexity. Learned policies may be introduced incrementally under controlled qualification, consistent with Minimal Threshold Evolution (MTE).

**Invariant:** The caller organizes qualified intelligence activation under explicit constraints; the responder retains local authority; unresolved evidence remains visible; and calling experience becomes reusable intelligence only through qualification.

The control plane should evolve toward fewer unnecessary calls as well as better discovery. Growth includes simplification, not merely proliferation.

---

**Next recommended specification:** `SPEC-008-Per-Node-Echo-Intelligence-and-Response-Qualification.md` — proposed continuation covering responder-side admission, local method dispatch, in-situ execution, response qualification and echo construction.
