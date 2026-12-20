# SPEC-009 — Echo Integration, Grouping, and Residual Localization

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; not experimentally validated  
**Dependencies:** SPEC-003 (Seed, Delta, and Residual Interface), SPEC-004 (Intelligence Handshaking Profile), SPEC-005 (Caller-Side Perspective Mapping and Translation Interface), SPEC-007 (Calling Control Plane and Adaptive Dispatch), SPEC-008 (Per-Node Echo Intelligence and Response Qualification).  
**Normative alignment:** DISC-008 — Caller-Side Perspective Mapping and Intelligence Handshaking.

## 1. Purpose and scope

A collection of locally qualified echoes does not automatically constitute globally qualified intelligence. Integration must resolve differences in perspective, scope, evidence provenance, dependency, and task relevance. It must also preserve unresolved questions rather than conceal them behind an aggregate score.

This specification defines the caller-side integration responsibility, its interfaces with responder-side intelligence, and its evolution into reusable integration methods. MUST, SHOULD, and MAY express proposed requirements, recommendations, and permitted alternatives, respectively. Field names are logical contracts, not a frozen wire schema.

## 2. Responsibility allocation

| Actor | Responsibility |
|---|---|
| Responder node | Local admission, execution, evidence qualification, and echo construction |
| Caller-side CPTU | Perspective alignment and mapping qualification |
| Echo integration unit | Admission, grouping, comparison, dependency analysis, and residual localization |
| Calling Control Plane | Decision, budget allocation, adaptive recalling, and termination |
| Method verification unit | Independent evaluation of candidate integration methods |

The caller MUST own task-level integration and decision responsibility. Execution may be delegated under explicit authorization. Local responder qualification MUST NOT be interpreted as certification of the caller's global objective. A responder retains authority over its private structures and disclosure boundaries.

## 3. Logical input and output contracts

Inputs comprise the task seed, qualified calling driver, expected response scope, echo envelopes, perspective mappings, applicable constraints, previous integration state, and resource budget. An integration output MUST identify its task and input versions, admitted evidence references, excluded or quarantined echoes with reasons, groups, comparison results, unresolved residuals, and decision readiness.

The unit SHOULD support incremental updates through typed deltas. Duplicate delivery MUST be idempotent. A version mismatch MUST trigger dependency-aware requalification or an explicit refresh, not silent substitution.

## 4. Echo admission and semantic alignment

Admission checks correlation identity, authorization, integrity, freshness, scope, method applicability, and mapping compatibility. Evidence may be admitted, conditionally admitted, quarantined, or rejected. Rejection from integration does not imply the responder's claim is false.

The seven response statuses defined in SPEC-008 retain their original semantics: POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED, and DEFERRED. Silence is a transport or coverage observation, not a NEGATIVE echo. A timeout MUST NOT be converted into evidence against a subject.

An admitted echo may support only a subset of the task. The caller MUST retain the original perspective, units, scope, and mapping provenance alongside any normalized representation. Unqualified translations MUST remain candidates.

## 5. Multi-perspective grouping

Grouping organizes echoes for comparison and subsequent localization. It is not necessarily a partition: one echo may belong to several groups under different perspectives.

Candidate grouping perspectives include subject identity, objective or constraint, evidence type, provenance family, time window, method family, and uncertainty or residual type. Each grouping operation MUST identify its perspective and version. Group membership alone MUST NOT establish semantic equivalence or evidence independence.

Sequential grouping can first localize subject identity, then compare constraint-specific evidence, then identify dependency families. Joint grouping may be preferable where perspectives interact strongly. The choice of phase ordering is a candidate learnable method, not a universal fixed rule.

## 6. Differential Tree and Scoring Tree cooperation

The Differential Tree organizes structural distinctions, candidate groups, and localization paths. The Scoring Tree evaluates task relevance and qualified comparison criteria within the localized scope. Neither structure substitutes for the other.

A proposed processing sequence is:

1. Localize candidate echo groups using low-cost qualified perspectives.
2. Apply safe exclusions where the exclusion predicate is justified.
3. Preserve uncertain boundary candidates for finer comparison.
4. Evaluate qualified evidence and constraint satisfaction using a Scoring Tree.
5. Feed unresolved distinctions back into the Differential Tree as residuals.

Group-level pruning MUST preserve mandatory coverage guarantees where required. Approximate pruning MUST disclose its recall limitations. Cross-boundary evidence and overlapping groups require explicit handling; the SISL secondary-structure approach is a candidate mechanism for reducing partition distortion.

## 7. Two-Ways CCC and directional comparison

Two-Ways CCC is used here as a structural comparison interface: common qualified components are separated from directional differences. For comparable representations A and B under a qualified perspective P, an implementation may expose a common component C_P(A,B), an A-relative difference D_P(A|B), and a B-relative difference D_P(B|A).

These symbols describe a logical interface, not a requirement that all CCC implementations use set subtraction. Numeric, relational, event-sequence, and structural representations may require distinct operators. Comparison MUST retain the perspective, tolerances, units, and mapping version.

Common components may support reuse or duplicate-work reduction, but commonality is not proof of shared provenance. Directional differences may indicate genuine disagreement, missing coverage, differing granularity, or translation distortion. These alternatives MUST remain distinguishable until qualified.

## 8. Evidence dependency and uncertainty

Echo count is not evidence count. Several responders may repeat a single source or use models trained from substantially overlapping evidence. Integration MUST preserve known provenance dependencies and avoid treating known duplicates as independent confirmations.

An evidence dependency graph may represent source reuse, derivation, shared method, temporal overlap, and unknown dependency. Unknown dependency MUST NOT default to independence. Exact duplicates may be collapsed for aggregation while retaining their delivery history.

For calibrated numerical estimates with a justified covariance matrix Sigma and linear weights w, the variance of a weighted estimate is w^T Sigma w. This formula does not apply automatically to ordinal confidence labels, arbitrary relevance scores, or nonlinear scoring trees. Where covariance is unavailable, the MVP SHOULD use conservative dependency grouping and sensitivity analysis rather than fabricate correlations.

A Scoring Tree SHOULD distinguish relevance, evidence quality, constraint satisfaction, uncertainty, and coverage. Echo Score is not Truth Score. Mandatory constraints MUST NOT be compensated away by high scores on optional criteria.

## 9. Integration and decision readiness

Let E_t be the received echoes, P_t the qualified perspective mappings, G_t the dependency-aware groups, and K_t the task constraints. A logical integration contract is:

```text
A_t = Admit(E_t, P_t, K_t)
G_t = Group(A_t, P_t)
Z_t = CompareAndScore(G_t, K_t, dependencies)
R_t = LocalizeResiduals(Z_t, K_t, expected_coverage)
O_t = (A_t, G_t, Z_t, R_t, readiness)
```

The functions are independently replaceable method interfaces. Readiness may be READY, CONDITIONAL, UNRESOLVED, or BLOCKED. These are integration-level states, not replacements for node echo statuses. The Control Plane owns the final action decision. A READY result is qualified relative to the declared task and evidence, not an assertion of universal truth.

## 10. Residual localization

Residuals describe the directional gap between the current qualified integration state and the required task state. They are first-class intelligence objects, not merely error messages.

| Residual type | Candidate next responsibility |
|---|---|
| Missing evidence | Locate an authorized evidence provider |
| Semantic mismatch | Caller-side CPTU requalification |
| Contradictory evidence | Targeted comparison or independent verification |
| Coverage gap | Expand the relevant localization group |
| Dependency uncertainty | Trace provenance or seek independent evidence |
| Method limitation | Propose a qualified alternative method |
| Authorization barrier | Respect the boundary; seek an authorized alternative or stop |
| Resource limitation | Defer, simplify, or request a revised budget |

A residual MUST carry a stable identifier, task reference, affected scope, supporting evidence references, direction, qualification state, and proposed responsibility. Priority SHOULD reflect task impact, expected resolution value, cost, and uncertainty. Residuals may remain open at termination.

## 11. Adaptive recalling and termination

A qualified residual can generate a new seed and a more specific driver through SPEC-003 and SPEC-006. Recalling SHOULD target the smallest justified unresolved scope before broadening discovery. The Control Plane MUST enforce authorization, call limits, depth limits, time limits, and resource budgets across recursive calls.

A possible policy is to recall only when estimated incremental resolution value exceeds incremental cost and risk, subject to mandatory coverage and governance constraints. Uncalibrated estimates are heuristic priorities, not measured expected utilities.

Stop when required evidence is sufficient, no authorized productive action remains, the budget is exhausted, or repeated calls fail to produce meaningful progress. Preserve unresolved residuals and the termination reason. Do not equate stopping with successful resolution.

```mermaid
flowchart TD
    A[Received echoes] --> B[Admission and alignment]
    B --> C[Multi-perspective grouping]
    C --> D[Differential Tree localization]
    D --> E[Dependency-aware Scoring Tree]
    E --> F[Residual localization]
    F --> G{Control Plane decision}
    G -->|Recall| H[Residual to seed and driver]
    H --> A
    G -->|Stop or defer| I[Qualified result and open residuals]
    I --> J[Verified method retention]
```

## 12. Illustrative integration envelope

The following synthetic JSON illustrates the logical contract. It is not a normative schema.

```json
{
  "integration_id": "INT-009-01",
  "task_ref": "TASK-LAPTOP-01@1",
  "method_ref": "constraint-first-grouping@0.1-candidate",
  "mapping_refs": ["mass-kg@1", "battery-hours@1"],
  "admitted_echo_refs": ["E-P1", "E-P2", "E-P3"],
  "groups": [
    {"subject": "P1", "state": "QUALIFIED"},
    {"subject": "P2", "state": "EXCLUDED_BY_CONSTRAINT"},
    {"subject": "P3", "state": "UNRESOLVED"}
  ],
  "dependency_groups": [],
  "dependency_assessment": "UNKNOWN",
  "residuals": [{
    "id": "R-P3-BATTERY",
    "type": "MISSING_EVIDENCE",
    "scope": "P3.battery_hours",
    "required_condition": "at least 9 hours under comparable test conditions",
    "evidence_refs": ["E-P3"],
    "owner_role": "CALLER_CONTROL_PLANE",
    "state": "OPEN"
  }],
  "readiness": "CONDITIONAL",
  "termination_reason": null
}
```

## 13. Bottom-up example: cross-system product matching

A buyer system requires a laptop priced at most USD 1,000, weighing at most 1.4 kg, with at least nine hours of battery life under comparable conditions. A seller system supplies synthetic echoes for P1 (USD 950, 1.2 kg, 10 hours), P2 (USD 800, 1.7 kg, 14 hours), and P3 (USD 850, 1.3 kg, battery unknown).

Assuming the stated values are qualified and battery measurements comparable, P1 satisfies all constraints. P2 is excluded by the mandatory mass constraint despite its lower price and longer battery life. P3 remains unresolved rather than negative. The caller can issue a targeted battery-evidence recall for P3 if discovering additional qualified alternatives is worth the cost.

If two echoes repeat the same manufacturer's battery test, they form a shared provenance group rather than two independent confirmations. If an authorized comparable test later establishes 11 hours for P3, a delta updates only the affected evidence, constraint evaluation, residual, and dependent ranking. Both P1 and P3 then qualify; a preference ranking requires an explicit objective beyond feasibility.

## 14. Three-site growth and method learning

Caller-side growth retains verified grouping, comparison, dependency-handling, and residual-routing methods. Responder-side growth improves local evidence qualification and response construction. Cross-system growth retains authorized shared semantics, mapping contracts, and reusable cooperation methods. The third site is logical and need not be a centralized repository.

Method generation, execution, and verification MUST remain separable. Candidate methods may arise from residuals, controlled experiments, LLM proposals, or historical path reuse. Retention requires independent qualification against task outcomes, coverage, cost, and failure cases. A successful historical interaction alone does not establish general applicability.

The integration unit is a candidate secondary intelligence structure under SISL. Its own evolution may simplify phases, replace costly comparisons, or improve evidence dependency handling. Growth includes simplification as well as proliferation.

## 15. Computational economy and incremental maintenance

Compare full recomputation with dependency-aware incremental integration using total cost, including indexing, storage, validation, maintenance, and recovery. A reuse strategy is economically favorable over N comparable tasks when:

```text
N * (C_full - C_incremental) > C_build + C_maintenance
```

This is a simplified break-even condition under stable average costs and comparable quality. It is not a measured performance result. No logarithmic complexity is assumed. Dense dependencies or large profile changes may make full recomputation preferable.

The MVP SHOULD maintain an evidence-to-group-to-score-to-residual dependency index and verify incremental results against a full recomputation oracle on controlled datasets.

## 16. MVP acceptance tests

All tests below are planned, not executed.

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Duplicate echo delivery | Idempotent integration |
| T02 | Unauthorized evidence | No admission or disclosure |
| T03 | Stale mapping version | Requalify or quarantine |
| T04 | Silence or timeout | No fabricated negative evidence |
| T05 | Partial echo | Preserve supported scope and residual |
| T06 | Overlapping groups | No accidental double counting |
| T07 | Shared source | Dependency-aware aggregation |
| T08 | Unknown dependency | No assumed independence |
| T09 | Conflicting evidence | Preserve conflict and provenance |
| T10 | Mandatory constraint failure | No compensatory score override |
| T11 | Boundary candidate | Preserve required coverage |
| T12 | Targeted recall | Resolve only justified residual scope |
| T13 | Budget exhaustion | Stop or defer with open residuals |
| T14 | Incremental update | Match full recomputation within declared tolerance |
| T15 | Candidate method retention | Require independent verification |

Baselines SHOULD include flat aggregation, ungrouped constraint evaluation, full recomputation, and dependency-unaware scoring. Report coverage, false exclusion rate, duplicate inflation, residual resolution rate, latency, and total cost. Use synthetic ground truth first, then authorized representative workloads.

## 17. Open residuals and next interfaces

Open research questions include learnable grouping perspectives, interaction-aware Scoring Trees, covariance estimation under sparse evidence, cross-system identity resolution, boundary compensation, and generalization of residual-routing methods. BUSI may extend the interaction histories into Growing Partner Intelligence and collective organization; DSMEI retains the qualified interaction and integration responsibility.

The next proposed specification should formalize In-Situ Computation and Three-Site Intelligence Growth, including placement, ownership, verification, retention, and authorized transfer.

> Echo integration should transform qualified local intelligence into task-qualified collective evidence while preserving directional residuals, uncertainty, and the autonomy of participating systems.
