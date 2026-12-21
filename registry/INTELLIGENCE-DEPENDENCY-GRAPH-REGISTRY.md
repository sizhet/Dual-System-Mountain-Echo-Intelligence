# Intelligence Dependency Graph Registry

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
Registry version: v0.1.0 | Status: proposed research interface

## 1. Purpose and responsibility

The Intelligence Dependency Graph (IDG) organizes actual, scoped dependencies among intelligence assets rather than merely their conceptual relationships. Its purpose is to support delta localization, conditional inheritance, selective requalification, and economical evolution across independently governed systems. It is a candidate secondary intelligence structure (DSMEI-S-017), not a replacement for the Calling Control Plane or an authorization service.

The central principle is **retain unaffected qualified intelligence; reconsider affected intelligence at the smallest justified boundary**. This principle connects SISL responsibility separation, NCII conditional inheritance, FIU composition, MET (Method Evolution and Transfer), and EFI open-ended evolution. MTE (Minimal Threshold Evolution) guides intervention selection after mandatory correctness and governance gates have been satisfied. These connections are research interfaces, not assertions of validated interoperability.

## 2. Graph model and identity

Let G=(V,E) be a directed, typed multigraph. An edge u→v means that consumer v depends on provider u. Forward traversal identifies potentially affected consumers; reverse traversal identifies prerequisites. Multiple dependency types may connect the same assets. A graph of executable dependencies should be acyclic unless an explicitly qualified feedback contract defines iteration, termination and state boundaries. Historical lineage and conceptual association belong to separate relations and need not obey this restriction.

Each vertex identifies an actual asset instance, not just a registry family. Its key comprises owner namespace, stable local asset ID, and immutable revision. A deployment may bind a logical asset to a particular revision through an independently versioned binding. Never silently redirect an existing dependency to a new revision. A method family ID such as DSMEI-M-005 does not identify a particular deployed differential dispatch implementation.

### Asset record

| Field | Responsibility |
|---|---|
| asset_key | Owner, local identity and immutable revision |
| registry_refs | Concept, structure, method, perspective or contract references |
| responsibility | Scoped intelligence obligation |
| contract_digest | Canonical contract identity and version |
| qualification_ref | Evidence-backed qualification for a specific scope |
| lifecycle | Candidate, isolated, qualified, active, suspended, retired or rejected |
| authority_ref | Current operation-specific permission reference |
| dependency_snapshot | Bound provider revisions and relevant projections |
| lineage_refs | Historical derivation, separately maintained |
| owner | Responsible authority for changes and requalification |

Registry identity is not proof of semantic equivalence. A digest establishes content identity under a defined canonicalization procedure, not correctness or authenticity by itself.

## 3. Typed dependency registry

The following IDs designate proposed dependency contract families. They are not actual graph edges. Every family starts with evidence maturity PROPOSED, qualification NOT_ASSESSED and lifecycle CANDIDATE. An actual edge requires separately recorded evidence and scope.

| Family ID | Dependency | Relevant change | Default impact obligation |
|---|---|---|---|
| DSMEI-IDG-001 | Semantic | Meaning, units, scope, interpretation | Requalify affected mapping and consumers |
| DSMEI-IDG-002 | Evidence | Correction, expiry, withdrawal, new observation | Recompute affected evidence conclusions |
| DSMEI-IDG-003 | Method execution | Implementation or execution contract | Check compatibility and regression |
| DSMEI-IDG-004 | Method qualification | Verification evidence or acceptance scope | Suspend affected qualification claims pending review |
| DSMEI-IDG-005 | Perspective | Feature definition, partition or localization contract | Recheck localization and false exclusions |
| DSMEI-IDG-006 | Calling interface | Driver schema, IHP compatibility | Revalidate affected calls |
| DSMEI-IDG-007 | Echo interface | Response semantics or evidence obligation | Revalidate admission and integration |
| DSMEI-IDG-008 | Resource | Capacity, availability, reservation | Recheck feasibility; do not automatically invalidate semantics |
| DSMEI-IDG-009 | Authority | Execution, disclosure, retention, training or transfer grant | Block affected operation and review downstream permissions |
| DSMEI-IDG-010 | Composition | Member binding, joint contract, orchestration | Requalify affected composite scope |
| DSMEI-IDG-011 | Control policy | Dispatch, stopping, budget or intervention rule | Recheck policy-dependent decisions |
| DSMEI-IDG-012 | Protocol | Negotiated primitive or protocol version | Revalidate affected interaction paths |

Metadata-only changes may preserve existing qualification if semantic equivalence and unchanged relevant bindings are established. Unknown change types require conservative review rather than silent acceptance. A resource update can change the feasibility of a plan without changing the correctness of its algorithm. An authority update can block execution without falsifying historical evidence.

## 4. Edge contract and cross-registry interfaces

Each actual edge records edge ID, provider and consumer keys, dependency family, scope, consumed projection, expected provider revision, relevant change selectors, propagation rule, qualification evidence, owner, disclosure permission and validity interval. Propagation rules must specify whether an impact requires recomputation, requalification, feasibility review, authorization review or only notification. Missing selectors must not be interpreted as proof of independence.

| Registry reference | IDG responsibility |
|---|---|
| DSMEI-C-036 | Intelligence Dependency Graph concept |
| DSMEI-C-039 | Conditional intelligence inheritance |
| DSMEI-S-017 | Dependency localization structure |
| DSMEI-S-018 | Responsibility discovery structure |
| DSMEI-M-025 | Dependency delta localization method |
| DSMEI-M-031 | Conditional mother–child inheritance method |
| DSMEI-M-033 | MTE intervention selection method |
| DSMEI-P-027 | Dependency impact perspective |
| DSMEI-P-028 | Authority perspective |
| DSMEI-IP-010 | Revocation primitive |
| DSMEI-IHP-010 | Profile version, delta and freshness |
| DSMEI-EC-010 | Echo delta and freshness |
| DSMEI-CD-004 | Delta-driven calling |

The references above identify candidate research assets. Their presence does not create executable edges. A deployment must bind specific versions and qualify each dependency contract.

## 5. Delta-driven impact localization

A delta record contains event identity, provider identity, previous and new revision, change class, changed projection, effective time, provenance and authorization. Duplicate events must be idempotent; out-of-order events require reconciliation against the authoritative revision. Unknown or missing history requires snapshot reconciliation.

The proposed algorithm is: validate delta provenance; locate matching outgoing edges; mark direct consumers with typed impact obligations; propagate through qualified dependency contracts; merge obligations without losing their scope; schedule requalification or recomputation in dependency order; publish a new consistent snapshot only after required checks. A conservative fallback marks all reachable consumers for review when propagation semantics are unavailable. Reachability is an upper bound on potential impact, not proof that every reachable result has changed.

Maintain both provider-to-consumer and consumer-to-provider indexes. A traversal over an explicitly stored graph costs O(V_r+E_r) for the visited subgraph under ordinary adjacency-list assumptions. Index maintenance, remote calls, qualification and reconciliation are additional costs. No logarithmic or universal performance advantage is asserted.

## 6. Conditional inheritance and recursive composition

A mother method may produce two child methods with different applicability and dependencies. Historical derivation from the mother does not require both children to depend on its executable implementation. Conversely, a shared semantic contract may invalidate both children even when neither executes the mother. Retain a child's qualification only if its scope, evidence, dependency bindings and current authority remain valid.

A composite FIU must register its joint contract, member bindings and shared resource identities. Member qualification does not imply composite qualification. Nested composites must account for duplicate resource use and joint obligations; a feasible plan is not a reservation. Cross-system dependency projections may disclose opaque dependency tokens and authorized impact notifications instead of private internal graphs. Each owner remains responsible for local admission and requalification. Missing notifications cannot establish freshness; leases, polling or reconciliation are required according to the negotiated contract.

## 7. Governance and evolution

Evidence maturity, qualification and lifecycle are independent axes. A scope-specific PASS is not operational authorization. Suspension blocks affected operations until obligations are resolved; retirement prevents new use according to policy while preserving authorized historical audit records. Revocation is operation-specific and does not automatically erase historical facts or reverse completed external effects. Rollback requires a compatible snapshot, current permissions and explicit compensation for effects that cannot be undone.

Repeated impact on a shared contract may reveal an intelligence responsibility residual: excessive coupling, duplicate verification, unowned semantic mapping or a bottleneck. Candidate interventions include local repair, reuse, responsibility extraction, reallocation, simplification and deferral. Compare their lifecycle costs and independently qualify the chosen intervention. MTE selects a minimally sufficient justified intervention, not necessarily the cheapest immediate edit. MET separates proposal generation, isolated execution and verification. IDG supports these processes but does not independently authorize them.

## 8. Executable reference lab

The following standard-library Python illustration uses an in-memory graph of logical bindings at one snapshot. It demonstrates typed first-hop selection followed by conservative downstream reachability. It deliberately does not implement immutable revision storage, distributed event delivery or automatic requalification.

```python
from collections import defaultdict, deque

edges = [
    ('travel_contract', 'travel_mapping', 'semantic'),
    ('travel_mapping', 'mother', 'semantic'),
    ('travel_mapping', 'child_travel', 'semantic'),
    ('device_contract', 'child_device', 'semantic'),
    ('mother', 'composite', 'composition'),
    ('child_travel', 'composite', 'composition'),
    ('capacity', 'allocation', 'resource'),
    ('allocation', 'composite', 'composition'),
    ('retain_grant', 'retention', 'authority'),
    ('travel_mapping', 'retention', 'semantic'),
]
lineage = [('mother', 'child_travel'), ('mother', 'child_device')]
forward, reverse = defaultdict(list), defaultdict(list)
for provider, consumer, kind in edges:
    forward[provider].append((consumer, kind))
    reverse[consumer].append((provider, kind))

def impact(provider, change):
    queue = deque(v for v, k in forward[provider]
                  if k == change or change == 'unknown')
    seen = set()
    while queue:
        v = queue.popleft()
        if v in seen:
            continue
        seen.add(v)
        queue.extend(w for w, _ in forward[v])
    return seen

semantic = impact('travel_contract', 'semantic')
assert semantic == {'travel_mapping', 'mother', 'child_travel',
                    'composite', 'retention'}
assert 'child_device' not in semantic
assert impact('capacity', 'resource') == {'allocation', 'composite'}
assert impact('retain_grant', 'authority') == {'retention'}
assert impact('travel_contract', 'resource') == set()
assert impact('travel_contract', 'unknown') == semantic
assert impact('mother', 'composition') == {'composite'}
assert ('mother', 'child_device') in lineage
assert set(reverse['composite']) == {
    ('mother', 'composition'), ('child_travel', 'composition'),
    ('allocation', 'composition')}
# A local admission illustration: review is not automatic requalification.
active = {'travel_mapping', 'mother', 'child_travel', 'child_device',
          'composite', 'allocation', 'retention'}
review = semantic & active
admitted = active - review
assert admitted == {'child_device', 'allocation'}
print('All 10 assertions passed.')
```

The fixture yields five potentially affected consumers for a travel semantic change, two for a capacity change, and one for retention revocation. The device child remains unaffected despite its lineage. The admission illustration conservatively blocks every affected active asset; production systems need operation-specific obligations rather than blanket suspension. The unmatched resource change assertion is valid only under this fixture's complete first-hop declarations. Unknown selectors in real deployments require conservative review.

## 9. Qualification and comparative evaluation

| Hypothesis | Strong baseline | Falsification condition |
|---|---|---|
| Typed deltas reduce unnecessary requalification | Versioned dependency cache | Equal or higher lifecycle cost at matched correctness |
| Scoped inheritance preserves useful assets | Full regression and rebuild | Missed invalidations or no net savings |
| Reverse indexes improve impact localization | Indexed build graph | No improvement after index maintenance cost |
| Cross-system projections reduce disclosure | Typed service catalog with opaque tokens | More disclosure or unacceptable missed impacts |
| Responsibility residuals guide useful refactoring | Conventional coupling analysis | No reproducible reduction in cost or coupling |

Measure missed impacts against an independently constructed full-recompute oracle, unnecessary reviews, qualification coverage, authorization violations, communication volume, latency and total lifecycle cost. Compare equivalent semantics and workloads. Include cycles, shared dependencies, stale notifications, concurrent revisions, revoked grants and composite failures. A small synthetic graph is a logic illustration, not evidence of superiority.

## 10. MVP and open residuals

Phase 1: implement persistent versioned nodes and typed edges with bidirectional indexes, snapshot checks and deterministic local tests. Phase 2: add delta event reconciliation, scope-aware impact obligations, independent requalification and conditional inheritance. Phase 3: exchange authorized dependency projections between two independent systems, testing delayed, duplicated and missing notifications. Phase 4: qualify recursive composites, learn responsibility interventions and compare lifecycle economics against conventional dependency engines.

Open residuals include semantic compatibility proof, incomplete dependency discovery, privacy-preserving cross-system impact propagation, feedback cycles, distributed consistency, evidence dependence and atomic commitment. These remain research questions. The proposed registry does not claim to solve them.

The next registry, `QUALIFICATION-AND-EVIDENCE-REGISTRY.md`, should define the independent evidence, qualification and lifecycle records required to turn candidate dependency contracts into qualified operational assets.
