# EX-007 — Algorithm Refactoring and Intelligence-Ready Asset Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Release:** v0.1.0  
**Status:** Synthetic executable laboratory; proposed architecture, not a production benchmark.  
**Related work within the repository:** SPEC-011 (algorithm refactoring), SPEC-010 (in-situ growth), SPEC-018 (validation and governance), EX-003–EX-006.

## 1. Research objective

Transform existing algorithms into Intelligence-Ready Assets (IRAs) without unnecessarily replacing their internal implementations. Test whether explicit responsibility, applicability, evidence and governance interfaces enable qualified direct calling, bounded composition and controlled reuse.

The central hypothesis is that historical algorithmic intelligence can be inherited through interfaces, while method selection and composition become separate learning objects. Refactoring is not synonymous with rewriting, and orchestration is not inherently superior to a standalone algorithm.

## 2. Experimental systems

System A owns the procurement objective, partner mapping, calling control and final decision. System B owns catalog data and existing local algorithms. B publishes a minimal Intelligence Handshaking Profile (IHP), not its private implementation or complete intelligence structure. A chooses a qualified method or a bounded composition based on that projection. B independently checks authorization and applicability before execution.

Site X denotes an authorized shared cooperation contract, not a mandatory third server. A may retain qualified partner-selection experience; B may retain local regression and execution experience; X may retain only jointly authorized contract information.

## 3. Deterministic fixture

All prices are USD cents, travel masses grams (device plus charger), and runtime minutes under a fixed office workload. Missing runtime is not zero. The objective is price <= 100000, mass <= 1400 and runtime >= 540.

| Subject | Price | Travel mass | Measured runtime |
|---|---:|---:|---:|
| P1 | 95000 | 1200 | 600 |
| P2 | 80000 | 1700 | 840 |
| P3 | 85000 | 1300 | missing |

Expected initial outcomes: P1 POSITIVE, P2 NEGATIVE, P3 PARTIAL. A later authorized measurement of 660 minutes for P3 changes its outcome to POSITIVE. The fixture assumes qualified measurements; it does not establish real-world measurement quality.

## 4. Historical algorithm assets

Preserve three existing scalar predicates and a standalone full-scan algorithm. The scalar predicates return True, False or None. The standalone algorithm evaluates all three predicates for every subject. It is the regression baseline and remains available as a qualified direct method.

An additional staged composition first calls the price and mass methods, then calls runtime only where the first two constraints pass. This composition is generated as a candidate rather than assumed qualified. Its applicability is restricted to conjunctive eligibility decisions without a requirement to report every failed predicate.

## 5. IRA contract

Represent an IRA as `(id, version, R, I, Q, f, O, V, K)`:

| Field | Responsibility |
|---|---|
| id, version | Stable method identity and revision |
| R | Explicit intelligence responsibility |
| I | Input types, units, semantics and dependencies |
| Q | Applicability and qualification conditions |
| f | Preserved executable implementation or adapter |
| O | Output and evidence contract |
| V | Verification procedure and regression fixtures |
| K | Authorization, budget, retention and disclosure policy |

The public IHP projects the authorized subset of these fields. A method reference binds to a specific version and contract. A wrapper must not silently change units, null semantics, side effects or numerical tolerances. For methods with side effects, read-only testing is insufficient; this lab intentionally excludes such methods.

## 6. Minimal refactoring procedure

1. Inventory the historical algorithm and freeze its observable baseline behavior.
2. Identify its intelligence responsibility and semantic input/output contract.
3. Wrap the existing implementation; do not modify its computational core.
4. Add authorization, version and applicability checks at the interface.
5. Attach evidence lineage and an independently specified verification oracle.
6. Publish an authorized capability projection and test direct invocation.
7. Generate candidate compositions only when a task residual or economic opportunity justifies them.
8. Qualify candidates before activation; retain the standalone fallback.

## 7. Algorithm Solo versus Symphony

Solo: A calls the full-scan IRA once; B executes its historical method in situ. Symphony: A calls a qualified composite method reference; B executes the local predicate IRAs through a staged calling path. Internal echoes carry predicate identity and result; grouping produces a subject-level decision. A receives only the authorized decision projection.

The composition does not claim a complete evidence report for rejected subjects. A skipped predicate is NOT_EVALUATED, not UNKNOWN or FAIL. If the task requires complete evidence, the standalone method is selected. Both paths are compared on the same decision projection, not on unequal evidence completeness.

## 8. Qualification and method learning

Separate generation, execution and verification (MET). The generator proposes a staged path; the executor runs it; the verifier compares it with a separately specified truth-table oracle and the preserved baseline. The lab enumerates 27 combinations of passing, failing and missing values across three predicates. The candidate is qualified only within this finite test domain and declared semantics.

Lifecycle: CANDIDATE -> ISOLATED -> QUALIFIED -> ACTIVE. Contract changes suspend reuse until requalification. Failed candidates are rejected, not silently retained as active methods. This is a deterministic candidate-selection demonstration, not autonomous open-ended method generation.

## 9. Executable reference lab

Save the following block as `ex007.py` and run `python3 ex007.py` (Python 3.10+, standard library only).

```python
from dataclasses import dataclass
from itertools import product

# Historical implementations: unchanged by the adapter.
def price(x): return None if x is None else x <= 100000
def mass(x): return None if x is None else x <= 1400
def runtime(x): return None if x is None else x >= 540

FUNCS = (price, mass, runtime)
NAMES = ('price', 'travel_mass', 'office_runtime')
SKIP = 'NOT_EVALUATED'

def decision(values):
    if False in values: return 'NEGATIVE'
    if all(v is True for v in values): return 'POSITIVE'
    if any(v is True for v in values): return 'PARTIAL'
    return 'UNKNOWN'

def legacy(row):
    return decision([f(x) for f, x in zip(FUNCS, row)])

@dataclass(frozen=True)
class IRA:
    id: str
    version: int
    responsibility: str
    implementation: object
    def call(self, value, *, authorized, version):
        if not authorized: raise PermissionError(self.id)
        if version != self.version: raise ValueError('stale contract')
        return self.implementation(value)

assets = tuple(IRA(n, 1, n, f) for n, f in zip(NAMES, FUNCS))

def execute(row, *, staged=False, authorized=True, version=1):
    if not authorized: raise PermissionError('catalog')
    if version != 1: raise ValueError('stale profile')
    echoes = []
    for a, x in zip(assets, row):
        if staged and False in echoes:
            echoes.append(SKIP)
        else:
            echoes.append(a.call(x, authorized=authorized, version=version))
    return decision(echoes), echoes, sum(v != SKIP for v in echoes)

# Separate truth-table oracle; does not call the historical predicates.
def oracle(states):
    if 'F' in states: return 'NEGATIVE'
    if states == ('T', 'T', 'T'): return 'POSITIVE'
    if 'T' in states: return 'PARTIAL'
    return 'UNKNOWN'

values = ({'T':95000,'F':110000,'U':None},
          {'T':1200,'F':1700,'U':None},
          {'T':600,'F':480,'U':None})
for states in product('TFU', repeat=3):
    row = tuple(v[s] for v,s in zip(values, states))
    assert legacy(row) == oracle(states)
    assert execute(row)[0] == oracle(states)
    assert execute(row, staged=True)[0] == oracle(states)

rows = {'P1':(95000,1200,600), 'P2':(80000,1700,840),
        'P3':(85000,1300,None)}

def batch(staged):
    results = {k:execute(v, staged=staged) for k,v in rows.items()}
    return {k:v[0] for k,v in results.items()}, sum(v[2] for v in results.values())

solo, cs = batch(False)
symphony, cp = batch(True)
assert solo == symphony == {'P1':'POSITIVE','P2':'NEGATIVE','P3':'PARTIAL'}
assert (cs, cp) == (9, 8)
assert execute(rows['P2'], staged=True)[1] == [True, False, SKIP]
assert execute(rows['P3'], staged=True)[1][-1] is None
assert execute((85000,1300,660), staged=True)[0] == 'POSITIVE'
assert all(a.implementation is f for a,f in zip(assets,FUNCS))

for kwargs, error in [({'authorized':False},PermissionError),
                      ({'version':2},ValueError)]:
    try: execute(rows['P1'], **kwargs)
    except error: pass
    else: raise AssertionError('gate failed')

# Illustrative control policy; cost units are assumed, not timed.
def choose(*, qualified, complete_evidence, expected_saving, overhead):
    return 'SYMPHONY' if qualified and not complete_evidence and expected_saving > overhead else 'SOLO'
assert choose(qualified=True,complete_evidence=False,expected_saving=1,overhead=0.2)=='SYMPHONY'
assert choose(qualified=True,complete_evidence=True,expected_saving=1,overhead=0.2)=='SOLO'
assert choose(qualified=False,complete_evidence=False,expected_saving=1,overhead=0)=='SOLO'
assert choose(qualified=True,complete_evidence=False,expected_saving=1,overhead=2)=='SOLO'
print('27 truth-table cases passed')
print('Decisions:', solo)
print('Predicate attempts: solo =', cs, '; symphony =', cp)
print('EX-007: all assertions passed')
```

## 10. Expected observations

Both methods produce the same eligibility decisions. Solo uses nine predicate attempts; the staged composition uses eight. P2's runtime is skipped after a decisive mass failure. P3's missing runtime is preserved as missing. No raw private catalog fields are needed in the decision projection.

The reference adapter is deliberately small: the full IRA schema, serialized IHP, network protocol and persistent registry are architectural extensions, not implemented features.

## 11. Computational economy

The measured operation count reduction in this fixture is `(9-8)/9 = 11.1%`. It is not a wall-clock speedup. A conventional short-circuit conjunction achieves the same saving and is an essential baseline. The scientific question is whether qualified composition and reuse can improve adaptation across heterogeneous methods and changing contracts, not whether short-circuiting is novel.

For N comparable tasks, retain a candidate only if quality gates pass and expected benefit exceeds build, validation, maintenance, migration and risk costs. A simplified economic condition is `N * (C_solo - C_composite) > C_build + C_verify + C_maintain`. Include orchestration and communication in the per-task costs. If the composite costs more, retain or restore the solo path.

## 12. Five levels of growing method intelligence

| Level | Learning object | Example |
|---|---|---|
| L1 | Parameter/configuration | Select a qualified threshold profile |
| L2 | Method selection | Solo versus staged evaluation |
| L3 | Method composition | Predicate order and conditional paths |
| L4 | Responsibility allocation | Caller versus responder qualification |
| L5 | Organization evolution | Extract a reusable composite FIU |

Only a fixed L2 policy and one manually proposed L3 candidate are exercised here. L1, L4 and L5 are research extensions. Method learning should support simplification and retirement as well as proliferation, consistent with Minimal Threshold Evolution (MTE).

## 13. Three-site retention and governance

A retains the qualified method reference, task scope, partner profile version and observed cost vector. B retains local method regression evidence and execution statistics. X may retain the shared decision contract and compatibility rules only with explicit permission. Execution, disclosure, training, retention and transfer authorizations are separate.

A runtime measurement delta invalidates dependent results, not automatically the method contract. A change from travel mass to device mass invalidates the semantic mapping and dependent composite qualification. A change to the full-evidence requirement changes applicability. Historical versions may be retained for audit where authorized, but stale methods must not execute as current methods.

## 14. Acceptance tests

| ID | Criterion | Coverage |
|---|---|---|
| AT01 | Preserve original predicate implementation identity | Executable |
| AT02 | Legacy behavior matches independent truth table | Executable |
| AT03 | Wrapped solo behavior matches oracle | Executable |
| AT04 | Staged decisions match oracle for 27 cases | Executable |
| AT05 | Missing evidence is not a negative | Executable |
| AT06 | Skipped predicate is explicitly marked | Executable |
| AT07 | New P3 evidence changes decision | Executable |
| AT08 | Unauthorized execution rejected | Executable |
| AT09 | Stale profile rejected | Executable |
| AT10 | Count predicate attempts consistently | Executable |
| AT11 | Unqualified candidate cannot be selected | Executable policy |
| AT12 | Full-evidence task selects solo | Executable policy |
| AT13 | Excess overhead selects solo | Executable policy |
| AT14 | Persistent versioned IHP and IRA registry | Future |
| AT15 | Independent external evidence verification | Future |
| AT16 | Authorized three-site retention and revocation | Future |
| AT17 | Networked comparative performance benchmark | Future |

## 15. Baselines and falsifiable hypotheses

Compare unchanged full scan, ordinary short-circuit evaluation, cached rule execution and IRA-based orchestration with equivalent authorization and output scope. Measure decision error, missing-evidence handling, total cost, adaptation effort, requalification latency and reuse frequency. H1: wrapping preserves behavior within the declared contract. H2: reusable qualified interfaces reduce integration effort under repeated heterogeneous tasks. H3: dependency-aware requalification reduces unnecessary rebuilding under local changes. H4: adaptive selection can outperform always-compose policies in mixed workloads. Only H1 receives finite synthetic evidence here; H2–H4 remain open.

## 16. Open residuals and relay directions

- Discover responsibility boundaries automatically from historical implementations and execution traces.
- Learn candidate calling paths while preserving independent qualification and rollback.
- Compare explicit differential-tree dispatch with learned ANN/Transformer proposals.
- Extract reusable composite FIUs when recurrence and economics justify it.
- Extend to SQL query planning, market-pattern matching and robotic control without assuming identical semantics or safety constraints.
- Study refactoring itself as a method-learning object, including when no refactoring is justified.

## 17. Conclusion

Algorithm Solo, Algorithm Symphony and Self-Evolving Intelligence Symphony are alternative levels of organization, not mandatory stages of replacement. Historical intelligence remains valuable. Qualified interfaces make it available for cooperation; controlled method learning may improve how it is used. The laboratory demonstrates a narrow executable foundation for this direction, while leaving autonomous generation, distributed execution and long-term intelligence growth to subsequent validation.
