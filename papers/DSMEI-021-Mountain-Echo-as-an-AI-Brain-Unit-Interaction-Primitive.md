# DSMEI-021 — Mountain-Echo as an AI Brain Unit Interaction Primitive

**Subtitle:** Beyond Prompt-Based Communication toward Growth-Driven Intelligence Interaction and Dynamic Organization  
**Author:** Sizhe Tan  
**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Research proposal and reference architecture; empirical validation pending

## Abstract

This paper proposes Mountain-Echo as an open interaction primitive among independently growing AI Brain Units (BUs). Rather than requiring every interaction to be expressed as a natural-language prompt, a calling unit may transmit a qualified structural driver, including a CCC expression, delta, residual, method reference, or task constraint. Receiving units interpret the driver through their own localization perspectives, execute appropriate methods in situ, and return qualified echoes. The calling unit integrates evidence, localizes unresolved residuals, and decides whether to act, recall, defer, or stop. Repeated verified interactions may generate reusable calling paths, protocols, and Flow Intelligence Units (FIUs). The proposal preserves existing agent communication, service discovery, and specialized algorithms through minimal necessary refactoring. It separates interaction capability from internal learning capability and treats the organization of intelligence as a potential method-learning object. A controlled laboratory and falsifiable hypotheses are proposed; no performance advantage is asserted as established.

**Keywords:** Mountain-Echo, Brain Unit, structural intelligence, calling driver, in-situ computation, method learning, FIU, dynamic organization, CCC, residual

## 1. From communication to intelligence interaction

Contemporary AI systems can exchange messages, invoke tools, and coordinate workflows. These capabilities provide valuable historical intelligence assets. DSMEI asks a further question: can an independently growing unit discover which other intelligence is qualified to resolve a newly encountered residual, without requiring a permanently specified calling path?

Communication transports a request or result. Intelligence interaction additionally concerns the discovery, qualification, activation, verification, and retention of the intelligence responsible for resolving that request. The distinction is functional, not a claim that existing agent systems lack these capabilities.

Mountain-Echo is proposed as a reusable interaction skeleton for situations in which the relevant recipient, perspective, method, or response remains uncertain. A known, qualified service should ordinarily be called directly rather than rediscovered.

## 2. Brain Units as independently growing intelligence systems

A BU is a logical unit of intelligence responsibility. It may be implemented by a conventional algorithm, database, differential tree, ANN, Transformer, LLM, human-assisted service, or composite FIU. It need not be a separate model, autonomous agent, process, or physical computer.

For this paper, a BU is described by the projection

$$B_i=(R_i,P_i,M_i,H_i,K_i,I_i),$$

where $R_i$ denotes responsibilities, $P_i$ localization perspectives, $M_i$ callable methods, $H_i$ retained experience and evidence, $K_i$ control policies, and $I_i$ interaction interfaces. This is a functional projection of the independent-system model, not a replacement for its canonical schema.

Independent growth means that a unit may revise its own qualified methods and structures without requiring all interacting units to undergo the same revision. Independence does not imply unrestricted autonomy: permissions, ownership, resource limits, and interface compatibility remain binding.

## 3. The Mountain-Echo interaction primitive

![Conceptual architecture of structural Brain Unit interaction](../figures/Fig-018-Beyond-Prompt-Based-Brain-Unit-Interaction.png)

A Mountain-Echo interaction comprises four responsibilities:

| Responsibility | Function |
|---|---|
| 33A | Transform a seed into a qualified calling driver |
| CPTU | Translate calling perspectives into candidate receiving perspectives and local drivers |
| 33B | Perform per-node localization, qualified execution, and echo construction |
| 33C | Integrate echoes, localize residuals, and select a subsequent action |

These are logical responsibilities rather than mandatory network hops. A single unit may implement several responsibilities; several units may compete or cooperate to fulfill one. CPTU may reside at the caller, receiver, or authorized interaction layer.

Let $s_t$ be a seed and $D_t=G_A(s_t,H_A,K_A)$ a candidate calling driver. An authorized discovery method selects a bounded candidate set $J_t$. For each candidate, translation and response produce

$$E_{j,t}=R_j(T_{A\rightarrow j}(D_t),K_j),\quad j\in J_t.$$

The caller integrates the resulting evidence through $Z_t=F_A(D_t,\{E_{j,t}\},H_A)$ and chooses $(s_{t+1},a_t)=C_A(Z_t,K_A)$. The action may be direct execution, another bounded call, deferral, or termination. A failed translation is an explicit outcome rather than evidence that the receiving unit lacks the required capability.

## 4. Beyond natural-language prompts

Natural language is valuable for novel, ambiguous, or weakly structured requests. However, translating a known structural object into prose and then reconstructing it at the receiver may add avoidable ambiguity and computation.

| Driver type | Example intelligence responsibility |
|---|---|
| Natural language | Interpret a novel problem |
| CCC expression | Localize structurally comparable objects |
| Delta | Update a previously qualified result |
| Residual | Diagnose an unresolved discrepancy |
| UTN reference | Identify a versioned type or named object |
| Method reference | Invoke a qualified reusable method |
| Task graph | Coordinate dependent responsibilities |
| Constraint set | Qualify admissible candidate solutions |
| Scoring tree | Compare candidates across perspectives |
| Event sequence | Localize a temporal structural pattern |
| FIU reference | Invoke a qualified composite intelligence flow |

A driver may combine several payload types. Structured representation does not guarantee shared semantics: schema versions, units, perspective mappings, and applicability must still be qualified. Natural language remains an important fallback and may be the most economical interface for unfamiliar tasks.

## 5. Endogenous seeds and growth-driven interaction

A BU may generate a seed when it encounters a counterexample, a confidence decrease, a new perspective, an unresolved residual, a method gap, a resource bottleneck, a newly available capability, or a changed environment. These events do not automatically authorize external action.

A local control policy first decides whether the seed merits investigation, whether local methods suffice, and whether an external call is permitted. This makes growth-driven interaction distinct from uncontrolled agent activity.

A useful design is to retain the originating residual, the expected improvement, the maximum cost, and the stopping criterion with each call. Subsequent recalls must be justified by new evidence or a changed hypothesis rather than merely repeating a failed request.

## 6. Direct calling versus Mountain-Echo

**Direct calling when qualified; Mountain-Echo when uncertain.**

A direct call is appropriate when the recipient, method, input contract, authorization, and applicability are known. Mountain-Echo is appropriate when one or more of these conditions remain unresolved. The control plane may first attempt low-cost registry lookup, then localized discovery, then broader exploration within budget.

Unbounded broadcast is not a required property of Mountain-Echo. Candidate pruning, grouping, cached qualified paths, and Two-Ways CCC may reduce unnecessary calls, but their effectiveness depends on the domain and must be measured. No general logarithmic complexity is assumed.

## 7. Open calling and echo envelopes

The following illustrative calling envelope is intentionally independent of transport technology. It is a projection for discussion; SPEC-005 and SPEC-015 will define the normative contracts.

```json
{
  "call_id": "c-021-01",
  "seed_ref": "residual:r17",
  "intent": "diagnose unresolved pattern mismatch",
  "payload_type": "residual",
  "payload": {"object_ref": "pattern:p7", "dimension": "duration"},
  "perspectives": ["temporal-structure"],
  "schema_version": "0.1.0",
  "budget": {"max_calls": 3, "max_rounds": 2},
  "authorization_ref": "policy:read-only-analysis",
  "expected_echo": ["qualification", "evidence", "residual"]
}
```

An echo includes the call reference, responding capability and version, response status, evidence or authorized evidence reference, uncertainty when supported, cost, unresolved residual, and optional suggested next method. The receiver must enforce authorization independently; a caller-supplied policy reference is not proof of permission.

The canonical response categories are POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED, and DEFERRED. A timeout or silence is a transport observation, not a qualified negative response. Echo relevance and evidential truth are distinct. Confidence must not be fabricated for methods that cannot estimate it.

## 8. Dynamic calling-path discovery

![Dynamic calling path discovery](../figures/Fig-019-Dynamic-Calling-Path-Discovery.png)

A calling path is a dependency structure of qualified method invocations. It may contain serial, parallel, conditional, and fallback branches. It is not merely a record of message routing.

A candidate path is generated through discovery, executed under explicit constraints, verified against task outcomes, and retained only within its demonstrated applicability. A later task may reuse the path directly or modify only the affected segment in response to a delta.

This makes the path itself an object of method learning. Path quality includes task effectiveness, evidence quality, latency, resource cost, failure recovery, and maintainability. A shorter path is not necessarily a better path.

## 9. From temporary organization to FIU

![Temporary organization and FIU retention](../figures/Fig-020-From-Temporary-Intelligence-Organization-to-FIU.png)

An unresolved seed may induce a temporary organization of specialist units. Once the task is complete, temporary resources should be released. The verified organizational method may nevertheless be retained as a versioned calling path.

Repeated success across qualified variations may justify distilling a path into an FIU with explicit input conditions, internal responsibilities, output contracts, verification methods, and rollback rules. This is a candidate transition from agentic exploration to structured intelligence reuse, not an automatic promotion based on repetition alone.

An FIU can subsequently act as a BU at a higher granularity. Recursive composition is subject to dependency checks, ownership, bounded execution, and independent validation. A new logical responsibility need not imply deployment of a new physical service.

## 10. In-situ computation and three-site growth

The caller may retain improved seed interpretation and echo integration methods. The receiver may retain improved localization and response methods. An authorized interaction layer may retain qualified perspective mappings, shared protocol conventions, or reusable cooperation methods.

These are the three logical growth sites A, B, and X introduced in DSMEI-016. Site X need not be centralized or physically separate. A shared method may be represented by compatible local references rather than copied private assets.

Execution locality and retention locality are independently qualified. A successful remote invocation does not grant the caller ownership of the receiver's data, model, or internal method. Evidence retention must respect purpose, consent, provenance, and applicable policy.

## 11. Complementary intelligence responsibilities

LLMs may assist with novel seed interpretation, candidate driver generation, heterogeneous perspective translation, method proposal, and distillation. Differential trees may support explicit localization, low-cost dispatch, counterexample branching, and incremental retention. ANNs and Transformers may learn recurrent translation and dispatch patterns from authorized historical trajectories. Conventional algorithms may execute specialized computations efficiently.

These assignments are candidates, not exclusive architectural rules. The control plane should select methods according to applicability, evidence, cost, and risk. An existing algorithm can participate in a learning organization without learning internally, as described in DSMEI-013 and DSMEI-014.

## 12. Protocol learning and evolution

A possible engineering progression is: manually defined interfaces and natural language; assisted structural translation; retention of qualified mappings; stable structured calling interfaces; low-cost direct invocation; and verified co-evolution of protocols and methods.

The progression is not mandatory or irreversible. A changed schema or novel residual may require renewed exploration. Compatibility tests, version negotiation, deprecation, and rollback protect previously qualified calling paths.

MTE (Minimal Threshold Evolution) guides the search for a sufficiently small justified structural change. MET (Method Evolution and Transfer) concerns the evolution and transfer of methods. They are distinct research concepts. Neither licenses unverified automatic deployment.

## 13. Brain Unit Mountain-Echo laboratory

A proposed laboratory contains six logical units: seed and residual generation; CCC localization; method retrieval; LLM-assisted method proposal; execution and verification; and retention and distillation. These may initially be ordinary Python modules with a shared test harness and separate logical registries.

Consider a synthetic time-series pattern matcher that returns a candidate occurrence but leaves its duration mismatch unresolved. The caller emits a residual driver containing a pattern reference and duration dimension. A registry identifies a temporal-normalization unit and a structural-scoring unit. The former returns a qualified transformation candidate; the latter requests additional evidence. An independent verifier evaluates the transformation on held-out examples and checks that it does not erase meaningful duration differences. If qualified, the path may be retained for the demonstrated pattern class. Otherwise the original residual remains unresolved.

This example illustrates responsibility allocation, not a measured result. All data, permissions, and candidate responses should be reproducible in the laboratory.

## 14. Reference orchestration algorithm

```python
def interact(seed, registry, policy, history):
    residual = seed
    echoes = []
    remaining = policy.max_calls
    seen = set()
    for _ in range(policy.max_rounds):
        if remaining <= 0:
            break
        driver = generate_driver(residual, history)
        if not policy.authorizes(driver):
            return defer(residual, "not authorized")
        key = canonical_fingerprint(driver)
        if key in seen:
            break
        seen.add(key)
        candidates = qualified_direct_or_discover(driver, registry, policy)
        for unit in candidates[:remaining]:
            remaining -= 1
            echo = bounded_invoke(unit, driver, policy)
            echoes.append(qualify_echo(echo, driver))
        decision = integrate_and_verify(driver, echoes, policy)
        if decision.verified:
            retain_if_authorized(decision, history, policy)
            return decision
        if not decision.recall_justified:
            break
        residual = decision.residual
    return defer(residual, "unresolved or budget exhausted")
```

This is unexecuted pseudocode. Implementations must additionally enforce wall-clock deadlines, byte and compute budgets, cancellation, receiver-side permissions, isolation, provenance, and independent outcome verification. Candidate discovery itself must be bounded. Echo integration must distinguish current-round evidence from historical evidence and avoid double counting correlated responses.

## 15. Evaluation and controlled delta experiments

Compare the following configurations using the same tasks, underlying capabilities, authorization rules, and resource budgets wherever possible.

| Configuration | Intervention |
|---|---|
| B0 | Fixed natural-language prompt workflow |
| B1 | Fixed typed direct calls |
| B2 | Registry-based capability discovery |
| B3 | Structural drivers with bounded adaptive recalling |
| B4 | B3 plus verified calling-path retention |
| B5 | B4 plus FIU distillation and incremental adaptation |

Run controlled changes to payload type, perspective availability, method version, receiver capability, residual novelty, and evidence quality. Include misleading echoes, unavailable units, incompatible schemas, and exhausted budgets. Compare known tasks separately from novel tasks. Use held-out task families and time-ordered evaluation to prevent retention leakage.

Measure task success, evidence correctness, communication bytes, tokens where applicable, latency, compute cost, candidate visits, rounds, path reuse, adaptation cost, unauthorized-call attempts, and unresolved residual rate. Report uncertainty and failure cases. Account for registry maintenance, model training, adapter development, and verification overhead when estimating total cost.

## 16. Testable hypotheses

- **H21-01:** For tasks with qualified structural interfaces, typed drivers reduce conversion overhead relative to prompt-only interaction at matched task quality. Reject if total cost does not improve or quality falls beyond a preregistered tolerance.
- **H21-02:** Bounded adaptive discovery improves resolution of novel capability gaps relative to fixed paths at matched budgets. Reject if gains disappear under equivalent discovery baselines.
- **H21-03:** Verified path retention reduces repeated-task cost without unacceptable degradation under controlled changes. Reject if maintenance and verification costs outweigh reuse benefits.
- **H21-04:** Growth-driven seeds improve detection and resolution of relevant method gaps compared with externally triggered interaction alone. Reject if additional exploration primarily generates redundant calls or false improvements.
- **H21-05:** Qualified FIU distillation preserves task effectiveness while reducing recurring organizational overhead on eligible task families. Reject if the distilled flow fails held-out applicability or incurs greater total cost.

These are local paper identifiers to be reconciled with the canonical research registry. Thresholds, sample sizes, and statistical tests should be fixed before evaluation.

## 17. Related work and limitations

Relevant comparison families include multi-agent systems, contract-net protocols, actor models, service discovery, capability registries, publish-subscribe systems, typed tool interfaces, workflow engines, emergent communication, and automated planning. Many already implement parts of the proposed skeleton. DSMEI's research question concerns their integration with independent structural growth, non-isomorphic localization, qualified per-node echoes, and outcome-linked method learning. A systematic literature review and priority assessment remain outstanding.

Principal limitations include translation errors, false pruning, correlated evidence, strategic or unreliable responses, stale capability descriptions, communication overhead, recursive call amplification, and unsafe retention. The architecture does not guarantee convergence, truthful echoes, privacy, or superior performance. In some domains a fixed direct-call workflow will remain the appropriate solution.

## 18. Conclusion and research relay

Mountain-Echo is proposed as a conditional intelligence interaction primitive, not a universal replacement for communication protocols. Its central opportunity is to connect the discovery and activation of independently growing intelligence with verification, retention, and organizational method learning.

The intended progression is from isolated capabilities to qualified interaction, from interaction to reusable calling paths, and from verified paths to growing intelligence organizations. The next research step is to specify generalized structural calling drivers and validate when they are preferable to natural-language prompts.

### Related repository assets

- [DSMEI-005 — Generalized Calling-Echo and Recalling Architecture](DSMEI-005-Generalized-Calling-Echo-and-Recalling-Architecture.md)
- [DSMEI-016 — In-Situ Growth and Three-Site Intelligence Growth](DSMEI-016-In-Situ-Growth-and-Three-Site-Intelligence-Growth.md)
- [DSMEI-022 — Beyond Prompts](DSMEI-022-Beyond-Prompts-Generalized-Structural-Calling-Drivers.md)
- [SPEC-015-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation.md](../specs/SPEC-015-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation.md)
- [EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab.md](../examples/EX-017-Dynamic-Supply-Demand-Matching-and-Mutual-Mountain-Echo-Lab.md)
- [EX-018-Multi-System-Competition-Cooperation-and-Collective-Intelligence-Lab.md](../examples/EX-018-Multi-System-Competition-Cooperation-and-Collective-Intelligence-Lab.md)
- [EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md](../examples/EX-019-Growing-Cooperation-Methods-and-Collective-Learning-Lab.md)
- [Research hypotheses](../research/TESTABLE-HYPOTHESES.md)

Repository links and figures include planned forward references. This paper is a research design, not a report of completed experiments.
