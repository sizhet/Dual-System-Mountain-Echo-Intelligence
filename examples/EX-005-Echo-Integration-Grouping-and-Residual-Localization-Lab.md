# EX-005 — Echo Integration, Grouping, and Residual Localization Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Release target:** v0.1.0  
**Status:** Executed deterministic reference experiment; proposed broader research architecture  
**Dependencies:** SPEC-008, SPEC-009, SPEC-015, SPEC-018; EX-001 through EX-004; DISC-008.

## 1. Objective

Isolate caller-side integration from responder-side computation. A collection of locally qualified echoes does not automatically constitute a qualified global conclusion. The caller must organize evidence, detect common provenance, preserve conflicts and identify the smallest useful next computation. This lab uses synthetic procurement data and requires no neural model or network service.

## 2. Responsibility boundary

The responder owns its local evidence and execution. The caller owns task-level interpretation, perspective grouping, decision and adaptive recalling. Both verify the interaction. Integration does not grant access to private evidence or permission to train on it. A shared cooperation asset requires separate authorization. This follows the caller-side mapping principle of DISC-008.

## 3. Experimental task

Accept a product only when total purchase price is at most USD 1,000, travel mass at most 1.4 kg, and measured office runtime at least nine hours. The fixture assumes a single measurement protocol and compatible subject identity. Price and mass evidence are already mapped. Runtime advertisements are not qualified measurements.

| Subject | Price (USD) | Mass (kg) | Runtime evidence (h) |
|---|---:|---:|---|
| P1 | 950 | 1.2 | 10 (two echoes, one root); 8 (another root) |
| P2 | 800 | 1.7 | 14 |
| P3 | 850 | 1.3 | missing; advertisement 11 (unqualified) |

P1 is deliberately conflicted. P2 has a decisive counterexample. P3 has partial evidence. A subsequent qualified measurement supplies 11 hours for P3. No real product is represented.

## 4. Echo contract

Each echo carries a correlation identifier, subject, perspective, unit, value or explicit missingness, evidence root, version, qualification and authorization. In production, root identity must be verified against provenance; it cannot be trusted merely because a sender supplies it. Qualification flags in this fixture are stipulated, not independently authenticated. Distinct roots are not proof of statistical independence.

## 5. Integration pipeline

```mermaid
flowchart TD
 A[Echo collection] --> B[Admission and correlation]
 B --> C[Subject and perspective grouping]
 C --> D[Provenance deduplication and version selection]
 D --> E[Predicate qualification]
 E --> F[Conjunctive decision]
 E --> G[Directional residuals]
 G --> H[Bounded adaptive recalling]
 H --> A
 F --> I[Authorized retention]
```

Admission rejects incompatible units, stale correlation, unauthorized or unqualified evidence. Duplicate message IDs are idempotent in the fixture. Production must additionally authenticate payloads and reject conflicting reuse of an ID. Grouping must precede aggregation; a runtime value cannot compensate for excessive mass.

## 6. Differential organization

A proposed differential tree first partitions by subject, then perspective, then provenance root and version. Alternative perspective orders are legitimate when their costs and recall are measured. The reference uses nested dictionaries rather than a complete differential tree. A production tree should maintain reverse dependencies from evidence to affected predicates and decisions. Boundary-sensitive grouping and approximate localization require separate qualification.

## 7. Two-Ways CCC and common evidence

For two echo groups with comparable root sets A and B, compute common roots A ∩ B and directional differences A \\ B and B \\ A. For example, {test1,test4} and {test1,test5} share test1, while test4 and test5 remain directional. The common block should not be counted twice. This is a set-based demonstration of the common/differential responsibility, not a complete CCC encoding algorithm. Similar values from different roots must not be collapsed solely because they agree. Shared calibration or training data can induce dependence across distinct roots.

## 8. Scoring tree and uncertainty

The differential organization localizes evidence; a scoring tree organizes evaluation and decision. Here the root is a hard conjunction with price, mass and runtime leaves. A leaf is PASS, FAIL, UNKNOWN or CONFLICT. A decisive qualified FAIL implies NEGATIVE even if other leaves remain unresolved; all PASS implies POSITIVE; otherwise any PASS implies PARTIAL, and no PASS implies UNKNOWN. Conflicts are retained explicitly as residuals. The overall status never erases the leaf states.

For a future soft scoring experiment, if X is a vector of comparable numerical estimators with covariance matrix Σ and fixed weights w, Var(wᵀX)=wᵀΣw. This requires an appropriate estimator model and covariance evidence; it does not turn an arbitrary echo score into a probability of truth. Hard constraints remain gates. No covariance estimation or learned scoring is implemented here.

## 9. Directional residual localization

A residual identifies subject, perspective, missing or conflicting evidence, applicable contract and the desired next operation. P1 requires conflict clarification (measurement protocol, calibration, or a qualified adjudication); P3 requires a measured runtime. P2 does not need further computation for the current conjunctive rejection, although other objectives may still require it. Unknown, unauthorized, deferred and negative responses are not interchangeable.

## 10. Adaptive recalling and termination

Select a residual only when authorized and useful under the remaining budget. For P3 request the runtime measurement, not the entire catalog. The fixture supplies a synthetic version-2 result for root test3. A newer version supersedes the old value within that root only. P1 remains conflicted. In deployment, each recall needs a fresh correlation ID linked to the parent task; the reference uses one logical correlation scope for simplicity. Stop when the decision is sufficient, the budget expires, no qualified operation is available, or repeated calls yield no progress. Record unresolved residuals at termination. Stopping is not resolution.

## 11. Executable reference

Save the following Python 3.10+ code as `ex005.py` and run `python ex005.py`. It uses only the standard library. Assertions exercise deterministic semantics, not real-world evidence quality.

```python
from dataclasses import dataclass, replace
from collections import defaultdict

@dataclass(frozen=True)
class Echo:
    id: str
    subject: str
    perspective: str
    value: float | None
    root: str
    version: int = 1
    qualified: bool = True
    authorized: bool = True
    call: str = 'C1'
    unit: str = 'h'

LIMIT = {'price': 1000, 'mass': 1.4, 'runtime': 9}
UNIT = {'price':'USD','mass':'kg','runtime':'h'}

def integrate(echoes, call='C1'):
    groups = defaultdict(dict)
    seen = set()
    rejected = []
    for e in echoes:
        if e.call != call or not e.authorized or not e.qualified or e.perspective not in LIMIT or e.unit != UNIT[e.perspective]:
            rejected.append(e.id); continue
        if e.id in seen: continue
        seen.add(e.id)
        key = (e.subject,e.perspective)
        old = groups[key].get(e.root)
        if old is None or e.version > old.version:
            groups[key][e.root] = e
        elif e.version == old.version and e.value != old.value:
            raise ValueError('inconsistent same-version evidence')
    return groups,rejected

def evaluate(groups, subject):
    states, residuals = {}, []
    for p, threshold in LIMIT.items():
        roots = groups.get((subject,p),{})
        votes = {e.value >= threshold if p=='runtime' else e.value <= threshold for e in roots.values() if e.value is not None}
        state = 'CONFLICT' if len(votes)>1 else 'PASS' if votes=={True} else 'FAIL' if votes=={False} else 'UNKNOWN'
        states[p]=state
        if state in ('CONFLICT','UNKNOWN'):
            residuals.append((subject,p,state))
    overall = 'NEGATIVE' if 'FAIL' in states.values() else 'POSITIVE' if all(v=='PASS' for v in states.values()) else 'PARTIAL' if 'PASS' in states.values() else 'UNKNOWN'
    return overall,states,residuals

def e(id,s,p,v,r,**kw): return Echo(id,s,p,v,r,unit=UNIT[p],**kw)
base=[e('a','P1','price',950,'invoice1'),e('b','P1','mass',1.2,'scale1'),e('c','P1','runtime',10,'test1'),e('d','P1','runtime',10,'test1'),e('e','P2','price',800,'invoice2'),e('f','P2','mass',1.7,'scale2'),e('g','P2','runtime',14,'test2'),e('h','P3','price',850,'invoice3'),e('i','P3','mass',1.3,'scale3'),e('j','P3','runtime',None,'test3'),e('k','P3','runtime',11,'advert',qualified=False),e('l','P1','runtime',8,'test4')]
g,rejected=integrate(base)
assert rejected==['k']
assert len(g['P1','runtime'])==2
assert evaluate(g,'P1')[1]['runtime']=='CONFLICT'
assert evaluate(g,'P2')[0]=='NEGATIVE'
assert evaluate(g,'P3')[0]=='PARTIAL'
assert evaluate(g,'P3')[2]==[('P3','runtime','UNKNOWN')]
assert integrate(base+[base[0]])[0]==g
assert integrate(base+[replace(base[0],id='foreign',call='C0')])[1]==['k','foreign']
assert integrate(base+[replace(base[0],id='private',authorized=False)])[1]==['k','private']
assert integrate(base+[replace(base[0],id='wrongunit',unit='cents')])[1]==['k','wrongunit']
# New evidence supersedes the missing measurement, not unrelated roots.
update=e('m','P3','runtime',11,'test3',version=2)
g2,_=integrate(base+[update])
assert evaluate(g2,'P3')[0]=='POSITIVE'
assert evaluate(g2,'P1')==evaluate(g,'P1')
assert evaluate(g2,'P2')==evaluate(g,'P2')
assert integrate(base+[update,replace(update,id='old',version=1,value=2)])[0]==g2
# Two-Ways CCC: shared versus directional root sets.
left={'test1','test4'}; right={'test1','test5'}
assert (left&right,left-right,right-left)==({'test1'},{'test4'},{'test5'})
for s in ('P1','P2','P3'): print(s,evaluate(g,s), '=>',evaluate(g2,s)[0])
print('EX-005: all assertions passed')
```

## 12. Observed reference results

| Subject | Initial result | Runtime leaf | After P3 update |
|---|---|---|---|
| P1 | PARTIAL | CONFLICT | PARTIAL |
| P2 | NEGATIVE | PASS | NEGATIVE |
| P3 | PARTIAL | UNKNOWN | POSITIVE |

The reference was executed successfully during document preparation; all embedded assertions passed. P1 has three admitted runtime messages but only two distinct provenance roots. Their independence is not established. P3's unqualified advertisement is rejected. The new P3 measurement resolves its missing-evidence residual without resolving P1's conflict.

## 13. Computational economy

A full predicate-decision recomputation for three subjects requires nine leaf evaluations. A dependency-aware implementation could evaluate only the changed P3 runtime leaf and recombine its parent decision: one leaf evaluation rather than nine, or 88.9% fewer leaf evaluations in that update phase. Across an initial nine and one update, the modeled counts are 10 versus 18 (44.4% fewer). These are analytical operation counts, not measured performance. The supplied reference deliberately rebuilds groups and reevaluates subjects for transparent regression checks; it does not implement the incremental index. Include admission, provenance checks, communication, dependency maintenance, verification and recovery in a real benchmark. Compare against conventional deduplication, incremental materialized views and rule engines under identical semantics.

## 14. Growing integration intelligence

Record grouping decisions, root lineage, conflict type, residual direction, selected recall, outcome and cost. Separate method generation, execution and verification. Candidate improvements include perspective ordering, provenance clustering, conflict-specific recall and learned ranking of unresolved needs. A candidate must be compared against a fixed baseline on held-out tasks before retention. A model trained on the same echo history is not independent corroboration. Site A grows integration and partner intelligence; site B grows local evidence and methods; site X may retain authorized shared contracts. No persistent learning is implemented in this lab.

## 15. Acceptance tests

| ID | Test | Status |
|---|---|---|
| AT01 | Reject unqualified advertisement | Executed |
| AT02 | Deduplicate common provenance | Executed |
| AT03 | Preserve conflicting roots | Executed |
| AT04 | Decisive counterexample rejects subject | Executed |
| AT05 | Missing runtime yields partial result | Executed |
| AT06 | Localize P3 runtime residual | Executed |
| AT07 | Duplicate message idempotence | Executed |
| AT08 | Reject foreign correlation | Executed |
| AT09 | Reject unauthorized evidence | Executed |
| AT10 | Reject incompatible unit | Executed |
| AT11 | Qualified new evidence resolves P3 | Executed |
| AT12 | Preserve unaffected P1 and P2 results | Executed |
| AT13 | Older version cannot overwrite newer | Executed |
| AT14 | Common and directional root sets | Executed |
| AT15 | Enforce recall budget and no-progress termination | Proposed |
| AT16 | Incremental dependency index equals full recomputation | Proposed |
| AT17 | Validate provenance and covariance assumptions independently | Proposed |

Executed means covered by the embedded assertions, not a comprehensive external validation suite.

## 16. Research hypotheses and limitations

H1: Provenance-aware grouping reduces duplicate evidence inflation compared with message-count voting. H2: Residual-directed recall reduces total lifecycle cost relative to full rescanning at equal decision quality. H3: Separate grouping and scoring responsibilities improve maintainability under perspective changes. H4: Outcome-qualified integration experience improves recall selection on held-out tasks. These are proposed hypotheses, not established comparative advantages. Test correlated roots, conflicting same-version evidence, malformed values, missing subjects, changing contracts, adversarial provenance and budget exhaustion. The reference assumes finite valid numeric inputs and trusted fixture identities; production must validate them. It implements neither full CCC nor differential/scoring tree engines, real network calls, automatic learning, nor independent evidence verification.

## 17. Next experiment

EX-006 should isolate in-situ computation and three-site intelligence growth: compare moving raw assets with moving qualified requests, measure communication and local computation separately, and demonstrate authorized retention of local versus shared intelligence. The primary research home for reusable secondary structures remains SISL; DSMEI supplies interaction-driven candidates and evidence.
