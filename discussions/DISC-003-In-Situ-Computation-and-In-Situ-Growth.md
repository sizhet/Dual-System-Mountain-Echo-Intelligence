# DISC-003 — In-Situ Computation and In-Situ Growth

## From Data Locality to Intelligence Locality and Three-Site Intelligence Growth

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Author:** Sizhe Tan  
**Discussion date:** 2026-12-18  
**Version:** v0.1.0  
**Status:** Research discussion reconstruction; proposed architecture and unvalidated hypotheses.

## Abstract

The original Dual-System Mountain-Echo proposal contains an important architectural implication: independently growing intelligence systems need not transfer all their internal assets to a central intelligence system in order to cooperate. A qualified calling driver may activate local intelligence, and a qualified echo may return the necessary result, evidence, uncertainty, and residual. This suggests a transition from data locality toward intelligence locality. A second, distinct question concerns where the intelligence produced by interaction should be retained and evolved. We propose three logical growth sites: the calling system, the responding system, and the cross-system interaction structure. This discussion reconstructs the motivation, subsequent extensions, critical qualifications, and research consensus behind these proposals. It does not report measured performance or establish historical priority.

## 1. The Original Discussion Seed

The second major extension of the original DSMEI proposal was the observation that interaction through Mountain-Echo implicitly encourages both in-situ computation and in-situ intelligence growth. This observation was regarded as a potentially important adjustment to the direction of AI architecture research.

The original intuition was not that central computation should disappear. Rather, it was that a growing intelligence system should not automatically assume that all relevant intelligence must be collected at the location of the caller. A responding system may already possess the appropriate localization structures, domain methods, execution resources, and historical experience. Calling that intelligence may be more appropriate than reconstructing it elsewhere.

This document is a thematic English reconstruction of the research discussion, not a verbatim transcript. The formal architectural treatments are developed in [DSMEI-015](../papers/DSMEI-015-In-Situ-Computation-and-Intelligence-Locality.md) and [DSMEI-016](../papers/DSMEI-016-In-Situ-Growth-and-Three-Site-Intelligence-Growth.md).

## 2. A Minimal Structural Extension with a Larger Implication

In the single-system Mountain-Echo architecture, calling, echoing, grouping, and localization occur within an organized intelligence structure. DSMEI extends this arrangement by allowing both sides to possess independently organized and independently evolving intelligence.

System A may generate a seed from a task, a structural delta, a newly discovered pattern, or an unresolved residual. System B may organize its own knowledge through perspectives that are not isomorphic to those of A. The two systems need not share a complete internal representation. They need sufficient qualified alignment for the current interaction.

Once this independence is admitted, moving the entire internal structure of B to A is no longer the natural default. A calling driver can instead activate the relevant local capabilities of B. This is an architectural opportunity arising from Minimal Threshold Evolution (MTE), not a proof that distributed execution is always cheaper.

## 3. From Data Locality to Intelligence Locality

Data locality is a familiar engineering concern: moving computation closer to data can reduce unnecessary data movement. DSMEI proposes a broader functional perspective, called **Intelligence Locality**.

The relevant local assets may include:

- data, observations, and domain-specific evidence;
- differential trees and localization perspectives;
- qualified rules, algorithms, and method registries;
- historical interaction experience and counterexamples;
- execution resources, permissions, and control policies;
- residuals and locally evolving methods.

The best location for a responsibility is therefore not necessarily the location of the largest dataset. It may be the location where the appropriate combination of evidence, method, authority, and execution capability exists.

**Proposed principle: Move intelligence requests before moving intelligence assets, where qualified execution and lifecycle economy justify the choice.**

This principle is conditional. Small authorized datasets may be cheaper to transfer; centralized execution may simplify consistency and verification; specialized remote resources may be unavailable. Placement must remain a decision subject to evidence.

![Figure 013 — Centralized versus In-Situ Computation](../figures/Fig-013-Centralized-versus-In-Situ-Computation.png)

## 4. Intelligence Responsibility Allocation in Mountain-Echo

| Responsibility | Proposed default placement | Qualification concern |
|---|---|---|
| 33A: seed-to-driver generation | A | Preserve intent and hard constraints |
| CPTU: perspective translation | A, B, or authorized interaction layer | Semantic compatibility and disclosure |
| 33B: per-node response | B | Local applicability, evidence, execution authority |
| 33C: echo integration and recalling | A | Correlation, uncertainty, decision validity |
| Shared method qualification | Participating systems or independent verifier | Evidence independence and consent |

These are defaults, not fixed physical assignments. CPTU can be deployed on either side or split across systems. A verifier may be local, remote, or jointly operated, provided its evidence and authority are appropriate. The responding system need not expose its full differential tree or proprietary methods.

A qualified echo should carry enough information for the caller to assess the outcome: response status, relevant evidence or evidence references, applicability, uncertainty, cost, and residual. Silence must not be interpreted as negative evidence. Unknown, not understood, not authorized, and deferred responses require different handling.

## 5. Computation Locality Is Not Growth Locality

A computation can execute at B while the resulting learning belongs at A, at B, or at an authorized interaction structure. The two placement decisions must be separated.

For example, B may execute an inventory query. A may learn that its original request omitted a delivery constraint. B may learn that its local classification failed to distinguish dispatch time from arrival time. Both may benefit from a qualified mapping between their delivery perspectives. These are three different learning objects, even though they arose from one interaction.

A successful computation is not automatically a valid training example. A useful local observation is not automatically a transferable method. A transferable method is not automatically authorized for sharing.

The growth responsibility includes identifying what has been learned, verifying its scope, selecting a retention location, recording provenance and version, and monitoring later applicability.

## 6. Three-Site Intelligence Growth

We propose three logical sites of intelligence growth:

| Site | Representative growth objects |
|---|---|
| A — Calling system | Seed generation, calling-driver selection, echo integration, demand perspectives, recalling methods |
| B — Responding system | Local localization, response qualification, execution methods, local perspectives, response evidence |
| X — Cross-system interaction structure | Shared vocabulary, qualified perspective mappings, links, protocols, cooperation methods, organizational templates |

![Figure 014 — Three-Site Intelligence Growth](../figures/Fig-014-Three-Site-Intelligence-Growth.png)

Site X is a logical relationship structure, not necessarily a third server, a central database, or an independently owned agent. It may be represented by compatible local records, a jointly maintained registry, a governed service, or a combination of these. Some assets may remain private while only their authorized interfaces are shared.

The three-site model is intended to preserve the autonomy of the participating systems while making the intelligence generated through their interaction reusable.

## 7. Bottom-Up Illustration: Delivery Perspective Alignment

Consider a synthetic buyer A and supplier B. A requests a component that must arrive within two days. B organizes its products by stock status, dispatch lead time, carrier class, and destination coverage. A's arrival-time perspective is not directly equivalent to B's dispatch-time perspective.

A sends a typed calling driver containing the component requirements, destination region, arrival deadline, and a request for evidence. B uses its local catalog and shipping methods to evaluate the request. Suppose the item can be dispatched within one day but transit time is unknown. B returns a partial echo rather than a promise of arrival.

A localizes the residual to missing transit evidence and issues a narrower call. B may consult an authorized carrier estimate. If the estimate supports the deadline under specified conditions, A can qualify the result for the current decision. If it does not, A must retain the unresolved status or search elsewhere.

Possible growth at the three sites is distinct:

- A retains a qualified calling method that explicitly requests arrival evidence.
- B retains a local distinction between dispatch and arrival qualification, if not already represented.
- X retains an authorized mapping between the two perspectives, including its conditions, validity horizon, and evidence requirements.

The example is illustrative and uses no actual supplier data. A carrier estimate is not a guarantee, and a single successful transaction does not justify a universal mapping.

## 8. Local Growth First, Qualified Generalization Later

The discussion identified a useful growth policy: retain narrowly supported intelligence at its justified granularity before promoting it to a more general structure.

A new counterexample may justify a local branch in a differential tree without requiring a global model update. Repeated verified examples may later support a more general method or a candidate training dataset. A method qualified for one system may be transferred to another only after checking applicability, representation, permissions, and evidence.

This connects to Node CCC Intelligence Inheritance (NCII), particularly conditional and partial inheritance. Weak evidence may justify exploration or a bounded candidate, but not unrestricted activation. It also connects to MTE: make the smallest justified structural change, measure its effect, and preserve rollback.

MTE means **Minimal Threshold Evolution**. MET means **Method Evolution and Transfer**. They are related research directions, not interchangeable abbreviations.

## 9. Global Intelligence and In-Situ Intelligence Are Complementary

The proposal is not an argument against large language models, centralized training, or global coordination. A global model may be useful for interpreting unfamiliar intent, proposing methods, translating heterogeneous perspectives, or identifying patterns across authorized histories. Local structures may be better positioned to execute domain methods, inspect current evidence, and retain narrow corrections.

A useful research decomposition is:

**Global Intelligence + In-Situ Intelligence + Cross-System Interaction Intelligence.**

The terms identify functional responsibilities rather than mutually exclusive hardware categories. A local system may itself contain an ANN or LLM. A global model may run locally. A shared interaction service may use explicit differential trees. The placement and representation decisions are independent.

The online differential-tree and offline ANN architecture in [DSMEI-026](../papers/DSMEI-026-Online-Differential-Tree-Growth-and-Offline-ANN-Learning.md) provides one concrete research path: fast local growth and slower aggregate learning, with qualified bidirectional transfer.

## 10. Placement as a Method-Learning Object

Let a candidate placement policy p assign each responsibility to an authorized execution site. A conceptual lifecycle objective is:

```
J(p) = E[C_compute + C_transfer + C_coordination
         + C_verification + C_rework + C_maintenance]
```

All terms must be expressed in a common cost unit or evaluated as a multi-objective vector. The policy is admissible only if it satisfies task quality, latency, permission, privacy, and resource constraints. Uncertainty in the cost estimates should be recorded rather than hidden by a single score.

Placement learning can compare central execution, local execution, and hybrid execution using verified outcomes. The policy itself can become a secondary intelligence responsibility with method generation, execution, and verification. A change in data size, network latency, capability availability, or governance may invalidate a previously qualified placement.

The objective is a proposed evaluation framework, not an established optimization result.

## 11. Governance and Failure Boundaries

In-situ execution does not by itself guarantee privacy, security, or truthfulness. A calling driver can disclose sensitive intent; an echo can leak information; a local executor can be mistaken or strategically selective. Repeated queries may reveal information not disclosed by any single response.

A practical control plane must enforce authorization, purpose restrictions, resource budgets, provenance, retention policy, and revocation. It must distinguish a response score from truth or independent evidence. Where multiple echoes derive from the same source, their agreement must not be treated as independent confirmation.

Local growth also creates maintenance risks: inconsistent versions, duplicated methods, stale mappings, and excessive branching. Shared intelligence requires explicit agreement on ownership, permitted use, compatibility, expiration, and withdrawal. A higher-level organization cannot silently expand the permissions of its component systems.

## 12. Proposed MVP and Controlled Delta Experiments

A small laboratory can use two independently organized Python modules, separate local catalogs or method registries, a typed calling-echo interface, and a lightweight control plane. No distributed cloud infrastructure is required for the first experiment; logical separation is sufficient, while network costs can be measured later in a real distributed deployment.

Compare four policies on the same task set:

| Baseline | Execution and growth policy |
|---|---|
| B0 | Authorized centralized data and computation |
| B1 | In-situ execution without retained interaction learning |
| B2 | In-situ execution with qualified local retention |
| B3 | In-situ execution with local and authorized cross-system retention |

Use controlled changes in data volume, perspective mismatch, new constraints, network latency, repeated task frequency, and method availability. Record task success, false exclusion, bytes transferred, compute time, end-to-end latency, verification cost, maintenance cost, adaptation delay, and reuse benefit. Include negative results and cases where central execution wins.

Separate chronological training and evaluation histories; avoid using future outcomes to qualify earlier decisions. Compare equivalent permissions and task requirements. Use independent ground truth or a separately qualified verifier where feasible. Report uncertainty across repeated runs.

See the planned [EX-007](../examples/EX-007-Algorithm-Refactoring-and-Intelligence-Ready-Asset-Lab.md), [EX-008](../examples/EX-008-Interaction-Driven-Language-Growth-and-Semantic-Qualification-Lab.md), and [SPEC-013](../specs/SPEC-013-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths.md).

## 13. Testable Discussion Hypotheses

The following local identifiers are provisional and should be reconciled with the canonical research registry.

| ID | Hypothesis | Potential falsification |
|---|---|---|
| D3-H1 | Qualified in-situ execution reduces transfer cost for suitable data-intensive tasks at comparable quality. | Total cost or quality is worse than centralized execution. |
| D3-H2 | Local retention reduces adaptation delay for recurring narrow residuals. | Repeated tasks show no improvement after accounting for maintenance. |
| D3-H3 | Authorized cross-system mappings reduce repeated translation effort. | Mapping maintenance or error costs exceed reuse benefits. |
| D3-H4 | Adaptive placement outperforms a fixed policy on heterogeneous workloads. | Dispatch overhead offsets any gains on held-out workloads. |
| D3-H5 | Local-first qualification reduces harmful propagation of narrow corrections. | Error propagation is unchanged or worse at comparable adaptation speed. |

None of these hypotheses has been experimentally established by this discussion.

## 14. Critical Comparison and Open Residuals

The proposed architecture overlaps with distributed databases, predicate pushdown, federated query processing, edge computing, service-oriented systems, federated learning, and multi-agent coordination. These are important comparison families rather than technologies to be displaced. Formal literature review and benchmark selection remain necessary before asserting novelty or comparative superiority.

The distinctive research question proposed here is whether locality of computation, locality of method learning, and locality of cross-system intelligence retention can be jointly organized as explicit, learnable responsibilities.

Open residuals include how to estimate placement costs under uncertainty, verify remote execution, preserve privacy during repeated calls, reconcile incompatible local updates, identify transferable intelligence, allocate ownership, and prevent unnecessary proliferation of shared structures.

## 15. Integrated Research Consensus

The discussion reached the following architectural consensus, subject to future validation:

1. Independent intelligence systems can cooperate without complete centralization of their internal assets.
2. Computation locality and growth locality should be treated as separate placement problems.
3. Local intelligence, global intelligence, and cross-system interaction intelligence can complement one another.
4. Interaction may produce reusable intelligence at multiple logical sites.
5. Placement, retention, and qualified generalization can themselves become method-learning responsibilities.

A concise formulation is:

> Compute where qualified; retain where justified; generalize where verified; share where authorized.

The long-term objective is not merely to distribute existing computation. It is to investigate how independently growing intelligence structures can cooperate, retain their qualified experience, and progressively improve their organization without requiring unnecessary centralization.

## 16. Research Relay and Related Assets

- [DISC-001 — Original Dual-System Mountain-Echo Proposal](DISC-001-Original-Dual-System-Mountain-Echo-Proposal.md)
- [DISC-002 — From Algorithm Solos to Intelligence Symphonies](DISC-002-From-Algorithm-Solos-to-Intelligence-Symphonies.md)
- [DISC-004 — Did Human Language Grow through Mountain-Echo?](DISC-004-Did-Human-Language-Grow-through-Mountain-Echo.md)
- [DSMEI-025 — Growing Interaction Protocols and Shared Intelligence](../papers/DSMEI-025-Growing-Interaction-Protocols-and-Shared-Intelligence.md)
- [SPEC-014-Growing-Interaction-Protocol-and-Intelligence-Interoperability.md](../specs/SPEC-014-Growing-Interaction-Protocol-and-Intelligence-Interoperability.md)
- [EXT-007-Algorithm-Refactoring-and-Growing-Intelligence-Ready-Assets.md](../extensions/EXT-007-Algorithm-Refactoring-and-Growing-Intelligence-Ready-Assets.md)
- [Flow Intelligence Units](https://github.com/sizhet/Flow-Intelligence-Units)
- [Node CCC Intelligence Inheritance](https://github.com/sizhet/Node-CCC-Intelligence-Inheritance)
- [Residual and Directional Intelligence](https://github.com/sizhet/Residual-and-Directional-Intelligence)
- [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer)

Figure paths and repository cross-references are planned integration references; their availability and consistency must be checked before release. The next discussion explores interaction-driven language emergence as a biomimetic hypothesis, not an established account of human language origins.
