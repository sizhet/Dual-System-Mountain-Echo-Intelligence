# DSMEI-003 — Independent Growing Intelligence Systems

*Structural Autonomy, Non-Isomorphic Localization, and Qualified Cross-System Cooperation*

**Research series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Date:** 2026-12-18  
**Status:** Proposed research architecture and testable hypotheses; not an experimentally validated system.

## Abstract

Dual-System Mountain-Echo Intelligence treats both ends of an interaction as independently organized and potentially growing intelligence systems. Each system may possess its own subjects, localization perspectives, differential trees, domain algorithms, historical experience, and control policies. Cooperation need not require global structural isomorphism or centralized ownership of these assets. Instead, qualified calling drivers, cross-system perspective translation, local execution, and evidence-bearing echoes can establish task-specific alignment. This paper specifies a conceptual model of structural autonomy, distinguishes independence from isolation, and proposes three sites of intelligence growth: the caller, the responder, and the interaction relationship. It further describes how existing algorithms can enter this architecture through minimal necessary refactoring, how local changes can be absorbed without mandatory global reconstruction, and how explicit differential-tree dispatch and offline learned translation can cooperate. The proposed advantages are conditional and require controlled comparison with centralized and federated alternatives.

**Keywords:** structural intelligence, independent growth, non-isomorphic perspectives, Mountain-Echo, in-situ intelligence, differential trees, method learning, MTE, cross-system localization.

## 1. Research motivation

A conventional search architecture frequently treats one side as a query producer and the other as a searchable collection. This abstraction is useful, but it does not fully describe interactions between two organizations, two professional intelligence units, or two independently evolving software systems. Both sides may discover new subjects, refine their own classifications, generate methods, and initiate interactions.

DSMEI makes the independence of both sides explicit. A supplier can call toward a demand system just as a buyer can call toward a supply system. A verification Brain Unit can initiate a request for a new method just as a method-generation unit can request verification. Caller and responder are interaction roles, not permanent system identities.

The research question is whether this relatively small architectural change can preserve existing intelligence while opening a path toward growing cooperation. This is a candidate instance of **Minimal Threshold Evolution (MTE)**. MTE must not be confused with **Method Evolution and Transfer (MET)**, which concerns the evolution and transfer of methods.

## 2. Structural independence is not isolation

An independent system has authority over a defined portion of its representation, computation, retention, and evolution. It need not be physically separate, independently owned, or free from all shared standards. Two Brain Units in the same process may be structurally independent; two remote services using identical schemas may not be independent in their evolution policies.

| Dimension | Proposed meaning |
|---|---|
| Representational autonomy | Local perspectives and subject descriptions can differ. |
| Computational autonomy | Local methods can execute under local qualification rules. |
| Evolutionary autonomy | Local structures and methods can change without mandatory simultaneous changes elsewhere. |
| Governance autonomy | Access, retention, disclosure, and resource policies remain explicit. |
| Interaction compatibility | Qualified interfaces permit cooperation despite local differences. |

Independence is therefore a design property with degrees, not a binary assertion of complete autonomy. Shared schemas, common infrastructure, and coordinated releases remain legitimate where they reduce cost or improve safety.

![Independent non-isomorphic localization structures](../figures/Fig-003-Independent-Non-Isomorphic-Localization-Structures.png)

*Figure 3 (planned): Two independent systems maintain local structures while exposing qualified interaction interfaces.*

## 3. A reference model of an intelligence system

For research purposes, define a system at time t as:

```text
S_i(t) = (X_i, P_i, T_i, M_i, H_i, C_i, I_i)_t
```

| Component | Responsibility |
|---|---|
| X | Subjects and locally available evidence |
| P | Registered localization perspectives and their semantics |
| T | Differential trees or alternative localization structures |
| M | Domain algorithms, callable methods, and method candidates |
| H | Qualified historical experience, counterexamples, and residuals |
| C | Control Plane: permissions, budgets, qualification, and lifecycle |
| I | Versioned calling, echo, and execution interfaces |

This tuple is a conceptual contract rather than a mandatory storage layout. A relational database, an ANN service, a conventional search index, or a human-assisted workflow may implement portions of it. The architecture does not require every local algorithm to become a differential tree.

A system is growing when qualified evidence can change one or more components under its lifecycle policy. Merely appending records is data growth; changing a reusable localization or execution capability is a stronger form of intelligence growth. The distinction should be evaluated through measurable changes in future task performance.

## 4. Perspectives as local computational commitments

A perspective is not merely a label. It identifies a way of organizing, comparing, qualifying, or localizing subjects for a purpose. A useful perspective declaration includes a subject type, relevant attributes or relations, comparison semantics, units, granularity, applicability conditions, and available methods.

A differential tree can organize distinctions under such a perspective. Different perspectives may organize the same subject population differently. A subject may therefore participate in several local trees without requiring those trees to share a single hierarchy.

Consider a buyer system that organizes requirements by work scenario, portability, and budget. A supplier system may organize products by hardware family, mass, battery test conditions, stock, and price. Both systems describe related objects, but their localization commitments differ. A work scenario is not identical to a hardware family; portability is not necessarily reducible to mass alone.

The architectural objective is to preserve these useful distinctions rather than flatten them prematurely into a universal taxonomy.

## 5. Non-isomorphism and qualified local alignment

Let P_A and P_B denote the perspective registries of systems A and B. DSMEI does not assume a bijection between them. A source perspective may map to several target perspectives, several source conditions may jointly qualify one target perspective, and some requests may have no supported translation.

Define a directional, context-dependent translation contract:

```text
Translate(A_driver, B_registry_version, context)
  -> candidate_local_drivers, qualification, evidence, residual
```

A candidate local driver identifies a target perspective, executable constraints, granularity, and any uncertainty relevant to localization. The translation is partial and may be one-to-many. A reverse translation is a separate responsibility; it cannot generally be obtained by inverting the forward mapping.

Qualified alignment is sufficient when the translated drivers preserve the task's essential constraints and support a valid downstream decision. Global equivalence of the internal representations is unnecessary for this objective. However, a common unit convention, identity mapping, or shared protocol may be necessary for particular tasks.

The Cross-System Perspective Translation Unit (CPTU) is proposed as an independently learnable secondary intelligence structure. Its detailed architecture belongs to [DSMEI-007](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md).

## 6. The interaction contract

A minimal interaction can be expressed as the following sequence:

```text
A: local seed -> qualified calling driver
A/B/interface: perspective translation -> candidate local drivers
B: local dispatch -> localization -> response qualification
B: evidence-bearing echoes -> A
A: integration -> decision, residual, or adaptive recalling
A and B: independently qualified retention and growth
```

The calling driver may carry natural language, CCC, Delta, Residual, method references, constraints, or combinations of structured objects. A prompt is one possible representation, not the definition of a calling driver.

The responder determines which local methods are permitted and appropriate. It can return a qualified result, a qualified negative result, an unknown result, an unsupported interpretation, a permission denial, or a deferred response. Silence and missing evidence must not be treated as proof of absence.

The caller evaluates the returned evidence against its own objective. A responder's confidence in local execution does not automatically establish the caller's confidence in the overall decision. A further calling round may change the perspective, granularity, or permitted budget.

## 7. In-situ computing and intelligence locality

The proposed default is to move qualified intelligence requests before moving intelligence assets, where doing so is appropriate. A responder can use local indexes, methods, and historical evidence without exporting its complete internal structure. It may return a compact qualified echo and references to evidence instead of an entire data collection.

This extends the familiar engineering idea of data locality toward intelligence locality: place a computational responsibility where the required representation, methods, evidence, and permissions are available at acceptable cost.

The default is conditional. Remote invocation may be slower than local replication; repeated calls may justify caching; global optimization may require joint computation. Privacy is not guaranteed merely by keeping raw data local, because echoes can disclose sensitive information. Access control, disclosure limits, and auditing remain necessary.

The decision should compare communication, computation, translation, verification, and maintenance costs rather than treating in-situ execution as universally superior.

## 8. Three sites of intelligence growth

Repeated interaction may produce reusable intelligence in three distinct locations.

![Three-site intelligence growth](../figures/Fig-014-Three-Site-Intelligence-Growth.png)

*Figure 14 (planned): Local growth in A and B and qualified growth of their interaction relationship.*

| Site | Candidate growth assets | Qualification |
|---|---|---|
| A | Better seed generation, calling methods, echo integration, demand distinctions | Improvement against A's task objectives |
| B | New localization branches, response methods, evidence qualification | Local correctness and applicability |
| A–B | Perspective mappings, protocol conventions, qualified links, reusable cooperation methods | Evidence of cross-system utility and permitted retention |

The third site is a logical relationship structure, not necessarily a third centralized database. Its assets may be replicated, distributed, privately retained, or jointly governed. A mapping learned by A may remain private; a protocol convention may require agreement by both sides.

Interaction history is not automatically a qualified intelligence asset. Retention should distinguish observations, candidate methods, verified methods, and obsolete or revoked assets. Shared retention must respect ownership and consent constraints.

## 9. Local evolution and compatibility boundaries

Suppose B adds a new battery-testing perspective while A continues to use its existing travel-work perspective. A full reconstruction of A should not be required merely because B has grown. A versioned interface can advertise the new capability, and the translation layer can acquire a new candidate mapping.

A proposed local evolution procedure is:

1. Detect a local Delta or unresolved Residual.
2. Propose a new distinction, mapping, or method.
3. Validate it within its declared applicability region.
4. Register a versioned candidate or qualified asset.
5. Identify affected interaction contracts and invalidate stale mappings where necessary.
6. Run targeted regression tests and retain rollback references.

This is a design goal of bounded change propagation, not a guarantee that changes never affect other systems. Changes to units, identity semantics, or hard constraints may require coordinated migration. A compatibility contract must distinguish additive changes from breaking changes.

## 10. Explicit and implicit translation intelligence

Independently growing systems create a continuing translation problem. Small-data regions, newly introduced perspectives, and rare cases may benefit from explicit differential-tree localization and dispatch of qualified translation methods. Historical interactions can subsequently provide training material for ANN or Transformer models.

A proposed hybrid lifecycle is:

```text
Local evidence -> explicit mapping candidate -> verification
               -> qualified tree branch -> online dispatch
               -> permitted historical training set
               -> offline ANN/Transformer training
               -> held-out and downstream verification
               -> versioned model deployment
               -> new residuals and candidate explicit mappings
```

The Control Plane selects methods according to coverage, uncertainty, cost, version compatibility, and consequences of error, rather than sample count alone. An exact qualified mapping may remain preferable even in a large-data region. A learned model may propose useful mappings that still require explicit verification.

Training records should include downstream outcomes and rejected alternatives where available. Historical selection bias and incomplete feedback can otherwise reinforce earlier mapping errors. No unqualified model prediction should silently override a hard constraint.

## 11. Existing algorithms as local intelligence assets

Structural autonomy is also an inheritance mechanism. Existing search, recommendation, optimization, database, and control algorithms may remain inside their local systems. DSMEI proposes exposing their capabilities through minimal necessary adapters rather than replacing their internal mathematics.

An adapter should declare inputs, outputs, applicability, failure states, cost estimates, evidence, and version information to the extent needed by the interaction. A black-box algorithm can participate even when its internal logic is unavailable, provided its contract and observed behavior can be qualified adequately for the intended task.

For example, a supplier may retain an inverted index for initial retrieval, a ranking model for ordering, and a stock service for availability qualification. The calling system need not know how these algorithms are internally implemented. Their orchestration may evolve independently as long as the external interaction contract remains valid.

This is the transition from isolated algorithmic solos toward a coordinated intelligence symphony. The metaphor describes a research objective, not an assertion that orchestration necessarily improves every standalone algorithm.

## 12. Bottom-up example: travel-work requirements

The following synthetic example illustrates the architecture. All records and thresholds are invented for demonstration; they are not product recommendations or measured results.

System A maintains a travel-work requirement with hard constraints of mass at most 1.5 kg and price at most 1,000 units of a common currency. It prefers battery endurance of at least eight hours under a declared workload. System B has separate perspectives for mass, price, battery testing, and stock.

| Subject | Mass (kg) | Price | Battery evidence | Stock |
|---|---:|---:|---|---|
| B1 | 1.3 | 900 | 9 h, comparable workload | Available |
| B2 | 1.4 | 850 | 10 h, workload unknown | Available |
| B3 | 1.7 | 700 | 11 h, comparable workload | Available |
| B4 | 1.2 | 1100 | 9 h, comparable workload | Available |

A qualified translation maps the two hard constraints to B's mass and price perspectives. B3 and B4 can be excluded under those constraints. B1 qualifies for the battery preference; B2 remains uncertain because its test conditions are not established. The appropriate echo distinguishes these cases rather than treating missing comparability as a failed battery test.

A can recall B with a narrower request for B2's test conditions. B may subsequently add a workload qualification branch to its battery perspective. A may retain a better calling method that explicitly requests workload metadata. The A–B relationship may retain a versioned convention for comparable battery evidence.

The example illustrates all three growth sites without requiring A to adopt B's complete product taxonomy or B to adopt A's entire demand hierarchy.

## 13. Brain Units and recursive composition

The same contract can be applied to AI Brain Units or Agents. One unit may organize problems by residual type; another may organize methods by applicability conditions; a third may organize execution evidence by verification procedure. Their perspectives need not be identical.

A successful interaction path may be retained as a reusable method or Flow Intelligence Unit (FIU), subject to verification. Known and qualified paths should ordinarily use direct invocation; Mountain-Echo discovery is useful when the appropriate recipient, method, or path is uncertain. This distinction prevents unnecessary repeated exploration.

A composite organization may expose its own calling and echo interface and participate as a higher-granularity system. Recursive composition is a research extension, requiring explicit budgets, cycle detection, responsibility boundaries, and rollback. Independence at one level does not imply unlimited autonomy at every level.

## 14. Failure modes and safeguards

| Failure mode | Proposed safeguard |
|---|---|
| Incorrect translation excludes a valid candidate | High-recall candidate generation, uncertainty reporting, adaptive recalling |
| Local schema drift invalidates mappings | Version checks, compatibility tests, targeted invalidation |
| Strategic or misleading echoes | Provenance, independent verification, separation of confidence and truth |
| Excessive calling fan-out | Qualified routing, budgets, stopping rules, direct-path reuse |
| Conflicting local objectives | Explicit objectives and negotiation constraints; no assumed shared utility |
| Unsafe or unauthorized retention | Permission checks, retention policies, revocation and audit |
| Over-fragmented local structures | Measure maintenance overhead; merge or share structures when justified |
| Recursive error propagation | Traceable dependencies, validation gates, bounded recursion |

Structural independence can increase integration and maintenance costs. It may be unnecessary for stable, homogeneous systems with a single owner and a simple task. The proposed architecture should earn its complexity through measured benefits.

## 15. Testable hypotheses and validation design

The following hypotheses are proposed, not established findings.

| ID | Hypothesis | Primary comparison |
|---|---|---|
| DSMEI-003-H1 | Task-specific alignment can preserve decision quality without global schema unification. | Partial translation versus unified schema and exhaustive reference |
| DSMEI-003-H2 | Versioned local growth can reduce the scope of required updates after additive perspective changes. | Independent versus synchronized schema evolution |
| DSMEI-003-H3 | In-situ execution can reduce transferred bytes at comparable task quality in suitable workloads. | Remote local execution versus centralized data movement |
| DSMEI-003-H4 | Three-site retention can improve future interaction efficiency beyond retaining only final results. | Result-only versus local and relationship method retention |
| DSMEI-003-H5 | Hybrid translation can improve adaptation under perspective drift at a controlled total cost. | Rules, tree-only, ANN-only, and hybrid translation |

Use synthetic systems with independently constructed perspectives and an exhaustive ground-truth evaluator. Vary perspective overlap, sample size, change frequency, communication latency, and error cost. Include a homogeneous control condition where independence may offer little benefit. Split training and evaluation by time and, where relevant, by unseen perspective combinations to avoid leakage.

Measure end-to-end precision and recall, hard-constraint violations, unresolved residuals, transferred bytes, visited nodes, translation latency, maintenance effort, and recovery time after changes. Report uncertainty across repeated runs and account for training, verification, and adapter costs. Compare systems at matched quality or matched budget rather than relying on isolated latency measurements.

## 16. Research boundaries and open questions

The proposed framework overlaps with federated information retrieval, distributed systems, ontology alignment, service discovery, multi-agent coordination, and workflow orchestration. These are relevant baseline families, not a verified claim of novelty over their literature. A detailed literature review is planned in the research directory.

Open questions include how much perspective metadata a system should expose; how translation responsibility should be allocated between caller and responder; how local methods can be verified without revealing proprietary internals; how shared mappings should be governed; and when a growing relationship deserves its own intelligence unit. Another important question is whether local autonomy and shared learning can coexist without accumulating excessive duplication or incompatible conventions.

## 17. Conclusion

DSMEI proposes that both ends of Mountain-Echo be treated as independently organized, potentially growing intelligence systems. Their cooperation is based on qualified local alignment rather than mandatory global structural identity. This creates an architectural opportunity to preserve existing algorithms, execute intelligence in situ, and retain reusable growth assets at the caller, responder, and relationship levels.

The central design principle is **independent growth with qualified interaction**. It does not reject common standards or centralized computation; it makes their adoption a qualified engineering decision. The proposed comparative advantages remain subject to controlled experiments.

## Related repository assets

The following relative links are planned repository assets; their presence and implementation status must be checked before release.

- [DSMEI-001 — Foundational paper](DSMEI-001-Dual-System-Mountain-Echo-Intelligence.md)
- [DSMEI-002 — From single-system search to cross-system interaction](DSMEI-002-From-Single-System-Search-to-Cross-System-Interaction.md)
- [DSMEI-007 — Perspective translation](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md)
- [DSMEI-015 — In-situ computation](DSMEI-015-In-Situ-Computation-and-Intelligence-Locality.md)
- [DSMEI-016 — Three-site intelligence growth](DSMEI-016-In-Situ-Growth-and-Three-Site-Intelligence-Growth.md)
- [SPEC-002 — Independent system and subject model](../specs/SPEC-002-Independent-System-and-Subject-Model.md)
- [EX-003 — Non-isomorphic localization perspectives](../examples/EX-003-Non-Isomorphic-Localization-Perspectives.md)
- [EX-008 — Three-site growth laboratory](../examples/EX-008-Three-Site-Intelligence-Growth-Laboratory.md)
- [Claims and evidence](../research/CLAIMS-AND-EVIDENCE.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

---

*DSMEI Research Relay Papers — v0.1.0. Open to implementation, criticism, controlled experiments, and further research relay.*
