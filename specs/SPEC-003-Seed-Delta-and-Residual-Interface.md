# SPEC-003 — Seed, Delta, and Residual Interface

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0 — proposed engineering specification  
**Dependencies:** SPEC-001, SPEC-002, DISC-008  
**Status:** Design proposal; implementation and validation pending.

## 1. Purpose

This specification defines three distinct intelligence objects for initiating, adapting, and learning from cross-system Mountain-Echo interactions: Seed, Delta, and Residual. They provide a common logical interface without requiring independent systems to share internal differential trees, methods, or representations.

A Seed initiates or redirects an intelligence activity. A Delta describes a change relative to a declared baseline. A Residual describes an unresolved difference between an expected or required condition and available evidence. None is restricted to natural language or numerical vectors.

The caller owns the responsibility for interpreting these objects in its task context and mapping them into qualified responder-facing perspectives, following DISC-008. The responder retains authority over local execution, authorization, and evidence qualification.

## 2. Normative conventions and scope

MUST denotes a requirement of this proposed contract; SHOULD denotes a recommended default; MAY denotes an optional capability. These requirements do not imply that an implementation already exists. Field names are illustrative logical names, not a frozen wire protocol.

The interface covers object identity, provenance, comparison context, versioning, dispatch, incremental processing, and learning eligibility. It does not prescribe a universal distance metric, a universal ontology, or a mandatory physical location for translation services.

## 3. Object distinctions

| Object | Meaning | Typical use | Required reference |
|---|---|---|---|
| Seed | An intelligence activity trigger with intent | Initial calling or redirected exploration | Subject and task context |
| Delta | A declared change between comparable states | Incremental calling and invalidation | Baseline and target versions |
| Residual | Unresolved discrepancy or missing evidence | Recalling, clarification, or method improvement | Requirement, observation, comparison perspective |
| Calling Driver | Executable or interpretable interaction request | Qualified cross-system dispatch | Seed or other origin and target interface |
| Echo | Responder-produced evidence or status | Integration and qualification | Driver and execution context |

A Seed is not necessarily a query. A Delta need not represent an error. A Residual need not indicate failure: it may represent uncertainty, a legitimate trade-off, or an unexplored opportunity. A Delta can trigger a new Seed, but the two identities remain distinct.

## 4. Shared envelope

Every object MUST have a stable identifier within an issuer namespace, a type, a schema version, an issuer, a subject reference, and provenance sufficient for authorized interpretation. Context-dependent objects MUST identify the relevant perspective and version. References MUST be resolvable by authorized participants or explicitly marked unavailable.

```json
{
  "id": "A:seed:001",
  "kind": "seed",
  "schema_version": "0.1.0",
  "issuer": "system:A",
  "subject_ref": "A:task:17",
  "context_ref": "A:context:17:v1",
  "created_at": "2026-12-20T00:00:00Z",
  "provenance": {"parent_refs": [], "origin": "task_intent"},
  "access_policy_ref": "A:policy:public-capabilities",
  "payload": {}
}
```

The timestamp is illustrative. Time alone MUST NOT establish causal order; explicit parent references and version relations are required. An object identifier MUST NOT be reused for changed immutable content. Sensitive payloads SHOULD remain local, with authorized projections exchanged instead.

## 5. Seed interface

A Seed SHOULD express an objective, subject, constraints, desired evidence, and termination conditions. It MAY contain a CCC, event sequence, structural pattern, SQL expression, method reference, natural-language statement, or a typed combination. The representation MUST identify its semantics or the interface through which they can be interpreted.

A Seed can originate from a human request, a local observation, an execution event, a Delta, a Residual, or an authorized method. Autonomous Seeds MUST be governed by resource, permission, and recursion limits.

```json
{
  "objective": "find_qualified_candidates",
  "subject_ref": "A:purchase:17",
  "constraints": {"max_price_usd": 1000, "max_mass_kg": 1.4,
                  "min_battery_hours": 9},
  "desired_evidence": ["price", "mass", "battery_test"],
  "perspective_ref": "A:portable-device:v1",
  "budget": {"max_calls": 4},
  "stop_conditions": ["qualified_result", "budget_exhausted"]
}
```

The caller MUST distinguish hard constraints from preferences and unknown values. A missing constraint MUST NOT silently become a universal permission or a default numerical zero.

## 6. Delta interface

A Delta is relative to a baseline. It MAY encode changes to values, constraints, nodes, links, methods, perspectives, schemas, capabilities, or evidence. The receiver MUST know whether the change is a patch, replacement, or invalidation notice.

```json
{
  "base_ref": "A:constraints:v1",
  "target_ref": "A:constraints:v2",
  "perspective_ref": "A:portable-device:v1",
  "operations": [{"op": "replace", "path": "/max_price_usd", "value": 900}],
  "affected_refs": ["A:eligibility:price"],
  "completeness": "declared_partial"
}
```

The operations above are illustrative and do not establish compliance with a particular patch standard. Implementations MUST define operation semantics, preconditions, and atomicity. A baseline mismatch MUST cause rejection, reconciliation, or explicit rebasing; silent application is prohibited.

For a declared comparison perspective p, write D_p(x0,x1) for a typed change descriptor. It need not be subtraction. Composition is valid only when intermediate states, semantics, and preconditions agree. Inversion is optional and may be impossible after information loss.

Delta-aware reuse MUST invalidate dependent results when relevant inputs, methods, permissions, or evidence change. A dependency index can reduce recomputation but cannot justify ignoring untracked dependencies.

## 7. Residual interface

A Residual records what remains unresolved under a stated requirement and comparison perspective. Its representation SHOULD distinguish magnitude, direction, evidence gap, uncertainty, and affected responsibility where meaningful.

```json
{
  "requirement_ref": "A:constraints:v1#/min_battery_hours",
  "observation_ref": "B:echo:003",
  "perspective_ref": "A:battery-qualification:v1",
  "residual_type": "missing_evidence",
  "expected": {"minimum": 9, "unit": "h"},
  "observed": {"state": "unknown"},
  "magnitude": null,
  "direction": "obtain_comparable_battery_evidence",
  "qualification": "unresolved",
  "candidate_action": "targeted_evidence_call"
}
```

For a numeric lower bound b and comparable observation y, a violation residual may be max(0,b-y). For an unknown observation, this expression is undefined, not zero. For structural or semantic comparisons, a residual may instead be a set of unmatched elements, conflicting constraints, or missing qualifications.

Residual categories SHOULD include constraint violation, missing evidence, semantic mismatch, structural mismatch, conflicting evidence, stale context, authorization gap, and method limitation. Authorization gaps MUST NOT trigger attempts to circumvent access restrictions.

## 8. Caller-side mapping and qualified dispatch

The caller retrieves an authorized Intelligence Handshaking Profile (IHP), selects candidate responder perspectives, and maps the Seed, Delta, or Residual into a target-compatible Calling Driver. Mapping MAY be delegated to a CPTU service, but the caller remains responsible for task-level suitability. The responder validates local applicability and authorization before execution.

A mapping record SHOULD retain source and target perspective references, profile version, method version, preserved constraints, known losses, and qualification status. Lossy mapping MUST NOT silently weaken hard constraints. When equivalence cannot be established, the caller SHOULD request clarification, use a qualified alternative, or stop.

Direct calling is preferred when a suitable interface is already qualified. Mountain-Echo discovery is appropriate when suitable capabilities or perspectives remain uncertain, subject to bounded fan-out and cost.

## 9. Interaction lifecycle

```mermaid
flowchart TD
    S[Seed] --> M[Caller-side mapping]
    P[Authorized responder profile] --> M
    M --> Q{Driver qualified?}
    Q -->|Yes| C[Calling]
    Q -->|No| R[Residual]
    C --> E[Local execution and Echo]
    E --> V[Caller integration and qualification]
    V -->|Unresolved| R
    V -->|Satisfied| T[Retain qualified result]
    R --> B{Authorized and within budget?}
    B -->|Yes| S2[Targeted new Seed]
    S2 --> M
    B -->|No| X[Stop with unresolved status]
    D[Delta] --> I[Dependency invalidation]
    I --> S2
```

Every new Seed SHOULD reference its causal predecessor. Recalling MUST be bounded by explicit call, time, or resource limits. Repeated equivalent unresolved states SHOULD trigger a stop or a change of method rather than an unbounded loop.

Echo statuses such as POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED, and DEFERRED remain distinct. Silence is not negative evidence. A positive response is not necessarily a qualified solution to the caller's overall task.

## 10. Three-site intelligence growth

| Site | Candidate learning assets |
|---|---|
| Caller | Seed generation methods, perspective mappings, dependency-aware reuse, residual localization, recalling strategies |
| Responder | Local execution methods, evidence production, capability descriptions, response qualification |
| Cross-system | Authorized mappings, shared semantic contracts, validated interaction methods |

Growth at one site does not require disclosure of all local assets. Shared learning requires authorization and explicit provenance. A candidate method derived from successful interactions MUST undergo qualification before promotion to reusable status. Failed interactions can provide useful evidence but MUST NOT automatically become trusted methods.

Explicit differential-tree dispatch and offline ANN/Transformer learning MAY cooperate. Neural proposals SHOULD be checked against current interface versions, constraints, and independent evidence where available. Agreement between models trained on the same history is not independent verification.

## 11. Bottom-up example: incremental device discovery

Consider two independent systems. A owns a procurement task; B owns a product catalog. A requires price at most $1,000, mass at most 1.4 kg, and battery endurance of at least 9 hours under an agreed test protocol.

| Candidate | Price | Mass | Battery evidence | Initial outcome |
|---|---:|---:|---|---|
| P1 | $950 | 1.2 kg | 10 h | Qualified |
| P2 | $800 | 1.7 kg | 14 h | Excluded by mass |
| P3 | $850 | 1.3 kg | Unknown | Unresolved |

All values are synthetic. A uses B's profile to map its portability perspective to catalog fields and an appropriate battery evidence interface. B performs authorized local filtering and returns evidence. A integrates the results.

P3 produces a missing-evidence Residual. A can generate a targeted Seed asking only for comparable battery evidence, rather than repeating the full catalog search. If B later provides qualified evidence of 11 hours, P3 becomes eligible. If no evidence is available, P3 remains unresolved.

A subsequent Delta lowers the price ceiling to $900. P1 is invalidated by the changed price constraint. P2 remains excluded by mass. P3 remains eligible only if its battery evidence and other relevant versions are still valid. No full search is necessary if the cached candidate coverage and dependency information are sufficient; otherwise A must request additional candidates or recompute.

This example demonstrates distinct Seed, Delta, and Residual responsibilities, not measured performance superiority.

## 12. Computational economy

For N comparable interactions, define total incremental cost as C_handshake + C_mapping + C_index + sum(C_delta + C_residual + C_call + C_verify) + C_maintenance. Compare this with a full-recomputation baseline over the same workload and quality requirements. Costs may include compute, latency, network traffic, storage, and human review; report them separately or declare a justified conversion.

Reuse is economically qualified only when savings exceed construction, invalidation, and maintenance costs without unacceptable quality degradation. Frequent schema drift, poor dependency coverage, and low reuse frequency may reverse the advantage. Offline preprocessing costs MUST be included, not hidden in the online comparison.

## 13. Control plane and failure handling

The control plane MUST enforce authorization, budget, version compatibility, and stop conditions. Duplicate delivery SHOULD be handled idempotently using object and execution identifiers. Concurrent changes MUST be reconciled explicitly. Unknown schema versions MUST be rejected or processed by a qualified adapter.

Logs SHOULD retain causal references, mapping decisions, evidence status, and termination reasons while respecting data minimization. A responder may reject or defer a request. A caller MUST NOT treat refusal as proof that the requested capability does not exist.

## 14. MVP acceptance tests

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Seed with typed constraints | Preserves intent through mapping |
| T02 | Unknown battery observation | Produces missing-evidence residual, not zero |
| T03 | Numeric constraint violation | Computes declared violation correctly |
| T04 | Delta with matching baseline | Applies change and invalidates dependencies |
| T05 | Delta with stale baseline | Rejects or explicitly reconciles |
| T06 | Profile version changes | Requalifies affected mappings |
| T07 | Lossy mapping of hard constraint | Blocks dispatch or requests clarification |
| T08 | Unauthorized evidence request | Stops without bypass |
| T09 | Repeated unresolved residual | Terminates within budget |
| T10 | Duplicate delivery | Avoids duplicate committed effects |
| T11 | Incremental versus full search | Equivalent qualified results under declared coverage |
| T12 | Candidate method retention | Requires explicit qualification and provenance |

These tests are planned acceptance criteria, not executed results. The MVP SHOULD report false exclusions, false inclusions, unresolved cases, call counts, latency, preprocessing cost, and maintenance cost against a full-recomputation baseline.

## 15. Open residuals and research boundaries

Open questions include cross-perspective residual comparability, uncertainty propagation, dependency completeness, semantic Delta composition, and learned selection of recalling methods. SISL provides a research home for reusable secondary structure patterns; BUSI provides the primary research home for growing partner and organization intelligence. DSMEI retains responsibility for cross-system interaction contracts and their qualification.

MTE (Minimal Threshold Evolution) motivates controlled local changes; MET (Method Evolution and Transfer) concerns method generation, execution, verification, and transfer. Neither term implies that the proposed mechanisms have been experimentally validated.

## 16. Summary and next specification

Seed initiates intelligence activity; Delta enables change-aware processing; Residual localizes unresolved intelligence responsibility. Their separation enables qualified, incremental, evidence-aware Mountain-Echo interactions while preserving system independence.

The next proposed specification is `SPEC-004-Intelligence-Handshaking-Profile.md`, which defines the capability and perspective projections needed for caller-side mapping.
