# SPEC-006 — Generalized Calling Driver Interface

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; implementation and validation pending  
**Dependencies:** SPEC-001–005; DISC-008  
**Research responsibility:** Caller-side generation of qualified, structured intelligence requests

## 1. Purpose and scope

A Calling Driver is an interaction-ready representation of an intelligence request. It is generated from a Seed, possibly informed by Delta and Residual objects, and adapted to the authorized capabilities and perspectives of a target system. It is neither necessarily a natural-language prompt nor an executable program.

This specification defines the boundary between driver generation, cross-system translation, dispatch, local execution, and echo integration. It does not prescribe the responder's internal differential tree, algorithm, model, or storage architecture. The proposed interface is a bottom-up primitive for open, recursive intelligence interaction, not a complete society-level cooperation protocol.

The normative words MUST, SHOULD and MAY describe requirements for a future conforming implementation, not capabilities already demonstrated.

## 2. Intelligence responsibility allocation

| Component | Responsibility |
|---|---|
| Seed owner | Establish objective, constraints and success conditions |
| Caller-side CPTU | Select and translate into qualified target perspectives |
| Driver generator | Construct a request with explicit semantics and dependencies |
| Calling Control Plane | Select route, enforce budget and authorize dispatch |
| Responder | Validate admission and local applicability; execute in situ |
| Echo integrator | Qualify evidence, integrate results and identify residuals |

Following DISC-008, the caller MUST own the responsibility for making its request appropriate to the responder. Translation computation MAY be delegated, but delegation does not remove the caller's obligation to verify task relevance. The responder MUST independently enforce its authorization and local execution constraints.

## 3. Seed-to-driver transformation

Let S be a Seed, H the caller's interaction history, P a versioned target profile, M a candidate mapping, and K the caller's control policy. A proposed generation interface is:

`G(S, H, P, M, K) -> {D_1, ..., D_n}`

Each candidate driver D contains an objective, typed payload, target perspective, constraints, expected echo contract, provenance and budget. Generation may return zero candidates when no authorized or semantically adequate mapping exists.

A Delta changes a referenced state or request; a Residual describes an unresolved responsibility or evidence gap. Neither should be silently interpreted as a new objective. A derived driver MUST preserve the originating Seed and identify the transformation that produced it.

```mermaid
flowchart TD
    S[Seed / Delta / Residual] --> G[Caller-side driver generation]
    P[Authorized profile snapshot] --> M[Caller-side CPTU]
    M --> G
    G --> Q{Qualified candidate?}
    Q -->|Yes| C[Calling Control Plane]
    Q -->|No| R[Mapping residual]
    C --> E[Responder admission and in-situ execution]
    E --> I[Echo qualification and integration]
    I --> R
    R -->|Budgeted refinement| G
```

## 4. Generalized driver type system

| Type | Payload responsibility | Required qualification |
|---|---|---|
| LANGUAGE | Natural-language request | Intent and ambiguity checks |
| CCC | Structured comparison request | Declared comparison semantics and operands |
| DELTA | Change relative to a baseline | Baseline identity and version |
| RESIDUAL | Unresolved evidence or responsibility | Scope and evidence provenance |
| UTN | Typed identity or capability reference | Namespace and version resolution |
| SQL | Declarative data request | Dialect, schema, authorization and resource bounds |
| METHOD_REF | Reference to a retained method | Version, applicability and permissions |
| METHOD_CANDIDATE | Proposed method or composition | Independent qualification before execution |
| EVENT_SEQUENCE | Ordered event pattern | Event vocabulary and ordering semantics |
| STRUCTURAL_PATTERN | Structural matching request | Structure type and matching contract |
| SCORE_TREE | Structured evaluation request | Criteria, weights and uncertainty semantics |
| FIU_REF | Flow intelligence unit reference | Interface, version and dependency qualification |
| COMPOSITE | Typed composition of drivers | Dependency graph and aggregate budget |

The type registry SHOULD be extensible using namespaced identifiers. Unknown types MUST produce an explicit unsupported-type outcome rather than an implicit language fallback. A UTN reference alone does not establish semantic equivalence or permission.

## 5. Proposed driver envelope

The following illustrative JSON is a logical contract, not a frozen wire schema. Field names must be reconciled with the final DSMEI shared envelope and registry.

```json
{
  "driver_id": "drv-006-001",
  "schema_version": "0.1.0",
  "caller_id": "system:A",
  "target_id": "system:B",
  "seed_ref": "seed:A:42@1",
  "parent_driver_ref": null,
  "profile_ref": "profile:B@3",
  "mapping_ref": "mapping:A-B:weight@2",
  "driver_type": "CCC",
  "objective": "Find products satisfying the buyer's hard constraints",
  "perspective_ref": "B:product-qualification@3",
  "payload": {
    "constraints": [
      {"field": "mass_g", "operator": "lte", "value": 1400},
      {"field": "price_usd", "operator": "lte", "value": 1000},
      {"field": "battery_hours", "operator": "gte", "value": 9}
    ]
  },
  "echo_contract": {
    "include_evidence": true,
    "include_residuals": true,
    "unknown_is_negative": false
  },
  "budget": {"max_nodes": 20, "max_depth": 2, "deadline_ms": 5000},
  "authorization_ref": "grant:A-B:catalog-read",
  "idempotency_key": "A:seed42:constraints-v1:B:profile3",
  "provenance_refs": ["seed:A:42@1", "profile:B@3"]
}
```

Authorization references are not proof of authorization. A responder must resolve and validate them against its own policy. Deadlines require agreed clock or duration semantics. Payload units, comparison operators, missing-value semantics and version compatibility MUST be explicit.

## 6. Candidate qualification and mapping

A driver is eligible for dispatch only if all mandatory gates pass:

`eligible(D) = schema_ok AND authorized AND compatible AND applicable AND budget_ok AND objective_preserved`

Soft criteria such as expected relevance, cost, latency and uncertainty may rank eligible candidates, but MUST NOT compensate for a failed mandatory gate. A mapping confidence score is not evidence that a hard constraint has been preserved. Unresolved semantic ambiguity must be returned as a residual or handled through an authorized clarification request.

The caller SHOULD reuse qualified mappings when their profile, method and context dependencies remain valid. Profile Delta events SHOULD invalidate affected mappings selectively; revoked authorization MUST block reuse regardless of cache freshness.

## 7. Direct calling and Mountain-Echo calling

Direct Calling is preferred when a qualified target and applicable method are known. Mountain-Echo Calling supports bounded discovery when target capability, localization or method applicability remains uncertain.

| Condition | Default action |
|---|---|
| Known qualified target | Direct calling |
| Multiple plausible targets | Bounded Mountain-Echo |
| Missing perspective semantics | Clarification or mapping residual |
| Authorization denied | Stop or seek a separately authorized route |
| Budget exhausted | Return partial result and residual |

Mountain-Echo is not indiscriminate broadcasting. The caller SHOULD localize candidates using published profiles, explicit indexes or qualified learned proposals, and dispatch only to authorized targets. Group-level exclusion is permissible only where the exclusion contract preserves the required recall or explicitly reports approximation risk.

## 8. Composition and recursive calling

A composite driver MAY describe sequential, parallel, conditional or aggregation dependencies. The composition MUST identify child drivers, required inputs, dependency edges, success criteria and budget allocations. An initial MVP SHOULD use acyclic dependency graphs. Cyclic or iterative execution requires an explicit termination policy and bounded iteration count.

A responder may become a caller in a nested interaction, but must generate its own qualified child drivers. Parent permissions do not automatically propagate. Child budgets must be reserved from the parent budget, including concurrency, node count and elapsed time. Correlation identifiers and ancestry records enable duplicate detection, cancellation and loop prevention.

## 9. Lifecycle and delivery semantics

Proposed lifecycle:

`DRAFT -> MAPPED -> QUALIFIED -> DISPATCHED -> ADMITTED -> EXECUTED -> ECHOED -> VERIFIED`

Alternative outcomes include REJECTED, EXPIRED, CANCELLED, DEFERRED and PARTIAL. These are lifecycle outcomes, distinct from the semantic status of an echo. Retries MUST preserve idempotency semantics. Side-effecting methods require explicit authorization and a responder-supported deduplication or reconciliation strategy; exactly-once execution is not assumed.

A verified echo does not necessarily mean that the original Seed is satisfied. The integrator must compare the returned evidence against the Seed's success criteria.

## 10. Echo contract and residual-driven recalling

The driver SHOULD declare expected result types, evidence requirements, uncertainty semantics, and whether partial responses are useful. The responder may return POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED or DEFERRED, subject to the final echo specification.

Silence, timeout and unavailable evidence are not negative evidence. A residual may identify an unknown value, mapping mismatch, missing capability, conflicting evidence or unfulfilled dependency. The caller can generate a narrower follow-up driver from that residual, preserving the parent reference and remaining budget. Recalling must stop when success criteria are met, further authorized progress is unavailable, or the budget is exhausted.

## 11. In-situ computation and security boundaries

Drivers SHOULD move intelligence requests rather than bulk intelligence assets when the responder can execute locally with adequate evidence and lower total cost. This is conditional on privacy, authorization, data quality and computational economy.

SQL drivers must be parsed against an allowed dialect and schema, parameterized where appropriate, and executed with least-privilege credentials and resource limits. Method candidates and language payloads are untrusted input; they cannot override control-plane policy. The responder must not execute arbitrary generated code merely because a driver is structurally valid. Sensitive profile fields, credentials and private evidence should not be copied into logs or training datasets without authorization.

## 12. Driver generation as a learnable method

The generation process should separate method proposal, execution and verification. A retained driver-generation method records its applicability conditions, target profile dependencies, transformation logic, qualification evidence, observed costs and version.

Online explicit learning may add or refine a differential-tree dispatch rule after a qualified interaction. Offline ANN or Transformer learning may propose mappings or driver templates from authorized outcome-linked histories. Neural proposals must pass the same qualification gates as explicit methods. Agreement between methods trained on the same evidence is not independent verification.

The caller may retain successful generation methods, but must also preserve counterexamples, failed mappings and conditions under which a simpler direct request is preferable. MTE (Minimal Threshold Evolution) favors the smallest justified local change; MET (Method Evolution and Transfer) provides the broader method-learning context.

## 13. Three-site intelligence growth

| Site | Retained intelligence |
|---|---|
| Caller | Qualified driver templates, mapping methods, dispatch experience |
| Responder | Local execution methods, admission rules, capability profile updates |
| Cross-system | Authorized shared vocabulary, protocol contracts and cooperation evidence |

Cross-system assets are logical shared assets, not necessarily centrally stored. Local growth should precede qualified generalization. Sharing requires permission and evidence of applicability beyond the original interaction. Society-level partner learning and organization evolution belong primarily to BUSI; reusable secondary structure qualification belongs to SISL.

## 14. Bottom-up example: product qualification

Consider synthetic catalog records P1 (1.2 kg, 10 h, USD 950), P2 (1.7 kg, 14 h, USD 800), and P3 (1.3 kg, unknown battery life, USD 850). The buyer Seed specifies mass at most 1.4 kg, battery life at least 9 h and price at most USD 1000.

The caller obtains the catalog profile, maps kilograms to grams and constructs the CCC driver in Section 5. The responder evaluates hard constraints locally. P1 qualifies; P2 fails the mass constraint; P3 remains UNKNOWN because battery evidence is missing. P3 must not be classified as negative solely for that reason.

A residual-driven follow-up requests only P3's battery evidence. If an authorized source subsequently supplies 11 h under a compatible measurement protocol, P3 qualifies. Otherwise it remains unresolved. This example demonstrates the intended semantics, not a measured implementation result.

## 15. Computational economy

For N comparable interactions, let B be initial profile and driver-method construction cost, M maintenance and requalification cost, c_r average qualified reuse cost, and c_b average baseline cost including blind translation, execution and integration. Reuse is economically favorable under the simplified model when:

`B + M + N*c_r < N*c_b`

When c_b > c_r, the break-even condition is `N > (B + M)/(c_b - c_r)`. Costs must be measured using consistent units and include failed calls, network transfer, verification, cache invalidation and coordination overhead. Quality, authorization and recall constraints must be evaluated separately. For one-off tasks, direct language requests may be more economical than constructing reusable structured methods.

## 16. MVP acceptance tests

| ID | Test | Expected outcome |
|---|---|---|
| AT-01 | Generate driver from a valid Seed | Objective and provenance preserved |
| AT-02 | Convert kg to g | Equivalent hard constraint |
| AT-03 | Unsupported driver type | Explicit rejection, no silent fallback |
| AT-04 | Stale profile dependency | Affected mapping requalified or blocked |
| AT-05 | Revoked permission | Dispatch or admission denied |
| AT-06 | Known qualified target | Direct route selected under default policy |
| AT-07 | Unknown target | Bounded authorized discovery |
| AT-08 | Missing evidence | UNKNOWN and localized residual |
| AT-09 | Duplicate delivery | No duplicate authorized side effect |
| AT-10 | Recursive budget exhaustion | Termination with partial evidence |
| AT-11 | Unsafe SQL or method payload | Local policy rejection |
| AT-12 | Learned driver proposal | Independent qualification before retention |
| AT-13 | Composite dependency failure | Dependent execution blocked or explicitly partial |
| AT-14 | Repeated workload comparison | Report total cost and quality against baseline |

These tests are proposed acceptance criteria. No execution results are claimed. The MVP should begin with LANGUAGE, CCC, RESIDUAL and METHOD_REF drivers, then add other types as their contracts become qualified.

## 17. Open residuals and implementation handoff

Open issues include interoperable type registries, uncertainty calibration, cross-system semantic drift, safe composition, distributed cancellation, profile invalidation latency and the cost of maintaining reusable driver methods. The final wire schema and exact lifecycle enums require repository-wide reconciliation.

The next engineering responsibility is the Calling Control Plane: selecting direct or Mountain-Echo dispatch, enforcing resource limits, handling partial evidence and controlling adaptive recalling. The subsequent responder-side specification should define admission, in-situ execution and qualified echo construction.

**Core principle:** A Calling Driver is not merely a message. It is a qualified, context-aware interface for activating another system's intelligence while preserving that system's autonomy.
