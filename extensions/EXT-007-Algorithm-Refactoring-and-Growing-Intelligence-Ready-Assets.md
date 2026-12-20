# EXT-007 — Algorithm Refactoring and Growing Intelligence-Ready Assets

**Research program:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Status:** Research extension; proposed architecture and bounded executable illustration  
**Version:** 0.1.0-draft

## 1. Abstract

Existing algorithms embody accumulated human intelligence. DSMEI proposes to preserve that intelligence while making its responsibilities discoverable, callable, composable, independently verifiable, and capable of controlled evolution. This extension investigates the transition from Algorithm Solo to Algorithm Symphony and ultimately to Self-Evolving Intelligence Symphony. Its central research object is not merely the algorithm but the method of refactoring, qualifying, selecting, and organizing algorithms. An Intelligence-Ready Asset (IRA) is a candidate engineering abstraction for this transition. The extension proposes minimal necessary refactoring, conditional inheritance, multi-granularity composition, lifecycle economics, and a research roadmap. It does not claim that autonomous refactoring or self-evolving orchestration has already been achieved.

## 2. Research motivation and boundaries

A mature sorting algorithm, spatial index, SQL query, scheduling solver, or numerical estimator need not be rewritten merely because it enters an AI-native environment. Its historical validation may be valuable within its original applicability domain. What is often missing is an explicit contract through which another system can discover its responsibility, interpret its inputs and outputs, assess its applicability, and invoke it under appropriate authority.

Conventional APIs, service wrappers, component architectures, and workflow engines already provide much of this infrastructure. The distinctive research hypothesis is that the production and evolution of such interfaces and compositions can themselves become qualified method-learning objects. Wrapping an algorithm alone is not evidence of that hypothesis.

The design principle is **Refactoring Rather Than Replacement; Conditional Intelligence Inheritance Rather Than Reinvention**. Replacement remains appropriate when an inherited algorithm is incorrect, unsafe, obsolete, or demonstrably inferior within the relevant contract.

## 3. Three evolutionary stages

| Stage | Responsibility | Qualification target |
|---|---|---|
| Algorithm Solo | Execute one bounded computation | Local algorithm contract |
| Algorithm Symphony | Coordinate several qualified responsibilities | Joint task contract, dependencies, resources |
| Self-Evolving Intelligence Symphony | Generate, test, retain and revise organization methods | Method-learning loop and governance |

These stages are capability levels, not mandatory migration steps. A qualified solo algorithm may remain the cheapest and safest solution. A symphony is justified only by additional task coverage or lifecycle benefit. A self-evolving symphony must be able to simplify, retire, or return to a solo method as well as proliferate.

## 4. Intelligence-Ready Asset contract

Define the logical asset as

`IRA = (id, version, R, I, Q, f, O, V, K)`

| Field | Meaning |
|---|---|
| id, version | Stable identity and immutable revision |
| R | Intelligence responsibility and explicit exclusions |
| I | Typed inputs, units, scope and required evidence |
| Q | Applicability conditions and dependency versions |
| f | Implementation or qualified implementation reference |
| O | Output semantics, residuals and evidence provenance |
| V | Verification procedure, regression suite and qualification record |
| K | Authority, resource limits, retention and lifecycle policy |

The tuple is a logical contract, not a frozen wire format. An IRA may wrap a pure function, an SQL procedure, a model, a human-assisted process, or a composite FIU. Its Intelligence Handshaking Profile (IHP) exposes only the authorized projection needed for interaction. A self-described capability is not a qualification record. A method reference is not permission to execute it.

For an algorithm with external effects, the contract additionally identifies idempotency, commitment boundaries, compensation options and irreversible effects. A registry rollback cannot be assumed to reverse actions already performed.

## 5. Minimal necessary refactoring

A proposed progression is:

1. Record the legacy algorithm, original scope, dependencies and regression evidence.
2. Identify the responsibility needed by a caller and its semantic residuals.
3. Add an adapter or contract without changing the validated computational core where possible.
4. Compare the adapter against the legacy implementation on the original domain.
5. Independently qualify any newly claimed domain or composition.
6. Publish an authorized IHP projection and retain the versioned asset only when justified.
7. Monitor residuals, drift, resource consumption and authorization changes.

Minimal Threshold Evolution (MTE) motivates the smallest justified intervention, not the smallest number of edited lines. A thin adapter that silently changes units or missing-value semantics is not a minimal valid intervention. A larger repair may be necessary to meet the contract.

A useful refactoring ladder is metadata-only registration, typed adapter, responsibility extraction, internal algorithm repair, and replacement. The control plane should compare these alternatives rather than default to the most elaborate one.

## 6. Stable skeleton and pluggable intelligence

A stable skeleton defines task-level obligations: admission, localization, execution, echo qualification, grouping and residual handling. Plugins implement specific responsibilities. A plugin can be substituted only when its semantic and resource contract is compatible with the composition.

```mermaid
flowchart TD
 A[Legacy algorithm] --> B[Responsibility discovery]
 B --> C[Minimal adapter and IRA contract]
 C --> D[Independent regression and qualification]
 D --> E[Authorized IHP and registry]
 E --> F[Calling Driver and Calling Path]
 F --> G[Qualified composite method]
 G --> H[Candidate FIU]
 G --> J[Residual and cost evidence]
 J --> B
```

The skeleton is itself versioned. Its stability is relative to a declared interface and is not an exemption from verification. In SISL terms, primary and secondary responsibilities are relative to the problem and may change when a structure is reused elsewhere.

## 7. Calling and orchestration

The caller owns task-level selection and qualification of target perspectives and drivers. The responder publishes qualified capability projections and retains authority over local execution. Physical translation may be delegated without transferring task-level responsibility.

CPTU identifies compatible perspectives; Calling Driver Intelligence generates a qualified invocation; Calling Path Intelligence organizes calls into a task method. Per-node Echo Intelligence admits the call, selects a local method, executes it in situ and qualifies the response. Grouping verifies the joint decision and localizes residuals. Direct invocation is preferred when the method and applicability are already qualified; bounded Mountain-Echo exploration is appropriate when uncertainty remains.

A negative echo, missing evidence, denied authorization and skipped computation are distinct states. A decision-only short-circuit contract may permit skipped predicates; a full diagnostic contract may not. Local qualification does not establish global resource feasibility or consent.

## 8. Five levels of refactoring method learning

| Level | Learning object | Example |
|---|---|---|
| L1 | Parameter or configuration | Select an applicable threshold |
| L2 | Method selection | Choose an index or exact scan |
| L3 | Method composition | Combine qualified mass and price predicates |
| L4 | Responsibility allocation | Move a computation to its qualified data owner |
| L5 | Organization evolution | Extract, merge or retire a reusable cooperation method |

Each level can be studied separately. Parameter tuning does not establish L5 learning. Method Evolution and Transfer (MET) separates generation, execution and verification: a generator proposes a refactoring; an isolated executor evaluates it; an independent verification responsibility checks the task contract and evidence. Retention requires separate authority and positive justification. Human-designed proposals are a legitimate MVP but must be identified as such.

## 9. Conditional inheritance and recursive composition

A child IRA may inherit an implementation, regression cases, semantic fragments or a calling path from its mother. Inherited evidence is valid only under its recorded assumptions. Changing a workload definition, unit, data source or authority can invalidate a previously valid qualification.

Method lineage records origin; the Intelligence Dependency Graph (IDG) records actual reliance. A child that replaces a dependency need not be invalidated by changes to the removed dependency. Conversely, an unrelated asset sharing a live dependency may require requalification.

A qualified composite path can become a candidate FIU with a stable external responsibility. Encapsulation must expose material uncertainty, resource bounds, dependency changes and residuals. Node, edge, path and composite qualification are separate. Recursive invocation requires a depth or work budget and an explicit termination policy. Authorization is not automatically transitive.

## 10. Lifecycle economics

For an admissible alternative a, define

`C(a,N) = B(a) + N*c(a) + M(a) + V(a) + R(a)`

where B is construction/migration, c is recurring execution and communication, M is maintenance, V is qualification, and R is expected recovery cost under declared assumptions. N is the expected number of uses over the evaluation horizon. Risk and correctness gates remain noncompensatory; a low modeled cost cannot justify a forbidden or incorrect method.

If a baseline costs 10 units per use and an adapted method costs 6 with 28 units of additional fixed lifecycle cost, the modeled net benefit is `4*N - 28`. Seven uses break even; eight yield a strictly positive benefit. These are hypothetical units, not measured performance. Sensitivity analysis should vary demand, drift, verification effort and failure costs. Conventional caching, RPC and workflow composition must be included as strong baselines.

## 11. Executable illustration: preserving a legacy predicate

The following Python 3 example uses synthetic laptop records and a hand-written adapter. It preserves the original device-mass predicate while introducing a distinct travel-mass responsibility. The travel contract includes a charger and uses integer grams. Missing charger evidence is UNKNOWN, not zero. The example compares a full decision oracle, conventional short-circuit evaluation, and an IRA-based dispatch with identical decision-only semantics.

```python
from dataclasses import dataclass
from itertools import product

PASS, FAIL, UNKNOWN = 'PASS', 'FAIL', 'UNKNOWN'

def legacy_mass(device_g, limit_g):
    return UNKNOWN if device_g is None else PASS if device_g <= limit_g else FAIL

def travel_mass(device_g, charger_g, limit_g):
    if device_g is None or charger_g is None:
        return UNKNOWN
    return legacy_mass(device_g + charger_g, limit_g)

def conjunction(values):
    return FAIL if FAIL in values else UNKNOWN if UNKNOWN in values else PASS

@dataclass(frozen=True)
class IRA:
    id: str
    version: int
    scope: str
    dependency: int
    fn: object

    def call(self, row, current, allowed):
        if not allowed:
            raise PermissionError(self.id)
        if self.dependency != current:
            raise RuntimeError('stale dependency')
        return self.fn(row)

rows = [
    (1100,100,95000,600),
    (1300,400,80000,840),
    (1200,None,85000,None),
    (1400,0,100000,540),
    (1400,1,100001,539),
]

def price(r):
    return UNKNOWN if r[2] is None else PASS if r[2] <= 100000 else FAIL

def runtime(r):
    return UNKNOWN if r[3] is None else PASS if r[3] >= 540 else FAIL

def mass(r):
    return travel_mass(r[0],r[1],1400)

assets = [IRA('travel',1,'travel',1,mass),
          IRA('price',1,'price',1,price),
          IRA('runtime',1,'measured-office',1,runtime)]

# Preserve the original algorithm's behavior on its declared domain.
for d in [None,0,1399,1400,1401,1700]:
    assert legacy_mass(d,1400) == (UNKNOWN if d is None else PASS if d <= 1400 else FAIL)
assert legacy_mass(1300,1400) == PASS
assert travel_mass(1300,400,1400) == FAIL
assert travel_mass(1200,None,1400) == UNKNOWN

def evaluate(row, mode):
    values = []
    for i, fn in enumerate([mass,price,runtime]):
        v = assets[i].call(row,1,True) if mode == 'ira' else fn(row)
        values.append(v)
        if mode != 'full' and v == FAIL:
            break
    return conjunction(values), len(values)

results = {m:[evaluate(r,m) for r in rows] for m in ['full','short','ira']}
expected = [PASS,FAIL,UNKNOWN,PASS,FAIL]
for vals in results.values():
    assert [v for v,n in vals] == expected
counts = {m:sum(n for v,n in vals) for m,vals in results.items()}
assert counts == {'full':15,'short':11,'ira':11}

# Reject a semantically incorrect adapter on a discriminating fixture.
wrong = lambda r: legacy_mass(r[0],1400)
assert wrong(rows[1]) != mass(rows[1])

# Composition oracle for all finite three-valued input combinations.
for a,b,c in product([PASS,FAIL,UNKNOWN],repeat=3):
    assert conjunction([conjunction([a,b]),c]) == conjunction([a,b,c])

for current,allowed,error in [(2,True,RuntimeError),(1,False,PermissionError)]:
    try:
        assets[0].call(rows[0],current,allowed)
    except error:
        pass
    else:
        raise AssertionError('gate failed')

# Actual dependency edges, not lineage edges.
deps = {'travel_adapter':{'travel_contract'},
        'procurement':{'travel_adapter','price_method'},
        'device_method':{'device_contract'}}
def affected(root):
    seen = {root}
    while True:
        nxt = seen | {k for k,v in deps.items() if v & seen}
        if nxt == seen:
            return seen - {root}
        seen = nxt
assert affected('travel_contract') == {'travel_adapter','procurement'}
assert 4*7-28 == 0 and 4*8-28 > 0
print('Decisions:', expected)
print('Predicate calls:', counts)
print('Affected:', sorted(affected('travel_contract')))
print('EXT-007: all assertions passed')
```

The example assumes valid nonnegative integer mass and price inputs and an already established measurement scope. It does not implement a general input validator, authentication service, persistent registry, real distributed execution or autonomous refactoring. The adapter is manually designed. The dependency example calculates affected identifiers rather than performing production invalidation. The three-valued check establishes associativity for this finite conjunction, not arbitrary workflow correctness.

## 12. Evidence and comparative interpretation

The synthetic records include an exact threshold, missing evidence and a discriminating case where device mass passes but travel mass fails. Full evaluation requires fifteen predicate calls; short-circuit and IRA dispatch require eleven each. These counts exclude adapter overhead, qualification, communication and maintenance. The ordinary short-circuit baseline achieves the same reduction, so no unique DSMEI speed advantage follows. The experiment demonstrates a bounded semantic separation and execution gate, not autonomous intelligence growth.

The proposed next experiment should use independently maintained legacy modules and a held-out set of responsibility changes. Measure correct qualified assets produced per unit of total engineering effort, not merely number of generated adapters. Freeze the test contract before candidate generation. Include rejected proposals and inconclusive cases in the denominator.

## 13. Testable hypotheses

| ID | Hypothesis | Strong baseline | Falsification condition |
|---|---|---|---|
| H1 | Minimal adapters preserve useful historical intelligence at lower migration cost | Manual API modernization | No cost reduction at matched regression coverage |
| H2 | Explicit responsibility contracts reduce semantic misuse | Typed API with schema validation | Equal or higher semantic error rate |
| H3 | Residual-driven refactoring improves adaptation efficiency | Issue-driven manual repair | No improvement in qualified repairs per effort |
| H4 | Dependency-aware requalification reduces unnecessary work | Incremental build and contract testing | Missed invalidations or no lifecycle benefit |
| H5 | Mother-child IRA inheritance improves reuse | Versioned component library | Adaptation cost or failure rate not improved |
| H6 | Hybrid explicit/implicit proposals improve method production | Template search and neural-only proposal | No improvement at matched verification budget |

Report confidence intervals or repeated-run distributions where stochastic methods are used. Separate task coverage, semantic correctness, authorization violations, qualification effort, latency and maintenance cost. Do not collapse mandatory safety gates into a compensatory score.

## 14. MVP validation roadmap

Phase 1: register two read-only legacy algorithms with typed adapters, explicit applicability and regression suites. Verify independent execution and qualified echoes across two processes.

Phase 2: introduce versioned IHPs, a persistent registry, semantic delta notifications and dependency-aware requalification. Compare against conventional service discovery and incremental maintenance.

Phase 3: generate candidate adapters and compositions using explicit rules and an optional offline model. Isolate execution; evaluate on held-out semantic changes; retain only independently qualified candidates. Record generation, execution and verification costs separately.

Phase 4: study recursive FIU composition, resource-constrained organization and controlled responsibility extraction. Add concurrency, reservation, revocation and recovery tests before any external effects. Test simplification and retirement as first-class evolution actions.

## 15. Cross-domain applicability and research interfaces

Potential domains include SQL predicate pushdown and query generation, industrial scheduling, market event-pattern matching, spatial search, robotics and scientific workflows. In each domain the legacy algorithm remains a historical asset with a bounded responsibility. For example, a market-pattern search stage may expose candidate occurrences without claiming final match accuracy; a fine-matching stage must independently qualify its scoring contract. A spatial index may return candidates without guaranteeing nearest-neighbor completeness unless boundary handling is verified.

DSMEI owns qualified cross-system interaction and composition; SISL owns secondary structure discovery and responsibility separation; MET owns method generation, execution, verification and transfer; NCII studies conditional inheritance; FIU studies recursive flow encapsulation; BUSI studies cooperation and organization evolution; EFI studies open-ended evolution. These are research interfaces, not claims that the respective implementations are complete.

## 16. Open residuals and conclusion

Open questions include automatic responsibility extraction from opaque legacy code, discovery of semantic preconditions, evidence independence, safe composition of stateful algorithms, economic estimation under drift, and governance of learned refactoring policies. Another question is when repeated adapter patterns justify an independently qualified secondary structure rather than another local wrapper. The decision must compare local repair, existing reuse, reallocation, extraction, merge/retirement and deferral.

**Preserve qualified historical intelligence; refactor only as necessary; learn the methods of refactoring and organization; retain new intelligence only with evidence, authority and justified lifecycle benefit.**

The long-term hypothesis is that existing algorithm ecosystems can become growing intelligence ecosystems without discarding their accumulated computational knowledge. The executable illustration is a small engineering foothold, not a demonstration of that long-term outcome.
