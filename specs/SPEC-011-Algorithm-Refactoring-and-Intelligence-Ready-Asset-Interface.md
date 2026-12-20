# SPEC-011 — Algorithm Refactoring and Intelligence-Ready Asset Interface

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; not an experimentally validated implementation

## 1. Purpose and scope

Existing algorithms embody accumulated human intelligence. DSMEI proposes to preserve their qualified computational responsibilities while making them discoverable, callable, composable, verifiable, and evolvable across independent systems. Refactoring is an integration strategy, not a presumption that every legacy algorithm needs replacement or autonomous modification.

This specification defines the Intelligence-Ready Asset (IRA), its adapters, qualification lifecycle, and interfaces to method learning. It applies to deterministic procedures, statistical estimators, learned models, database operations, and composite workflows. Their distinct evidence requirements remain intact.

The terms MUST, SHOULD, and MAY indicate requirements, recommendations, and permitted alternatives within this proposed specification. Field names are logical contracts, not a frozen wire schema.

## 2. Dependencies and responsibility boundaries

- SPEC-001 and SPEC-002: reference architecture and independent system ownership.
- SPEC-003: Seed, Delta, and Residual interfaces.
- SPEC-004 and SPEC-005: Intelligence Handshaking Profile (IHP) and caller-side perspective mapping.
- SPEC-006 through SPEC-009: drivers, dispatch, per-node echo, and integration.
- SPEC-010: in-situ computation and three-site intelligence growth.
- DISC-008: caller-side perspective mapping and intelligence handshaking.

The asset owner MUST retain authority over implementation, local admission, execution, and disclosure. The caller MUST own task-level selection and qualification of target perspectives and drivers. An adapter MAY perform delegated translation, but delegation does not transfer task ownership. A published capability is not proof of suitability for every task.

## 3. Minimal Necessary Refactoring

The default intervention is the smallest change sufficient to satisfy a specified interaction contract. Prefer wrapping a stable implementation to rewriting its internal computation. Preserve behavior within the original qualified domain, unless a deliberate behavioral change is separately proposed and verified.

| Level | Intervention | Typical trigger |
|---|---|---|
| R0 | Register existing callable | Contract already satisfied |
| R1 | Add interface adapter | Input or output representation mismatch |
| R2 | Expose responsibility and qualification | Applicability or evidence not explicit |
| R3 | Separate execution from orchestration | Embedded dispatch prevents reuse |
| R4 | Decompose or revise computation | Demonstrated structural or functional limitation |

These levels are alternatives, not mandatory maturity steps. A stable R1 asset may be preferable to a costly R4 decomposition. The owner MUST record why a deeper intervention is justified, including regression risk and maintenance cost.

## 4. Intelligence-Ready Asset model

Define the versioned logical asset as:

`IRA = (id, version, R, I, Q, f, O, V, K)`

- `R`: responsibility, including explicit exclusions.
- `I`: accepted input contracts and perspective references.
- `Q`: applicability and qualification conditions.
- `f`: implementation or authorized execution reference.
- `O`: output, evidence, and residual contracts.
- `V`: verification procedures and qualification records.
- `K`: governance, ownership, resource, retention, and disclosure constraints.

An IRA is an interface-bearing intelligence asset, not necessarily an autonomous Brain Unit. A node may host multiple IRAs. An IRA may itself reference a qualified composite method or FIU. An immutable asset version MUST identify the implementation and contract versions used to produce an execution result.

## 5. Logical asset contract

```json
{
  "asset_id": "urn:example:asset:battery-estimator",
  "asset_version": "1.0.0",
  "contract_version": "0.1.0",
  "owner_system": "supplier-b",
  "responsibility": {
    "provides": ["battery_runtime_estimate"],
    "excludes": ["purchase_recommendation"]
  },
  "inputs": [{"name": "product_id", "type": "string"},
             {"name": "test_profile", "type": "reference"}],
  "perspectives": ["runtime_hours_under_profile"],
  "qualification": {
    "required": ["supported_test_profile", "current_measurement"],
    "state": "CANDIDATE",
    "evidence_refs": []
  },
  "execution_ref": "local:runtime-estimator@1.0.0",
  "outputs": ["estimate_hours", "uncertainty", "evidence_refs", "residuals"],
  "verification_ref": "local:runtime-regression-suite@1",
  "governance": {
    "execution": "owner_only",
    "disclosure": "authorized_summary",
    "side_effects": "none",
    "timeout_ms": 500
  }
}
```

This synthetic record deliberately declares CANDIDATE status. Registration alone MUST NOT promote it to a qualified production asset. Private execution references need not appear in public IHP projections.

## 6. Adapter and execution interface

An adapter SHOULD implement the following conceptual operations:

```text
 describe(scope) -> authorized capability projection
 qualify(driver, context) -> applicability decision + reasons
 execute(qualified_driver, budget) -> local result + provenance
 verify(result, context) -> qualification record
 construct_echo(result, qualification) -> echo + residuals
```

Qualification and authorization MUST precede execution. Verification MUST be distinct from merely observing successful completion. Adapters MUST preserve units, null semantics, time windows, and relevant assumptions. They MUST NOT silently coerce unknown values into negative evidence or convert incompatible perspectives into apparently comparable values.

State-changing operations require explicit authorization, declared side effects, and appropriate idempotency or compensation controls. Retry policies MUST distinguish safe replay from repeated side effects. Failures MUST preserve enough diagnostic information for authorized residual localization without exposing private internals.

## 7. Qualification lifecycle

```mermaid
flowchart TD
 A[Existing algorithm] --> B[Responsibility and contract discovery]
 B --> C[Minimal adapter or refactoring]
 C --> D[Candidate IRA]
 D --> E[Independent qualification and regression]
 E -->|Pass within scope| F[Qualified IRA]
 E -->|Fail or insufficient evidence| G[Residual and repair candidate]
 G --> C
 F --> H[Authorized IHP projection]
 H --> I[Caller mapping and dispatch]
 I --> J[In-situ execution and qualified echo]
 J --> K[Outcome evidence and method learning]
 K --> D
 F -->|Drift or revocation| L[Suspend or retire]
```

Qualification is scoped to an input domain, perspective, version, and operating conditions. Suggested states are CANDIDATE, QUALIFIED, SUSPENDED, and RETIRED. Qualification evidence MUST identify test data, baseline, metric, acceptance threshold, and evaluator. Expired or invalidated evidence MUST trigger requalification or suspension rather than silent continued use.

## 8. Behavioral preservation and regression

Before refactoring, capture representative inputs, outputs, invariants, known failure cases, resource use, and side effects. Compare the wrapped or revised implementation against the baseline on the original domain. Use exact equality where appropriate, explicit numerical tolerances for approximate computations, and distributional or task-level tests for stochastic models.

A regression suite SHOULD include boundary cases, malformed inputs, missing evidence, version mismatch, concurrency, and resource exhaustion. Passing a finite suite does not establish universal equivalence. New capabilities MUST be qualified independently from preservation of old behavior. Where the baseline itself is defective, document the defect and separately approve the intended correction.

## 9. Algorithm Solo to Algorithm Symphony

An Algorithm Solo is a single qualified method sufficient for a task. A Symphony is an organized composition of methods whose responsibilities and dependencies jointly address a task. A Self-Evolving Intelligence Symphony additionally learns and qualifies changes to that composition.

A composite asset MUST declare dependency versions, input-output compatibility, ordering constraints, failure propagation, and aggregate verification. Individual qualification is necessary but not sufficient for composite qualification. Interactions can introduce new errors, correlated evidence, or resource bottlenecks.

A direct Solo SHOULD remain available when it meets task requirements more economically. Composition is not intrinsically superior. The control plane should choose the least costly qualified organization, not maximize the number of participating methods.

## 10. Five levels of method evolution

| Level | Learning object | Example |
|---|---|---|
| L1 | Parameter or configuration | Select a qualified tolerance |
| L2 | Method selection | Choose estimator by operating domain |
| L3 | Method composition | Combine filter and fine comparison |
| L4 | Responsibility allocation | Move eligible computation to the owner |
| L5 | Organization generation and evolution | Discover and qualify a new calling path |

Each level has a separate search space, verification requirement, and rollback boundary. A learned candidate MUST NOT acquire execution authority merely because it was generated by an LLM, ANN, or another qualified method. Method generation, execution, and verification remain distinguishable responsibilities.

## 11. Refactoring as a learnable method

A refactoring episode records the original asset, target responsibility, interface residuals, proposed transformation, regression evidence, integration outcome, and costs. Repeated qualified episodes may become reusable refactoring methods.

An explicit differential tree may dispatch known transformations by mismatch type, such as unit conversion, missing provenance, or incompatible input structure. An offline model may propose transformations for novel cases. Both routes MUST pass the same independent qualification gates. Historical acceptance alone is not a correctness label.

The learning target is not simply code generation. It includes discovering which responsibility should be separated, which interface should remain stable, and when no refactoring is justified. This makes Algorithm Refactoring Intelligence a candidate secondary intelligence structure for SISL-style independent qualification.

## 12. Delta, dependency, and rollback

Asset updates MUST distinguish implementation, contract, qualification, governance, and dependency changes. A versioned Delta SHOULD identify the base and target versions and affected responsibilities. Consumers maintain dependency references to IHP projections, caller-side mappings, dispatch rules, and composite methods.

A change invalidates only the affected qualification scope when that scope can be established safely. Otherwise use conservative requalification. An incompatible base version requires reconciliation or a full refresh. Revoked authorization MUST take effect even if a cached mapping remains structurally valid.

Rollback MUST restore a compatible qualified version or suspend the asset. Rolling back software does not automatically reverse external side effects or erase invalid evidence already consumed by other systems.

## 13. Three-site growth and governance

Site A learns asset selection, perspective mapping, composition, and task-level verification. Site B learns local adapters, execution methods, qualification, and capability projection. Site X may retain authorized shared contracts, verified mappings, and cooperation methods. Site X is a logical growth location, not a mandatory central service.

The owner retains private implementation and data unless sharing is explicitly authorized. The caller may retain authorized outcome evidence under agreed retention constraints. Jointly qualified mappings require a defined revision and revocation mechanism. Move intelligence requests before moving intelligence assets when that placement is qualified and economical.

## 14. Computational economy

For a workload of N comparable tasks, let C_old and C_new be per-task costs including execution, mapping, verification, and communication. Let C_build and C_maint be incremental refactoring and maintenance costs over the same horizon. A simplified break-even condition is:

`N * (C_old - C_new) > C_build + C_maint`

This comparison is meaningful only for equivalent required quality, coverage, permissions, and risk. If the new route changes task quality, report that separately. Include tail latency, failure recovery, integration overhead, and requalification where material. Measure rather than assume that distributed or in-situ execution is cheaper. For uncertain workloads, compare scenarios and report sensitivity to reuse frequency.

## 15. Bottom-up synthetic example

A buyer requires a laptop costing at most $1,000, weighing at most 1.4 kg, with at least nine hours of runtime under an agreed test profile. A supplier has a legacy catalog filter and a separate runtime estimator.

| Product | Price | Weight | Runtime |
|---|---:|---:|---|
| P1 | $950 | 1.2 kg | 10 h |
| P2 | $800 | 1.7 kg | 14 h |
| P3 | $850 | 1.3 kg | Unknown |

The supplier wraps the existing catalog filter as IRA-F and the runtime estimator as IRA-R. The caller maps its constraints to the supplier's published perspectives. IRA-F excludes P2 by weight, retaining the exclusion evidence. IRA-R evaluates P1 and P3 where applicable. P1 qualifies if the synthetic evidence satisfies the agreed profile and all other constraints. P3 remains UNKNOWN with a runtime evidence residual, not NEGATIVE.

The caller may issue a bounded residual-driven request for P3. If a later qualified measurement reports 11 hours under the same profile, P3 becomes another eligible candidate. The caller retains final selection responsibility. No purchase action is authorized by this example.

A reusable composition of IRA-F followed by IRA-R is a candidate Symphony. It becomes qualified only after comparison against an appropriate exhaustive baseline, including missing values, boundary cases, and cost. Reordering phases may be learned later; it must not discard eligible products through unjustified filtering. All values are synthetic, not experimental results.

## 16. MVP acceptance tests

| ID | Planned test | Acceptance condition |
|---|---|---|
| AT-01 | Register legacy asset | Stable identity, version, responsibility and exclusions present |
| AT-02 | Minimal wrapper | Original implementation unchanged where wrapper suffices |
| AT-03 | Regression | Baseline behavior preserved within declared tolerances |
| AT-04 | Candidate isolation | Unqualified candidate cannot enter production dispatch |
| AT-05 | Applicability | Unsupported perspective produces explicit residual |
| AT-06 | Authorization | Unauthorized execution or disclosure denied |
| AT-07 | Evidence | Output carries version and evidence provenance |
| AT-08 | Missing values | Unknown is not converted to negative |
| AT-09 | Composition | Incompatible contracts rejected; composite verified separately |
| AT-10 | Delta | Affected mappings and dependencies identified |
| AT-11 | Rollback | Qualified compatible version restored or asset suspended |
| AT-12 | Side effects | Retry cannot silently duplicate a state-changing operation |
| AT-13 | Method learning | Proposed refactoring passes independent verification before retention |
| AT-14 | Economy | Cost and quality compared against unrefactored and direct baselines |
| AT-15 | Ownership | IHP exposes only authorized projection, not private implementation |

These tests are planned, not executed. The first MVP SHOULD use deterministic adapters, a small explicit registry, and a two-method composition. Learned refactoring and recursive organization are subsequent extensions.

## 17. Open residuals and research relay

Open questions include automatic responsibility discovery, semantic contract extraction, qualification transfer across domains, composition-level uncertainty, safe adaptation of stateful algorithms, and the economics of long-lived adapter ecosystems. Compare against ordinary API wrapping, workflow orchestration, service discovery, and manual refactoring before claiming a distinctive advantage.

DSMEI provides the qualified cross-system interaction skeleton; SISL provides the research home for secondary-structure qualification; BUSI extends partner and organization learning. Cross-repository links do not imply that any candidate mechanism has already been validated.

**Guiding principle:** Preserve qualified historical intelligence; refactor only what is necessary; compose where beneficial; evolve only through verified changes.
