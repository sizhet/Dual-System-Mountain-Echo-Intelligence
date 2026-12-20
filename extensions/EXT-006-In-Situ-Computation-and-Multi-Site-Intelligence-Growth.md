# EXT-006 — In-Situ Computation and Multi-Site Intelligence Growth

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed research extension with a finite synthetic executable illustration; not a validated distributed learning architecture.

## 1. Research motivation

An independent intelligence system accumulates domain-specific representations, methods, evidence and operational constraints. Moving all these assets to another system merely to answer a question can be unnecessary, expensive or prohibited. Mountain-Echo offers an alternative: localize the relevant intelligence, activate it through a qualified calling driver, and return a qualified echo rather than an entire internal representation.

The deeper research opportunity is to apply the same localization principle to intelligence production. Interaction creates experience at multiple sites. The caller learns how to use a partner; the responder learns how to execute its local responsibility; participants may jointly qualify a reusable cooperation method. These are distinct learning objects. They need not be stored, trained or executed at the same physical location.

The proposed principle is **Compute Where Qualified, Grow Where Responsible, Generalize Where Verified, Share Where Authorized.** It is a conditional engineering principle, not a requirement to decentralize every computation.

## 2. Four independent placement decisions

| Responsibility | Placement question | Qualification criterion |
|---|---|---|
| Computation | Where should a particular operation execute? | Semantic applicability, resources, permission and cost |
| Learning | Where can experience produce a useful candidate method? | Evidence access, learning responsibility and validation feasibility |
| Retention | Who should maintain the resulting asset? | Ownership, retention permission, dependencies and expected reuse |
| Generalization | Where else can the asset be applied? | Independent target-scope qualification and transfer permission |

Physical deployment is separate from logical responsibility. A caller may delegate translation execution to a service without surrendering responsibility for selecting the task-level perspective. A shared method may be physically hosted by one participant while remaining governed by a multi-party contract. Neither physical possession nor successful execution establishes a right to train on or redistribute an asset.

## 3. From three sites to multiple sites

Let S = {S_1, ..., S_n} denote independent systems. Each system owns a versioned local intelligence state I_i, local evidence E_i, a capability projection H_i (Intelligence Handshaking Profile), and governance constraints K_i. For an authorized participant group G, X_G denotes a logical cooperation site, not necessarily a central database.

The original dual-system model is the special case n = 2 with caller A, responder B and X_{A,B}. A multi-system interaction may create several overlapping cooperation sites. Membership in one group does not grant access to another group's assets.

```mermaid
flowchart TD
    A[Caller A: partner mapping and task control] -->|Qualified call| B[Responder B: local computation]
    A -->|Qualified call| C[Responder C: local computation]
    B -->|Qualified echo| A
    C -->|Qualified echo| A
    A --> X[Logical cooperation site X_G]
    B --> X
    C --> X
    X --> V[Independent qualification and retention gates]
    V --> R[Versioned cooperation method]
    R --> A
```

The arrows into X_G represent authorized evidence projections, not unrestricted data replication. Roles may change per interaction. A composite FIU may itself become a participant, but its interface must expose material dependencies, resource constraints and residuals.

## 4. Site-specific growth responsibilities

| Site | Candidate growth asset | Example |
|---|---|---|
| Caller | Partner intelligence and CPTU mapping | Learn that a responder's travel mass requires device plus charger |
| Responder | Local execution and indexing method | Maintain a qualified aggregate or secondary index |
| Cooperation site | Shared semantic contract or calling path | Retain a jointly qualified procurement method |
| Independent verifier | Qualification method | Generate discriminating probes for a changed contract |
| Authorized learning service | Implicit proposal model | Rank candidate mappings using permitted historical outcomes |

A learning service is not automatically an independent verifier. Two models trained on the same evidence may share systematic errors. Evidence provenance and verification independence must be evaluated explicitly.

## 5. Request movement versus asset movement

The candidate default is **Move Intelligence Requests Before Moving Intelligence Assets**. A request may contain a typed perspective, constraint, method reference or residual. An echo may contain a decision, bounded measurement, provenance reference or unresolved residual. Neither message needs to expose the full local dataset.

Alternative placements include remote computation, authorized projection transfer, local execution on replicated data, and hybrid decomposition. A planner should first exclude placements that violate semantics, permissions, residency or resource constraints. Only then should it optimize costs among eligible placements.

For N repeated tasks, an illustrative comparison is:

- Remote: C_R = B_R + N(c_call + c_local + c_echo + c_verify) + M_R.
- Transfer: C_T = B_T + N(c_local-copy + c_verify-copy) + M_T.

B includes setup and qualification; M includes refresh, invalidation, recovery and retirement. Transfer may win for stable authorized datasets and frequent reuse. Remote execution may win for large, changing or non-exportable datasets. Neither follows universally from the architecture. Measure latency, bytes, compute, storage and monetary cost separately unless a justified conversion model exists. Privacy and authorization are hard gates, not merely monetary penalties.

## 6. Offline–online intelligence responsibility allocation

SISL's Offline Impacting Points Collection illustrates the general principle of moving repeated work to an appropriate maintenance phase. In DSMEI, a responder may build local indexes offline, while the caller maintains a versioned capability-to-perspective dispatch structure. A cooperation site may retain a qualified path that avoids repeated discovery.

Online work should check current applicability, dependency versions, permissions and evidence freshness. Offline work may propose new mappings, indexes or calling paths. Publication requires independent qualification and authorized retention. Offline construction is not free: include build, update, storage and invalidation costs in the benchmark.

A useful design separates evidence deltas from semantic deltas. A changed measurement may invalidate one cached result. A changed definition of measured runtime may invalidate a mapping, its driver and dependent composite methods. A permission revocation blocks affected operations immediately; it is not evidence that the underlying proposition is false.

## 7. SI-SQL as an implementation candidate

Consider a procurement caller that needs a travel-mass decision. A responder owns a table with device_g and charger_g. A parameterized, read-only query can compute the decision at the data site:

```sql
SELECT subject_id,
       CASE WHEN device_g IS NULL OR charger_g IS NULL THEN 'UNKNOWN'
            WHEN device_g + charger_g <= :limit_g THEN 'PASS'
            ELSE 'FAIL' END AS decision
FROM qualified_mass_view
WHERE subject_id = :subject_id;
```

This is a proposed interface illustration, not an executed SQL benchmark. The view must establish the relevant subject, measurement scope, units and evidence version. Parameter binding, access control, query budgets and result disclosure rules remain necessary. A query planner or stored procedure may already provide the same computation placement advantage. SI-SQL research should focus on learning and qualifying the selection, generation and evolution of such methods, rather than claiming novelty for predicate pushdown.

## 8. Conditional inheritance and multi-site dependencies

An intelligence asset should carry an identifier, version, responsibility, scope, provenance roots, executable dependencies, lineage, qualification record and separate permissions for execution, disclosure, training, retention and transfer.

NCII motivates conditional inheritance: a child can inherit a qualified fragment under its original conditions, but a new composition or scope requires independent verification. FIU lineage records how a method was generated; the Intelligence Dependency Graph (IDG) records what it actually depends on. These graphs need not coincide.

For a changed dependency d, compute the transitive set of affected assets along executable dependency edges. Suspend affected uses until requalification where required. Do not invalidate unrelated assets simply because they share an ancestor. Restoration requires a new valid qualification record, not merely relabeling the old version. Rollback of a registry does not reverse external actions.

## 9. Explicit–implicit co-growth across sites

Four flows provide a research interface between explicit structures and implicit models:

| Flow | Responsibility | Example |
|---|---|---|
| F1 | Explicit to implicit distillation | Train on authorized, qualified mapping outcomes |
| F2 | Implicit to explicit extraction | Propose a compact dispatch rule from model behavior |
| F3 | Explicit qualification of implicit proposals | Check scope, evidence and semantic constraints |
| F4 | Implicit guidance of explicit growth | Rank residual-driven candidate branches |

Fast local growth can coexist with slow global learning. A local repair need not wait for a global model update. A global proposal need not be accepted by every local system. Federated learning, centralized training, retrieval and rule extraction are alternative implementation strategies, not interchangeable guarantees of privacy or correctness.

## 10. Executable synthetic placement lab

The following Python 3 example uses three local subjects and a logical cooperation registry. It compares remote decision execution with an authorized projected-data baseline, counts canonical JSON payload bytes, and illustrates dependency-aware invalidation. The example deliberately uses the same decision semantics in both placements. The synthetic records and permissions are authored fixtures, not observations from real independent systems.

```python
import json
from dataclasses import dataclass

ROWS = {
    'P1': (1100, 100),
    'P2': (1300, 400),
    'P3': (1200, None),
}

def size(obj):
    return len(json.dumps(obj, sort_keys=True, separators=(',', ':')).encode())

def decision(device, charger, limit=1400):
    if device is None or charger is None:
        return 'UNKNOWN'
    return 'PASS' if device + charger <= limit else 'FAIL'

def remote(subject, allow_execute=True, allow_disclose=True):
    if not (allow_execute and allow_disclose):
        return 'BLOCKED', 0
    request = {'subject': subject, 'contract': 'travel-v1', 'limit_g': 1400}
    reply = {'subject': subject, 'contract': 'travel-v1',
             'decision': decision(*ROWS[subject]), 'evidence_version': 1}
    return reply['decision'], size(request) + size(reply)

def projection(subject, allow_transfer=True):
    if not allow_transfer:
        return 'BLOCKED', 0
    request = {'subject': subject, 'projection': 'travel-v1'}
    device, charger = ROWS[subject]
    reply = {'subject': subject, 'contract': 'travel-v1',
             'device_g': device, 'charger_g': charger, 'evidence_version': 1}
    return decision(reply['device_g'], reply['charger_g']), size(request) + size(reply)

expected = ['PASS', 'FAIL', 'UNKNOWN']
r = [remote(s) for s in ROWS]
p = [projection(s) for s in ROWS]
assert [x[0] for x in r] == [x[0] for x in p] == expected
assert remote('P1', allow_disclose=False)[0] == 'BLOCKED'
assert projection('P1', allow_transfer=False)[0] == 'BLOCKED'

# Separate permissions and a simplified executable dependency graph.
@dataclass(frozen=True)
class Asset:
    site: str
    deps: tuple
    retain: bool = True

assets = {
    'caller_mapping': Asset('A', ('travel_contract',)),
    'local_method': Asset('B', ('travel_contract',)),
    'shared_path': Asset('X_AB', ('caller_mapping', 'local_method')),
    'price_method': Asset('C', ('price_contract',)),
    'unretained_proposal': Asset('X_AB', ('shared_path',), False),
}
registry = {k: v for k, v in assets.items() if v.retain}
assert 'unretained_proposal' not in registry

def affected(changed, registry):
    reached = set(changed)
    while True:
        more = {k for k, a in registry.items() if reached.intersection(a.deps)}
        if more <= reached:
            return reached - set(changed)
        reached |= more

stale = affected({'travel_contract'}, registry)
assert stale == {'caller_mapping', 'local_method', 'shared_path'}
assert 'price_method' not in stale

# A measurement update is not a semantic contract update.
ROWS['P3'] = (1200, 100)
assert remote('P3')[0] == projection('P3')[0] == 'PASS'
assert affected({'P3_measurement'}, registry) == set()

# Hypothetical normalized lifecycle cost, not measured runtime.
def cost(n):
    return 20 + 6*n, 80 + 2*n
assert cost(10) == (80, 100)
assert cost(15) == (110, 110)
assert cost(16) == (116, 112)
print('Decisions:', expected)
print('Payload bytes, remote / projection:', sum(x[1] for x in r), sum(x[1] for x in p))
print('Affected retained assets:', sorted(stale))
print('Lifecycle break-even: 15; transfer strictly cheaper from 16')
print('EXT-006: all assertions passed')
```

## 11. Interpretation and experimental boundaries

The lab tests equivalence on three finite fixtures, preservation of UNKNOWN, separate disclosure and transfer gates, retention gating and transitive dependency localization. The byte counts include only the canonical application request and response objects; they exclude transport headers, authentication, profile discovery, storage and verification. A compact decision is not equivalent to a raw projection for every downstream task. The comparison is restricted to the stated decision contract. A conventional remote procedure or database query can produce the same result.

The dependency graph calculates an affected set but does not implement persistent suspension, distributed cache coherence or transactional recovery. The measurement update is evaluated directly, not through an implemented cache. The cost crossover is hypothetical and excludes additional costs not represented in its coefficients. No autonomous learning, real network, SQL execution, neural training or production authorization is implemented. The example supports only a finite engineering illustration, not a general performance claim.

## 12. Testable hypotheses and strong baselines

| ID | Hypothesis | Strong baseline | Falsification criterion |
|---|---|---|---|
| H1 | Qualified remote execution reduces lifecycle cost for changing non-exportable assets | RPC, predicate pushdown, materialized views | No advantage under equal semantics and admissible placements |
| H2 | Local learning reduces time to qualified repair | Centralized retraining and local rule repair | Equal or worse repair cost or correctness |
| H3 | Dependency-aware evolution reduces requalification work | Incremental build and cache invalidation | Missed affected assets or no cost reduction |
| H4 | Shared cooperation methods reduce repeated discovery | Versioned workflow registry | No net benefit after qualification and maintenance |
| H5 | Hybrid local/global learning improves qualified proposal yield | Rule search, neural retrieval, federated learning | No improvement at equal evidence and validation budget |
| H6 | Conditional transfer improves cross-domain reuse | Handwritten adapters and transfer learning | Higher false acceptance or adaptation cost |

Use held-out tasks, semantic changes, partner changes and permission changes. Separate discovery and evaluation evidence. Report negative results, abstention rates, false acceptance, false rejection, task coverage, communication volume, latency and total lifecycle cost. Do not compare a qualified system against a baseline denied equivalent caching or access to the same evidence.

## 13. Multi-site governance and failure handling

A placement controller must distinguish eligibility from optimization. Missing permission, incompatible semantics or insufficient evidence cannot be repaired by a high score. Unknown capabilities may trigger a bounded clarification call. Network silence must remain distinct from a negative echo. Concurrent resource use requires reservation or another appropriate consistency mechanism; retries require idempotency or explicit duplicate handling.

Shared assets require participant-specific grants, a defined maintenance responsibility and revocation handling. Retention and training rights must be evaluated independently. A responder may return a qualified decision without granting the caller access to the underlying dataset. A shared method must not expose restricted evidence through logs or model updates. Production designs require threat modeling, authentication, audit, isolation and applicable privacy controls.

## 14. Bottom-up validation roadmap

1. Two independent read-only processes: implement IHP, typed calls, correlated echoes and explicit permissions. Exit gate: equivalent decisions against a local oracle and correct blocked/unknown behavior.
2. Versioned local and shared registries: implement evidence refresh, semantic invalidation and persistent dependency tracking. Exit gate: no stale execution under controlled changes.
3. Placement and learning experiments: compare remote, projected and replicated execution under identical contracts. Add explicit candidate generation and independent verification. Exit gate: reproducible cost and quality results against strong baselines.
4. Multi-site hybrid learning: introduce authorized model proposals, recursive FIU composition and overlapping cooperation groups. Exit gate: independently qualified transfer, bounded resource use and revocation correctness.

Each phase should preserve a simple conventional fallback. MTE (Minimal Threshold Evolution) motivates the smallest justified change, including simplification or retirement; MET (Method Evolution and Transfer) supplies the generation–execution–verification separation.

## 15. Cross-repository responsibilities and open residuals

DSMEI owns qualified interaction and placement contracts. SISL owns reusable secondary structures and responsibility discovery. SI-SQL provides a candidate in-situ relational execution substrate. NCII investigates conditional intelligence inheritance. MET studies method production and transfer; FIU studies recursive flow encapsulation; EFI investigates open-ended evolution; BUSI studies cooperation and organization intelligence.

Open residuals include placement under uncertain future reuse, multi-party ownership of derived methods, semantic drift across independently updated sites, privacy leakage from learned models, and distributed qualification without a trusted central coordinator. These are candidate Relay Pieces, not solved problems. A future extension should investigate how legacy algorithms become intelligence-ready assets without discarding their established local advantages.

## 16. Conclusion

In-situ intelligence is not simply computation near data. It is a proposed responsibility-aware architecture in which computation, learning, retention and generalization are separately localized and qualified. Local growth should be preserved where useful; shared intelligence should emerge only through verified and authorized cooperation. The goal is not maximum decentralization, but an economically justified, governable and growing distribution of intelligence responsibilities.
