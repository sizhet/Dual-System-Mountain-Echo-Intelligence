# EX-016 — Cross-Domain DSMEI Application and Algorithm Refactoring Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Release:** v0.1.0  
**Status:** Synthetic executable reference experiment; cross-domain production claims remain hypotheses.

## 1. Research objective

Test whether a stable interaction skeleton can accommodate three heterogeneous domain algorithms without replacing their internal computational logic. The transfer object is the interaction and qualification method, not a universal domain similarity metric. The experiment follows SPEC-011 (algorithm refactoring), SPEC-015 (hybrid intelligence), SPEC-017 (responsibility discovery), SPEC-018 (governance), and the caller-side mapping amendment in DISC-008. EX-015 supplies the conceptual integration baseline.

## 2. Research questions

Can independently owned systems expose sufficient capability information for qualified calling? Can a caller select a suitable perspective without knowing the responder's private representation? Can a shared orchestration skeleton preserve legacy decisions, unknowns and boundaries? When is refactoring preferable to retaining a standalone algorithm? Can a transferred skeleton be qualified independently in a new domain?

## 3. Stable skeleton and variable intelligence

```mermaid
flowchart TD
 S[Domain seed] --> H[IHP and caller-side mapping]
 H --> Q[Qualified driver]
 Q --> A[Admission and local dispatch]
 A --> E[Legacy method in situ]
 E --> G[Echo admission and grouping]
 G --> R[Decision and residual]
 R --> V[Independent transfer qualification]
 V --> X[Authorized reusable cooperation contract]
 R --> H
```

The return edge is bounded and conditional, not an unconditional loop. The stable skeleton owns correlation, version checks, authorization, budget, echo integration and residual routing. Plugins own domain meaning, units, applicability, local computation and evidence interpretation. A shared skeleton does not imply shared private data or identical objectives.

## 4. Three domain contracts

| Domain | Caller perspective | Responder perspective | Qualification |
|---|---|---|---|
| Commerce | delivered price | landed_cents | at most 100000 cents |
| Commerce | travel mass | packed_g | at most 1400 g |
| Commerce | measured runtime | office_min | at least 540 min |
| Scheduling | completion deadline | finish_min | at most 120 min |
| Scheduling | machine capacity | free_slots | at least 2 slots |
| Scheduling | setup duration | changeover_min | at most 15 min |
| Knowledge | topic relevance | topic_match | verified Boolean true |
| Knowledge | evidence availability | verified_sources | at least 2 sources |
| Knowledge | response deadline | reply_min | at most 60 min |

Scheduling assumes a fixed task, time origin and resource snapshot; it does not solve job-shop optimization. Knowledge matching is a toy capability screen, not a truth or expertise estimator. Source count does not establish statistical independence. Commerce is a read-only procurement screen, not a purchase action.

## 5. Intelligence-ready asset (IRA)

Represent each adapted algorithm by `(id, version, responsibility, input, applicability, implementation, output, verification, governance)`. Preserve the legacy function and wrap it with an explicit contract. An adapter must not silently change the threshold, unit, population, measurement conditions or missing-value policy. A domain-specific implementation may be replaced later only after separate qualification. The caller owns task-level perspective selection; the responder owns local execution and its capability projection.

## 6. Synthetic fixtures and independent expected outcomes

| Domain | Subject | Local values in contract order | Expected |
|---|---|---|---|
| Commerce | P1 | 95000, 1200, 600 | PASS |
| Commerce | P2 | 80000, 1700, 840 | FAIL |
| Commerce | P3 | 85000, 1300, missing | UNKNOWN |
| Commerce | H1 | 100000, 1400, 540 | PASS |
| Commerce | H2 | 100001, 1400, 540 | FAIL |
| Scheduling | P1 | 100, 3, 10 | PASS |
| Scheduling | P2 | 130, 3, 10 | FAIL |
| Scheduling | P3 | 100, missing, 10 | UNKNOWN |
| Scheduling | H1 | 120, 2, 15 | PASS |
| Scheduling | H2 | 120, 2, 16 | FAIL |
| Knowledge | P1 | true, 3, 40 | PASS |
| Knowledge | P2 | false, 3, 40 | FAIL |
| Knowledge | P3 | true, missing, 40 | UNKNOWN |
| Knowledge | H1 | true, 2, 60 | PASS |
| Knowledge | H2 | true, 1, 60 | FAIL |

P rows are development fixtures; H rows are withheld from adapter design in the conceptual protocol but authored together here. They are boundary regression cases, not statistically independent empirical holdouts.

## 7. Executable reference lab

Python 3.10+, standard library only. The code models local calls in one process. The legacy methods are independent domain predicate functions; the flat baseline uses the same functions to isolate orchestration overhead. The manually specified expected outcomes are a second check.

```python
from dataclasses import dataclass
from itertools import product

PASS, FAIL, UNKNOWN = 'PASS', 'FAIL', 'UNKNOWN'

def le(x, limit):
    return UNKNOWN if x is None else PASS if x <= limit else FAIL

def ge(x, limit):
    return UNKNOWN if x is None else PASS if x >= limit else FAIL

def topic(x):
    return UNKNOWN if x is None else PASS if x is True else FAIL

# Existing domain algorithms: unchanged by the adapter.
legacy = {
    'commerce': (lambda x: le(x, 100000), lambda x: le(x, 1400),
                 lambda x: ge(x, 540)),
    'scheduling': (lambda x: le(x, 120), lambda x: ge(x, 2),
                   lambda x: le(x, 15)),
    'knowledge': (topic, lambda x: ge(x, 2), lambda x: le(x, 60)),
}
profiles = {
    'commerce': ('landed_cents', 'packed_g', 'office_min'),
    'scheduling': ('finish_min', 'free_slots', 'changeover_min'),
    'knowledge': ('topic_match', 'verified_sources', 'reply_min'),
}
needs = {
    'commerce': ('delivered_price', 'travel_mass', 'measured_runtime'),
    'scheduling': ('deadline', 'capacity', 'setup'),
    'knowledge': ('relevance', 'evidence', 'response_deadline'),
}
fixtures = {
    'commerce': [(95000,1200,600),(80000,1700,840),(85000,1300,None),
                 (100000,1400,540),(100001,1400,540)],
    'scheduling': [(100,3,10),(130,3,10),(100,None,10),
                   (120,2,15),(120,2,16)],
    'knowledge': [(True,3,40),(False,3,40),(True,None,40),
                  (True,2,60),(True,1,60)],
}
expected = [PASS, FAIL, UNKNOWN, PASS, FAIL]

def group(values):
    return FAIL if FAIL in values else PASS if all(v == PASS for v in values) else UNKNOWN

@dataclass(frozen=True)
class Driver:
    domain: str
    subject: int
    perspective: str
    local_key: str
    version: int
    correlation: str

@dataclass(frozen=True)
class Echo:
    driver: Driver
    result: str

versions = dict.fromkeys(legacy, 1)
permissions = dict.fromkeys(legacy, True)
# Human-qualified mappings: no autonomous semantic discovery claimed.
mappings = {d: dict(zip(needs[d], profiles[d])) for d in legacy}
qualified_versions = dict(versions)

def make_driver(d, i, p):
    return Driver(d, i, p, mappings[d][p], qualified_versions[d], f'{d}:{i}:{p}')

def respond(driver):
    d = driver.domain
    if not permissions[d]:
        raise PermissionError('execution denied')
    if driver.version != versions[d]:
        raise ValueError('stale contract')
    if mappings[d].get(driver.perspective) != driver.local_key:
        raise ValueError('unqualified mapping')
    j = profiles[d].index(driver.local_key)
    return Echo(driver, legacy[d][j](fixtures[d][driver.subject][j]))

def admit(driver, echo):
    if echo.driver != driver or echo.result not in (PASS, FAIL, UNKNOWN):
        raise ValueError('foreign or malformed echo')
    return echo.result

def run(d, i, budget=3, short=True):
    results = {}
    for p in needs[d]:
        if len(results) >= budget:
            break
        driver = make_driver(d, i, p)
        results[p] = admit(driver, respond(driver))
        if short and results[p] == FAIL:
            break
    complete = [results.get(p, UNKNOWN) for p in needs[d]]
    residual = [p for p in needs[d] if results.get(p) == UNKNOWN]
    skipped = [p for p in needs[d] if p not in results]
    return group(complete), len(results), residual, skipped

def flat(d, i, short=False):
    values = []
    for f, x in zip(legacy[d], fixtures[d][i]):
        values.append(f(x))
        if short and values[-1] == FAIL:
            break
    return group(values), len(values)

def blocked(fn, error):
    try:
        fn()
    except error:
        return
    raise AssertionError('expected rejection')

# Exhaustive three-valued logic oracle, independent expression.
for v in product((PASS, FAIL, UNKNOWN), repeat=3):
    oracle = {0: UNKNOWN, 3: PASS}.get(v.count(PASS), UNKNOWN)
    if any(x == FAIL for x in v):
        oracle = FAIL
    assert group(v) == oracle

full_total = short_total = integrated_total = 0
for d in legacy:
    observed = [run(d, i) for i in range(5)]
    assert [r[0] for r in observed] == expected
    assert [flat(d,i)[0] for i in range(5)] == expected
    assert [flat(d,i,True)[0] for i in range(5)] == expected
    assert observed[2][2] == [needs[d][1 if d != 'commerce' else 2]]
    assert run(d,0,budget=1)[0] == UNKNOWN
    assert len(run(d,0,budget=1)[3]) == 2
    f = sum(flat(d,i)[1] for i in range(5))
    s = sum(flat(d,i,True)[1] for i in range(5))
    k = sum(r[1] for r in observed)
    full_total += f; short_total += s; integrated_total += k
    print(d, 'full / flat-short / DSMEI:', f,s,k)

# Governance and correlation tests.
d = 'commerce'
a = make_driver(d,0,needs[d][0])
b = make_driver(d,1,needs[d][0])
blocked(lambda: admit(a,respond(b)), ValueError)
permissions[d] = False
blocked(lambda: respond(a), PermissionError)
permissions[d] = True
versions[d] = 2
blocked(lambda: respond(a), ValueError)
assert run('scheduling',0)[0] == PASS
assert run('knowledge',0)[0] == PASS
# Explicitly simulated requalification after independent review.
qualified_versions[d] = 2
assert run(d,0)[0] == PASS
print('Totals:', full_total,short_total,integrated_total)
print('EX-016: all assertions passed')
```

## 8. Interpretation of operation counts

A leaf attempt is one invocation of a domain predicate, including one returning UNKNOWN. Mapping lookup, admission, echo construction, validation, serialization, network, training and maintenance costs are excluded. Full evaluation and short-circuit evaluation provide different evidence coverage; compare them only under a decision-only contract. The flat short-circuit baseline is the fair computational comparator for this narrow experiment. No speedup over that baseline is expected.

## 9. Transfer qualification protocol

Freeze the skeleton and its invariants before adding a new plugin. Document semantic mapping and units; preserve the original algorithm; compare boundary, missing-data and adversarial cases against independent expectations. Test permissions, stale contracts, correlation and budgets. Evaluate costs with identical output scope. Only then authorize the plugin and its cooperation contract. A new domain does not inherit qualification merely because the skeleton was previously qualified.

## 10. Three-site growth

Site A retains caller mappings and qualified partner experience. Site B retains local algorithms and evidence. Site X is the logical location of authorized shared contracts and reusable interaction methods. Execution permission does not imply disclosure, retention, training or transfer permission. The reference code simulates only execution permission and contract versions; it does not implement separate stores or real identities.

## 11. Residual-driven evolution

An UNKNOWN predicate creates a semantic or evidence residual. A skipped predicate is NOT EVALUATED, not negative evidence. A budget stop leaves unresolved responsibilities visible. Evidence updates can permit targeted recall; semantic changes require contract requalification. In production, an IDG should propagate invalidation to dependent mappings and composite paths. This lab demonstrates domain-local version invalidation only.

## 12. From solo to symphony

A standalone algorithm remains preferable when its scope and cost suffice. Refactoring exposes its qualified responsibility as a callable asset. A symphony combines such assets under explicit contracts. A self-evolving symphony additionally learns which responsibilities, mappings and paths to generate, retain, simplify or retire. The third stage is a research objective, not a demonstrated property of this code.

## 13. Computational economy and MTE

For equal output quality and authorization, let `B = N*(c_solo-c_adapted) - C_adapter - C_verify - C_maintain - C_migrate - C_risk`. Include communication and runtime qualification in per-call costs. If the adapted method costs more per call, direct computational savings alone cannot justify it. Independently quantify reuse across callers, maintenance locality and newly enabled cooperation. MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer. Do not conflate them. Prefer the smallest justified structural change, including no change.

## 14. Acceptance tests

| ID | Requirement | Evidence |
|---|---|---|
| AT01 | Preserve commerce decisions | executable |
| AT02 | Preserve scheduling decisions | executable |
| AT03 | Preserve knowledge decisions | executable |
| AT04 | Boundary equality accepted | executable fixtures |
| AT05 | Boundary violation rejected | executable fixtures |
| AT06 | Missing evidence remains unknown | executable |
| AT07 | Localize missing perspective | executable |
| AT08 | Budget stop preserves unresolved scope | executable |
| AT09 | Foreign echo rejected | executable |
| AT10 | Unauthorized execution rejected | executable |
| AT11 | Stale contract rejected | executable |
| AT12 | Unaffected domains remain usable | executable |
| AT13 | Recovery under new version | simulated qualification |
| AT14 | Three-valued grouping | 27 executable cases |
| AT15 | Real network interoperability | proposed |
| AT16 | Autonomous mapping discovery | proposed |
| AT17 | Independent empirical transfer qualification | proposed |
| AT18 | End-to-end lifecycle cost advantage | proposed |

## 15. Testable hypotheses and baselines

H1: a frozen skeleton reduces adapter engineering effort across held-out domains compared with separately developed integrations. Measure implementation time, changed lines, defects and maintenance effort. H2: dependency-local requalification reduces maintenance work under controlled semantic changes compared with global rebuilding. H3: learned caller mappings reduce discovery cost versus fixed adapters and conventional schema matching at equal correctness. H4: qualified cross-domain responsibility reuse reduces lifecycle cost compared with shared libraries and conventional workflow engines. Reject each hypothesis if the advantage disappears under equal quality and full costs. Use independent domain teams and preregistered workloads where feasible.

## 16. Cross-repository responsibilities and limitations

DSMEI owns interaction and transfer qualification; SISL owns secondary structure organization; MET owns method generation, execution and verification; FIU owns reusable flow composition; BUSI owns partner, cooperation and organization intelligence. One primary research home, multiple qualified research links. Potential applications extend to SI-SQL, geoscience and market informetrics, but require their own domain contracts and evidence. This toy lab does not implement actual scheduling, search ranking, autonomous Mountain-Echo discovery, differential trees, ANN/Transformer training, security enforcement or distributed orchestration. It demonstrates a reusable interface pattern, not universal applicability.

## 17. Relay invitation

Extend the experiment with a genuinely unseen domain, a non-isomorphic representation, competing objectives, and an independently authored oracle. Compare a conventional adapter, workflow engine and DSMEI implementation. Publish failures and residuals as well as successful transfer. The next research step is to test cross-system interaction under supply-demand asymmetry and changing partner capabilities, rather than merely adding more static plugins.
