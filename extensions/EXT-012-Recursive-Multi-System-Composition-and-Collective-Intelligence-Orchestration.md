# EXT-012 — Recursive Multi-System Composition and Collective Intelligence Orchestration

**Research program:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Status:** Proposed research extension; executable synthetic reference experiment  
**Version:** v0.1.0

## 1. Abstract

This extension generalizes qualified dual-system interaction into recursive multi-system composition. Independently growing systems may discover complementary responsibilities, establish qualified cooperation edges, and expose a composite capability through an Intelligence Handshaking Profile (IHP). Such a composite may participate in another interaction without surrendering the autonomy of its members. The research objective is not merely workflow execution but the production, qualification, retention, and evolution of orchestration methods. Collective power is treated as potential capability, not as demonstrated collective performance. A small executable experiment distinguishes pairwise qualification, joint feasibility, recursive dependency qualification, and authorization. No autonomous organization discovery or distributed performance advantage is claimed.

## 2. From dual interaction to collective organization

A dual-system interaction provides a candidate primitive: Calling, Echoing, Grouping, and residual-driven recalling. Generalizing this primitive does not imply that all multi-party tasks can be reduced to independent pairwise decisions. Joint constraints may involve shared capacity, temporal ordering, confidentiality, or mutually exclusive commitments. A system may play caller and responder roles in different interactions. Roles are contextual rather than permanent hierarchy.

Represent the interaction environment by a versioned directed graph G=(S,E), with systems S and qualified directional interaction edges E. Add a family J of joint contracts over subsets of S. Each joint contract identifies the required roles, resource constraints, objective, evidence requirements, and authorization. A complete directed graph of n systems contains n(n-1) possible directed edges; this is a combinatorial bound, not a runtime claim. Localization and bounded search should avoid unnecessary exploration of this space.

## 3. Recursive composite intelligence system

A candidate composite C=(M,E,J,P,K,V) contains member references M, interaction edges E, joint contracts J, an external capability projection P, governance K, and verification V. Members remain independently governed. The composite is a logical system, not necessarily a physical service or a new legal entity.

A composite may expose an IHP describing its qualified responsibility, applicability, input/output semantics, evidence requirements, resource envelope, version, and revocation interface. Its caller need not inspect all internal methods. The caller owns task-level perspective mapping; the composite owns its declared response responsibility and internal dispatch, subject to member authority. Delegation of physical translation does not transfer accountability automatically.

A recursive composition may use another composite as a member. Every expansion must preserve the original resource identities and authorization scopes. Otherwise two aliases of one underlying resource can be mistaken for two independent capabilities. A recursion stack, depth limit, work budget, and correlation identifiers are required for bounded execution. Cycles are not universally forbidden in iterative workflows, but must have an explicit termination contract; the MVP rejects recursive expansion cycles.

## 4. Three independent qualification layers

| Layer | Qualification object | Failure example |
|---|---|---|
| Member | Local capability and applicability | A verifier lacks the required domain |
| Edge | Directional semantic and authorization contract | Caller and responder disagree on units |
| Composite | Joint responsibility, evidence and feasibility | Two qualified paths exceed shared capacity |

Member qualification does not imply edge qualification. Edge qualification does not imply composite qualification. Composite qualification does not imply consent to a particular execution. A composite should publish only the intersection of capabilities and permissions actually supported by its current contracts, not the union of all member privileges.

Mandatory correctness and authority gates are noncompensatory. Unknown evidence remains unknown; a high preference score cannot repair missing permission or an unsatisfied mandatory constraint. A decisive negative result may permit early termination only when the requested evidence contract permits it.

## 5. Collective power localization

Collective power is the potential to satisfy a responsibility through a set of complementary capabilities. It is contextual: a collection of highly capable systems may be unsuitable for a particular task. A candidate localization process begins with the task seed, differentiates required roles, calls relevant IHP projections, qualifies candidate edges, and searches feasible joint assignments. Residuals may identify missing capability, incompatible semantics, resource scarcity, or missing authorization.

The output should be a set of candidate cooperation structures with explicit unresolved conditions rather than a single opaque ranking. Differential Trees may localize candidates; Scoring Trees may rank qualified alternatives; a constraint solver may establish joint feasibility. These are distinct responsibilities and may be implemented by existing algorithms. Mountain-Echo is a proposed interaction skeleton, not a replacement for optimization algorithms.

## 6. Joint allocation and commitment

For task t, role r, and system s, let binary x(t,r,s) indicate assignment. Each admitted task must receive all required roles. Assignments must satisfy role applicability, directional contracts, resource limits, and any separation-of-duty requirements. A resource constraint is sum over assigned roles of consumption <= capacity, evaluated on canonical resource identities. A candidate objective may maximize admitted task priority and then minimize cost. Other objectives, including fairness and deadlines, require explicit contracts.

A feasible plan is not a reservation. Distributed commitment requires fresh resource versions, consent, reservation expiry, idempotency, and a protocol for concurrent changes. Atomic commitment may be appropriate for some environments; compensating actions may be appropriate for others. Neither guarantees reversal of irreversible external effects. The reference experiment below implements planning only.

## 7. Distributed Calling Control Plane

A caller controls its task objective, budget, and partner selection. Each responder controls admission, local execution, disclosure, and local retention. A composite coordinator controls only its delegated orchestration scope. Shared cooperation sites retain authorized contracts and qualified methods, not unrestricted private intelligence.

A candidate control plane chooses direct calling for qualified stable paths, bounded Mountain-Echo for uncertain responsibilities, targeted recalling for localized residuals, and defer or stop when evidence or budget is insufficient. It records parent calls, correlation IDs, dependency versions, and remaining budgets. A coordinator failure must not be interpreted as a negative domain result. Timeout, refusal, unknown evidence, and failed qualification are separate statuses.

## 8. From temporary cooperation to FIU

A temporary organization is a candidate experiment, not an automatically reusable Flow Intelligence Unit (FIU). A qualified path may be retained when its responsibility, applicability, input/output contract, dependencies, and verification are stable enough for reuse. A composite FIU additionally requires independent qualification of the joint outcome. Mother–child lineage records derivation; executable dependencies determine invalidation.

The MET separation of generation, execution, and verification applies recursively. A generator proposes organization methods; an executor runs them within authorized bounds; a verifier evaluates them against independent criteria. Role separation alone does not guarantee evidence independence. Shared training data and common observations must remain visible in provenance.

## 9. Orchestration method learning

Learning objects include role decomposition, partner selection, perspective translation, calling order, allocation policy, composite extraction, and retirement. A repeated residual may seed a candidate intervention: repair a local method, reuse an existing path, reallocate responsibility, extract a composite, merge redundant structures, or defer. Minimal Threshold Evolution (MTE) favors justified bounded intervention rather than mandatory proliferation.

An explicit registry may retain qualified local paths while an offline ANN or Transformer proposes cross-task patterns. Explicit-to-implicit distillation transfers authorized experience; implicit-to-explicit extraction produces candidate methods; explicit qualification and implicit guidance provide directional assistance. No learned proposal bypasses the independent qualification gate. Fast local growth and slow global learning are candidate responsibility allocations, not fixed technology laws.

## 10. Multi-site growth and dependency evolution

Caller sites learn partner selection and task decomposition. Responder sites learn local methods and response qualification. Shared logical cooperation sites learn contracts and composite paths. Verification sites learn discriminating tests. Learning services may generate candidates using authorized experience. Physical deployment, responsibility, and ownership remain separate.

An Intelligence Dependency Graph (IDG) records actual executable dependencies, including semantic contracts, resource identities, permission versions, and member method versions. A semantic delta may invalidate a composite transitively while leaving unrelated assets active. A capacity delta may require replanning without invalidating the underlying semantic method. Revocation blocks future execution within its scope. Historical evidence is retained only according to its own retention authority.

## 11. Executable reference experiment

Two tasks A and B require analysis and verification by distinct systems. X provides analysis, Y verification, and Z either role. Each role consumes one capacity unit. Task priorities are 6 and 9; role costs are X=4, Y=3, Z=5. The experiment uses exhaustive enumeration as a small exact oracle. It also tests nested resource aliases and transitive dependency invalidation. All fixtures and contracts are human-designed.

```python
from itertools import product

roles = {'X': {'analysis'}, 'Y': {'verification'},
         'Z': {'analysis', 'verification'}}
cost = {'X': 4, 'Y': 3, 'Z': 5}
priority = {'A': 6, 'B': 9}

def paths(allowed):
    return [None] + [(a, v) for a in sorted(allowed)
                     for v in sorted(allowed)
                     if a != v and 'analysis' in roles[a]
                     and 'verification' in roles[v]]

def solve(capacity, allowed):
    best = None
    attempts = 0
    for choices in product(paths(allowed), repeat=2):
        attempts += 1
        usage = {s: 0 for s in roles}
        value = expense = 0
        for t, p in zip(priority, choices):
            if p is not None:
                value += priority[t]
                for s in p:
                    usage[s] += 1
                    expense += cost[s]
        if any(usage[s] > capacity[s] for s in roles):
            continue
        key = (value, -expense)
        if best is None or key > best[0]:
            best = (key, choices)
    return best, attempts

initial, n0 = solve(dict(X=1,Y=1,Z=1), set(roles))
expanded, n1 = solve(dict(X=1,Y=1,Z=2), set(roles))
revoked, n2 = solve(dict(X=1,Y=1,Z=2), {'X','Y'})
assert initial[0] == (9,-7)
assert expanded[0] == (15,-17)
assert revoked[0] == (9,-7)
assert (n0,n1,n2) == (16,16,4)

# Composite expansion preserves canonical resource identities.
composites = {'C1': ('X','Y'), 'C2': ('X','Z'),
              'Outer': ('C1','C2'), 'Cycle': ('Cycle',)}
def expand(node, stack=(), depth=8):
    if node in stack or depth < 0:
        raise ValueError('unbounded expansion')
    if node in roles:
        return [node]
    return [leaf for child in composites[node]
            for leaf in expand(child, stack+(node,), depth-1)]
leaves = expand('Outer')
assert leaves.count('X') == 2
assert leaves.count('X') > 1  # X capacity is one
try:
    expand('Cycle')
except ValueError:
    pass
else:
    raise AssertionError('cycle accepted')

# Dependency reachability, not lineage alone.
deps = {'Y_contract': {'C1'}, 'C1': {'Outer'},
        'X_contract': {'C1','C2'}, 'C2': {'Outer'}}
def affected(root):
    seen, todo = set(), [root]
    while todo:
        for child in deps.get(todo.pop(), set()):
            if child not in seen:
                seen.add(child)
                todo.append(child)
    return seen
assert affected('Y_contract') == {'C1','Outer'}
assert 'C2' not in affected('Y_contract')
assert affected('X_contract') == {'C1','C2','Outer'}
print('Initial, expanded, revoked:', initial[0], expanded[0], revoked[0])
print('Candidate assignments:', n0,n1,n2)
print('Nested resource leaves:', leaves)
print('EXT-012: all assertions passed')
```

## 12. Interpretation and evidence boundaries

Initially only one task can be admitted because two tasks require four role units and only three are available. Increasing Z capacity to two permits both tasks with priority 15 and cost 17. Revoking Z leaves only the X/Y path. Nested expansion detects duplicate use of X even when the two child composites are individually plausible. A Y contract delta affects C1 and Outer, not C2.

Enumeration counts are candidate combinations, not measured latency. The smaller revoked search space follows directly from filtering unauthorized candidates. Conventional constraint programming or integer optimization can implement the same checks. The experiment does not implement actual IHP exchange, independent remote execution, learned path discovery, distributed reservation, cryptographic authorization, or persistent registries. It is not empirical evidence of collective intelligence emergence.

## 13. Lifecycle economy

Let N be anticipated reuse, d the per-task cost of rediscovery, h the cost of retained orchestration including freshness checks, B the establishment and qualification cost, and M the maintenance and recovery cost. Retention is economically favorable under comparable correctness and coverage when N(d-h)>B+M. This is a conditional model. Workload drift, rare failures, resource contention, and verification cost must be included in real measurements. A direct solo algorithm remains preferable when sufficient and cheaper. The system must learn simplification as well as proliferation.

## 14. Testable hypotheses and strong baselines

| ID | Hypothesis | Baseline and falsification |
|---|---|---|
| H1 | Perspective localization improves feasible partner discovery | Indexed capability registry; reject if feasible recall falls or total cost does not improve |
| H2 | Recursive contracts reduce repeated integration work | Typed workflow composition; reject if qualification and maintenance erase savings |
| H3 | Joint qualification prevents resource conflicts | Conventional constraint solver; reject if infeasible plans pass or valid plans are unnecessarily lost |
| H4 | Retained paths improve recurring task economy | Versioned workflow cache; reject if lifecycle benefit is nonpositive |
| H5 | IDG reduces unnecessary requalification | Incremental dependency engine; reject if stale assets escape or cost is not improved |
| H6 | Hybrid proposals improve qualified orchestration production | Rule-based and learned planners under equal budgets; reject if held-out qualified yield does not improve |

Report task coverage, feasible recall, invalid commitments, unknown outcomes, verification effort, latency distributions, communication bytes, and lifecycle costs. Separate discovery and held-out tasks by semantic class where possible; do not count repeated fixtures as independent evidence.

## 15. MVP roadmap and acceptance criteria

Phase 1: two independent read-only services with versioned IHP, directional contracts, correlation and bounded calls. Test semantic mismatch, missing evidence, and denied disclosure.

Phase 2: three services with explicit role allocation, canonical resource identities, joint constraints, and an exact small-instance oracle. Test concurrent reservation conflicts separately from planning.

Phase 3: nested composite IHP and FIU candidates with persistent IDG, scoped delegation, revocation, and regression tests. Verify resource aliases, cycle handling, and selective invalidation.

Phase 4: learn candidate orchestration methods from authorized outcome-linked histories. Compare explicit, implicit, and hybrid approaches under equal qualification budgets. Evaluate unseen tasks, drift, and organization retirement. No phase is considered validated merely because its predecessor succeeds.

## 16. Research interfaces and open relay

DSMEI owns qualified interaction and recursive composition primitives; SISL owns reusable secondary structure qualification; FIU owns flow encapsulation and lineage; MET owns method production separation; NCII owns conditional inheritance; EFI owns open-ended evolution; BUSI owns deeper partner, cooperation, and organization intelligence. These are proposed research responsibility boundaries, not claims of exclusive novelty.

Open questions include decentralized allocation without complete disclosure, fair resource arbitration, uncertainty-aware joint contracts, compositional verification, learning organization boundaries, and collective learning under heterogeneous incentives. Related baselines include multi-agent systems, service composition, hierarchical task networks, constraint programming, distributed scheduling, and workflow engines. A systematic literature review remains open.

**Guiding principle:** Discover complementary intelligence through qualified interaction; compose under joint constraints; preserve local autonomy; verify composite responsibility independently; learn and retain orchestration methods only within authorized and economically justified boundaries.

From mutual intelligence matching to recursive collective intelligence orchestration, and from orchestration execution to orchestration method learning.
