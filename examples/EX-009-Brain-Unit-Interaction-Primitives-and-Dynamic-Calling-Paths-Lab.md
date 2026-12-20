# EX-009 — Brain Unit Interaction Primitives and Dynamic Calling Paths Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Release:** v0.1.0  
**Status:** Deterministic reference experiment; not a validated distributed implementation.  
**Primary specification:** `../specs/SPEC-013-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths.md`

## 1. Research objective

Demonstrate how a caller can discover a temporary cooperation path, qualify it against an explicit task contract, retain it with permission, and reuse or invalidate it as dependencies change. The experiment separates node competence from path competence and responsibility allocation. It does not assume that a successful conversation is already a learned method.

A prompt is one possible calling driver, not the universal interaction primitive. Structured requests, CCC constraints, residuals and qualified method references can all activate local intelligence.

## 2. Minimal experimental environment

Use two independent logical systems, A (procurement) and B (catalog), with three local Brain Units at B: price, travel mass and measured runtime. A owns the task and path selection. B owns local execution and authorization. X is a logical shared contract location, not a required server.

The synthetic task is to determine whether a laptop costs at most $1,000, weighs at most 1.4 kg including charger, and has measured office runtime of at least nine hours. No purchase or external action is performed.

| Subject | Price USD | Travel mass g | Measured runtime min |
|---|---:|---:|---:|
| P1 | 950 | 1200 | 600 |
| P2 | 800 | 1700 | 840 |
| P3 | 850 | 1300 | missing |

Use integer units. PASS, FAIL and UNKNOWN are predicate outcomes. A skipped predicate is NOT_EVALUATED, not UNKNOWN. A decisive qualified FAIL establishes NEGATIVE for this conjunctive task; all PASS establishes POSITIVE; otherwise the result is PARTIAL or UNKNOWN depending on available evidence.

## 3. Interaction primitive contract

| Primitive | Responsibility | Required guard |
|---|---|---|
| HANDSHAKE | Exchange authorized IHP projection | Identity, profile version |
| CALL | Activate a local responsibility | Qualified driver and execution permission |
| ECHO | Return scoped outcome and evidence reference | Correlation and disclosure permission |
| GROUP | Integrate compatible echoes | Subject, semantics and evidence lineage |
| CLARIFY | Resolve a semantic or contract ambiguity | Bounded request, no invented evidence |
| RECALL | Address a localized residual | Current dependency and residual scope |
| DELEGATE | Assign a responsibility to another unit | Explicit delegation permission and budget |
| QUALIFY | Verify a candidate result or path | Independent oracle or adequate evidence |
| RETAIN | Preserve a qualified asset | Separate retention permission |
| REVOKE | Withdraw future eligibility | Authorized lifecycle transition |

Every envelope should carry interaction ID, parent ID, sender, recipient, primitive, subject, contract version, scope, budget and relevant dependency references. These are logical fields, not a frozen wire protocol. Silence is not an echo. A transport acknowledgment is not a qualified result.

## 4. Responsibility separation

Node Intelligence selects and executes an applicable local method. Path Intelligence selects a sequence or graph of qualified calls, manages termination and integrates outcomes. Responsibility Allocation Intelligence decides which unit should own a computation or verification responsibility. Physical execution can be delegated without transferring task-level accountability.

The caller learns how to use the responder; the responder retains authority over its local intelligence. Neither needs the other's entire private structure.

## 5. Dynamic path discovery

Begin with a handshake. Discover the three advertised predicate capabilities and construct candidate orderings. For the decision-only contract, a qualified FAIL permits early termination. For the full-evidence contract, all three predicates must be attempted. These contracts must never be conflated.

Candidate paths are permutations of price, mass and runtime. This finite enumeration is a deliberately small discovery mechanism, not a general graph-search algorithm. Reject paths with missing capabilities, repeated nodes, stale versions or incompatible permissions. A path is a conditional execution policy, not simply a list of successful historical calls.

## 6. Qualification before retention

Generate candidates using the discovery subjects. Independently check each candidate against a truth-table oracle over all 27 combinations of three-valued predicate outcomes. The oracle is separate from the execution function. It is still a synthetic oracle, not external empirical evidence.

Rank only qualified candidates by operation count on discovery data. Use a deterministic tie-break. Evaluate the selected path on a separate holdout set without retuning. A path that passes this finite test is qualified only for the specified logical contract and dependency versions.

## 7. Dynamic calling trace

For P2, a mass-first path produces CALL(mass), ECHO(FAIL), GROUP(NEGATIVE). Price and runtime are not evaluated. For P3, all three calls are needed, and the runtime UNKNOWN becomes a directional residual. A later authorized measurement of 660 minutes permits a runtime-only RECALL if cached price and mass evidence remain valid. Otherwise re-evaluate the affected dependencies.

CLARIFY is appropriate for a changed definition of runtime; RECALL is appropriate for missing measurement evidence under an unchanged definition. They are not interchangeable. DELEGATE is allowed only to a qualified unit with explicit authority; it cannot expand the original request's permission.

## 8. Executable reference experiment

Save the following block as `ex009.py` and run `python3 ex009.py` (Python 3.9+, standard library only).

```python
from itertools import permutations, product

FIELDS = ('price', 'mass', 'runtime')
VERSION = 'office-v1'
TRAIN = [(950,1200,600), (800,1700,840), (850,1300,None)]
HOLDOUT = [(1100,1200,600), (900,1400,540), (900,1300,None)]

def predicate(field, value):
    if value is None:
        return 'UNKNOWN'
    ok = value <= 1000 if field == 'price' else (
        value <= 1400 if field == 'mass' else value >= 540)
    return 'PASS' if ok else 'FAIL'

def oracle(values):
    if 'FAIL' in values:
        return 'NEGATIVE'
    if values.count('PASS') == 3:
        return 'POSITIVE'
    return 'UNKNOWN' if values.count('UNKNOWN') == 3 else 'PARTIAL'

def execute(order, outcomes, full=False, budget=3):
    if set(order) != set(FIELDS) or len(order) != 3:
        raise ValueError('invalid path')
    trace, seen = [], {}
    for field in order:
        if len(seen) >= budget:
            return 'DEFERRED', seen, trace
        trace.append(('CALL', field))
        seen[field] = outcomes[field]
        trace.append(('ECHO', field, seen[field]))
        if seen[field] == 'FAIL' and not full:
            break
    if 'FAIL' in seen.values():
        result = 'NEGATIVE'
    elif all(seen.get(f) == 'PASS' for f in FIELDS):
        result = 'POSITIVE'
    elif all(seen.get(f) == 'UNKNOWN' for f in FIELDS):
        result = 'UNKNOWN'
    else:
        result = 'PARTIAL'
    trace.append(('GROUP', result))
    return result, seen, trace

def outcomes(row):
    return {f: predicate(f,v) for f,v in zip(FIELDS,row)}

def qualify(order):
    for vals in product(('PASS','FAIL','UNKNOWN'), repeat=3):
        data = dict(zip(FIELDS,vals))
        for full in (False, True):
            result, seen, _ = execute(order,data,full)
            assert result == oracle(list(vals))
            if full:
                assert len(seen) == 3
    return True

def cost(order, rows, full=False):
    return sum(len(execute(order,outcomes(r),full)[1]) for r in rows)

candidates = [p for p in permutations(FIELDS) if qualify(p)]
selected = min(candidates, key=lambda p: (cost(p,TRAIN),p))
assert selected[0] == 'mass'
assert cost(selected,TRAIN) == 7
assert cost(FIELDS,TRAIN,True) == 9
assert cost(FIELDS,TRAIN) == 8
for row in HOLDOUT:
    assert execute(selected,outcomes(row))[0] == oracle(list(outcomes(row).values()))

# Minimal lifecycle: qualification, retention, version and permission checks.
def retain(order, permission):
    if not permission or not qualify(order):
        return None
    return {'path':order, 'version':VERSION, 'active':True,
            'scope':'decision-only'}

def eligible(asset, version, permission, scope):
    return bool(asset and asset['active'] and permission
                and asset['version']==version and asset['scope']==scope)

asset = retain(selected,True)
assert retain(selected,False) is None
assert eligible(asset,VERSION,True,'decision-only')
assert not eligible(asset,'office-v2',True,'decision-only')
assert not eligible(asset,VERSION,False,'decision-only')
assert not eligible(asset,VERSION,True,'full-evidence')
asset['active'] = False  # authorized REVOKE simulation
assert not eligible(asset,VERSION,True,'decision-only')

# Residual-directed update, with unchanged price/mass dependencies assumed.
result, cache, _ = execute(selected,outcomes(TRAIN[2]))
assert result == 'PARTIAL' and cache['runtime'] == 'UNKNOWN'
cache['runtime'] = predicate('runtime',660)
assert oracle([cache[f] for f in FIELDS]) == 'POSITIVE'
assert execute(selected,outcomes(TRAIN[0]),budget=1)[0] == 'DEFERRED'
print('Qualified paths:',len(candidates))
print('Selected:',selected)
print('Discovery costs: full, fixed short-circuit, selected:',9,8,cost(selected,TRAIN))
print('Holdout costs: fixed, selected:',cost(FIELDS,HOLDOUT),cost(selected,HOLDOUT))
print('EX-009: all assertions passed')
```

## 9. Expected interpretation

Six candidate permutations qualify under the finite truth-table contract. The discovery set favors mass-first evaluation. The selected order is mass, price, runtime. The holdout set favors price-first evaluation, demonstrating that a locally successful calling path is not universally optimal. No path should be promoted solely because it wins on discovery data.

The code executes CALL, ECHO and GROUP traces, models qualification and retention gates, and simulates a localized recall and revocation. HANDSHAKE, CLARIFY and DELEGATE are specified interfaces, not implemented network primitives. The recall example assumes unchanged dependencies rather than implementing an IDG.

## 10. Computational economy

| Baseline | Discovery predicate attempts | Holdout predicate attempts |
|---|---:|---:|
| Full evaluation | 9 | 9 |
| Fixed price-first short circuit | 8 | 7 |
| Selected mass-first path | 7 | 8 |

Full evaluation supplies more evidence and is not interchangeable with decision-only execution. Fixed short-circuit is the stronger comparable baseline. Candidate enumeration, qualification, communication and lifecycle maintenance are additional costs, excluded from these predicate counts. The six discovery candidates together consume 48 predicate attempts; the exhaustive qualification loops incur further costs.

For comparable quality and permissions, retain a path economically only when expected reuse satisfies

`N * (C_explore - C_reuse) > C_build + C_maintain`.

Include verification, invalidation, communication and recovery in the relevant terms. If the difference is nonpositive, no positive reuse count guarantees savings under this model. A simple direct path may be preferable to a complex organization.

## 11. From temporary path to candidate FIU

A successful temporary path is an observation. A qualified reusable path adds an input/output contract, applicability, evidence, termination, version and authorization. A candidate Flow Intelligence Unit (FIU) additionally exposes a coherent responsibility, callable interface, verification method, dependency graph and lifecycle policy. Promotion to a qualified FIU requires separate integration and regression tests. A retained list of nodes is not automatically a FIU.

## 12. Three-site growth

Site A retains authorized path-selection experience and partner applicability. Site B retains its local method and evidence experience. Site X may retain a jointly authorized cooperation contract and compatible path interface. Sharing the path does not require sharing raw local data. Execution, disclosure, retention, training and transfer permissions remain distinct.

## 13. Lifecycle and control

Candidate → isolated execution → qualified → retained/active → suspended or retired. A semantic profile delta invalidates dependent paths; a measurement delta may invalidate only an outcome. Revocation prevents future reuse and invokes the applicable retention policy. It does not imply reversal of past external effects. Bound recursion, calls, depth and cost; on exhaustion return DEFERRED with unresolved scope. Detect cycles using the active call ancestry, not merely a global visited set, since legitimate repeated calls can occur in different branches.

## 14. Acceptance tests

| ID | Test | Coverage |
|---|---|---|
| AT01 | Six finite candidates qualify | Executable |
| AT02 | 27 truth combinations per path and mode | Executable |
| AT03 | Full evidence contract attempts all predicates | Executable |
| AT04 | Discovery cost and selection | Executable |
| AT05 | Holdout decision agreement | Executable |
| AT06 | Missing evidence remains PARTIAL | Executable |
| AT07 | Targeted runtime update | Simulated |
| AT08 | Retention denied without permission | Executable |
| AT09 | Profile version invalidation | Executable |
| AT10 | Reuse permission check | Executable |
| AT11 | Scope mismatch rejected | Executable |
| AT12 | Revocation blocks reuse | Simulated |
| AT13 | Budget exhaustion returns DEFERRED | Executable |
| AT14 | Network handshake and correlation | Future |
| AT15 | Authorized delegation and cycle detection | Future |
| AT16 | Dependency-aware concurrent updates | Future |
| AT17 | FIU promotion and independent integration verification | Future |

## 15. Testable research hypotheses

H1: Outcome-linked path experience reduces recurring discovery cost under stable task distributions. H2: Dependency-aware invalidation reduces requalification work without increasing stale-result acceptance. H3: Responsibility-aware delegation improves completion under heterogeneous capabilities relative to fixed routing. H4: Qualified path-to-FIU promotion improves reuse across task families without compromising local autonomy.

Test against fixed routing, ordinary workflow caching, short-circuit optimization and conventional DAG orchestration. Use held-out tasks, distribution shifts, authorization failures and comparable output contracts. Measure quality, unresolved residuals, latency, messages, compute, maintenance and verification cost. Do not infer general superiority from this toy example.

## 16. Open residuals and relay directions

Extend from permutations to branching and recursive paths; add a real IHP exchange, typed envelopes, capability discovery, explicit delegation, distributed budgets, IDG maintenance, persistent experience and independent qualification. Learn candidate generation separately from execution and verification, following MET. Apply MTE (Minimal Threshold Evolution) to controlled proliferation and simplification of paths. Explore explicit differential-tree dispatch and offline learned ranking only after the deterministic baseline is established.

DSMEI owns the qualified interaction primitive; SISL provides reusable secondary-structure organization; FIU research addresses flow intelligence units; BUSI addresses growing partner, cooperation and organization intelligence. These are complementary research responsibilities, not claims of implemented interoperability.

## 17. Conclusion

Intelligence interaction can produce reusable path intelligence, not merely consume node intelligence. Preserve the distinction between observed success, qualified method, authorized retention and autonomous learning. The next engineering step is to make interaction contracts themselves evolvable while preserving compatibility, evidence and governance.
