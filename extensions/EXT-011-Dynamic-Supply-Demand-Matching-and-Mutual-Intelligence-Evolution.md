# EXT-011 — Dynamic Supply–Demand Matching and Mutual Intelligence Evolution

**Research program:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Status:** Research extension; proposed architecture with executable synthetic reference experiment  
**Version:** v0.1.0  
**Related directions:** SISL, MET, NCII, FIU, BUSI, EFI

## 1. Abstract

Supply and demand are not necessarily passive records in a centralized search space. They may belong to independently governed, independently growing intelligence systems, each possessing local perspectives, constraints, methods, resources and objectives. This extension proposes mutual Mountain-Echo as a general interaction skeleton for discovering, qualifying, organizing and evolving relationships between such systems. It distinguishes directional localization, bilateral qualification, global allocation, commitment and subsequent method learning. The proposed research opportunity is not merely improved matching, but the production of reusable intelligence through repeated qualified interactions. A deterministic reference experiment illustrates mutual matching, incremental graph maintenance and the difference between individually feasible relationships and collectively feasible allocations. No autonomous learning or empirical superiority is claimed.

## 2. From search to mutual intelligence localization

Conventional retrieval may answer which supply objects satisfy a demand query. Mutual localization additionally asks which demands a supplier can and wishes to serve. Neither direction is reducible in general to the other. A supplier may meet a buyer's quality and price requirements but lack sufficient capacity or reject the payment terms. Conversely, a buyer may satisfy a supplier's requirements while the supplier cannot meet the buyer's deadline.

The two systems need not use identical representations or objective functions. Each retains its local intelligence and authority. Caller-side perspective mapping uses the partner's authorized Intelligence Handshaking Profile (IHP), while the responder qualifies the request and executes its local method. The roles can reverse within the same interaction. Physical execution of translation may be delegated, but the caller remains responsible for task-level interpretation.

The general skeleton is:

```mermaid
flowchart TD
 A[Demand system: seed and perspectives] --> B[Qualified directional call]
 B --> C[Supply system: local echo]
 C --> D[Reverse call and demand echo]
 D --> E[Mutual qualification and grouping]
 E --> F[Candidate matching graph]
 F --> G[Global allocation and separate commitment]
 G --> H[Outcome evidence and residuals]
 H --> I[Local and shared method learning]
 I --> A
```

Direct calling is preferred when a qualified method already exists. Bounded Mountain-Echo exploration is useful when the partner, perspective or method is uncertain. The diagram is a logical organization, not a requirement that every interaction execute all stages sequentially.

## 3. Formal directional model

Let D(t) and S(t) denote versioned sets of demand and supply subjects. For each pair (d,s), define directional qualification functions Q_D(d,s,t) and Q_S(s,d,t), evaluated against their respective semantic contracts. Each returns PASS, FAIL or UNKNOWN; an admission failure is separately represented as BLOCKED. A directional echo contains the subject pair, direction, correlation identifier, contract version, subject versions, evidence roots, status and residuals.

A mutual edge is qualified only when both directions pass, both echoes are admissible and their versions are current. A qualified decisive failure can exclude the pair; an unknown cannot be treated as a failure or a pass. BLOCKED is not evidence of incompatibility. Silence, deferral and budget exhaustion must retain their own operational meanings. The resulting graph G(t) is bipartite, with qualified edges E(t) and separately maintained unresolved candidates.

A mutual edge expresses conditional compatibility at a snapshot. It is not consent, a reservation, a contract or proof of future availability. An authorized transaction requires a separate commitment protocol.

## 4. Multi-perspective matching and computational economy

Demand perspectives may include price, quality, time, risk and compatibility. Supply perspectives may include capacity, minimum quantity, payment terms, opportunity cost and service constraints. Some are hard qualification gates; others are soft preferences. A high utility score must never compensate for a mandatory failed constraint or missing authority.

Multi-Perspective Sequential Differentiation can progressively narrow candidate sets using inexpensive qualified tests. A differential tree localizes candidates; a scoring tree ranks eligible candidates. A learned ordering may reduce evaluation cost, but must preserve the decision contract. For decision-only evaluation, a decisive failure may permit short-circuiting; a complete diagnostic contract may require all predicates. Compare methods only under equivalent output obligations.

Two-Ways CCC may help identify common and directional evidence or shared constraints. Common evidence is not automatically independent corroboration, and structural overlap is not a numerical covariance estimate. Where utility estimates have a justified joint statistical model, uncertainty propagation can follow EXT-010. Otherwise retain intervals, unresolved residuals or abstention rather than invent probabilities.

## 5. Local matching versus collective allocation

Let x_ds be a binary decision to assign demand d to supply s, and let q_d be the required quantity. For indivisible demand, a simple allocation model is:

- x_ds = 0 for every unqualified edge;
- sum_s x_ds <= 1 for each demand;
- sum_d q_d x_ds <= capacity_s for each supply;
- maximize sum_ds u_ds x_ds under the above constraints.

The utility u_ds must be explicitly defined and may represent priority, welfare or another agreed objective. Different participants may have incompatible objectives; no universal welfare function is assumed. Splittable demand, bundles, deadlines and shared resources require additional constraints. Pairwise qualification alone cannot certify global feasibility. Even a globally feasible snapshot requires concurrency-safe reservation and revalidation before commitment.

## 6. Dynamic graph maintenance

A demand delta affects its incident edges; a supply delta affects its incident edges. This is a safe coarse invalidation rule when pairwise predicates depend only on the two endpoints and fixed contracts. A semantic contract delta can affect many more edges. Shared capacity, market-wide prices or derived features introduce additional dependencies that must be indexed explicitly.

Maintain an Intelligence Dependency Graph (IDG) from evidence and semantic contracts to directional echoes, mutual edges, allocations and retained methods. Distinguish an evidence update (recompute affected outputs) from a semantic change (requalify affected methods). A stale allocation cannot be committed merely because its original edges were valid. Version checks and atomic reservations are necessary for concurrent use.

An indexed implementation may avoid repeated scans, but no logarithmic complexity is assumed. In the worst case, a contract change or dense graph can require revisiting all pairs. Compare against incremental joins and dynamic matching algorithms rather than only against full recomputation.

## 7. Mutual intelligence evolution

Repeated interactions can generate different intelligence assets at different sites:

| Site | Candidate growth responsibility |
|---|---|
| Demand system | Supplier localization, perspective mapping, demand formulation and calling paths |
| Supply system | Demand localization, response qualification, capacity-aware service methods |
| Logical cooperation site | Shared vocabulary, qualified bilateral contracts, reusable cooperation methods |
| Independent verification site | Discriminating probes, regression tests and allocation validation |

The cooperation site is logical, not necessarily a centralized physical server. Local Growth First, Qualified Generalization Later. Each participant may learn from authorized interaction experience without disclosing its complete internal structure. Execution, disclosure, retention, training and transfer permissions remain distinct.

Mutual evolution does not require convergence to identical objectives. It can instead improve mutual intelligibility and reduce repeated discovery costs. A change in one participant may require adaptation in another; it does not confer authority to modify the other participant's assets.

## 8. Method learning and negotiation

A residual may reveal a missing perspective, a poor calling order, an unsuitable partner, a resource bottleneck or a genuine conflict of objectives. These are distinct diagnoses. A candidate intervention can clarify semantics, repair a local method, reuse an existing method, reallocate responsibility, propose alternative terms or defer.

MET (Method Evolution and Transfer) separates method generation, execution and verification. A proposal is evaluated in isolation before authorized retention. MTE (Minimal Threshold Evolution) favors a minimal justified intervention, not automatic structural proliferation. Mother–child method lineage records inheritance, while actual executable dependencies determine invalidation.

Negotiation is a separate interaction method: proposals and counterproposals may change terms but cannot silently relax hard constraints. Consent is independently recorded. Competitive settings introduce strategic reporting, manipulation and information asymmetry. A truthful echo cannot be presumed solely from protocol compliance. Independent evidence, incentives, audit and privacy constraints are open research responsibilities.

## 9. Hybrid explicit–implicit matching intelligence

An explicit differential tree can retain qualified dispatch rules and repair local branches. Offline ANN or Transformer learning may propose partner candidates, perspective mappings or calling sequences from authorized histories. Four directional flows connect them: F1 explicit-to-implicit distillation, F2 implicit-to-explicit candidate extraction, F3 explicit qualification of implicit proposals, and F4 implicit guidance of explicit growth.

A learned ranker may improve discovery under a limited budget, but pruning can lose feasible partners. Measure candidate recall and qualification cost, preserve fallback exploration and test unseen partner classes. Historical selections are biased by previous exposure and allocation; nonselected pairs are not necessarily negative examples. Shared training roots do not constitute independent verification.

## 10. Executable synthetic reference experiment

The following standard-library Python experiment uses three demands and three supplies. Price is a synthetic integer monetary amount, quality is ordinal, lead and payment terms are days, and quantities are indivisible units. The example deliberately separates mutual compatibility from capacity allocation. It uses a fixed deterministic policy and a tiny exhaustive allocation oracle, not a scalable solver or learned method.

```python
from dataclasses import dataclass, replace
from itertools import product

@dataclass(frozen=True)
class Demand:
    budget: int
    grade: int
    deadline: int
    units: int
    pay: int
    priority: int

@dataclass(frozen=True)
class Supply:
    ask: int
    grade: int
    lead: int | None
    minimum: int
    capacity: int
    maxpay: int

D = {'D1': Demand(10000,2,5,4,10,6),
     'D2': Demand(8000,3,4,2,30,4),
     'D3': Demand(12000,2,7,8,5,9)}
S = {'S1': Supply(9000,3,4,3,6,15),
     'S2': Supply(7500,3,3,1,10,20),
     'S3': Supply(10000,2,None,2,10,30)}

def tri(values):
    return 'FAIL' if False in values else (
        'UNKNOWN' if None in values else 'PASS')

def directional(d,s):
    return (tri([s.ask <= d.budget, s.grade >= d.grade,
                 None if s.lead is None else s.lead <= d.deadline]),
            tri([d.units >= s.minimum, d.units <= s.capacity,
                 d.pay <= s.maxpay]))

def mutual(d,s):
    a,b = directional(d,s)
    return 'FAIL' if 'FAIL' in (a,b) else (
        'PASS' if a == b == 'PASS' else 'UNKNOWN')

def full():
    return {(d,s): mutual(D[d],S[s]) for d in D for s in S}

def matrix(g):
    return [[g[d,s] for s in S] for d in D]

def allocate(g):
    best = (-1, ())
    for choices in product([None,*S], repeat=len(D)):
        pairs = tuple((d,s) for d,s in zip(D,choices) if s is not None)
        if any(g[d,s] != 'PASS' for d,s in pairs):
            continue
        if any(sum(D[d].units for d,t in pairs if t == s) > S[s].capacity
               for s in S):
            continue
        score = sum(D[d].priority for d,s in pairs)
        if score > best[0]:
            best = score,pairs
    return best

g = full()
assert matrix(g) == [['PASS','PASS','UNKNOWN'],
                     ['FAIL','FAIL','FAIL'],
                     ['FAIL','PASS','UNKNOWN']]
assert D['D1'].units + D['D3'].units > S['S2'].capacity
assert g['D1','S2'] == g['D3','S2'] == 'PASS'
assert allocate(g) == (15,(('D1','S1'),('D3','S2')))
count = len(g)

def update_supply(s, **delta):
    global count
    S[s] = replace(S[s], **delta)
    for d in D:
        g[d,s] = mutual(D[d],S[s])
        count += 1
    assert g == full()  # independent full recomputation of cache contents

update_supply('S3',lead=6)
assert matrix(g) == [['PASS','PASS','FAIL'],
                     ['FAIL','FAIL','FAIL'],
                     ['FAIL','PASS','PASS']]
update_supply('S2',capacity=3)
assert matrix(g) == [['PASS','FAIL','FAIL'],
                     ['FAIL','FAIL','FAIL'],
                     ['FAIL','FAIL','PASS']]
assert allocate(g) == (15,(('D1','S1'),('D3','S3')))
assert count == 15
assert 3*3*3 == 27
print('Final matrix:', matrix(g))
print('Final allocation:', allocate(g))
print('Incremental/full pair evaluations:', count, 27)
print('EXT-011: all assertions passed')
```

## 11. Interpretation and evidence boundaries

The initial graph admits D1–S2 and D3–S2 individually, yet their combined quantity 12 exceeds S2's capacity 10. A feasible alternative serves D1 through S1 and D3 through S2, achieving priority 15. Updating S3's lead time opens a new qualified relationship for D3. Reducing S2's capacity then removes its qualified relationships, while the alternative S3 permits the same total priority.

The incremental maintenance policy evaluates 15 pairs across the initial state and two updates, compared with 27 for repeated full recomputation (44.4% fewer pair evaluations). Each pair evaluates six predicates. The experiment also runs full recomputation checks, so the 15 count excludes oracle work and allocation enumeration. A conventional incremental join achieves the same logical savings. The oracle uses the same predicate implementation, so it checks cache consistency rather than independently establishing semantic correctness. The exhaustive allocation search is only suitable for this small fixture.

The experiment does not implement network communication, actual authorization, concurrent reservation, negotiated contracts, neural learning, autonomous method discovery or production-scale indexing. Its priority objective is a deliberately chosen synthetic policy, not a fairness or welfare claim. The initial fixture is adapted from the EX-017 research direction; this extension adds a global allocation oracle and does not claim independent empirical replication.

## 12. Lifecycle economy

For N comparable interactions, a retained mutual matching method is economically justified when N(c_baseline - c_retained) exceeds incremental construction, qualification, maintenance, migration and recovery costs. Include both parties' costs and any externalized burden. Positive aggregate benefit does not imply that every participant benefits or consents. If the baseline is unqualified, retaining it solely for economic reasons is not acceptable.

Measure communication bytes, candidate evaluations, solver effort, verification effort, stale-edge exposure, allocation quality, missed feasible edges and cost of recovery. Separate online cost from offline learning and index construction. Compare under equivalent evidence, authorization, freshness and output contracts.

## 13. Testable hypotheses and strong baselines

| ID | Hypothesis | Strong baseline and falsification condition |
|---|---|---|
| H1 | Mutual localization reduces incompatible proposals | Bidirectional constraint join; reject advantage if equal or worse under matched coverage and cost |
| H2 | Residual-driven recall improves update economy | Indexed incremental join; reject if total update and verification cost is not improved |
| H3 | Retained cooperation methods reduce repeated discovery | Versioned workflow registry; reject if lifecycle savings are nonpositive |
| H4 | Hybrid proposals improve feasible-partner discovery | Learned retrieval with constraint filtering; reject if recall or qualified yield under budget is worse |
| H5 | Dependency-aware evolution limits unnecessary requalification | Fine-grained versioned dependency system; reject if stale assets escape or requalification cost is not reduced |
| H6 | Adaptive allocation methods improve collective outcomes | Exact optimization or suitable approximation under identical objectives; reject if quality, feasibility or cost targets fail |

Pre-register workloads, budgets, correctness gates and objective functions. Include sparse and dense graphs, drift, missing evidence, strategic reports, capacity shocks and previously unseen partners. Separate discovery and holdout scenarios by time or partner family. Report negative results and uncertainty rather than selecting only favorable cases.

## 14. MVP and acceptance roadmap

Phase 1: two independent read-only processes with typed IHP, directional echoes, version checks and explicit admission. Phase 2: persistent incremental matching graph and dependency invalidation; compare against database joins. Phase 3: constrained allocation with atomic reservation, idempotent commitment and failure recovery. Phase 4: isolated candidate generation and verification, authorized retention, hybrid ranking and cross-partner transfer.

Acceptance tests should cover asymmetric eligibility, missing evidence, unauthorized requests, stale echoes, duplicate roots, capacity conflicts, simultaneous reservations, cancellation, semantic drift, objective changes and rollback limitations. Only the deterministic compatibility, incremental consistency and small allocation checks are executed in this document. External commitments cannot generally be undone by restoring a local registry.

## 15. Universal applications and research boundaries

Commerce, advertising, industrial scheduling, scientific collaboration and Brain Unit capability discovery can share this interaction skeleton without sharing identical domain objectives. In BUSI, a demand may be an unresolved intelligence responsibility and a supply may be a qualified Brain Unit capability. Mutual qualification then concerns semantic compatibility, evidence, available resources and authority. FIU encapsulation may turn verified cooperation paths into candidate reusable composite methods; composition still requires independent qualification.

DSMEI owns the qualified cross-system interaction research; SISL owns reusable secondary structure qualification; MET owns method learning; NCII owns conditional inheritance; FIU owns recursive flow encapsulation; BUSI owns broader partner and organization intelligence; EFI owns open-ended evolution. These are proposed research responsibility boundaries, not exclusive claims over established disciplines such as matching theory, operations research, multi-agent systems or mechanism design.

## 16. Conclusion and open relay

Mutual Mountain-Echo is a proposed general skeleton for directional localization, bilateral qualification and growing cooperation. Its distinctive research question is whether verified interaction experience can become reusable, evolving intelligence without sacrificing local autonomy or global feasibility. The reference experiment establishes only a finite illustration of the separation between matching and allocation and the correctness of a simple incremental cache on the chosen fixtures.

Open residuals include incentive-compatible information exchange, distributed commitment, uncertainty-aware allocation, fair multi-objective cooperation, learned perspective translation, and independent qualification of recursively composed cooperation methods.

**Guiding principle:** Discover mutually qualified relationships, allocate resources under global constraints, commit only with authority, and learn cooperation methods from verified outcomes.
