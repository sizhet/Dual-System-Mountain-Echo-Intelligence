# EX-015 — End-to-End DSMEI Integrated MVP Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Executed synthetic reference experiment; proposed production architecture  
**Dependencies:** SPEC-001–018; DISC-008 (Caller-Side Perspective Mapping and Intelligence Handshaking); EX-001–014.

## 1. Research objective

Integrate the previously isolated intelligence responsibilities into a minimal end-to-end loop. The objective is not to replace existing algorithms, but to make qualified local methods callable, composable, reusable and evolvable across independently governed systems. The lab tests the interfaces of a deliberately small deterministic implementation, not the general effectiveness of autonomous intelligence.

## 2. System boundary and architecture

System A owns the procurement objective and caller-side perspective selection. System B owns local product evidence and computation. Site X is a logical shared location for authorized cooperation assets, not necessarily a third server. The reference implementation represents all three in one process.

```mermaid
flowchart TD
 A[Seed and caller control plane] --> M[Caller-side perspective mapping]
 B[Responder IHP] --> M
 M --> D[Qualified calling driver]
 D --> E[Responder local execution and echo]
 E --> G[Caller grouping and decision]
 G --> R[Residual localization]
 R --> D
 G --> V[Independent path qualification]
 V --> X[Authorized shared path registry]
 X --> A
 B --> I[Profile delta and dependency invalidation]
 I --> M
 I --> X
```

The caller learns how to use the responder; the responder publishes its capabilities and controls local execution; both sides verify their interaction. The implementation uses a small explicit lookup table rather than a differential tree. It simulates direct calling after mapping discovery, not a distributed Mountain-Echo search engine.

## 3. Seed, Delta and Residual

The seed asks for a laptop costing at most 100,000 cents, with travel mass at most 1,400 grams and measured light-office runtime at least 540 minutes. These are conjunctive requirements. A seed expresses the task, not necessarily a complete query. An evidence delta updates a measured value; a semantic delta changes the meaning of a capability. A residual identifies the unresolved requirement and may motivate a targeted recall. Missing evidence is not a negative echo.

## 4. Canonical synthetic fixtures

| Subject | Price (cents) | Device (g) | Charger (g) | Office runtime (min) | Oracle |
|---|---:|---:|---:|---:|---|
| P1 | 95000 | 1100 | 100 | 600 | PASS |
| P2 | 80000 | 1300 | 400 | 840 | FAIL |
| P3 | 85000 | 1200 | 100 | missing | UNKNOWN |
| H1 | 100001 | 1000 | 100 | 600 | FAIL |
| H2 | 100000 | 1250 | 150 | 540 | PASS |

H1 and H2 are execution holdouts, not evidence of generalization to new semantic categories. P3 later receives a synthetic measured runtime of 660 minutes. All quantities are exact integers to avoid floating-point boundary ambiguity.

## 5. Intelligence Handshaking Profile and mapping

B publishes field identity, semantic scope and version. A selects the matching capability and retains it only when authorized. A rejects device-only mass for a travel-mass requirement. Runtime measured under heavy load cannot silently substitute for light-office runtime. A production IHP additionally needs authenticated identity, provenance, units, workload definitions, authorization, resource limits and profile-delta signatures. The lab uses trusted in-memory tuples as a minimal substitute.

## 6. Generalized Calling Driver and control plane

A driver is represented by subject, field, correlation and remaining leaf budget. The mapping determines its semantic contract. A qualified mapping permits direct dispatch; an absent mapping triggers bounded candidate enumeration. Failure to locate a compatible mapping yields NOT_UNDERSTOOD. The control plane uses a fixed mass-first candidate path and stops on decisive failure under a decision-only contract. A full-evidence contract would require all predicates, including those skipped by early termination. The budget limits leaf execution only, not total search or communication cost.

## 7. Per-node echo and integration

B evaluates a local predicate and emits correlation, subject, field, contract and result. A groups the results by requirement. FAIL dominates conjunction; PASS requires all three positive results; otherwise the decision is UNKNOWN. NOT_AUTHORIZED, NOT_UNDERSTOOD and DEFERRED remain distinct interaction statuses even when the overall decision is unresolved. Skipped fields are absent from the trace, not negative. The lab uses synchronous trusted responses; a production echo admission layer must reject foreign correlation, replay, invalid signatures, stale evidence and duplicate roots. It must not infer statistical independence from echo count.

## 8. Three-site intelligence growth

| Site | Retained intelligence | Evolution trigger |
|---|---|---|
| A | Qualified perspective cache and task evidence | Mapping discovery or profile delta |
| B | Local measured evidence and local predicate implementation | New measurement or semantic revision |
| X | Authorized version-bound cooperation path | Qualification and retention decision |

The shared registry is logical. Retention, execution, disclosure, training and transfer are separate permissions. In this lab the shared registry is an authorized local simulation; no actual external transfer or training takes place. The evidence cache is updated only when retention is permitted.

## 9. Method learning and qualification

The candidate mass-first path is human-proposed. A separate truth-table oracle checks all 27 combinations of PASS, FAIL and UNKNOWN for decision equivalence. Duplicate or missing responsibilities are rejected. This is a minimal generation–execution–verification separation at the function level, not independent organizational verification. The retained path is a candidate FIU interface, not a qualified FIU. No autonomous path generation, ANN training or Transformer inference is claimed. A production verifier must bind qualification to code identity, semantic scope, evidence and current dependency versions.

## 10. Evidence delta and targeted recall

Initially P3 is unresolved because runtime evidence is missing. When a new measurement arrives, only runtime is recalled. The retained price and travel-mass echoes remain applicable under the unchanged fixture assumptions. The new composite decision is PASS. In a real system, cached evidence requires freshness, subject identity, correlation lineage and dependency checks; the reference code uses trusted fixture identity and explicitly controlled updates.

## 11. Semantic delta and recovery

B changes runtime from office_minutes v1 to heavy_load_minutes v2. A invalidates the runtime mapping and all runtime evidence; X removes the dependent path. Price and mass mappings remain intact. The incompatible runtime call is rejected before leaf execution. Restoring office_minutes at v3 requires a new mapping and path check. This simulates dependency-aware recovery, not a full persistent IDG or distributed rollback. The truth-table check does not independently prove the restored measurement semantics; those are supplied by the trusted fixture. No external side effects are reversed.

## 12. Executable reference implementation

Save the following as `ex015.py` and run `python3 ex015.py` (Python 3.10+, standard library only).

```python
from dataclasses import dataclass
from itertools import product

P,F,U='PASS','FAIL','UNKNOWN'
@dataclass(frozen=True)
class Row:
    price:int; device:int; charger:int; runtime:int|None
rows={'P1':Row(95000,1100,100,600),'P2':Row(80000,1300,400,840),'P3':Row(85000,1200,100,None),'H1':Row(100001,1000,100,600),'H2':Row(100000,1250,150,540)}
fields=('price','mass','runtime')
profile={'price':('price_cents',1),'mass':('travel_grams',1),'runtime':('office_minutes',1)}
expected={'price':'price_cents','mass':'travel_grams','runtime':'office_minutes'}
permissions={'execute':True,'disclose':True,'retain':True,'train':False,'transfer':False}
cache={}; evidence={}; shared={}; trace=[]
counts={'mapping':0,'leaf':0,'reuse':0}
def combine(values):
    return F if F in values else P if all(v==P for v in values) else U

def oracle(r):
    if r.price>100000 or r.device+r.charger>1400 or (r.runtime is not None and r.runtime<540): return F
    return U if r.runtime is None else P

def mapping(field):
    current=profile[field]
    if cache.get(field)==current:
        counts['reuse']+=1; return current
    # Caller selects from responder's published capabilities.
    for candidate in (('device_grams',current[1]),current) if field=='mass' else (current,):
        counts['mapping']+=1
        if candidate[0]==expected[field]:
            if permissions['retain']: cache[field]=candidate
            return candidate
    return None

def call(subject,field,correlation,budget):
    if not permissions['execute'] or not permissions['disclose']: return 'NOT_AUTHORIZED'
    if budget[0]<=0: return 'DEFERRED'
    contract=mapping(field)
    if contract is None: return 'NOT_UNDERSTOOD'
    budget[0]-=1; counts['leaf']+=1
    r=rows[subject]
    value={'price':r.price,'mass':r.device+r.charger,'runtime':r.runtime}[field]
    result=U if value is None else (P if (value>=540 if field=='runtime' else value<= {'price':100000,'mass':1400}[field]) else F)
    echo=(correlation,subject,field,contract,result)
    trace.append(echo)
    if permissions['retain']: evidence[subject,field]=echo
    return result

def run(subject,correlation,order=fields,budget=3,short=True):
    out={}; remaining=[budget]
    for field in order:
        out[field]=call(subject,field,correlation,remaining)
        if short and out[field]==F: break
    decision=F if F in out.values() else P if len(out)==3 and all(v==P for v in out.values()) else U
    return decision,out

def qualify_path(order):
    if len(order)!=3 or set(order)!=set(fields): return False
    # Separate truth-table oracle; no training labels used here.
    for vals in product((P,F,U),repeat=3):
        d=dict(zip(fields,vals)); observed=[]
        for f in order:
            observed.append(d[f])
            if d[f]==F: break
        got=combine(observed)
        target={0:P,1:U,2:F}[max({P:0,U:1,F:2}[v] for v in vals)]
        if got!=target: return False
    return True

assert qualify_path(('mass','price','runtime'))
assert not qualify_path(('mass','price','price'))
order=('mass','price','runtime')
if permissions['retain'] and qualify_path(order): shared['path']=(order,dict(profile))
initial={s:run(s,'initial-'+s,order) for s in ('P1','P2','P3')}
assert [initial[s][0] for s in initial]==[P,F,U]
assert 'runtime' not in initial['P2'][1]
assert counts['leaf']==7
assert counts['mapping']==4
assert counts['reuse']==4
for s in ('H1','H2'): assert run(s,'holdout-'+s,order)[0]==oracle(rows[s])
assert counts['leaf']==12
# Evidence delta: targeted recall, not a new semantic mapping.
rows['P3']=Row(85000,1200,100,660)
assert call('P3','runtime','recall-P3',[1])==P
assert combine([evidence['P3',f][-1] for f in fields])==P
assert counts['leaf']==13
# Semantic delta: invalidate affected mappings, cached evidence and path.
profile['runtime']=('heavy_load_minutes',2)
cache.pop('runtime',None)
for k in list(evidence):
    if k[1]=='runtime': del evidence[k]
shared.pop('path',None)
assert 'mass' in cache and 'price' in cache
assert call('P1','runtime','drift',[1])=='NOT_UNDERSTOOD'
assert 'path' not in shared
assert run('P1','budget',order,budget=0)[0]==U
permissions['execute']=False
assert call('P1','price','denied',[1])=='NOT_AUTHORIZED'
permissions['execute']=True
assert not permissions['train'] and not permissions['transfer']
# Recovery is a new version, not silent reuse of old qualification.
profile['runtime']=('office_minutes',3)
assert call('P1','runtime','recovery',[1])==P
assert cache['runtime']==('office_minutes',3)
assert qualify_path(order)
shared['path']=(order,dict(profile))
print('Initial decisions:',[initial[s][0] for s in initial])
print('Initial leaf attempts: 7; five-subject attempts: 12; targeted recall: 1')
print('Final counters:',counts)
print('EX-015: all assertions passed')
```

## 13. Observed results

The reference code was executed with all assertions passing. Initial decisions were PASS, FAIL, UNKNOWN. The initial three subjects required seven leaf attempts and four mapping candidate checks; four subsequent mapping lookups reused the cached contracts. The five-subject discovery-plus-holdout workload required twelve leaf attempts. Targeted P3 recall required one additional leaf attempt. Including the semantic-drift and recovery scenarios, the final counters were six mapping candidate checks, fourteen leaf attempts and ten cache reuses. These are operation counts, not elapsed time or network cost.

## 14. Baselines and computational economy

| Decision-only workload | Leaf attempts |
|---|---:|
| Full flat evaluation, five subjects | 15 (analytical count) |
| Flat mass-first short circuit | 12 (analytical count) |
| Integrated mass-first DSMEI | 12 (executed count) |
| Full reevaluation of P3 after delta | 3 (analytical count) |
| Targeted P3 recall | 1 (executed count) |

The flat short-circuit baseline has the same leaf count and less orchestration overhead. A conventional versioned cache can also achieve targeted recall. DSMEI's proposed advantage is the ability to discover, qualify, organize and evolve cross-system cooperation methods, not an inherent speedup on this toy task. For equivalent output scope and quality, let B be build and qualification cost, M cumulative maintenance and recovery cost, and c0 and c1 total per-use costs including communication and validity checks. Retention is economically justified under the simplified model when N(c0-c1)>B+M. No empirical cost parameters are supplied. Mandatory correctness and authorization gates cannot be traded for economic benefit.

## 15. Acceptance tests and evidence status

| ID | Test | Status |
|---|---|---|
| AT01 | Initial positive, negative, unresolved decisions | Executed |
| AT02 | Reject duplicate path responsibility | Executed |
| AT03 | All 27 three-valued decision cases | Executed |
| AT04 | Early stop skips runtime on P2 | Executed |
| AT05 | Initial mapping and cache counts | Executed |
| AT06 | Holdout decision agreement | Executed |
| AT07 | Five-subject leaf count | Executed |
| AT08 | Targeted runtime recall | Executed |
| AT09 | Updated P3 decision | Executed |
| AT10 | Unaffected mappings survive semantic delta | Executed |
| AT11 | Incompatible runtime rejected | Executed |
| AT12 | Dependent path removed | Executed |
| AT13 | Zero budget cannot yield positive decision | Executed |
| AT14 | Execution denial blocks call | Executed |
| AT15 | Training and transfer permissions distinct in fixture | Executed state check only |
| AT16 | New runtime version remapped | Executed |
| AT17 | Authenticated echo admission and replay resistance | Proposed |
| AT18 | Distributed revocation and recovery | Proposed |
| AT19 | Autonomous path generation and independent verification | Proposed |
| AT20 | End-to-end measured cost against equally gated baselines | Proposed |

## 16. Testable hypotheses and next implementation increments

H1: Caller-side mapping reuse reduces repeated discovery cost under stable partner profiles. Compare with equally qualified conventional adapters. H2: Dependency-local invalidation reduces maintenance work without increasing stale-result acceptance. Compare with full invalidation and a standard dependency cache. H3: Residual-directed recall reduces recomputation under localized evidence changes. Measure total cost and decision agreement. H4: Learned cooperation paths improve performance under changing workloads relative to fixed paths, after accounting for discovery, qualification and maintenance. H5: Separately governed explicit and implicit methods improve coverage without weakening mandatory gates; compare with explicit-only and learned-only systems.

Increment 1: separate A and B processes with authenticated read-only messages and trace validation. Increment 2: implement versioned IHP, typed residuals, persistent evidence lineage and dependency-aware registry. Increment 3: introduce candidate generation, independent holdouts, explicit tree dispatch and offline learned ranking. Increment 4: add recursive composition, independently governed retention and recovery, and benchmark complete lifecycle costs. Each increment must preserve the prior decision contract or explicitly version it.

## 17. Research responsibility and open relay

DSMEI owns qualified cross-system interaction; MET owns method generation, execution and verification; SISL owns reusable secondary structures and IDG; FIU owns flow-unit integration; BUSI owns growing partner, cooperation and organization intelligence; EFI provides the open-ended evolution research context. MTE means Minimal Threshold Evolution, not Method Evolution and Transfer. The integrated lab is a minimal executable skeleton rather than a completed implementation of all preceding specifications. It deliberately leaves real transport, autonomous learning, independent evidence acquisition, full governance enforcement and production security as open research responsibilities.

**Engineering principle:** Discover where uncertain; call directly where qualified; compute where responsible; retain where authorized and justified; evolve with dependency-aware verification.
