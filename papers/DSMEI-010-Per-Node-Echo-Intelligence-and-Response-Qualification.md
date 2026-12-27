# DSMEI-010 — Per-Node Echo Intelligence and Response Qualification

*From Passive Search Objects to Qualified, In-Situ, Growing Response Intelligence*

**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Proposed research architecture; experimental validation pending

## Abstract

Dual-System Mountain-Echo Intelligence treats the receiving system as an independently growing intelligence system rather than a passive collection of searchable objects. This paper isolates research responsibility 33B: the interpretation, localization, computation, qualification, and generation of echoes by nodes within that receiving system. A node may inherit common methods, invoke specialized algorithms, discover local evidence, or expose unresolved residuals without exporting its entire intelligence assets. The proposed architecture distinguishes semantic understanding, applicability, evidence quality, permission, and response confidence. It also distinguishes a negative response from an unknown, deferred, unauthorized, or uninterpretable response. Per-node intelligence is a logical responsibility, not a requirement to deploy a separate model or process for every node. Existing algorithms can be refactored into qualified response methods, while verified interaction experience may support incremental method growth. We propose an interface, a controlled response lifecycle, a synthetic supply–demand example, and falsifiable experiments. No performance superiority or empirical validation is claimed.

**Keywords:** Mountain-Echo, Per-Node Intelligence, response qualification, CCC, differential trees, in-situ computation, method learning, uncertainty, structural intelligence.

## 1. Research position

The generalized DSMEI architecture separates three responsibilities:

- **33A:** generation of calling drivers from qualified seeds.
- **33B:** receiving-system interpretation, localization, and qualified echo generation.
- **33C:** caller-side integration, grouping, decision, and adaptive recalling.

The Cross-System Perspective Translation Unit (CPTU) bridges non-isomorphic localization perspectives. It may reside on either side or in an authorized interaction layer. Its output is a candidate local interpretation, not a guarantee that the receiving node can execute or satisfy the request.

This paper focuses on 33B. Its central question is how a receiving node can contribute its own intelligence to a cross-system interaction, rather than merely return a similarity score or stored record.

![Proposed per-node echo intelligence architecture](../figures/Fig-009-Per-Node-Echo-Intelligence-and-Qualification.png)

*Figure 1. Planned architecture illustration; the figure is a forward reference.*

## 2. From searchable nodes to intelligent response responsibilities

A conventional search node may represent an object, index partition, category, or feature vector. DSMEI preserves these representations and adds an optional response responsibility. The node can determine whether a request is relevant, whether an applicable method exists, what evidence may be returned, and what remains unresolved.

This is a proposed Minimal Threshold Evolution (MTE) of the search architecture: preserve useful existing structures and add the minimum interfaces necessary for qualified interaction. MTE means **Minimal Threshold Evolution**, distinct from MET, **Method Evolution and Transfer**.

A node need not be autonomous in every respect. A leaf may delegate computation to a shared method service; a parent may provide inherited qualification rules; a group may use a single neural model. Logical ownership of a responsibility is distinct from physical deployment.

## 3. Node model and granularity

Represent a receiving node at version v by

`N_j(v) = (O_j, P_j, M_j, E_j, H_j, C_j, R_j)`

where O denotes represented objects or capabilities, P local perspectives, M callable methods, E available evidence, H qualified history, C applicable controls, and R unresolved residuals. These components may be references rather than duplicated assets.

Nodes can represent products, product families, service providers, method families, Brain Units, or recursively composed Flow Intelligence Units (FIUs). A parent response may summarize descendants only when its coverage and aggregation semantics are declared. A parent-level estimate must not be mistaken for a verified leaf-level result.

A node can participate under several perspectives. A product family may be localized by capability, price, availability, or compatibility. The same node may therefore produce different qualified echoes under different calling contexts.

## 4. Interpretation and local applicability

Let D be a calling envelope, and let T(D) provide candidate translated drivers with target perspective, uncertainty, and provenance. A receiving node first checks schema compatibility, semantic fidelity, authorization, and local applicability.

The CPTU may suggest several perspectives. The node should not silently choose a single interpretation when materially different interpretations remain plausible. It may return a clarification request or execute multiple inexpensive probes within budget.

The distinction between interpretation and satisfaction is fundamental. A node can understand a request perfectly while being unable to satisfy it. Conversely, a high similarity score does not demonstrate that the node understood the relevant constraints.

## 5. Six logical response stages

| Stage | Responsibility | Output |
|---|---|---|
| R1 | Admission and authorization | Accepted scope or restricted response |
| R2 | Interpretation and perspective qualification | Local driver or clarification residual |
| R3 | Local method localization and dispatch | Applicable method candidates |
| R4 | In-situ execution | Observations and evidence |
| R5 | Response qualification | Status, constraint checks, uncertainty |
| R6 | Echo construction and controlled release | Qualified echo envelope |

These stages are logical boundaries, not mandatory sequential network calls. A qualified cached response may bypass expensive execution. A simple deterministic lookup may implement several stages at once. Authorization must precede any protected computation or disclosure.

## 6. Local method dispatch and CCC

Differential trees may organize methods by applicability differences, context, evidence, cost, and version. CCC comparisons may identify relevant commonality and differences between a translated driver and a node's qualified capability description. Two-Ways CCC may support low-cost exclusion where the exclusion condition is demonstrably sound.

An unknown attribute is not an exclusion proof. Approximate comparisons should retain uncertain candidates or explicitly report coverage loss. Pruning decisions should record the predicate, version, and evidence used, so a later counterexample can identify the responsible method.

Weak evidence inheritance, as explored in NCII, may provide a candidate method or provisional applicability estimate. Inherited evidence must remain distinguishable from direct evidence. A child-specific counterexample can override a parent default without invalidating every sibling.

## 7. Echo status semantics

The proposed initial status vocabulary is deliberately richer than binary match/no-match.

| Status | Meaning |
|---|---|
| POSITIVE | Evidence supports the requested proposition within declared scope |
| PARTIAL | Some requested conditions are supported; others remain unresolved or unsatisfied |
| NEGATIVE | Evidence contradicts a specified condition within declared scope |
| UNKNOWN | Available evidence is insufficient |
| NOT_UNDERSTOOD | A usable interpretation could not be established |
| NOT_AUTHORIZED | Policy prevents the requested operation or disclosure |
| DEFERRED | Response is postponed because of resource, timing, or dependency constraints |

Statuses may be attached to individual constraints as well as to an overall response. A partial response must identify which conditions are unresolved. A timeout or missing echo is a transport observation, not a semantic NEGATIVE. Even NOT_AUTHORIZED may need to be replaced with a generic response if revealing node existence is prohibited.

## 8. Response qualification and uncertainty

A qualification record should distinguish at least five dimensions: interpretation adequacy, method applicability, evidence quality, constraint satisfaction, and disclosure permission. Confidence is meaningful only relative to a proposition, evidence basis, and calibration procedure.

A scoring tree may organize these dimensions, but a weighted sum must not override a mandatory constraint. For example, high product relevance cannot compensate for a verified violation of a hard budget limit. Unknown hard constraints should remain pending rather than be imputed as satisfied.

Where probabilities are used, correlated evidence must not be counted as independent. An uncalibrated score should be labeled as such. Echo Score is not Truth Score: a response may be strategically selective, stale, or mistaken. Caller-side verification remains a separate responsibility.

## 9. Proposed echo envelope

```json
{
  "schema_version": "0.1.0-proposed",
  "call_id": "call-017",
  "node_ref": "authorized-node-42",
  "perspective_ref": "B.portable-computing.v1",
  "method_ref": "B.check-capability.v2",
  "status": "PARTIAL",
  "constraints": [
    {"id": "weight", "status": "POSITIVE", "value": 1.3, "unit": "kg"},
    {"id": "battery", "status": "UNKNOWN"}
  ],
  "evidence_refs": ["authorized-evidence-17"],
  "confidence": {"kind": "uncalibrated", "value": null},
  "residuals": ["battery-test-protocol-missing"],
  "coverage": {"scope": "one-product", "complete": false},
  "cost": {"method_calls": 1},
  "suggested_recall": "request-comparable-battery-test",
  "retention_ref": null
}
```

This synthetic envelope is illustrative, not a finalized wire protocol. Evidence references require access checks; the receiver may disclose a permitted summary rather than raw evidence. Schema versions, timestamps, expiry, correlation identifiers, and provenance should be included where relevant. Suggested recalls are proposals, not instructions that bypass the caller's Control Plane.

## 10. In-situ computation and algorithm refactoring

Existing inventory checks, numerical solvers, search indexes, classifiers, simulation methods, and rule engines can become response methods through minimal adapters. An adapter declares input schema, applicability, execution cost, output semantics, evidence requirements, and failure behavior.

The purpose is not to rewrite a mature algorithm as a neural model. It is to make the algorithm an intelligence-ready participant in a larger interaction. Protected data and methods can remain at their qualified execution site; only authorized echoes travel across the interface.

In-situ execution is not universally cheaper. Repeated remote calls, synchronization, and privacy-preserving computation can introduce overhead. Placement should be chosen according to measured costs, trust boundaries, and latency requirements.

## 11. Bottom-up synthetic example

System A seeks a portable work computer with mass at most 1.5 kg, price at most 1,200 units, and at least eight hours of battery operation under a specified workload. System B organizes products by chassis, price band, and power-test protocol, rather than by A's travel-work perspective.

| Node | Mass (kg) | Price | Comparable battery evidence | Echo |
|---|---:|---:|---|---|
| B1 | 1.3 | 1100 | 9 h | POSITIVE |
| B2 | 1.2 | 1000 | Missing | PARTIAL |
| B3 | 1.7 | 900 | 10 h | NEGATIVE: mass |
| B4 | 1.4 | 1150 | 11 h under idle test only | PARTIAL |

All values are synthetic. CPTU maps A's intent into B's local perspectives. B1 can return qualified evidence; B2 cannot claim battery satisfaction; B3 can return a low-cost negative echo without running additional tests if the hard mass constraint is verified; B4 identifies a protocol mismatch rather than treating the idle result as comparable.

33C may retain B1, request comparable evidence from B2 and B4, and exclude B3 under the current constraint. If A later changes the mass limit, B3 may become relevant again. A negative echo is conditional, not a permanent judgment of the node.

## 12. Reference algorithm

```python
def respond(node, call, translated_candidates, control):
    admission = control.authorize(node, call)
    if not admission.allowed:
        return control.safe_denial(call, admission)
    local = qualify_interpretations(node, translated_candidates, admission)
    if not local.usable:
        return safe_echo(call, status="NOT_UNDERSTOOD", residual=local.residual)
    budget = control.allocate(call, node)
    candidates = localize_methods(node, local, budget)
    method = qualify_and_dispatch(candidates, local, budget)
    if method is None:
        return safe_echo(call, status="UNKNOWN", residual="no-qualified-method")
    if not budget.can_execute(method):
        return safe_echo(call, status="DEFERRED")
    try:
        result = execute_in_situ(method, local, budget)
    except BudgetExceeded:
        return safe_echo(call, status="DEFERRED")
    except ExecutionFailure:
        return safe_echo(call, status="UNKNOWN", residual="execution-failure")
    qualified = qualify_response(result, local, method)
    echo = build_echo(call, node, qualified)
    return control.release_authorized_fields(echo, admission)
```

This is unexecuted architectural pseudocode. Production implementation must define atomic budget accounting, cancellation, exception sanitization, audit records, and authorization for retention. A method execution failure must not be converted into a semantic negative response.

## 13. Per-node method learning

The method learning cycle separates generation, execution, and verification. A node may retrieve an existing response method, generate a candidate through explicit rules or an LLM, execute it under a bounded policy, and verify the resulting echo against independent evidence or downstream outcomes.

Retention is conditional on evidence, permissions, and applicability. A successful echo does not prove every internal decision correct. Failure attribution should distinguish translation error, method dispatch error, execution error, evidence deficiency, and caller-side integration error.

Counterexamples can trigger local differential-tree branches, revised qualification rules, or candidate methods. Unverified changes remain candidates; versioned promotion and rollback protect previously qualified behavior. Shared methods may be inherited across nodes without forcing every node to train its own model.

## 14. Three-site growth and Brain Unit interaction

System B can retain improved local response methods and evidence qualification rules. System A can retain improved calling and integration methods. An authorized cross-system layer can retain compatible perspective mappings, shared protocol conventions, and verified interaction methods. These are distinct ownership sites, not necessarily three physical databases.

When nodes are AI Brain Units, an echo may return a method reference, a qualified capability description, a structural residual, or a bounded execution result. Natural-language prompts are one possible medium, not the required interface. Known qualified paths should use direct calling where appropriate; Mountain-Echo discovery is useful when the relevant capability or path is uncertain.

Recursive calls require correlation identifiers, cycle detection, depth and fan-out limits, deadlines, and explicit delegation permissions. An echo must not grant itself authority to launch further calls.

## 15. Controlled experiments and metrics

Use a fixed synthetic catalog and a reproducible exhaustive oracle for the initial MVP. Compare passive record retrieval, conventional filter-and-rank, adapted local algorithms, and qualified per-node response methods. Match access rights, data snapshots, and resource budgets across conditions.

| Experiment | Controlled change | Primary measurement |
|---|---|---|
| E1 | Binary versus typed echoes | False exclusion under missing evidence |
| E2 | Exact versus approximate pruning | Recall and visited-node ratio |
| E3 | Direct versus inherited evidence | Error rate on child-specific exceptions |
| E4 | Centralized versus in-situ execution | Bytes transferred, latency, total cost |
| E5 | Fixed versus growing dispatch | Adaptation cost and held-out success |
| E6 | Flat versus grouped response | Coverage, duplicate evidence, cost |
| E7 | Prompt versus structured BU echo | Semantic errors and communication cost |

Report precision, recall, constraint violation rate, abstention coverage, calibration where applicable, evidence freshness, unauthorized disclosure incidents, and end-to-end cost. Include confidence intervals across repeated runs. Separate offline training costs from online execution costs and test unseen contexts and versions.

## 16. Falsifiable hypotheses

- **H10-1:** Typed echoes reduce false semantic negatives under incomplete evidence relative to binary responses at matched coverage; reject if the improvement disappears under controlled evaluation.
- **H10-2:** Qualified local exclusion reduces execution cost while maintaining a predeclared recall tolerance; reject if missed relevant nodes exceed that tolerance.
- **H10-3:** In-situ response execution reduces transferred data for selected workloads without exceeding a predeclared latency or cost budget; reject if total overhead outweighs the benefit.
- **H10-4:** Counterexample-driven local method growth improves held-out exception handling compared with fixed dispatch; reject if gains do not generalize or regressions exceed the allowed bound.
- **H10-5:** Structured echo interfaces reduce interpretation errors in repeated Brain Unit interactions relative to a prompt-only baseline; reject if equivalent task success requires equal or greater total cost without compensating benefit.

Thresholds, sample sizes, and acceptance criteria must be preregistered for each benchmark. These paper-local identifiers do not replace the repository-wide hypothesis registry.

## 17. Limitations and open residuals

Per-node responsibility can introduce excessive metadata, fragmented methods, inconsistent versions, and costly qualification. A minimal adapter may be preferable to a rich node model. Hierarchical summaries can conceal relevant exceptions; approximate pruning can introduce irreversible omissions. Strategic participants may misrepresent evidence, and shared history can encode biased selection effects. Silence cannot establish absence. Privacy restrictions may limit both verification and learning.

Related engineering families include federated search, distributed query processing, capability discovery, multi-agent protocols, and uncertainty-aware retrieval. Their overlap with this proposal requires a dedicated literature comparison; no claim of academic priority is made here.

Open research includes the minimum useful node granularity, learned dispatch, evidence calibration, qualification under strategic incentives, distributed trust, and safe aggregation of correlated echoes.

## 18. Conclusion

A receiving node should be able to contribute qualified intelligence, not merely expose a searchable representation. The proposed 33B responsibility preserves existing algorithms while enabling local interpretation, execution, evidence qualification, and controlled growth. Its central principle is:

> Localize the applicable response method, compute where qualified, return only authorized evidence, and preserve uncertainty rather than manufacture certainty.

This architecture offers a testable route from passive search objects toward independently growing response intelligence. Its value must be established through controlled experiments rather than assumed from structural elegance.

## Related repository assets

The following paths include planned forward references:

- [DSMEI-005 — Generalized architecture](DSMEI-005-Generalized-Calling-Echo-and-Recalling-Architecture.md)
- [DSMEI-007 — CPTU](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md)
- [DSMEI-011 — Echo integration](DSMEI-011-Echo-Integration-Grouping-and-Adaptive-Recalling.md)
- [SPEC-010-In-Situ-Computation-and-Three-Site-Intelligence-Growth.md](../specs/SPEC-010-In-Situ-Computation-and-Three-Site-Intelligence-Growth.md)
- [SPEC-005-Caller-Side-Perspective-Mapping-and-Translation-Interface.md](../specs/SPEC-005-Caller-Side-Perspective-Mapping-and-Translation-Interface.md)
- [EXT-004-Growing-Calling-Path-Intelligence-and-Recursive-Method-Composition.md](../extensions/EXT-004-Growing-Calling-Path-Intelligence-and-Recursive-Method-Composition.md)
- [ECHO-CONTRACT-REGISTRY.md](../registry/ECHO-CONTRACT-REGISTRY.md)
- [Testable hypotheses](../research/TESTABLE-HYPOTHESES.md)
