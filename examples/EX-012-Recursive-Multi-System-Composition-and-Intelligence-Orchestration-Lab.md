# EX-012 — Recursive Multi-System Composition and Intelligence Orchestration Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Release:** v0.1.0  
**Status:** Executable synthetic reference experiment; proposed architecture, not production validation.  
**Primary dependency:** [SPEC-016 — Recursive Multi-System Composition and Intelligence Orchestration](../specs/SPEC-016-Recursive-Multi-System-Composition-and-Intelligence-Orchestration.md)

## 1. Research objective

Extend qualified dual-system interaction into recursive multi-system composition without requiring the participating systems to surrender their local intelligence, ownership, or evolution authority. A composite should be callable through a bounded interface and may itself participate as a member of another composite.

The experiment separates member intelligence, edge intelligence, and composite intelligence. It also separates a successful execution from a qualified reusable organization. The central hypothesis is that qualified composition can become a learnable method rather than a permanently hard-coded topology.

## 2. Minimal architecture

```mermaid
flowchart TD
 A[Caller A] --> C[Composite procurement evaluator]
 C --> B[Budget system B]
 C --> T[Travel suitability composite T]
 T --> M[Mass system M]
 T --> R[Runtime system R]
 M --> T
 R --> T
 T --> C
 B --> C
 C --> A
```

Each arrow represents a bounded interaction contract, not unrestricted access to another system. T has its own composite Intelligence Handshaking Profile (IHP). C consumes T's declared output contract rather than needing access to its internal data or implementation. The reverse arrows represent correlated echoes. The graph is a logical organization, not a deployment diagram.

## 3. Synthetic task and local responsibilities

A requests a decision-only procurement evaluation: purchase price at most USD 1,000, travel mass at most 1.4 kg, and measured light-office runtime at least nine hours. All data are fictional. The systems own distinct local predicates and can evolve independently.

| Subject | Price USD | Travel mass kg | Measured runtime h | Expected decision |
|---|---:|---:|---:|---|
| P1 | 950 | 1.2 | 10 | PASS |
| P2 | 800 | 1.7 | 14 | FAIL |
| P3 | 850 | 1.3 | missing | UNKNOWN |
| H1 | 1100 | 1.2 | 12 | FAIL |
| H2 | 900 | 1.4 | 9 | PASS |

H1 and H2 are separately specified execution checks, not statistically independent samples of a real population. P3 is intentionally incomplete. A later authorized evidence delta supplies 11 hours for P3. Missing evidence is not a negative result.

## 4. Composite IHP

A proposed composite profile includes identity and version, responsibility, subject domain, input and output semantics, member and edge dependencies, qualification record, authorization scope, resource bounds, and residual interface. It exposes only information necessary for interaction. A public profile need not reveal the private dependency graph; a trusted local verifier still needs access to sufficient dependency evidence.

For T, the declared output is a three-valued conjunction of travel mass and measured runtime under the named thresholds. C combines this result with the price predicate. A decision-only contract permits short-circuit evaluation; a complete-evidence contract does not. Neither composite may silently substitute advertised runtime or device-only mass.

## 5. Three qualification levels

| Level | Required evidence | Example failure |
|---|---|---|
| Member | Local applicability, version, evidence and execution permission | Runtime method changes workload semantics |
| Edge | Compatible input/output semantics, delegation scope and correlation | Caller lacks permission to delegate to R |
| Composite | Coverage of task obligations, correct composition, termination and output contract | Missing runtime branch or incorrect OR operator |

All three gates are conjunctive. A member's qualification does not imply permission to call it. Qualified edges do not prove that the overall graph covers the task. A composite qualification is scoped to its dependency versions and contract. In the executable fixture, qualification flags stand in for trusted records; production systems must not trust caller-supplied booleans.

## 6. Recursive calling and echo integration

Use PASS, FAIL and UNKNOWN as decision values, with strong Kleene conjunction: any FAIL dominates; all PASS yields PASS; otherwise UNKNOWN. Operational outcomes such as NOT_AUTHORIZED, DEFERRED, STALE and CYCLE are separate from predicate truth. The reference executor raises a typed exception for blocked execution rather than turning a blocked call into FAIL or silently dropping a required branch.

A composite echo must preserve the correlation identifier, subject, contract version, decision and evidence references or residuals required by the caller. The minimal code below returns only a decision and records a local trace. It does not implement a full wire envelope or evidence transport. A skipped predicate is NOT_EVALUATED, not UNKNOWN. Full evidence and decision-only contracts must be compared separately.

## 7. Executable reference experiment

Save the following Python block as `ex012.py` and run with Python 3.10 or later. No external dependencies are required.

```python
from dataclasses import dataclass
from itertools import product

PASS, FAIL, UNKNOWN = 'PASS', 'FAIL', 'UNKNOWN'
DATA = {'P1': (950, 1.2, 10), 'P2': (800, 1.7, 14),
        'P3': (850, 1.3, None), 'H1': (1100, 1.2, 12),
        'H2': (900, 1.4, 9)}

def oracle(values):
    return FAIL if FAIL in values else PASS if all(v == PASS for v in values) else UNKNOWN

@dataclass(frozen=True)
class Node:
    children: tuple = ()
    version: int = 1
    qualified: bool = True

class Blocked(Exception):
    pass

N = {'C': Node(('B','T')), 'T': Node(('M','R')),
     'B': Node(), 'M': Node(), 'R': Node()}
EDGES = {('A','C'), ('C','B'), ('C','T'), ('T','M'), ('T','R')}
EXPECTED = {k: v.version for k,v in N.items()}
# Independently specified responsibility coverage for this fixture.
REQUIRED = {'C': {'B','M','R'}, 'T': {'M','R'}}

def validate(name, nodes, edges, expected, parent='A', stack=()):
    if name in stack: raise Blocked('CYCLE')
    if (parent,name) not in edges: raise Blocked('NOT_AUTHORIZED')
    node = nodes[name]
    if not node.qualified: raise Blocked('UNQUALIFIED')
    if node.version != expected.get(name): raise Blocked('STALE')
    if not node.children:
        if name not in {'B','M','R'}: raise Blocked('COVERAGE')
        return {name}
    leaves = set()
    for child in node.children:
        sub = validate(child,nodes,edges,expected,name,stack+(name,))
        if leaves & sub: raise Blocked('DUPLICATE_RESPONSIBILITY')
        leaves |= sub
    if leaves != REQUIRED.get(name): raise Blocked('COVERAGE')
    return leaves

def execute(subject, nodes=N, edges=EDGES, expected=EXPECTED,
            short=True, budget=20):
    validate('C',nodes,edges,expected)
    trace = []
    def call(name):
        if len(trace) >= budget: raise Blocked('BUDGET')
        trace.append(name)
        node = nodes[name]
        if node.children:
            values = []
            for child in node.children:
                values.append(call(child))
                if short and values[-1] == FAIL: break
            return oracle(values)
        i = {'B':0,'M':1,'R':2}[name]
        x = DATA[subject][i]
        if x is None: return UNKNOWN
        ok = x >= 9 if i == 2 else x <= (1000,1.4)[i]
        return PASS if ok else FAIL
    result = call('C')
    return result, sum(n in {'B','M','R'} for n in trace), len(trace)

# Independent finite truth table for associativity.
for a,b,c in product((PASS,FAIL,UNKNOWN), repeat=3):
    expected = FAIL if a==FAIL or b==FAIL or c==FAIL else (
        PASS if a==b==c==PASS else UNKNOWN)
    assert oracle([a,oracle([b,c])]) == expected

labels = dict(zip(DATA, (PASS,FAIL,UNKNOWN,FAIL,PASS)))
full = [execute(s,short=False) for s in DATA]
short = [execute(s) for s in DATA]
assert [r[0] for r in full] == list(labels.values())
assert [r[0] for r in short] == list(labels.values())
assert sum(r[1] for r in full) == 15
assert sum(r[1] for r in short) == 12
assert sum(r[2] for r in full) == 25
assert sum(r[2] for r in short) == 21

def rejects(reason, **kwargs):
    try: execute('P1', **kwargs)
    except Blocked as e: assert str(e) == reason, str(e)
    else: raise AssertionError('Expected '+reason)

rejects('NOT_AUTHORIZED', edges=EDGES-{('T','R')})
rejects('UNQUALIFIED', nodes={**N,'R':Node(qualified=False)})
rejects('STALE', nodes={**N,'R':Node(version=2)})
rejects('COVERAGE', nodes={**N,'T':Node(('M',))})
rejects('DUPLICATE_RESPONSIBILITY', nodes={**N,'T':Node(('M','M','R'))})
rejects('CYCLE', nodes={**N,'T':Node(('M','C'))}, edges=EDGES|{('T','C')})
rejects('BUDGET', budget=2)
# Evidence delta does not change the semantic contract.
DATA['P3'] = (850,1.3,11)
assert execute('P3')[0] == PASS
assert execute('P2')[0] == FAIL
# Explicit requalification of changed dependency in this simulation.
new_nodes = {**N,'R':Node(version=2)}
assert execute('P1',nodes=new_nodes,expected={**EXPECTED,'R':2})[0] == PASS
print('27 truth-table cases passed')
print('Full / short leaf attempts:',sum(r[1] for r in full),sum(r[1] for r in short))
print('Full / short node invocations:',sum(r[2] for r in full),sum(r[2] for r in short))
print('EX-012: all assertions passed')
```

## 8. Interpretation and fair baselines

Full recursive execution performs 15 leaf attempts and 25 node invocations. Decision-only recursive execution performs 12 leaf attempts and 21 node invocations. The decisions agree for all five fixtures. A flat short-circuit implementation with the same predicate order also performs 12 leaf attempts, without composite invocation overhead. Therefore the experiment does not establish a speed advantage for recursion. The potential benefit is encapsulation, reuse and independent evolution across heterogeneous systems. Preflight validation traverses the graph on every request in this code; its cost is not included in the invocation counts. No latency or network benchmark is claimed.

## 9. Dynamic orchestration and bounded delegation

A control plane may select direct execution, a qualified composite, or bounded exploratory calling. It must first check the requested evidence scope and the authority of each edge. Delegation must not expand the original permission scope. A budget exhaustion event preserves an unresolved residual. The code uses a node-invocation budget and cycle rejection; production additionally requires deadlines, fan-out limits, cancellation, idempotency and distributed correlation. Recursive composition need not imply recursive runtime calls: a qualified graph can be compiled into a flat plan when appropriate.

## 10. Multi-site intelligence growth

Each member owns its local methods and evidence. A owns partner mappings and task-level selection. T and C may retain qualified composition methods within their respective authority. X_G denotes a logical shared cooperation site for a group G, not necessarily a physical repository. Shared contracts require explicit retention and disclosure authorization. Training, execution, retention and onward transfer permissions are distinct. A group can dissolve without deleting unrelated member intelligence.

## 11. Dependency-aware evolution

An evidence delta may change a decision without changing the method contract. A semantic or method-version delta requires impact localization through an Intelligence Dependency Graph (IDG). If R changes its runtime semantics, T and C must suspend affected qualifications until revalidated. B and M need not be rebuilt. The fixture checks version mismatch and explicit replacement of the expected version; this replacement simulates a completed qualification decision, not a real verification procedure. Production must store the new evidence and independently validate affected composite contracts before activation.

## 12. From composite to candidate FIU

A retained composition can become a candidate Flow Intelligence Unit when its responsibility, applicability, input/output contracts, dependencies, residual handling and verification are explicit. A candidate FIU still needs integration qualification, regression tests and authorized lifecycle management. Successful interaction does not automatically establish a reusable FIU. A mother FIU may generate child compositions, but each child must qualify within its own context.

## 13. Computational economy and MTE

For N equivalent tasks, retain a composite when N(c_flat - c_composite) exceeds build, qualification, maintenance and recovery costs, using comparable quality and authorization constraints. If the composite has no per-task savings, reuse may still be justified by separately measured engineering benefits, such as reduced integration effort. Do not mix those benefits with runtime savings without a common valuation model. Minimal Threshold Evolution (MTE) permits flattening, pruning, replacing or retiring a composite as well as growing it.

## 14. Acceptance tests

| ID | Test | Coverage |
|---|---|---|
| AT01 | Three-valued recursive conjunction | 27 exhaustive cases |
| AT02 | Full decisions match fixture labels | Executable |
| AT03 | Short-circuit decisions match labels | Executable |
| AT04 | Leaf attempt accounting | Executable |
| AT05 | Node invocation accounting | Executable |
| AT06 | Unauthorized edge rejected | Executable |
| AT07 | Unqualified member rejected | Executable |
| AT08 | Stale dependency rejected | Executable |
| AT09 | Missing responsibility rejected | Executable |
| AT10 | Duplicate responsibility rejected | Executable |
| AT11 | Cycle rejected | Executable |
| AT12 | Budget exhaustion distinguished from failure | Executable |
| AT13 | Evidence delta updates P3 | Executable |
| AT14 | Unaffected P2 decision preserved | Executable |
| AT15 | Simulated version requalification | Executable |
| AT16 | Distributed authorization and revocation | Proposed |
| AT17 | Full evidence and correlation transport | Proposed |
| AT18 | Persistent composite qualification and IDG maintenance | Proposed |

## 15. Testable hypotheses and next experiments

H1: Composite interfaces reduce integration effort for repeated heterogeneous cooperation relative to independently wired flat plans. Measure adapter changes, engineering time and regression failures.

H2: Dependency-local requalification reduces maintenance cost relative to whole-organization requalification while preserving correctness. Inject semantic and evidence deltas separately and compare with a full verification oracle.

H3: Adaptive orchestration outperforms a fixed qualified topology under changing workload distributions after accounting for discovery, execution and maintenance costs. Use held-out workloads and a flat adaptive baseline.

H4: Qualified reusable composites can support recursive FIU generation without unbounded authority expansion. Test nested delegation, revocation, cycles and resource exhaustion.

## 16. Research boundaries and cross-DOI responsibility

DSMEI owns qualified interaction and composition; SISL owns independent secondary intelligence structures; MET owns method generation, execution and verification; FIU owns reusable flow units and recursive generation; BUSI owns growing partner, cooperation and organization intelligence. These are research interfaces, not claims that the referenced systems have already been implemented. The fixture uses manually authored topology, synthetic data and simulated permissions. It does not demonstrate autonomous organization discovery, real distributed execution or general composition correctness. The conjunction oracle is shared by both execution modes; separately specified labels and exhaustive finite cases provide limited checks, not independent real-world evidence.

## 17. Relay direction

The next experiment should investigate how repeated residuals, duplicated responsibilities, bottlenecks and dependency changes can reveal new secondary intelligence structures. Compare local repair, existing method reuse, responsibility reallocation, extraction of a new structure, merging or retirement, and deferral. Preserve the option not to create a new structure. The long-term objective is not merely to execute a given organization but to learn when and how its intelligence responsibilities should evolve.

**Core principle:** Compose where qualified; delegate within authority; retain where justified; evolve with dependency-aware verification.
