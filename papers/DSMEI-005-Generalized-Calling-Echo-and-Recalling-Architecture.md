# DSMEI-005 — Generalized Calling, Echo, and Recalling Architecture

**Subtitle:** An Open Structural Framework for Cross-System Localization, Qualified Interaction, and Growing Method Intelligence

**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Research proposal and reference architecture; experimental validation pending.

## Abstract

Dual-System Mountain-Echo Intelligence generalizes search within a localization structure into interaction between independently growing intelligence systems. This paper proposes a reusable Calling–Echo–Recalling architecture in which a qualified seed generates a calling driver, a receiving system interprets and localizes that driver through its own perspectives, participating nodes produce qualified echoes, and the initiating system integrates the echoes to decide whether to act, terminate, or call again. The architecture separates stable intelligence responsibilities from replaceable and learnable methods. It accommodates natural language, CCC representations, residuals, structural patterns, method references, and executable requests without requiring globally identical representations. Existing algorithms can participate through minimally necessary adapters. The architecture further provides interfaces for in-situ computation, three-site intelligence growth, controlled method learning, and dynamic organization of AI Brain Units. Its comparative advantages remain hypotheses to be evaluated against domain-specific and distributed-search baselines.

**Keywords:** Mountain-Echo, Calling Driver, Per-Node Intelligence, Perspective Translation, Adaptive Recalling, Method Learning, In-Situ Growth, Structural Intelligence.

## 1. From a Search Algorithm to an Interaction Architecture

Single-system Mountain-Echo search exploits the organization of a localization structure to distribute a calling request and collect relevant echoes. DSMEI grants both ends of this process the status of independent intelligence systems. Each may possess its own perspectives, differential trees, algorithms, histories, permissions, and control policies.

The minimal structural extension is not to make every node intelligent in the same way. It is to establish interfaces through which different intelligence responsibilities can be exercised, qualified, and improved independently.

This is a candidate instance of **Minimal Threshold Evolution (MTE)**. MTE concerns evolution through a minimal necessary structural threshold; **Method Evolution and Transfer (MET)** concerns the evolution and transfer of methods. The two concepts are complementary but not interchangeable.

See [DSMEI-002](DSMEI-002-From-Single-System-Search-to-Cross-System-Interaction.md) and [DSMEI-003](DSMEI-003-Independent-Growing-Intelligence-Systems.md).

## 2. Stable Responsibilities and Open Methods

The architecture separates three principal intelligence responsibilities, corresponding to the original research openings 33A, 33B, and 33C.

| Responsibility | Input | Output | Candidate implementations |
|---|---|---|---|
| 33A — Calling Driver Intelligence | Qualified seed and local context | One or more calling drivers | Rules, differential trees, LLMs, learned generators |
| 33B — Cross-System Echo Intelligence | Driver and receiving-system context | Qualified node or group echoes | Perspective translation, indexes, CCC comparison, ANN retrieval, local methods |
| 33C — Echo Integration and Recalling Intelligence | Echoes, original intent, history | Decision, revised seed, or residual | Grouping, scoring trees, decision rules, learned policies |

These are logical responsibilities, not mandatory physical services. A small implementation may combine them in one process; a large implementation may distribute each across several Brain Units. The receiving system may delegate perspective translation to a qualified Cross-System Perspective Translation Unit (CPTU), subject to permissions and version compatibility.

![Planned generalized interaction loop](../figures/Fig-005-Generalized-Calling-Echo-and-Recalling-Loop.png)

*Figure 5. Planned illustration of the generalized Calling–Echo–Recalling loop. The figure is a forward reference to a repository asset yet to be generated.*

## 3. Formal Interaction Model

Let A and B denote independent intelligence systems. At interaction round t, let H_A and H_B denote their respective histories, K_A and K_B their control policies, and s_t a qualified seed belonging to A.

A proposed functional decomposition is:

```text
D_t = G_A(s_t, H_A, K_A)
Q_t = T_A→B(D_t, C_t)
J_t = L_B(Q_t, H_B, K_B)
E_t = { R_B,j(Q_t, H_B, K_B) : j ∈ J_t }
Z_t = F_A(E_t, D_t, H_A, K_A)
(a_t, s_next, r_t) = C_A(Z_t, K_A)
```

G generates drivers; T translates them into candidate receiving perspectives and local drivers; L selects eligible nodes or groups; R produces echoes; F integrates evidence; C selects a next action, optional seed, and residual. C_t denotes authorized interaction context. These functions may be deterministic, stochastic, learned, or composed of several methods.

J_t need not include every node. Its construction may be adaptive, and R may recursively invoke subordinate structures within the authorized budget. Empty J_t is not proof of absence: it may indicate translation failure, inaccessible nodes, or insufficient search coverage.

## 4. Phase A — Seed Qualification and Calling Driver Generation

A seed expresses a reason to interact rather than necessarily a fully specified query. It may originate from a user request, a new capability, a detected Delta, a residual, a counterexample, a confidence decline, or a locally generated intention.

The initiating system qualifies the seed before generating a driver. Qualification checks purpose, scope, authorization, estimated utility, duplication, and budget. A rejected or deferred seed may be retained locally with a reason code rather than silently discarded.

The driver expresses an operational request. It may specify a target pattern, candidate perspectives, desired evidence, constraints, granularity, or an expected response type. One seed may generate several drivers; a driver may combine multiple payload types. Driver generation is a method-learning responsibility in its own right, distinct from executing the generated request.

See [DSMEI-004](DSMEI-004-Seed-Driven-and-Growth-Driven-Mountain-Echo.md) and the planned [DSMEI-006](DSMEI-006-Seed-to-Calling-Driver-Generation.md).

## 5. Phase B1 — Cross-System Perspective Translation

The calling perspective of A need not coincide with a localization perspective of B. A request for a travel-ready workstation, for example, may map to separate weight, battery, memory, connectivity, and price perspectives in B.

A CPTU generates candidate tuples containing a receiving perspective, local driver, applicability estimate, and uncertainty. Translation does not itself establish that a matching object exists. Its purpose is to enable qualified localization.

An explicit mapping may be used directly when its conditions hold. Small-data and long-tail cases may use differential-tree dispatch and locally qualified methods. Repeated, verified interaction histories may support offline ANN or Transformer learning. A hybrid control policy can select among these approaches and preserve alternative perspectives when translation is uncertain.

Translation should avoid irreversible pruning on weak evidence. An uncertain mapping may justify a broader initial call, a clarification request, or parallel low-cost probes. Translation failure must remain distinguishable from a genuine negative echo.

See planned [DSMEI-007](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md), [DSMEI-008](DSMEI-008-Differential-Tree-Based-Translation-and-Method-Dispatch.md), and [DSMEI-009](DSMEI-009-ANN-and-Transformer-Based-Perspective-Translation.md).

## 6. Phase B2 — Hierarchical Calling and Local Localization

The receiving system determines where and how to execute a translated request. Candidate methods include direct lookup, indexed retrieval, hierarchical differential-tree localization, vector search, and domain-specific filters.

A group-level echo may indicate that a subtree deserves further exploration, that a qualified exclusion applies, or that finer evidence is required. Such echoes can reduce unnecessary work if the group summaries are valid for the current perspective and version. Approximate summaries must not be treated as exact exclusion certificates.

A direct call is preferable when the target and method are already qualified. Mountain-Echo discovery is useful when the target, perspective, method, or calling path remains uncertain. This distinction prevents the framework from degenerating into universal broadcasting.

## 7. Phase B3 — Per-Node Echo Intelligence

An eligible node interprets the local driver, checks applicability, invokes its qualified methods, and returns an echo. The node may provide a candidate match, partial evidence, a negative result, a residual, a clarification request, or a reference to another qualified capability.

| Echo status | Interpretation |
|---|---|
| Positive | Evidence supports the requested relation under stated conditions |
| Partial | Some requirements are supported; others remain unresolved |
| Negative | Qualified evidence contradicts the requested relation within stated scope |
| Unknown | Evidence is insufficient |
| Not understood | Driver or perspective cannot be interpreted reliably |
| Not authorized | Access or execution is prohibited |
| Deferred | Evaluation has not completed or is temporarily unavailable |

Silence, timeout, and missing echoes are transport or coverage conditions, not negative evidence. A node may return a compact evidence reference rather than moving its complete local intelligence assets.

![Planned per-node echo architecture](../figures/Fig-009-Per-Node-Echo-Intelligence-and-Qualification.png)

*Figure 9. Planned per-node interpretation, qualification, local execution, and echo generation.*

## 8. Phase C1 — Echo Integration and Grouping

The caller integrates echoes relative to the original intent, not merely their reported scores. Integration may group candidates by shared characteristics, preserve alternative explanations, compare constraints, identify conflicting evidence, and isolate residuals.

Scoring trees can organize multiple dimensions such as relevance, evidence quality, uncertainty, cost, and feasibility. Hard constraints must remain distinct from soft preferences. Correlated echoes must not be counted as independent confirmations without justification. Strategic or commercially motivated echoes require provenance and independent qualification where appropriate.

An echo score is not automatically a truth probability. Calibration, missingness, and evidence dependence must be addressed before interpreting scores probabilistically. Grouping may also expose new perspectives that were absent from the initial call.

## 9. Phase C2 — Adaptive Recalling

Recalling is a new, conditionally generated calling operation, not necessarily repetition of the original query. Its purpose is to resolve a meaningful residual or exploit a newly discovered opportunity.

| Recalling dimension | Example |
|---|---|
| Granularity | Move from product family to individual configuration |
| Perspective | Replace a vague portability criterion with weight and battery constraints |
| Scope | Expand to another qualified group or restrict to a promising subtree |
| Evidence | Request a current availability check rather than a descriptive claim |
| Method | Switch from approximate retrieval to exact constraint evaluation |
| Goal | Revise a soft preference with appropriate user or policy authorization |

A recalling method may preserve the original driver and express only its Delta. This can reduce communication and repeated computation when both systems retain compatible state. Otherwise, a complete driver or explicit resynchronization is required.

Recalling must not silently relax hard constraints, change the principal's objective, or extend permissions. The caller records the reason for each revision and distinguishes a newly proposed goal from an authorized goal.

![Planned adaptive recalling architecture](../figures/Fig-010-Echo-Integration-and-Adaptive-Recalling.png)

*Figure 10. Planned echo grouping, residual isolation, and adaptive recalling.*

## 10. Generalized Calling and Echo Envelopes

A proposed logical interface is shown below. It is illustrative rather than a finalized wire protocol.

```yaml
calling:
  interaction_id: I-001
  round: 1
  seed_ref: S-001
  intent: locate_qualified_candidates
  payload_type: structural_constraints
  payload: {weight_kg_max: 1.5, memory_gb_min: 16}
  perspective_candidates: [portability, configuration]
  granularity: product
  constraints: {currency: USD, price_max: 1200}
  budget: {max_rounds: 3, max_node_evaluations: 20}
  permission_ref: P-001
  expected_echo: qualified_candidate
  schema_version: '0.1'
```

```yaml
echo:
  interaction_id: I-001
  round: 1
  source_ref: B-node-07
  status: partial
  response: {candidate_ref: product-07}
  evidence_ref: E-007
  qualification: {weight: pass, memory: pass, price: unknown}
  uncertainty: {price: missing}
  residual: verify_current_price
  cost: {node_evaluations: 1}
  suggested_recall: current_price
  schema_version: '0.1'
```

Production interfaces require authentication, replay protection, expiry, idempotency, version negotiation, and authorization enforcement at the receiver. A permission reference supplied by a caller is not itself proof of permission. Sensitive evidence references require access controls.

See the planned [SPEC-005](../specs/SPEC-005-Calling-Envelope-and-Echo-Envelope.md).

## 11. Dual-Sided Control and Termination

Both systems retain control over their own intelligence assets. The caller governs intent, budget, evidence requirements, and next actions. The receiver governs local access, resource allocation, method eligibility, and disclosure. Shared policies may coordinate an interaction but do not automatically override local authority.

Termination may follow sufficient qualified evidence, a valid scoped exclusion, exhaustion of the budget, repeated non-progress, revoked authorization, or an explicit decision to defer. A partial result should preserve unresolved residuals and coverage information.

A possible recalling policy compares estimated incremental utility with incremental cost and risk. This is a decision aid, not a guarantee of optimality. Hard safety and authorization constraints take precedence. Recursive calls must inherit bounded budgets and carry lineage identifiers to detect cycles and duplicated work.

## 12. Reference Execution Skeleton

```python
def interact(seed, caller, receiver, budget):
    history = []
    while budget.can_start_round():
        if not caller.qualify_seed(seed):
            return caller.finalize(history, reason='seed_not_qualified')
        budget.start_round()
        drivers = caller.generate_drivers(seed, budget)
        echoes = []
        for driver in drivers:
            if not budget.can_dispatch():
                break
            # Receiver enforces local permissions and resource limits.
            result = receiver.qualified_echo(driver, budget.remaining())
            budget.account(result.cost)
            echoes.extend(result.echoes)
        integrated = caller.integrate(echoes, seed, history)
        history.append(integrated)
        decision = caller.decide(integrated, budget)
        if decision.stop or not budget.can_start_round():
            return caller.finalize(history, reason=decision.reason)
        if not caller.authorize_revision(decision.next_seed):
            return caller.finalize(history, reason='revision_not_authorized')
        seed = decision.next_seed
    return caller.finalize(history, reason='budget_exhausted')
```

This pseudocode specifies responsibility boundaries, not runnable software. An implementation must enforce resource limits during remote execution, account for failed calls, handle asynchronous responses, and prevent repeated side effects. Method retention is a separate qualified operation after evaluation.

## 13. Bottom-Up Example: Non-Isomorphic Product Localization

Consider synthetic systems A (buyer) and B (supplier). A seeks a portable development computer with at least 16 GB memory and a maximum price of USD 1,200. Portability is initially a soft preference. B organizes its inventory by product family, configuration, weight, and commercial availability.

| Candidate | Weight | Memory | Price | Initial evidence |
|---|---:|---:|---:|---|
| P1 | 1.3 kg | 16 GB | $1,150 | All fields available |
| P2 | 1.1 kg | 8 GB | $900 | Memory constraint fails |
| P3 | 1.4 kg | 32 GB | Unknown | Price residual |
| P4 | 1.8 kg | 32 GB | $1,050 | Lower portability preference |

Round 1 translates the buyer's request into B's configuration and commercial perspectives. A qualified memory filter excludes P2. P1 and P4 satisfy known hard constraints; P3 remains unresolved. A does not equate missing price with excessive price.

Round 2 recalls only P3's price and availability. Suppose B returns USD 1,190 with current availability. P3 now qualifies under the hard constraints. A can compare P1, P3, and P4 using its own preference method. If the caller values additional memory sufficiently, P3 may be preferred; otherwise P1 may remain preferable. The framework does not prescribe the preference weights.

The interaction may retain a verified mapping from the buyer's portability vocabulary to supplier attributes, and a reusable method for resolving missing commercial fields. These are candidate learning assets, not demonstrated performance improvements. Reversing the roles permits supplier-initiated recommendation, subject to buyer consent and different objective functions.

## 14. Algorithm Refactoring and Intelligence Locality

Existing search, recommendation, classification, optimization, and ranking algorithms may serve one or more responsibilities. Minimal refactoring exposes their input/output contracts, applicability conditions, cost, evidence, failure modes, and version identity. Internal logic need not be rewritten when a qualified adapter suffices.

The framework seeks to move intelligence requests before moving intelligence assets when locality, privacy, latency, and cost favor that arrangement. This is conditional: centralized computation may be superior for some workloads. In-situ execution preserves the receiver's access to specialized structures and local history; in-situ growth permits useful new methods and evidence to remain near their responsible structures.

## 15. Three-Site Growth and Method Learning

An interaction can generate candidate intelligence assets at three sites:

- A: seed qualification, driver generation, echo integration, and recalling methods.
- B: perspective translation, local localization, response qualification, and echo methods.
- A–B: qualified mappings, shared vocabulary, protocols, relationship evidence, and reusable cooperation methods.

The cross-system site is a logical locus, not necessarily a centralized database or a jointly owned asset. Retention requires explicit ownership, access, provenance, validation, and lifecycle rules.

Method learning separates proposal, execution, and verification. Successful interactions may supply examples for learning, but success alone does not establish transferability. Counterexamples, failed methods, costs, and applicability boundaries should also be retained where permitted. A candidate method becomes qualified only under a declared validation regime, with versioning and rollback.

## 16. Brain Units and Recursive Organization

When A and B are AI Brain Units or Agents, a calling driver may contain a residual, CCC structure, method reference, constraint set, or task graph rather than a natural-language prompt. Qualified direct calls can reuse established paths; uncertain tasks can invoke Mountain-Echo discovery to identify appropriate capabilities.

A successful temporary organization may be retained as a calling path, distilled into a reusable method, or composed into a Flow Intelligence Unit (FIU). This progression is conditional on verification and resource economics. Multi-system composition introduces additional trust, scheduling, and recursion risks; it is not necessary for the initial dual-system MVP.

## 17. Evaluation and Controlled Delta Experiments

The following comparisons isolate proposed contributions rather than attributing all improvements to the complete architecture.

| Experiment | Controlled change | Primary measures |
|---|---|---|
| E1 | Exhaustive calling versus hierarchical localization | Recall, visited nodes, latency |
| E2 | Fixed perspective mapping versus adaptive CPTU | Perspective coverage, false exclusions, translation cost |
| E3 | One-shot response versus bounded recalling | Task success, residual resolution, total cost |
| E4 | Unqualified scores versus typed qualified echoes | Decision error, missing-evidence handling |
| E5 | Central execution versus in-situ execution | Data movement, compute, latency, quality |
| E6 | Fixed methods versus verified retained methods | Held-out success, reuse, adaptation cost |
| E7 | Prompt-only versus qualified structural drivers | Communication cost, task success, conversion errors |

All comparisons should use equivalent task distributions, authorization constraints, and resource budgets. Include difficult negatives, unseen perspectives, stale mappings, correlated evidence, and transport failures. Report quality-cost trade-offs, not merely averages or token savings. Compare against strong domain-specific indexes and retrieval methods, not only exhaustive search.

## 18. Testable Hypotheses and Limitations

**H005-1:** Hierarchical calling reduces evaluated nodes at a matched recall target on suitably organized data. This is falsified if pruning costs or false exclusions eliminate the benefit.

**H005-2:** Typed echo qualification reduces erroneous conclusions from missing or inaccessible evidence compared with untyped responses.

**H005-3:** Bounded adaptive recalling improves residual resolution at matched total budget compared with a fixed one-shot strategy on tasks containing resolvable uncertainty.

**H005-4:** Qualified retention of perspective mappings and calling methods reduces subsequent interaction cost on related held-out tasks without unacceptable quality degradation.

**H005-5:** Structural drivers reduce avoidable representation conversion relative to prompt-only interaction when both endpoints support compatible qualified interfaces.

No universal sublinear complexity, convergence guarantee, optimal orchestration, or superiority over existing retrieval systems is claimed. Worst-case calling can approach exhaustive evaluation, and multiple rounds can increase cost. Distributed interaction can introduce stale evidence, privacy leakage, strategic distortion, and cascading failures. Existing distributed search, service discovery, multi-agent coordination, and information retrieval already implement portions of the proposed responsibilities; a verified comparative literature analysis is reserved for the research baseline document.

## 19. Conclusion

The generalized Calling–Echo–Recalling architecture provides a candidate structural interface for independently growing intelligence systems. Its principal design choice is to stabilize the responsibilities of calling, qualified echo generation, and adaptive recalling while leaving their internal methods open to refactoring, learning, and replacement. The architecture is intended to preserve historical algorithm intelligence, support local computation and growth, and enable qualified interaction experience to become reusable intelligence. Its value must be established through controlled experiments rather than architectural breadth alone.

**Stable responsibilities; open methods; qualified interaction; controlled growth.**

## Repository Navigation

- [DSMEI-001 — Foundational paper](DSMEI-001-Dual-System-Mountain-Echo-Intelligence.md)
- [DSMEI-006 — Seed-to-Calling-Driver Generation](DSMEI-006-Seed-to-Calling-Driver-Generation.md)
- [DSMEI-010 — Per-Node Echo Intelligence](DSMEI-010-Per-Node-Echo-Intelligence-and-Response-Qualification.md)
- [DSMEI-011 — Echo Integration and Adaptive Recalling](DSMEI-011-Echo-Integration-Grouping-and-Adaptive-Recalling.md)
- [SPEC-001 — Reference Architecture](../specs/SPEC-001-DSMEI-Reference-Architecture.md)
- [SPEC-018 — Permissions, Budgets, Trust, and Controlled Proliferation](../specs/SPEC-018-Permissions-Budgets-Trust-and-Controlled-Proliferation.md)
- [EX-004 — Adaptive Granularity and Perspective Recalling](../examples/EX-004-Adaptive-Granularity-and-Perspective-Recalling.md)
- [Research — Benchmark and Evaluation Protocol](../research/BENCHMARK-AND-EVALUATION-PROTOCOL.md)

Links to later repository assets are intentional forward references in the v0.1.0 development sequence.
