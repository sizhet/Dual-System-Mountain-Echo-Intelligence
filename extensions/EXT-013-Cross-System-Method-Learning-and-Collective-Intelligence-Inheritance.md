# EXT-013 — Cross-System Method Learning and Collective Intelligence Inheritance

**Research program:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Status:** Research extension / proposed architecture / executable synthetic illustration  
**Version:** v0.1.0

## 1. Abstract

Cross-system interaction can consume existing intelligence or produce new intelligence. This extension investigates the second possibility: retaining qualified cooperation methods beyond the lifetime of the organization that discovered them. Independent systems may learn local methods, jointly qualify cooperation paths, and transfer selected intelligence to successor organizations without transferring their entire internal assets. The proposed architecture combines caller-side perspective mapping, Method Evolution and Transfer (MET), Node CCC Intelligence Inheritance (NCII), Flow Intelligence Units (FIU), and dependency-aware governance. Collective intelligence inheritance is treated as conditional reuse, not automatic validity or unrestricted ownership transfer. A synthetic executable illustration demonstrates lineage-independent invalidation, scoped reuse, and qualification gates. No empirical superiority or autonomous method discovery is claimed.

## 2. From collective execution to collective production

A successful task is an outcome, not necessarily a reusable method. A reusable method requires an explicit responsibility, applicability conditions, an executable representation or reference, verification evidence, and authority. A cooperation episode may yield three different products: a task result, local improvements for individual participants, and a shared cooperation method. These products have different owners, dependencies, and retention requirements.

The proposed progression is individual method learning → cooperation method learning → collective intelligence production → intergenerational intelligence inheritance. These are distinguishable responsibilities rather than mandatory chronological stages. A one-off cooperation may be valuable without producing any reusable asset. A successor organization may reuse a qualified method without repeating its original discovery process.

## 3. Three-site learning and ownership

| Site | Learning responsibility | Retained asset |
|---|---|---|
| Caller A | Partner localization, perspective translation, calling drivers | Qualified partner mapping |
| Responder B | Local dispatch, execution and response qualification | Local method and index |
| Shared site X_AB | Cooperation semantics, calling paths and joint qualification | Authorized cooperation contract or FIU |
| Independent verification site | Discriminating tests and regression evidence | Versioned qualification record |

Shared sites are logical cooperation scopes, not necessarily centralized infrastructure. The responder publishes a qualified capability projection; the caller learns how to use it; both sides verify the interaction. Delegating translation computation does not transfer task-level responsibility. Neither participation nor execution implies permission to retain, train on, disclose, or transfer another participant's intelligence.

## 4. Method learning as an independent responsibility

MET separates method generation, execution and verification. A generator proposes a candidate from seeds, deltas, residuals and qualified histories. An executor runs it within an isolated authorized scope. A verifier compares outcomes with independently specified contracts and evidence. Role separation is useful but does not itself establish statistical independence: common training data and evidence roots must be recorded.

A failed cooperation should produce a typed residual rather than an automatically retained method. Possible residuals include missing capability, semantic mismatch, resource contention, invalid evidence, authorization failure and incorrect composition. Different residuals require different interventions. MTE (Minimal Threshold Evolution) motivates the smallest justified intervention that resolves the diagnosed gap; it does not guarantee global optimality.

## 5. Collective method asset contract

Represent a candidate collective method as M = (id, version, responsibility, applicability, implementation, evidence, dependencies, lineage, governance). A registry record should additionally expose lifecycle state, qualification scope, resource requirements, evidence roots, provenance, permitted operations, expiration and recovery policy. A method reference is not proof that the referenced implementation is available or authorized.

The shared registry should distinguish candidate, isolated, qualified, active, suspended and retired states. Qualification is scoped to a contract and version. Activation requires current dependencies, execution authority and justified operational benefit. Retention and transfer require separate grants. Unknown authority is not permission. Registry synchronization must not silently widen the scope of a grant.

## 6. Mother–child methods and conditional inheritance

A mother method records an established cooperation arrangement. A child may reuse its stable submethods while changing one participant, perspective, resource policy or calling path. Lineage records historical derivation; executable dependencies record what must remain valid at runtime. A child need not depend on every component of its mother. Conversely, unrelated lineages may share a critical dependency.

For each inherited component distinguish full inheritance within an unchanged qualified scope, partial inheritance of a reusable component, conditional inheritance requiring additional evidence, and rejected inheritance. Weak evidence may prioritize a candidate or motivate a probe; it must not satisfy a mandatory qualification gate by itself. A new organization must verify the compatibility of subject semantics, versions, authority, resources and composition before activation.

## 7. From temporary organization to reusable FIU

A temporary calling path becomes a candidate cooperation method when its responsibility and applicability can be articulated. A qualified path may be encapsulated as a candidate FIU with typed input/output, internal responsibility allocation, resource envelope, failure semantics and verification contract. FIU encapsulation does not automatically qualify the composite. Member, edge and composite qualification remain distinct.

A successor organization can call the FIU through a capability projection without receiving private implementation details. Nested FIUs must expose sufficient resource and dependency information to detect hidden contention. Delegation must be bounded; authority is not transitive by default. Cycles, budget exhaustion and unavailable participants require explicit termination or residual handling.

## 8. Dependency-aware inheritance and evolution

Use an Intelligence Dependency Graph (IDG) with directed edges from prerequisites to dependent assets. A semantic delta invalidates affected descendants until requalification. An observation update may instead invalidate only cached results, depending on the contract. Revocation must block subsequent execution even when a cached method remains technically correct. Historical evidence may be retained only under applicable retention rules.

Lineage is a separate graph. Do not propagate invalidation merely because one method descends from another. A shared analysis contract change may affect both mother and child; a public verification contract change may affect only the mother if the child uses a different verifier. In distributed implementations, version checks and authorization checks need race-aware enforcement at execution time; a local graph traversal is not a distributed consistency protocol.

## 9. Collective learning economy

For N comparable future tasks, let d be discovery-plus-execution cost per task, h retained-method lookup, validation and execution cost per task, B initial construction and qualification cost, and M incremental maintenance, migration and recovery cost. The modeled benefit is N(d-h)-B-M. Reuse is economically justified only when this quantity is positive and all noncompensatory gates pass. Costs must include failed candidates and requalification, not just successful execution. If the baseline is already invalid, economic deferral cannot justify continuing it.

Compare against conventional workflow registries, versioned caches, service discovery and dependency-aware build systems. These can already provide substantial reuse benefits. DSMEI's research question is whether residual-driven discovery and cross-system method production improve qualified coverage or lifecycle cost beyond equally capable baselines.

## 10. Executable synthetic illustration

The example uses a shared analysis contract, a public verification contract and a restricted verification contract. A mother path serves public tasks; a child path serves restricted tasks. The child inherits the analysis component, not the public verification dependency. The candidate paths and grants are manually specified. This example checks governance and dependency mechanics, not autonomous learning.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Method:
    name: str
    scope: str
    deps: tuple
    parent: str | None = None

versions = {'analysis': 1, 'public_verify': 1, 'restricted_verify': 1}
mother = Method('mother', 'public', ('analysis', 'public_verify'))
child = Method('child', 'restricted', ('analysis', 'restricted_verify'), 'mother')
methods = {m.name: m for m in (mother, child)}
stamps = {m.name: {d: versions[d] for d in m.deps} for m in methods.values()}
grants = {m.name: {'execute', 'retain'} for m in methods.values()}
active = set(methods)

def eligible(m, scope):
    return (m.name in active and m.scope == scope
            and 'execute' in grants[m.name]
            and all(stamps[m.name][d] == versions[d] for d in m.deps))

def dispatch(scope):
    return [m.name for m in methods.values() if eligible(m, scope)]

def affected(delta):
    return {m.name for m in methods.values() if delta in m.deps}

assert dispatch('public') == ['mother']
assert dispatch('restricted') == ['child']
assert affected('public_verify') == {'mother'}
assert affected('analysis') == {'mother', 'child'}
versions['public_verify'] += 1
assert dispatch('public') == []
assert dispatch('restricted') == ['child']
# Simulated external requalification; not autonomous verification.
stamps['mother']['public_verify'] = versions['public_verify']
assert dispatch('public') == ['mother']
grants['child'].remove('execute')
assert dispatch('restricted') == []
assert 'retain' in grants['child'] and 'transfer' not in grants['child']
versions['analysis'] += 1
assert dispatch('public') == []
assert dispatch('restricted') == []

def benefit(n, d=10, h=6, fixed=28):
    return n*(d-h)-fixed

assert benefit(7) == 0 and benefit(8) == 4
assert benefit(10) == 12 and benefit(2) == -20
print('Public delta affects:', sorted(affected('public_verify')))
print('Shared delta affects:', sorted(affected('analysis')))
print('Break-even uses: 7; strictly positive from 8')
print('EXT-013: all assertions passed')
```

The reference program requires Python 3.10 or newer and only the standard library. Its stamps model qualification results; changing a stamp is explicitly a simulated external requalification. It does not implement a verifier, actual access control, network calls, persistent registry or transitive graph traversal. The dependency sets are direct prerequisites in this small fixture.

## 11. Evidence and qualification boundaries

The executable assertions establish only behavior of the stated fixture. They do not establish correctness for arbitrary organizations, autonomous method generation, successful cross-domain transfer, or measured economic superiority. The cost units are hypothetical. The example deliberately avoids equating method agreement with independent evidence. Future experiments should record root provenance, held-out task families, candidate failures, validation budgets and uncertainty. Distillation from a shared source must not be counted as independent corroboration.

## 12. Testable research hypotheses

| ID | Hypothesis | Strong baseline | Falsification criterion |
|---|---|---|---|
| H1 | Retained cooperation methods reduce repeated discovery cost | Versioned workflow registry | No lifecycle savings at equal coverage and correctness |
| H2 | Conditional inheritance improves adaptation efficiency | Modular component reuse | Equal or worse adaptation cost under matched tests |
| H3 | Dependency-aware evolution limits unnecessary requalification | Incremental dependency engine | Missed invalidations or no improvement over baseline |
| H4 | Residual-driven method generation improves qualified yield | Budget-matched search and human templates | No improvement in held-out qualified yield |
| H5 | Scoped shared retention improves successor organization performance | Conventional service catalog | No transfer benefit after qualification and maintenance costs |
| H6 | Explicit–implicit cooperation improves method production | Explicit-only and learned-only systems | No improvement under equal evidence and compute budgets |

Pre-register metrics, resource budgets and failure thresholds. Report negative results and coverage gaps, not only successful transfers. Evaluate authorization violations separately as mandatory failures rather than compensatory score penalties.

## 13. MVP validation roadmap

Phase 1: implement two independent read-only processes with versioned IHP, qualified drivers and echo contracts. Record local and shared outcomes separately. Phase 2: implement a persistent method registry, explicit lineage and IDG, revocation checks, and replayable qualification records. Phase 3: introduce a third system, candidate path generation and held-out successor tasks; compare with conventional registry reuse. Phase 4: introduce learned proposal ranking and bidirectional distillation, independent qualification, recursive FIU composition and distributed resource reservation. Each phase requires regression and failure-injection tests before advancing.

## 14. Cross-repository research interfaces

DSMEI owns qualified cross-system interaction and cooperation discovery. MET owns generation–execution–verification separation. NCII supplies conditional inheritance and weak-evidence research. FIU supplies recursive flow encapsulation. SISL supplies responsibility separation and dependency-aware secondary structures. EFI investigates open-ended intelligence evolution. BUSI investigates partner intelligence, collective learning and growing organizations. These interfaces are proposed research responsibilities, not claims that all implementations already exist. Keep one primary research home for each extension and use qualified cross-references rather than duplicating entire research programs.

## 15. Open residuals and relay directions

How can a system distinguish a reusable cooperation method from an accidental success? How can independent organizations qualify inherited intelligence without disclosing protected assets? How should shared ownership, withdrawal, retention and model training rights be represented? How can distributed revocation remain effective during concurrent execution? How can a successor discover missing assumptions in a mother method? How can learned proposals improve discovery without reinforcing shared evidence errors? How can organizations retire obsolete methods while preserving legitimate historical provenance? These questions remain open and should motivate independent relay experiments.

## 16. General engineering principle and conclusion

**Learn from qualified cooperation; retain only authorized intelligence; inherit conditionally; requalify changed responsibilities; evolve executable dependencies rather than lineage alone.**

Collective intelligence production is not merely the aggregation of individual answers. It includes the production of reusable cooperation methods, responsibility allocations and organizational knowledge. A temporary organization may dissolve while its authorized, qualified methods remain available to successors. This creates a possible pathway from repeated collective execution to cumulative collective learning. The architecture is a research proposal whose value must be established through controlled comparisons, explicit governance and reproducible experiments.
