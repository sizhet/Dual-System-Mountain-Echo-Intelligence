# DSMEI-015 — In-Situ Computation and Intelligence Locality

*From Data Locality to Qualified Intelligence Responsibility Allocation*

**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Research proposal and reference architecture; empirical validation pending.

## Abstract

Dual-System Mountain-Echo Intelligence (DSMEI) provides a framework for interaction between independently growing intelligence systems. This paper develops an architectural principle implicit in that framework: a calling system need not acquire the internal intelligence assets of a responding system to benefit from its intelligence. Instead, a qualified calling driver may activate local perspectives, methods, evidence and computational resources, with authorized echoes returned to the caller. We distinguish data locality from intelligence locality, and execution placement from the ownership and retention of intelligence growth. We propose a conditional placement policy, an in-situ execution interface, and a controlled experimental program comparing centralized, remote and hybrid execution. The objective is not universal decentralization, but qualified responsibility allocation with measurable computational and organizational benefits. Existing distributed computing techniques are treated as reusable intelligence assets rather than displaced technologies.

**Keywords:** Mountain-Echo; intelligence locality; in-situ computation; per-node intelligence; method learning; differential tree; distributed control plane; algorithm refactoring.

## 1. Motivation

A conventional integration strategy collects data from multiple sources and constructs a common computational environment. This can be appropriate when the task requires global optimization, shared state or repeated joint analysis. However, it may duplicate existing indexes, specialized methods, qualification logic and accumulated experience. It may also require disclosure of assets that the originating system cannot authorize.

Consider a buyer seeking a product that satisfies a changing set of requirements. The seller already maintains inventory, product perspectives, availability rules and fulfillment methods. Transferring its complete inventory and rebuilding its qualification logic at the buyer is not necessarily the most economical solution. The buyer may instead communicate a qualified request and receive evidence-bearing responses from the seller.

DSMEI generalizes this pattern to independently growing intelligence systems. The responding system is not simply a data source. It may already possess the methods needed to interpret, localize, compute and qualify an answer. The architectural question becomes: which system or node should carry each intelligence responsibility, under what conditions, and with what evidence returned?

![Centralized versus in-situ computation](../figures/Fig-013-Centralized-versus-In-Situ-Computation.png)

*Figure 13. Proposed comparison of asset movement and qualified request movement. The figure is a planned repository asset, not an experimental result.*

## 2. From Data Locality to Intelligence Locality

Data locality concerns the relationship between computation and the location of its data. Intelligence locality additionally concerns the location of the structures and methods that make computation meaningful and qualified.

| Asset | Locality consideration |
|---|---|
| Data and observations | Access cost, freshness, authorization |
| Localization perspectives | Semantic interpretation and granularity |
| Differential trees and indexes | Reuse of existing structural organization |
| Methods and algorithms | Applicability, execution cost, specialized resources |
| Evidence and historical experience | Provenance, verification and contextual validity |
| Control Plane | Authority, budget, policy and stopping conditions |
| Residuals and candidate methods | Ownership and responsibility for further learning |

Intelligence locality is therefore a placement and responsibility principle, not a claim that all intelligence must reside near its raw data. A method may be better executed elsewhere because of specialized hardware, a qualified external solver, or the need for cross-system aggregation. Locality is conditional on the task and the available capabilities.

## 3. Independent Systems and the Calling Boundary

Let systems A and B possess local intelligence assets I_A and I_B, respectively. Their perspectives and internal structures need not be isomorphic. Each system retains its own authorization and resource policies.

For a qualified seed s, A constructs a calling driver d_A. A Cross-System Perspective Translation Unit (CPTU) proposes a set of target perspectives and local drivers. B qualifies those proposals against its own capabilities and policies. Eligible nodes execute applicable methods in situ and return authorized echoes. A integrates those echoes and decides whether to act, stop, defer or recall.

The essential distinction is between transferring an intelligence asset and invoking its qualified capability. A call may contain a reference to an asset without transferring the asset itself. A returned echo may expose a verified property or bounded result without exposing the full supporting dataset. Neither operation is automatically private or safe; authorization and disclosure checks remain necessary.

## 4. Intelligence Responsibility Allocation

The DSMEI architecture separates four cooperating responsibilities:

| Responsibility | Typical placement | Locality rationale |
|---|---|---|
| 33A: Calling Driver Intelligence | A | Access to original intent, seed and local residuals |
| CPTU: Perspective Translation | A, B or qualified shared interface | Access to authorized semantic mappings |
| 33B: Per-Node Echo Intelligence | B or qualified execution site | Access to local methods, structures and evidence |
| 33C: Echo Integration and Recalling | A | Access to caller objectives and decision context |

These are logical responsibilities, not mandatory physical locations. CPTU may be split across both systems. A local node may invoke a specialized external solver when authorized. A shared integration service may be appropriate when neither party can independently perform the required comparison.

The placement of a responsibility should be decided separately from the selection of its internal method. This separation makes placement itself a candidate method-learning problem.

## 5. A Conditional Placement Model

For task q, let a placement plan p specify the execution sites, data transfers, method versions and permitted evidence flows. Define the feasible set F(q) by authorization, capability, semantic compatibility, resource limits and required verification.

An illustrative cost model is:

$$J(p|q)=w_c C_{compute}+w_n C_{network}+w_t C_{latency}+w_a C_{adaptation}+w_v C_{verification}+w_r C_{risk}.$$

Each term must be normalized or expressed in compatible units before weighting. Risk terms are application-specific estimates, not substitutes for hard policy constraints. The feasible plan must also satisfy a task-quality threshold Q_min, with uncertainty explicitly represented.

$$p^* = \arg\min_{p\in F(q),\ Q(p)\ge Q_{min}} J(p|q).$$

This is a reference decision model rather than a claim of optimal solvability. Quality and cost may only be estimated before execution. A practical Control Plane may use conservative bounds, Pareto comparisons, historical evidence and limited probes. If no plan qualifies, the correct outcome may be DEFERRED or UNKNOWN rather than an unauthorized fallback.

## 6. Move Requests Before Assets

The proposed default is **Move Intelligence Requests Before Moving Intelligence Assets**. The default should be tested against alternatives rather than imposed universally.

A request-first approach is attractive when the responding system has a mature index or differential tree, a qualified local method, current evidence and a compact response interface. Asset movement may instead be preferable when repeated remote calls dominate cost, when joint computation cannot be decomposed without losing quality, or when a permitted replica enables reliable low-latency operation.

A hybrid plan may perform local candidate generation and authorized global reranking. Another may transmit sufficient statistics instead of raw observations, provided those statistics actually suffice for the intended computation. The correct placement depends on the mathematical and operational structure of the task.

## 7. Per-Node In-Situ Computation

Per-Node Intelligence makes a node a potential carrier of computational responsibility rather than merely a passive comparison object. It does not require a separate neural model or agent at every node. A node can reference a shared method implementation, a local index or a specialized execution service.

A proposed response sequence is:

1. Admit the call and check authorization.
2. Qualify the translated perspective and driver.
3. Localize an applicable method using explicit rules, differential trees or learned dispatch.
4. Execute the method at an authorized and qualified site.
5. Qualify the result, evidence, uncertainty and cost.
6. Release an authorized echo and retain permitted local experience.

Group-level localization may avoid unnecessary node visits when exclusion evidence is sound. Approximate pruning must preserve an explicit recovery route for uncertain candidates. No general sublinear complexity is asserted: worst-case visitation can remain exhaustive.

## 8. Reference In-Situ Interface

The following illustrative request separates intent from execution authority. The receiving Control Plane must independently verify permissions; a field supplied by a caller does not grant access.

```json
{
  "call_id": "call-015-01",
  "driver": {"type": "STRUCTURED_CONSTRAINTS", "payload_ref": "driver-01"},
  "target_perspectives": ["availability", "delivery"],
  "method_hint": "qualified-inventory-check",
  "budget": {"max_node_visits": 50, "deadline_ms": 500},
  "authorization_ref": "policy-grant-01",
  "expected_echo": {"evidence_required": true, "raw_data_requested": false}
}
```

A response may include call and node identifiers, method version, execution site, qualification status, evidence references, freshness, uncertainty, resource usage and residuals. The response must distinguish POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED and DEFERRED. Silence or timeout is a transport observation, not a negative finding.

See [SPEC-013](../specs/SPEC-013-In-Situ-Execution-and-Growth-Interface.md) for the planned interface specification and [DSMEI-010](DSMEI-010-Per-Node-Echo-Intelligence-and-Response-Qualification.md) for the response responsibility.

## 9. Existing Algorithms as Local Intelligence Assets

The local system may already possess database engines, numerical solvers, search indexes, optimization algorithms and statistical methods. DSMEI does not require their replacement. An Intelligence-Ready Algorithm adapter exposes a typed invocation, applicability conditions, cost estimates, evidence and verification hooks while preserving qualified internal computation.

Predicate pushdown, remote procedure calls, federated query processing, edge computing and distributed optimization offer established implementation patterns. DSMEI proposes to integrate such patterns with perspective translation, adaptive calling, per-node qualification and outcome-linked method learning. The integration is a research proposal; novelty relative to the full literature remains to be assessed.

Minimum Necessary Refactoring is particularly important for local high-performance kernels. Wrapping each arithmetic operation in a remote protocol would generally destroy computational economy. The appropriate interface granularity is a learnable design choice.

## 10. Distributed Control Planes

A controls the purpose of its call, the permitted expenditure and its acceptance criteria. B controls local execution, resource allocation and disclosure. A shared agreement may constrain both, but cannot silently override either system's authority.

The execution protocol should support bounded delegation, cancellation, idempotency keys, versioned evidence, deadlines and cycle detection. A parent budget must be partitioned across child calls rather than copied in full to each child. Late echoes should be marked and evaluated against current context. State-changing actions require distinct authorization from read-only localization.

Local computation does not imply confidentiality: repeated queries may reveal sensitive properties through inference. Rate limits, disclosure policies, aggregation and auditing are needed where applicable. Local execution also does not establish the truth of a response; provenance and independent verification remain relevant.

## 11. Bottom-Up Example: Product Availability and Delivery

Suppose A requests a laptop meeting a memory requirement, a price ceiling and a delivery deadline. B organizes products by model family and warehouse availability rather than A's work-task perspectives. CPTU translates the request into qualified local predicates. B uses its existing inventory index and delivery estimator, and returns product references, qualification evidence and freshness timestamps.

Consider the following synthetic accounting scenario. It illustrates possible cost tradeoffs only; none of the values are measured.

| Quantity | Centralized snapshot | In-situ call |
|---|---:|---:|
| Product records in B | 100,000 | 100,000 |
| Bytes per transferred record | 200 | Not transferred |
| Snapshot payload | 20,000,000 B | 0 B |
| Request payload | Excluded | 1,000 B |
| Returned candidates | Computed at A | 20 |
| Bytes per returned candidate | Not applicable | 500 B |
| Total illustrative payload | 20,000,000 B | 11,000 B |

Under these assumptions, the snapshot payload is about 1,818 times the single-call payload. This is not a speedup claim. Index construction, protocol overhead, refresh traffic, execution costs and result quality are excluded. A cached snapshot amortized over many calls may reverse the comparison. If the same snapshot remains valid, approximately 1,819 such calls exceed its initial payload cost, ignoring all other traffic.

A subsequent echo may report that delivery is uncertain for several otherwise qualified products. A can issue a narrower call for delivery evidence rather than repeat the complete search. B may retain a qualified local method for answering similar delivery requests. A may retain the improved calling method. Both may retain an authorized mapping between task-level deadlines and local fulfillment perspectives.

## 12. Reference Placement Algorithm

```python
def execute_qualified_call(seed, caller, target, control):
    driver = caller.generate_driver(seed)
    if not caller.qualify_driver(driver):
        return deferred('unqualified driver')
    candidates = control.propose_placement_plans(driver, target)
    feasible = [p for p in candidates if control.qualify_plan(p)]
    if not feasible:
        return deferred('no qualified placement')
    plan = control.select_by_cost_quality_and_uncertainty(feasible)
    reservation = control.reserve_budget(plan)
    if reservation is None:
        return deferred('budget unavailable')
    try:
        # Receiver independently checks authority and local applicability.
        echo = target.execute_authorized(plan, driver, reservation)
        result = caller.qualify_and_integrate(echo)
        control.record_permitted_outcome(plan, result)
        return result
    finally:
        control.reconcile_budget(reservation)
```

This is architecture-level pseudocode, not a runnable implementation. A production design needs transport failure handling, independent authorization, concurrency controls, evidence validation and safe cancellation.

## 13. From In-Situ Computation to In-Situ Growth

Execution locality answers where a responsibility is performed. Growth locality answers where the resulting intelligence is retained, organized, revised and inherited. They are related but not identical.

Three-Site Intelligence Growth distinguishes A-local calling and integration methods, B-local response methods, and cross-system mappings or interaction methods. Cross-system assets may be shared, distributed or privately retained under explicit agreements. A successful interaction does not grant either party ownership of the other's internal intelligence assets.

![Three-site intelligence growth](../figures/Fig-014-Three-Site-Intelligence-Growth.png)

*Figure 14. Planned architecture illustration of A-local, B-local and cross-system growth.*

Local experience should be qualified before generalization. Repeated successful methods may be distilled into FIUs or learned models; counterexamples may trigger local differential-tree branching. Global learning is appropriate when authorized evidence supports broader transfer. This is developed further in [DSMEI-016](DSMEI-016-In-Situ-Growth-and-Three-Site-Intelligence-Growth.md).

## 14. Method Learning, MTE and MET

Placement decisions themselves produce learning opportunities. Historical traces can associate task context, method availability, communication cost, quality and residuals with the selected placement. A differential tree may organize explicit placement methods in small-data settings; an ANN may later estimate cost or rank candidate plans from sufficiently representative histories. Neither bypasses hard constraints.

MTE means **Minimal Threshold Evolution**: a minimal qualified structural change, such as adding a typed remote invocation to an existing local method, may enable a larger interaction capability. MET means **Method Evolution and Transfer**: qualified placement or response methods may be adapted and transferred to other contexts. These are distinct research concepts.

## 15. Controlled Evaluation

The proposed benchmark uses identical task distributions, quality requirements and authorization constraints across feasible alternatives. Infeasible centralized configurations should be reported as infeasible, not assigned arbitrary poor scores.

| Baseline | Configuration |
|---|---|
| B0 | Centralized snapshot and local computation |
| B1 | Cached centralized replica with refresh |
| B2 | Remote local computation with fixed interface |
| B3 | Hybrid local filtering and global integration |
| B4 | DSMEI with fixed qualified placement policy |
| B5 | DSMEI with learned placement and adaptive recalling |

Controlled delta experiments vary data volume, request frequency, selectivity, network latency, evidence freshness, perspective mismatch and local method availability. Ablations remove adaptive recalling, local method reuse or learned placement individually. Report end-to-end quality, recall, bytes transferred, total compute, p50/p95 latency, setup and maintenance cost, unauthorized disclosure events, residual resolution and adaptation cost. Use repeated trials, held-out task families and uncertainty intervals. Record the cost of training and maintaining learned policies separately and in amortized totals.

## 16. Testable Hypotheses

- **H015-1:** With selective requests and qualified local indexes, request-first execution reduces transferred bytes at matched task quality relative to fresh snapshot transfer. Reject if the advantage disappears under the preregistered workload.
- **H015-2:** Reusing local specialized methods reduces duplicated setup or maintenance cost compared with rebuilding equivalent methods at the caller. Reject if adapter and coordination costs offset the savings.
- **H015-3:** Adaptive recalling reduces unnecessary repeated computation relative to full re-querying at matched coverage and evidence quality. Reject if additional rounds erase the benefit.
- **H015-4:** Context-dependent placement improves the cost-quality frontier relative to fixed local or centralized placement across heterogeneous workloads. Reject if no robust frontier improvement is observed after policy learning costs are included.
- **H015-5:** Qualified local experience retention improves adaptation to local changes without unacceptable cross-system regression. Reject if retained methods cause persistent quality degradation or adaptation cost exceeds the fixed baseline.

These are hypotheses, not established findings. Numerical acceptance margins and workload distributions should be preregistered before implementation experiments.

## 17. Limitations and Open Residuals

In-situ computation may incur excessive network round trips, remote service contention, inconsistent snapshots or costly semantic translation. Strategic respondents may provide incomplete or misleading echoes. Global constraints may require joint optimization that cannot be reproduced by independent local decisions. Local learning may overfit narrow contexts or generate incompatible interface versions. These are reasons to retain centralized and hybrid alternatives, independent verification, explicit uncertainty and controlled rollback.

The paper does not establish a new complexity bound, privacy guarantee or universal advantage over federated computation. The placement objective, interfaces and experimental design are proposals. Related-work priority and terminology require a dedicated literature review.

## 18. Conclusion

Intelligence locality extends the placement question beyond raw data to the perspectives, methods, evidence and responsibilities that enable qualified computation. DSMEI offers a framework in which independently growing systems may invoke one another's intelligence without first consolidating all their assets. Its intended contribution is an open architecture for qualified responsibility allocation, adaptive interaction and method learning, not the replacement of established distributed algorithms.

**Compute where the intelligence responsibility is best qualified; move only what the task requires and the participating systems authorize; retain growth where its evidence and ownership justify retention.**

## Repository connections

- [DSMEI-003 — Independent Growing Intelligence Systems](DSMEI-003-Independent-Growing-Intelligence-Systems.md)
- [DSMEI-005 — Generalized Calling, Echo, and Recalling Architecture](DSMEI-005-Generalized-Calling-Echo-and-Recalling-Architecture.md)
- [DSMEI-013 — Intelligence-Ready Algorithms](DSMEI-013-Intelligence-Ready-Algorithms-and-Open-Method-Interfaces.md)
- [EX-007 — Centralized versus In-Situ Computation](../examples/EX-007-Centralized-versus-In-Situ-Computation.md)
- [EXT-007 — Distributed Control Planes and Intelligence Locality](../extensions/EXT-007-Distributed-Control-Planes-and-Intelligence-Locality.md)
- [Benchmark and Evaluation Protocol](../research/BENCHMARK-AND-EVALUATION-PROTOCOL.md)

Repository links include planned assets. No implementation or empirical results are claimed in this release draft.
