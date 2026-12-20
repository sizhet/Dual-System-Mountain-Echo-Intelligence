# EX-017 — Dynamic Supply–Demand Matching and Mutual Mountain-Echo Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Evidence status:** Synthetic, executable reference experiment; not a validated market mechanism or distributed implementation.

## 1. Research objective

Extend the one-directional Calling–Echoing–Grouping skeleton into reciprocal localization between independently governed demand and supply systems. Each party owns its objectives, perspectives, constraints, evidence, authorization and evolution. Neither party's positive echo substitutes for the other's qualification or consent.

The transferable object is the interaction method, not a universal utility function. Mutual Mountain-Echo may support commerce, resource allocation, research cooperation and other domains, subject to domain-specific qualification.

## 2. Architectural context

This lab builds on EX-015 (integrated MVP), EX-016 (cross-domain refactoring), SPEC-005 (caller-side mapping), SPEC-010 (three-site growth), SPEC-016 (recursive composition), SPEC-018 (governance), and the caller-side responsibility amendment in DISC-008. These references describe intended research relationships; this lab does not certify their implementation.

```mermaid
flowchart LR
 D[Demand system] -->|Demand calling driver| S[Supply system]
 S -->|Qualified supply echo| D
 S -->|Supply calling driver| D
 D -->|Qualified demand echo| S
 D --> G[Mutual qualification grouping]
 S --> G
 G --> R[Residual localization]
 G --> X[Authorized cooperation candidate]
 R --> D
 R --> S
```

Calling roles are temporary. The caller owns task-level perspective selection in each direction; the responder owns admission, local execution and response qualification. Physical translation may be delegated without transferring accountability.

## 3. Independent perspectives and asymmetric constraints

Demand asks whether an offer satisfies its budget, minimum quality and delivery deadline. Supply asks whether an order meets its minimum quantity, available capacity and payment deadline. Price is an offered price, not an inferred willingness to pay. Quality is an illustrative ordinal contract field, not a measured universal quality metric.

| Direction | Caller perspective | Responder field | Predicate |
|---|---|---|---|
| D → S | Budget | ask_cents | ask ≤ budget |
| D → S | Required quality | grade | grade ≥ required |
| D → S | Delivery deadline | lead_days | lead ≤ deadline |
| S → D | Minimum order | units | units ≥ minimum |
| S → D | Capacity | units | units ≤ available |
| S → D | Payment deadline | pay_days | pay ≤ maximum |

The two directions need not have the same dimensionality, ordering or representation. A shared field name does not prove semantic equivalence. Here the mappings and units are explicitly supplied by the experiment designer; automatic translation is an open problem.

## 4. Synthetic fixtures

Demand profiles (budget in cents; time in days):

| ID | Budget | Required grade | Delivery deadline | Units | Payment days |
|---|---:|---:|---:|---:|---:|
| D1 | 10000 | 2 | 5 | 4 | 10 |
| D2 | 8000 | 3 | 4 | 2 | 30 |
| D3 | 12000 | 2 | 7 | 8 | 5 |

Supply profiles:

| ID | Ask | Grade | Lead days | Minimum units | Capacity | Max payment days |
|---|---:|---:|---:|---:|---:|---:|
| S1 | 9000 | 3 | 4 | 3 | 6 | 15 |
| S2 | 7500 | 3 | 3 | 1 | 10 | 20 |
| S3 | 10000 | 2 | unknown | 2 | 10 | 30 |

All profiles begin at version 1. These are fictional orders and offers, not actual commercial recommendations. Capacity is evaluated per pair; concurrent allocation across orders is deliberately excluded.

## 5. Mutual qualification semantics

A directional result is PASS if every required predicate passes, FAIL if any fails, and UNKNOWN otherwise. DENIED indicates lack of permission, not negative evidence. A mutual result is FAIL if a qualified directional failure exists, BLOCKED if authorization is missing and no decisive failure exists, PASS only when both directions pass, and UNKNOWN otherwise. Preserve the directional statuses even when the aggregate is decisive.

A skipped call is NOT_EVALUATED, never UNKNOWN or FAIL. A decision-only contract permits early termination after decisive negative evidence. Full diagnostic contracts do not permit this shortcut. The reference code uses full directional diagnostics.

## 6. Calling drivers and echoes

Each logical driver identifies the pair, direction, correlation ID, semantic contract version and current profile versions. A responder may reject unauthorized or stale calls. An echo binds the result to those identifiers and reports unresolved fields. In production it would also carry evidence roots, expiry, method identity and provenance.

The reference code simulates these contracts locally. It does not implement authentication, network transport, privacy-preserving computation or cryptographic evidence.

## 7. Mutual grouping and residual localization

Group only echoes belonging to the same pair, correlation and version vector. Reject foreign or stale echoes. A positive demand echo and negative supply echo expose asymmetric feasibility; they must not be averaged into a positive score. Unknown delivery evidence produces a directional residual, not a fabricated estimate.

Multiple mutually qualified edges form a candidate bipartite cooperation graph. This graph is not a matching allocation: capacity, exclusivity, reservation and simultaneous commitments require additional methods.

## 8. Dynamic evolution experiment

First evaluate all nine pairs. Then supply S3 publishes measured lead time of six days (profile version 2). Reevaluate only the three incident pairs. Next S2 reduces capacity to three units (profile version 2); reevaluate its three incident pairs. Preserve unaffected cached results and reject stale echoes.

A profile evidence or value delta does not necessarily invalidate a semantic mapping. A semantic delta (e.g., business days replacing calendar days) requires mapping requalification and invalidation of dependent cooperation methods. The code demonstrates profile-version invalidation, not automatic semantic translation.

## 9. Executable reference implementation

Save the following block as `ex017.py` and run with Python 3.10 or later. No external dependencies are required.

```python
from dataclasses import dataclass, replace
from itertools import product

@dataclass(frozen=True)
class Demand:
    budget: int; grade: int; deadline: int; units: int; pay: int
    version: int = 1

@dataclass(frozen=True)
class Supply:
    ask: int; grade: int; lead: int | None; minimum: int; capacity: int; maxpay: int
    version: int = 1

D = {'D1': Demand(10000,2,5,4,10), 'D2': Demand(8000,3,4,2,30),
     'D3': Demand(12000,2,7,8,5)}
S = {'S1': Supply(9000,3,4,3,6,15), 'S2': Supply(7500,3,3,1,10,20),
     'S3': Supply(10000,2,None,2,10,30)}

def conjunction(values):
    return 'FAIL' if False in values else 'UNKNOWN' if None in values else 'PASS'

def mutual(a,b):
    if 'FAIL' in (a,b): return 'FAIL'
    if 'DENIED' in (a,b): return 'BLOCKED'
    return 'PASS' if a == b == 'PASS' else 'UNKNOWN'

@dataclass(frozen=True)
class Echo:
    pair: tuple; direction: str; correlation: str; versions: tuple
    contract: str; status: str; residuals: tuple

counts = {'pairs':0, 'predicates':0}

def call(pair, direction, correlation, authorized=True):
    d,s = D[pair[0]], S[pair[1]]
    versions = (d.version,s.version)
    if not authorized:
        return Echo(pair,direction,correlation,versions,'v1','DENIED',())
    if direction == 'D>S':
        checks = {'price':s.ask <= d.budget, 'grade':s.grade >= d.grade,
                  'lead':None if s.lead is None else s.lead <= d.deadline}
    elif direction == 'S>D':
        checks = {'minimum':d.units >= s.minimum, 'capacity':d.units <= s.capacity,
                  'payment':d.pay <= s.maxpay}
    else: raise ValueError('unknown direction')
    counts['predicates'] += len(checks)
    return Echo(pair,direction,correlation,versions,'v1',conjunction(list(checks.values())),
                tuple(k for k,v in checks.items() if v is None))

def group(a,b):
    assert a.direction == 'D>S' and b.direction == 'S>D'
    assert (a.pair,a.correlation,a.versions,a.contract) == (b.pair,b.correlation,b.versions,b.contract)
    assert a.versions == (D[a.pair[0]].version,S[a.pair[1]].version)
    assert a.contract == 'v1'
    return mutual(a.status,b.status)

def evaluate(pair):
    counts['pairs'] += 1
    correlation = f'C{counts["pairs"]}'
    a,b = call(pair,'D>S',correlation),call(pair,'S>D',correlation)
    return a,b,group(a,b)

pairs = list(product(D,S))
cache = {p:evaluate(p) for p in pairs}
expected = ['PASS','PASS','UNKNOWN','FAIL','FAIL','FAIL','FAIL','PASS','UNKNOWN']
assert [cache[p][2] for p in pairs] == expected
assert cache['D2','S2'][0].status == 'PASS' and cache['D2','S2'][1].status == 'FAIL'
assert cache['D3','S1'][0].status == 'PASS' and cache['D3','S1'][1].status == 'FAIL'
assert cache['D1','S3'][0].residuals == ('lead',)
print('Initial:', [cache[p][2] for p in pairs])
old = cache['D3','S3']

def refresh(sid):
    before = dict(cache)
    for p in pairs:
        if p[1] == sid: cache[p] = evaluate(p)
    assert all(cache[p] is before[p] for p in pairs if p[1] != sid)

S['S3'] = replace(S['S3'],lead=6,version=2)
refresh('S3')
assert cache['D1','S3'][2] == 'FAIL' and cache['D3','S3'][2] == 'PASS'
try:
    group(old[0],old[1])
except AssertionError: pass
else: raise AssertionError('stale echo accepted')
print('After lead delta:', [cache[p][2] for p in pairs])
S['S2'] = replace(S['S2'],capacity=3,version=2)
refresh('S2')
assert cache['D1','S2'][2] == cache['D3','S2'][2] == 'FAIL'
print('After capacity delta:', [cache[p][2] for p in pairs])
assert counts == {'pairs':15,'predicates':90}
print('Incremental counts:', counts)
# Independent full-scan oracle, same current profile snapshot.
def oracle(d,s):
    if (s.ask>d.budget or s.grade<d.grade or d.units<s.minimum or
        d.units>s.capacity or d.pay>s.maxpay or
        (s.lead is not None and s.lead>d.deadline)): return 'FAIL'
    return 'UNKNOWN' if s.lead is None else 'PASS'
assert all(cache[p][2] == oracle(D[p[0]],S[p[1]]) for p in pairs)
a = call(('D1','S1'),'D>S','auth',False)
b = call(('D1','S1'),'S>D','auth')
assert group(a,b) == 'BLOCKED'
try:
    group(a,replace(b,correlation='foreign'))
except AssertionError: pass
else: raise AssertionError('foreign echo accepted')
# Qualification is not commitment; both parties must separately consent.
def commit(result, demand_consent, supply_consent):
    return result == 'PASS' and demand_consent and supply_consent
assert not commit('PASS',True,False)
assert not commit('UNKNOWN',True,True)
assert commit('PASS',True,True)
print('EX-017: all assertions passed')
```

## 10. Baselines and computational economy

The initial Cartesian evaluation uses nine pairs and 54 predicate evaluations. Two supply deltas require six further pair evaluations and 36 predicates. Three complete snapshots would require 27 pairs and 162 predicates. Incremental execution therefore uses 15 pairs and 90 predicates, a 44.4% reduction relative to full recomputation. The counters exclude diagnostic authorization tests and the independent oracle, which are verification overhead, not operational work. A conventional versioned incremental join can achieve the same counts. No runtime, memory or network advantage is established.

For a larger system, let N be the number of repeated interactions, c0 and c1 comparable per-interaction costs, and F the total discovery, qualification, maintenance, migration and recovery cost. Retention has positive projected direct benefit only if N(c0−c1)>F. Mandatory correctness and authorization gates remain non-compensatory.

## 11. Three-site intelligence growth

Site D retains authorized supply-profile mappings, demand-side localization methods and qualified interaction experience. Site S retains its independent demand-side mappings and capacity/payment qualification methods. Site X is a logical shared location for explicitly authorized cooperation contracts and reusable interaction paths. Raw private objectives need not be shared. The experiment's centralized Python dictionaries are simulation fixtures, not a proposed data-sharing requirement.

## 12. From matching to cooperation method learning

A candidate cooperation method can emerge from repeated successful interactions: profile discovery, reciprocal qualification, residual-directed recall, consent and monitoring. Retain only after separate generation, execution and verification, plus authorization and economic evaluation. A failed negotiation may still produce useful authorized learning evidence. A successful pair is not automatically a qualified FIU.

The current implementation does not learn a path or negotiate terms; it supplies a reproducible seed for MET and FIU experiments. MTE (Minimal Threshold Evolution) motivates testing minimal repairs and reuse before introducing new structures.

## 13. Governance and commitment boundary

Execution, disclosure, retention, training and transfer permissions are independent. Mutual qualification is not an order, reservation, contract or payment. The consent function is a Boolean illustration only. A real commitment protocol requires atomic capacity reservation, expiry, concurrency control, identity, idempotency and dispute handling. Neither a cached PASS nor a previously granted permission guarantees present eligibility. Local registry rollback cannot reverse external effects.

## 14. Acceptance tests

| ID | Test | Evidence |
|---|---|---|
| AT01 | Nine initial pair outcomes | Executable |
| AT02 | Demand passes while supply fails (payment) | Executable |
| AT03 | Demand passes while supply fails (capacity) | Executable |
| AT04 | Missing lead creates residual | Executable |
| AT05 | Lead delta resolves D3/S3 | Executable |
| AT06 | Lead delta rejects D1/S3 | Executable |
| AT07 | Unaffected pairs preserved | Executable |
| AT08 | Stale echo rejected | Executable |
| AT09 | Capacity delta removes two eligible edges | Executable |
| AT10 | Incremental operation counts | Executable |
| AT11 | Final cache equals independent full oracle | Executable |
| AT12 | Denied call does not imply negative evidence | Executable |
| AT13 | Foreign correlation rejected | Executable |
| AT14 | Mutual consent separately required | Executable illustration |
| AT15 | Semantic delta and mapping requalification | Proposed |
| AT16 | Concurrent allocation and reservation | Proposed |
| AT17 | Autonomous perspective discovery | Proposed |
| AT18 | Real distributed authorization and evidence provenance | Proposed |

## 15. Testable research hypotheses

H1: Reciprocal qualification reduces false feasible edges relative to unilateral demand qualification, measured against independently labeled bilateral feasibility. H2: Dependency-aware recalling reduces repeated work under sparse profile changes, compared with both full recomputation and a conventional incremental join. H3: Retained cooperation paths amortize discovery and qualification costs under recurring interactions, compared with fixed adapters and fresh discovery. H4: Residual-directed negotiation improves feasible cooperation discovery without increasing unauthorized disclosure, compared with full-profile exchange under equal budgets. H3 and H4 are not tested by this reference code.

## 16. Open residuals and cross-domain relay

Explore non-isomorphic metric spaces, many-to-many matching, multi-objective preference conflicts, strategic misreporting, incentive compatibility, evidence uncertainty, correlated capacity, privacy-preserving localization and bounded negotiation. Compare with constraint programming, bipartite matching, market design and conventional distributed service discovery. Mutual Mountain-Echo is not a substitute for those algorithms; they may become qualified local intelligence assets.

DSMEI owns reciprocal interaction; SISL owns reusable secondary structures and dependency maintenance; MET owns method learning; FIU owns qualified flow composition; BUSI owns growing partner and organization intelligence. These are proposed research responsibilities, not established performance claims.

## 17. Engineering conclusion

Discover mutually feasible relationships before attempting commitment. Preserve independent objectives and local authority. Reuse qualified interaction methods, recall only affected responsibilities where justified, and verify cooperation independently. Mutual Mountain-Echo is a candidate general interaction primitive, not proof of universal market efficiency or autonomous co-evolution.
