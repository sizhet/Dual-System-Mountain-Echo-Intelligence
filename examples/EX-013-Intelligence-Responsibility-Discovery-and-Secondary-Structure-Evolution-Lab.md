# EX-013 — Intelligence Responsibility Discovery and Secondary Structure Evolution Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Synthetic executable reference experiment; not a production implementation or evidence of autonomous structure discovery.  
**Dependencies:** SPEC-017 (Intelligence Responsibility Discovery and Secondary Structure Evolution), SPEC-016 (Recursive Multi-System Composition), SPEC-018 (Integrated Validation Governance), EX-012. Cross-project research interfaces: SISL, MET, FIU, BUSI.

## 1. Research objective

A successful intelligence organization may still repeatedly perform the same semantic qualification, boundary compensation, evidence normalization, or dependency maintenance. These repeated responsibilities are potential seeds for secondary intelligence structures. The objective is to discover a responsibility, distinguish it from its current implementation, and determine whether local repair, reuse, reallocation, extraction, consolidation, or deferral is justified.

DSMEI owns the interaction-driven discovery problem; SISL provides a research home for independently organized reusable secondary structures. Primary and secondary are relative functional roles, not permanent ranks. An extracted structure can itself become a primary structure in another task.

## 2. Research questions

Can execution traces localize duplicated responsibilities without confusing similar names with equivalent semantics? Can a qualified existing structure avoid unnecessary proliferation? Can dependency-aware evolution preserve unrelated intelligence? Can a control plane reject an economically attractive but semantically invalid candidate?

The proposed mechanism is a research interpretation of Minimal Threshold Evolution (MTE), not a formal equivalence to every MTE formulation. Method Evolution and Transfer (MET) supplies the separate generation, execution and verification responsibilities.

## 3. Synthetic scenario

Two independently governed callers A and C use responder B's mass evidence. Both repeatedly normalize grams to kilograms and qualify the semantic scope of travel mass. Their current implementations duplicate this responsibility. A third caller D requests device mass; its similarly named calculation must not be merged with travel-mass qualification.

| Subject | Device g | Charger g | Travel kg | Travel limit 1.4 kg |
|---|---:|---:|---:|---|
| P1 | 1100 | 100 | 1.2 | PASS |
| P2 | 1300 | 400 | 1.7 | FAIL |
| P3 | 1200 | missing | unknown | UNKNOWN |
| H1 | 900 | 600 | 1.5 | FAIL |
| H2 | 1400 | 0 | 1.4 | PASS |

P1–P3 are discovery fixtures; H1–H2 are held-out execution fixtures. The semantic contract is supplied by the experiment designer. Neither the fixtures nor the labels are real market evidence.

## 4. Discovery signals and responsibility identity

A trace record identifies caller, responsibility, semantic scope, version, cost and evidence root. Group by responsibility, scope and version rather than function name. Repeated calls by different owners create an extraction candidate, not a proof that extraction is appropriate. Repeated evidence roots are not independent evidence.

Other candidate triggers include unresolved residuals, repeated boundary distortion, incompatible outputs, bottlenecks and dependency fan-out. These are proposed extensions; the executable detector below only implements repeated cross-caller responsibility discovery.

## 5. Evolution options

| Option | Qualification question |
|---|---|
| LOCAL_REPAIR | Can a local correction remove the residual without introducing a shared dependency? |
| REUSE | Is an existing structure semantically compatible, authorized and independently qualified? |
| REALLOCATE | Can another owner assume the responsibility within its authority and budget? |
| EXTRACT | Does an independent interface justify its creation and maintenance costs? |
| MERGE_RETIRE | Can duplicate implementations be consolidated without losing required behavior or rollback capability? |
| DEFER | Is evidence or economic justification insufficient? |

A candidate generator may propose all six options. A separate verifier checks their contracts. The control plane selects only among admissible options. The reference code models option costs and authorization flags; it does not implement actual migration for every option.

## 6. Architecture

```mermaid
flowchart TD
 T[Execution traces and residuals] --> D[Responsibility discovery]
 D --> G[Candidate generation: repair / reuse / reallocate / extract / merge / defer]
 G --> V[Independent qualification]
 V --> C[Control plane: economic selection]
 C --> R[Authorized retention and dependency registration]
 R --> M[Monitored execution]
 M --> T
 M --> I[Delta invalidation and requalification]
 I --> V
```

The discovery engine is itself a candidate secondary structure. Its own responsibility, costs and dependencies should be exposed and qualified before reuse. This recursive observation does not imply unlimited recursive execution.

## 7. Candidate interface and evidence

A candidate structure declares identity, version, responsibility, input units, semantic scope, output states, applicability, provenance, owner, authorization, dependencies, verification record and retirement policy. Missing evidence is UNKNOWN; an unexecuted operation is NOT_EVALUATED. Neither means FAIL.

The extracted travel-mass method accepts nonnegative integer grams, with missing charger mass represented by None. Its decision compares total grams with 1400. The device-mass method is intentionally different. The independent oracle uses a supplied table of expected outcomes, including exact-boundary and missing-evidence cases.

## 8. Computational economy

For an admissible candidate j, define net benefit over N future calls:

$$B_j=N(c_0-c_j)-b_j-m_j-t_j-r_j$$

Here c0 is baseline cost per call, cj is candidate cost per call, b is build/qualification cost, m is maintenance, t is migration and r is a risk-cost allowance. All quantities must use a common cost unit. Mandatory safety and authorization gates cannot be traded against economic benefit. Select DEFER if no admissible candidate has strictly positive benefit. Forecast uncertainty should be reported separately; the toy model uses fixed estimates.

| Option | Per-call cost | Build | Maintenance | Migration | Risk |
|---|---:|---:|---:|---:|---:|
| Local repair | 8 | 5 | 3 | 0 | 0 |
| Reuse | 4 | 10 | 5 | 2 | 0 |
| Reallocate | 5 | 15 | 8 | 4 | 3 |
| Extract | 3 | 40 | 10 | 5 | 5 |
| Merge/retire | 4 | 20 | 8 | 6 | 2 |

Baseline cost is 10. These are hypothetical normalized costs, not measured latency. At N=10, reuse yields 43 and extraction yields 10. At N=100, extraction yields 640 and reuse yields 583. If reuse is unavailable or unauthorized it is excluded. At N=1 no candidate is profitable. This is a selection demonstration, not a universal cost ranking.

## 9. Runnable reference experiment

Python 3.10+, standard library only. Save the following block as `ex013.py` and run `python ex013.py`.

```python
from dataclasses import dataclass, replace
from collections import defaultdict

@dataclass(frozen=True)
class Trace:
    caller: str
    responsibility: str
    scope: str
    version: int
    root: str

traces = [Trace(a, 'mass-qualification', 'travel', 1, p)
          for a in ('A', 'C') for p in ('P1', 'P2', 'P3')]
traces += [Trace('D', 'mass-qualification', 'device', 1, 'P1')]

def discover(records):
    groups = defaultdict(set)
    for t in records:
        groups[(t.responsibility, t.scope, t.version)].add(t.caller)
    return {k: v for k, v in groups.items() if len(v) >= 2}

found = discover(traces)
assert found == {('mass-qualification', 'travel', 1): {'A', 'C'}}
assert discover(traces[:3] * 3) == {}
assert discover(traces + [replace(traces[0], version=2)]) == found

# Preserved local implementations and proposed shared implementation.
def legacy_a(device, charger):
    if charger is None:
        return 'UNKNOWN'
    return 'PASS' if (device + charger) / 1000 <= 1.4 else 'FAIL'

def legacy_c(device, charger):
    if charger is None:
        return 'UNKNOWN'
    return 'FAIL' if device + charger > 1400 else 'PASS'

def shared(device, charger):
    if type(device) is not int or device < 0:
        raise ValueError('invalid device mass')
    if charger is None:
        return 'UNKNOWN'
    if type(charger) is not int or charger < 0:
        raise ValueError('invalid charger mass')
    return 'PASS' if device + charger <= 1400 else 'FAIL'

fixtures = [(1100,100,'PASS'), (1300,400,'FAIL'),
            (1200,None,'UNKNOWN'), (900,600,'FAIL'),
            (1400,0,'PASS')]
for d, c, expected in fixtures:
    assert shared(d,c) == legacy_a(d,c) == legacy_c(d,c) == expected
assert shared(1400,1) == 'FAIL'
assert shared(900,600) == 'FAIL' and 900 <= 1400
try:
    shared(1000,-1)
except ValueError:
    pass
else:
    raise AssertionError('invalid input admitted')

@dataclass(frozen=True)
class Option:
    name: str
    cost: int
    build: int
    maintain: int
    migrate: int
    risk: int
    qualified: bool = True
    authorized: bool = True
    def benefit(self,n):
        return n*(10-self.cost)-self.build-self.maintain-self.migrate-self.risk

options = [Option('LOCAL_REPAIR',8,5,3,0,0),
           Option('REUSE',4,10,5,2,0),
           Option('REALLOCATE',5,15,8,4,3),
           Option('EXTRACT',3,40,10,5,5),
           Option('MERGE_RETIRE',4,20,8,6,2)]

def select(n, candidates):
    valid = [o for o in candidates if o.qualified and o.authorized
             and o.benefit(n)>0]
    return max(valid,key=lambda o:(o.benefit(n),o.name)).name if valid else 'DEFER'

assert select(1,options) == 'DEFER'
assert select(10,options) == 'REUSE'
assert select(100,options) == 'EXTRACT'
assert select(10,[replace(options[1],authorized=False)]) == 'DEFER'
assert select(100,[replace(options[3],qualified=False)]) == 'DEFER'
assert options[1].benefit(10)==43 and options[3].benefit(100)==640

# Dependency edges point from dependency to dependent.
edges = {'travel-contract': {'shared-method'},
         'shared-method': {'A-mapping','C-mapping'},
         'A-mapping': {'A-composite'}, 'C-mapping': {'C-composite'},
         'device-contract': {'D-method'}}

def affected(seed):
    seen, pending = set(), [seed]
    while pending:
        node = pending.pop()
        if node not in seen:
            seen.add(node)
            pending.extend(edges.get(node,()))
    return seen

stale = affected('travel-contract')
assert len(stale)==6 and 'D-method' not in stale
# Separate evidence cache invalidation from semantic contract invalidation.
cache = {'P1': 'PASS', 'P2': 'FAIL', 'P3': 'UNKNOWN'}
cache.pop('P3')
cache['P3'] = shared(1200,100)
assert cache == {'P1':'PASS','P2':'FAIL','P3':'PASS'}

# Simplified lifecycle: retention and execution are separate permissions.
def retain(verified, retention_permission):
    return 'ACTIVE' if verified and retention_permission else 'CANDIDATE'
assert retain(True,False)=='CANDIDATE'
assert retain(False,True)=='CANDIDATE'
assert retain(True,True)=='ACTIVE'
print('Discovered:', sorted(found))
print('Fixture checks:', len(fixtures))
print('Selection:', [(n,select(n,options)) for n in (1,10,100)])
print('Stale assets:', sorted(stale))
print('EX-013: all assertions passed')
```

## 10. Baselines and interpretation

Compare against duplicated local implementations, a manually authored shared library, a fixed responsibility allocation and an existing qualified structure registry. A conventional shared library can reproduce the extracted method and its execution benefits. The research target is discovery and qualified evolution under changing conditions, not a claim that modular programming is novel. The code checks five fixtures across three implementations; it does not measure a runtime improvement. Six trace records for travel mass represent three evidence roots, not six independent observations.

## 11. Three-site growth and ownership

Site A and site C retain their own caller mappings and partner applicability knowledge. Site B retains local evidence and execution methods. A logical shared site X may retain the qualified shared interface and cooperation contract only with appropriate permission. The physical location of the implementation is a deployment decision. Execution, disclosure, retention, training and transfer permissions are distinct. A shared method must not silently acquire access to raw local evidence. Each caller may retain an independently qualified local fallback.

## 12. Dependency-aware evolution

A new measurement for P3 invalidates its cached result, not automatically the travel-mass semantic contract. A change from travel mass to device mass invalidates the affected contract and its transitive dependents. Unrelated device-mass intelligence remains available. The toy graph demonstrates reachability, not distributed consistency. Requalification requires fresh evidence and authorization; merely changing a version number is insufficient.

## 13. Retention, consolidation and rollback

Candidate → isolated execution → independent qualification → authorized retention → monitored reuse. Suspend on incompatible delta or revoked permission. Consolidate only after regression checks, consumer migration and dependency verification. Retire only after confirming that no required responsibility is lost. Rollback must target a still-qualified and authorized implementation; if none exists, defer. Rollback of a method does not automatically undo external side effects. The reference experiment implements only a minimal retention gate, not these full lifecycle transitions.

## 14. Acceptance tests

| ID | Requirement | Coverage |
|---|---|---|
| AT01 | Discover duplicated cross-caller responsibility | Code |
| AT02 | Repeated single-caller traces do not establish cross-caller duplication | Code |
| AT03 | Separate semantic scopes and versions | Code |
| AT04 | Preserve legacy results on discovery fixtures | Code |
| AT05 | Match held-out execution labels | Code |
| AT06 | Preserve unknown and boundary behavior | Code |
| AT07 | Reject negative input | Code |
| AT08 | Defer when benefit is nonpositive | Code |
| AT09 | Select reuse at short horizon | Code |
| AT10 | Select extraction at long horizon | Code |
| AT11 | Exclude unauthorized candidates | Code |
| AT12 | Exclude unqualified candidates | Code |
| AT13 | Propagate semantic invalidation selectively | Code |
| AT14 | Update only affected evidence cache entry | Code |
| AT15 | Require verification and retention permission | Code |
| AT16 | Independently qualify generated interfaces on heterogeneous systems | Proposed |
| AT17 | Execute safe migration, merge, retirement and rollback | Proposed |
| AT18 | Measure end-to-end economics against strong baselines | Proposed |

## 15. Testable hypotheses

H1: Responsibility-aware trace grouping improves precision of extraction proposals relative to name-only grouping on labeled heterogeneous traces. Measure precision, recall and missed responsibilities.

H2: Registry-first reuse reduces unnecessary structure creation compared with extraction-first policies at matched correctness and authorization. Measure new assets, total cost and maintenance burden.

H3: Dependency-aware requalification reduces validation work relative to full requalification while preserving decision correctness under controlled semantic and evidence deltas.

H4: A horizon-aware selection policy outperforms a fixed extraction policy in total lifecycle cost under changing workloads. Include forecast errors and negative results.

## 16. Open residuals and MVP roadmap

Phase 1: instrument deterministic traces and compare candidate discovery with manually labeled responsibilities. Phase 2: introduce a versioned registry, independent verifier and measured execution costs. Phase 3: test controlled migration, shared permissions, drift and rollback across two processes. Phase 4: allow an LLM or learned model to propose responsibility boundaries and candidate interfaces, keeping execution and verification separate. Compare with conventional profiling, refactoring and service extraction tools.

Open problems include semantic equivalence beyond finite fixtures, optimal granularity, ownership negotiation, privacy-preserving trace collection, correlated evidence, cost uncertainty, concurrent invalidation and the discovery engine's own evolution. No autonomous learning, real network execution or production security is demonstrated here.

## 17. Research relay and general significance

The same discovery skeleton may apply to SISL boundary compensation (including offline impacting-point collection), SI-SQL repeated localization, FIU path extraction and BUSI cooperation responsibility discovery. Transfer requires new domain-specific qualification; the mass example does not validate those applications. Keep the primary research home for reusable secondary structures in SISL, with DSMEI supplying interaction evidence and MET supplying method-learning interfaces.

**Discover responsibilities before creating structures; reuse where qualified; extract where justified; simplify where possible; evolve with independent verification.**

Suggested next lab: EX-014 — Integrated Validation Governance and Evolution Control.
