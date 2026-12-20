# SPEC-008 — Per-Node Echo Intelligence and Response Qualification

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; not an experimentally validated implementation

**Dependencies:** [SPEC-001](SPEC-001-DSMEI-Reference-Architecture.md), [SPEC-002](SPEC-002-Independent-System-and-Subject-Model.md), [SPEC-003](SPEC-003-Seed-Delta-and-Residual-Interface.md), [SPEC-004](SPEC-004-Intelligence-Handshaking-Profile.md), [SPEC-005](SPEC-005-Caller-Side-Perspective-Mapping-and-Translation-Interface.md), [SPEC-006](SPEC-006-Generalized-Calling-Driver-Interface.md), [SPEC-007](SPEC-007-Calling-Control-Plane-and-Adaptive-Dispatch.md), and [DISC-008](../discussions/DISC-008-Caller-Side-Perspective-Mapping-and-Intelligence-Handshaking.md).

## 1. Purpose and scope

Per-Node Echo Intelligence is the responder-side responsibility for converting an admitted Calling Driver into a locally qualified, evidence-bearing Echo. A responding node may be an entity, service, structural index, Brain Unit, or independently governed subsystem. It need not contain a neural model or an autonomous learning mechanism to participate.

The specification defines logical contracts, not a frozen transport schema. MUST, SHOULD, and MAY express requirements, recommendations, and permitted alternatives within the proposed architecture. The caller retains responsibility for task-level perspective mapping, dispatch, integration, and final decisions. The responder retains authority over local interpretation, data, methods, execution, and disclosure.

## 2. Responsibility boundary

| Responsibility | Caller | Responder |
|---|---|---|
| Global task objective and constraints | Owns | Receives authorized projection |
| Partner perspective mapping | Owns by default | Publishes IHP and clarifies semantics |
| Local admission and authorization | Supplies credentials and scope | Owns enforcement |
| Local method selection and execution | May propose a method | Qualifies and executes |
| Echo evidence and local uncertainty | Checks on receipt | Constructs and qualifies |
| Global grouping and decision | Owns | No implicit responsibility |
| Learning | Partner and calling intelligence | Local response intelligence |

Physical translation may be delegated by agreement; responsibility for task-level mapping remains with the caller. A responder MUST NOT silently reinterpret a materially different objective to produce an apparently successful Echo. It MAY request clarification or return a directional residual.

## 3. Reference computation

For node j in system B, let D be an incoming driver, H_j its authorized capability projection, K_j its governance and resource constraints, and L_j its local intelligence state.

```text
A_j = Admit(D, H_j, K_j)
P_j = QualifyPerspective(D, H_j, L_j)       if admitted
M_j = DispatchLocalMethod(D, P_j, L_j)      if qualified
Y_j = ExecuteInSitu(M_j, D, L_j, K_j)       if authorized
Q_j = QualifyResponse(Y_j, D, P_j, M_j)
E_j = ConstructEcho(A_j, P_j, M_j, Y_j, Q_j)
```

Every failed gate leads to a bounded, appropriately qualified response or a transport-level outcome. No subsequent gate is implied to have succeeded. Local method selection can be deterministic, learned, or hybrid; qualification requirements remain unchanged.

```mermaid
flowchart TD
 D[Calling Driver] --> A{Admission}
 A -->|Admitted| P{Local perspective qualification}
 P -->|Qualified| M[Local method dispatch]
 M --> X[In-situ execution]
 X --> Q[Response qualification]
 A -->|Rejected or deferred| E[Qualified Echo construction]
 P -->|Unresolved| E
 Q --> E
 E --> C[Caller-side integration]
 Q --> L[Local learning candidate]
 L --> V[Independent verification and retention]
```

## 4. Admission and authorization

Admission MUST precede protected computation. The node checks identity, delegated authority, requested operation, subject scope, purpose restrictions, resource limits, supported driver type, and relevant versions. It MUST enforce local policy even when the caller reports successful qualification.

Authorization to query does not imply authorization to mutate, export, train on, or redistribute local intelligence assets. A method reference is not permission to execute arbitrary code. Executable candidates require separate validation, isolation, and explicit permission. Repeated requests SHOULD be correlated using scoped idempotency keys; replay protection and retention limits are deployment-specific.

A rejected request MUST NOT reveal protected subject existence, policy internals, or private evidence through its status or diagnostic payload. Authentication failures may be handled outside the Echo protocol.

## 5. Local perspective qualification

The node verifies that the mapped perspective exists in its current authorized IHP, has compatible units and semantics, applies to the referenced subject, and supports the requested comparison or operation. It checks whether the caller's mapping references a compatible profile version.

A stale mapping may remain usable only when compatibility is established. Otherwise the node returns a safe version-mismatch residual or an authorized Profile Delta reference. It does not reconstruct the caller's entire problem merely because the mapping is incomplete.

A local adapter MAY convert units or normalize representation when the conversion is qualified and disclosed. Lossy conversion, semantic ambiguity, and missing observations MUST remain distinguishable from exact equivalence.

## 6. Local method localization and dispatch

The responder locates a method using its own perspective organization, differential trees, registry, or other qualified dispatch mechanism. It SHOULD reuse a suitable existing algorithm before generating a replacement. Candidate methods are not qualified methods.

Method selection considers applicability, evidence requirements, expected error, available resources, and side effects. A qualified exact method may be preferable to a more expensive exploratory method. When no method is qualified, the node may return UNKNOWN, DEFERRED, or a scoped clarification request rather than inventing a result.

The caller may supply a Method Reference, but the responder independently verifies its local compatibility and authority. This preserves the Algorithm Solo-to-Symphony refactoring principle without forcing replacement of useful local algorithms.

## 7. In-situ execution and evidence

Computation SHOULD occur near the qualified local intelligence assets when doing so is economical and permitted. The node returns the minimum sufficient authorized evidence, rather than automatically transferring raw data or internal structures.

Execution records SHOULD include method and perspective versions, observation time, applicable subject scope, resource consumption, and provenance references. Evidence may be a measured value, a qualified aggregate, a signed attestation, or a reference to accessible supporting records. An attestation does not by itself establish factual correctness.

Timeouts, incomplete execution, and unavailable dependencies MUST be recorded separately from substantive negative findings. Mutating operations require explicit authorization and suitable transactional safeguards; an exploratory Echo MUST NOT imply a commitment to execute a downstream action.

## 8. Response qualification

Three gates are logically distinct:

1. **Admission qualification:** may this node perform the requested operation?
2. **Method qualification:** is the local perspective and method applicable to this subject and task projection?
3. **Evidence qualification:** does the produced evidence support the stated local conclusion within its declared scope?

Passing one gate does not imply passing the others. Response qualification checks coverage, freshness, provenance, constraint evaluation, uncertainty, and disclosure policy. Qualification is scoped and versioned; it is not a permanent property of a node.

The caller independently checks whether the Echo is relevant to its global task. A locally correct answer can be globally insufficient.

## 9. Seven Echo statuses

| Status | Meaning | Typical caller treatment |
|---|---|---|
| POSITIVE | Qualified evidence supports the requested local predicate | Admit within scope |
| PARTIAL | Some requested evidence is qualified; material gaps remain | Retain evidence and localize residual |
| NEGATIVE | Qualified evidence establishes failure of a local predicate | Exclude only within justified scope |
| UNKNOWN | Evidence is insufficient to determine the predicate | Preserve uncertainty |
| NOT_UNDERSTOOD | Driver or perspective cannot be interpreted adequately | Clarify or remap |
| NOT_AUTHORIZED | Requested operation or disclosure is not permitted | Respect boundary; do not retry to bypass |
| DEFERRED | Execution or qualification cannot presently complete | Revisit only under policy and budget |

Status is relative to the requested predicate, not a general judgment of node quality. A transport timeout or silence is not NEGATIVE and is not a responder-issued Echo. For multi-predicate requests, per-predicate outcomes SHOULD accompany the overall status. The overall status must follow an explicit aggregation policy; it cannot conceal unresolved mandatory constraints.

## 10. Logical Echo envelope

| Field | Responsibility |
|---|---|
| echo_id, interaction_id, driver_id | Correlation and deduplication |
| responder_ref, subject_ref | Authorized identity and scope |
| profile_version, perspective_ref, method_ref | Versioned applicability |
| status, predicate_results | Local conclusion and coverage |
| qualification | Gate outcomes and evidence limitations |
| evidence_refs | Authorized provenance and observation references |
| uncertainty | Typed uncertainty, not necessarily a probability |
| residuals | Unresolved directional intelligence responsibilities |
| resource_usage, observed_at, valid_until | Cost and temporal validity |
| disclosure_scope | Permitted downstream use |

Illustrative synthetic response:

```json
{
  "echo_id": "echo-p3-01",
  "interaction_id": "shopping-lab-01",
  "driver_id": "driver-006",
  "responder_ref": "catalog-B",
  "subject_ref": "P3",
  "profile_version": "1.2",
  "perspective_ref": "portable-laptop@1",
  "method_ref": "constraint-check@1",
  "status": "PARTIAL",
  "predicate_results": [
    {"predicate": "price_usd<=1000", "status": "POSITIVE", "value": 850},
    {"predicate": "mass_kg<=1.4", "status": "POSITIVE", "value": 1.3},
    {"predicate": "battery_hours>=9", "status": "UNKNOWN"}
  ],
  "qualification": {"admission": "PASS", "method": "PASS", "evidence": "PARTIAL"},
  "evidence_refs": ["synthetic-catalog:P3@1"],
  "uncertainty": {"kind": "missing_observation", "scope": "battery_hours"},
  "residuals": [{"kind": "evidence_gap", "target": "battery_hours", "owner": "unresolved"}],
  "disclosure_scope": "synthetic-lab"
}
```

Optional fields may be omitted when unavailable; omission must not be interpreted as successful qualification. This example is not a normative JSON Schema.

## 11. Confidence, evidence, and Echo Score

An Echo Score is a task-dependent measure of response usefulness or qualification, not necessarily a probability of truth. Confidence MUST identify what it refers to: mapping, measurement, method applicability, predicate evaluation, or another explicitly named object.

A scoring tree MAY combine evidence coverage, freshness, reliability, and applicability. Dependencies among observations must be preserved so that multiple reports derived from one source are not treated as independent corroboration. Probabilistic confidence requires an explicit interpretation and calibration procedure. Missing evidence must not be encoded as zero confidence in the truth of the predicate without a defined model.

## 12. Residuals and adaptive recalling

Residuals describe unresolved responsibility, not necessarily failure. They may identify missing observations, ambiguous perspectives, incompatible versions, unavailable methods, resource limits, or conflicting evidence. Each residual SHOULD carry scope, provenance, direction, and a proposed next action when authorized.

The caller decides whether a residual warrants a new Seed, a revised driver, another responder, deferral, or termination. The responder may resolve a local residual within its admitted budget but MUST NOT initiate unbounded cross-system recursion. Authorization residuals are not invitations to bypass restrictions.

## 13. In-situ growth and three-site ownership

Responder-side learning candidates include improved local dispatch, evidence extraction, qualification rules, adapters, and capability descriptions. Retention requires validation against relevant baselines, regression cases, and local governance. An observed caller preference is not automatically a valid local method.

Caller-side growth concerns partner knowledge, perspective mappings, and calling paths. Cross-system growth concerns authorized shared vocabulary, qualified interface contracts, and reusable cooperation methods. The cross-system site is logical, not necessarily a central repository.

A changed local capability SHOULD trigger a versioned IHP update when its authorized external projection changes. Private learning need not be published. Local growth first; qualified generalization later. Rollback and requalification must remain possible.

## 14. Computational economy

For N comparable requests, a simplified reuse condition is:

```text
N * (C_fresh - C_reuse) > C_build + C_maintain + C_requalify
```

Costs must be measured over the same workload and include admission, dispatch, execution, qualification, communication, and relevant learning overhead. Quality, privacy, and authorization constraints are separate requirements, not interchangeable with cost savings.

Compare in-situ qualified summaries against authorized raw-data transfer and centralized computation where both are feasible. No universal advantage or asymptotic complexity is asserted. Cache reuse requires compatible versions, freshness, scope, and permissions.

## 15. Bottom-up synthetic example

A caller requests laptops priced at most USD 1,000, weighing at most 1.4 kg, and offering at least nine hours of battery life. The caller maps its task to the catalog's published perspectives and sends a qualified driver.

| Node | Price | Mass | Battery | Local result |
|---|---:|---:|---:|---|
| P1 | 950 | 1.2 kg | 10 h | POSITIVE |
| P2 | 800 | 1.7 kg | 14 h | NEGATIVE: mass constraint |
| P3 | 850 | 1.3 kg | Missing | PARTIAL: battery residual |

The responder evaluates its local predicates without deciding the buyer's global preference. The caller may retain P1, exclude P2 for this task, and issue a bounded battery-specific recall for P3. If an authorized, comparable observation later reports 11 hours for P3, the affected predicate is requalified and the caller may reconsider P3. All values are invented for the lab; no product performance is asserted.

## 16. MVP acceptance tests

All tests below are proposed and have not been executed.

| ID | Test | Expected behavior |
|---|---|---|
| AT-01 | Authorized compatible driver | Qualified local execution |
| AT-02 | Unauthorized disclosure | No protected evidence returned |
| AT-03 | Unsupported driver semantics | NOT_UNDERSTOOD or safe protocol rejection |
| AT-04 | Incompatible profile version | Requalification or version residual |
| AT-05 | Exact unit conversion | Qualified conversion with provenance |
| AT-06 | Unqualified method candidate | No ordinary production execution |
| AT-07 | All mandatory predicates supported | POSITIVE |
| AT-08 | Proven mandatory constraint violation | NEGATIVE within scope |
| AT-09 | Some evidence missing | PARTIAL or UNKNOWN, never fabricated value |
| AT-10 | Resource exhaustion | DEFERRED or explicit incomplete result |
| AT-11 | Transport silence | Caller records missing response, not NEGATIVE |
| AT-12 | Shared evidence origin | Dependency retained; no false corroboration |
| AT-13 | Duplicate driver | Idempotent handling within declared policy |
| AT-14 | Local method update | Versioned validation and rollback |
| AT-15 | Incremental evidence arrival | Requalify affected predicate and dependent conclusion |

The first MVP SHOULD use deterministic local predicates, a static IHP, a small method registry, and explicit evidence records. Compare against an unqualified response baseline and a full-recomputation baseline using identical synthetic cases. Measure status accuracy, false exclusions, evidence coverage, latency, and total cost.

## 17. Open residuals and next interface

Open research includes learned response qualification, uncertainty calibration, privacy-preserving evidence, correlated Echo scoring, adversarial or unreliable responders, incremental qualification, and recursive composition of responding nodes. These are research directions rather than established capabilities.

The next engineering interface is caller-side Echo integration, grouping, and residual localization. It must preserve local qualification boundaries while constructing task-level evidence and decisions.

**Core principle:** A node should respond with what it can locally qualify, explicitly preserve what it cannot resolve, and learn from verified interactions without surrendering its autonomy.
