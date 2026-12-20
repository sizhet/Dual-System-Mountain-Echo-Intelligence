# EX-018 — Multi-System Competition, Cooperation and Collective Intelligence Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Release:** v0.1.0  
**Status:** Executable synthetic laboratory; proposed architecture, not field validation  
**Research links:** EX-012 (recursive composition), EX-013 (responsibility discovery), EX-014 (governance), EX-017 (mutual matching), SISL, MET, FIU and BUSI.

## 1. Research objective

Extend mutual Mountain-Echo from two independent systems to a population of autonomous systems that compete for scarce resources while cooperating through complementary capabilities. Discover collective power, qualify candidate organizations, and distinguish organization execution from organization learning.

The central proposition is that competition and cooperation can share a typed interaction skeleton without sharing an objective function. Competition is relative to a resource, objective and time window; cooperation is relative to a collective responsibility and authorized contract. Neither is a permanent label on a system.

## 2. Research boundaries

Collective Power is potential capability, not delivered performance. Collective Intelligence is the qualified organization and use of that capability. Collective Learning is the generation, execution, independent verification and authorized retention of improved cooperation methods. A successful allocation alone does not demonstrate learning.

Mutual qualification is necessary for the edges used in this lab, but is insufficient for global feasibility. A coalition must satisfy capacity, responsibility coverage, semantic compatibility and authorization simultaneously. A qualified proposal is not a commitment.

## 3. Independent systems and perspectives

Two task owners A and B seek analysis and verification services. Three providers X, Y and Z publish bounded capability projections. Each provider has its own minimum acceptable reward and capacity per planning window. Task owners have separate budgets and priorities. No party is required to disclose its private internal model.

| Task | Required responsibilities | Budget | Priority |
|---|---|---:|---:|
| A | analysis, verification | 9 | 6 |
| B | analysis, verification | 10 | 9 |

| Provider | Capability | Capacity | Minimum reward |
|---|---|---:|---:|
| X | analysis | 1 | 4 |
| Y | verification | 1 | 3 |
| Z | analysis or verification | 1 | 5 |

Each responsibility consumes one capacity unit. Rewards are synthetic integer accounting units, not market prices. Each task requires two distinct providers under the experiment's separation policy. The provider's reward floor is assumed to be its offered price. All tasks occupy the same planning window.

## 4. Multi-system interaction skeleton

```mermaid
flowchart TD
 A[Independent task owners] --> H[Authorized capability handshakes]
 H --> M[Caller-side perspective mapping]
 M --> E[Mutual calls and qualified echoes]
 E --> G[Candidate coalition grouping]
 G --> V[Global feasibility verification]
 V --> P[Proposed organization]
 P --> C[Separate commitment gate]
 V --> R[Residual localization]
 R --> M
 C --> L[Cooperation experience and candidate method learning]
 L --> Q[Independent qualification and authorized retention]
```

The caller owns the interpretation of its task and selection of relevant provider perspectives. Providers retain authority over their capability projection and admission policy. The shared coordinator receives only the information required for this bounded allocation. The coordinator is a temporary responsibility, not a mandatory permanent central authority.

## 5. Competition and cooperation as typed relations

A relation has participants, perspective, resource, planning window, contract version and qualification state. A and B compete for X's single analysis slot. X and Y cooperate in a candidate organization serving A or B. Z can substitute for either role, but not both simultaneously with capacity one. These relations coexist without contradiction.

A provider's capability is not equivalent to availability; availability is not authorization; authorization is not commitment. Unknown evidence remains unknown rather than being silently converted to rejection.

## 6. Collective power localization

Construct candidate coalitions by joining qualified role echoes. Each candidate records the task, role-to-provider mapping, aggregate reward, capacity consumption and dependency versions. Distinct-provider separation is a policy for this experiment, not a universal requirement. Distinct providers do not establish statistical independence of their evidence.

The initial candidate set for each task contains XY, XZ and ZY. These are potential collective capabilities, not six simultaneously executable organizations. Pairwise compatibility cannot detect all higher-order resource conflicts.

## 7. Global organization qualification

For candidate selection variables x(t,c) in {0,1}, impose at most one coalition per task and total provider consumption no greater than its capacity. Each coalition must meet the task budget and cover each required role exactly once. Only mutually qualified and authorized edges may enter a coalition.

The illustrative control plane maximizes total task priority, then minimizes total reward, then uses deterministic lexical tie-breaking. This is an explicitly chosen coordinator policy, not a claim that all participants share that utility. A real deployment requires agreement on the policy, fairness, incentives and dispute resolution.

## 8. Dynamic deltas and residuals

Initially only one task can be served: two tasks require four slots but the system has three. A capacity delta increases Z from one to two slots, allowing both tasks to be served with complementary coalitions. A subsequent authorization revocation removes Z's participation, returning the organization to one served task.

An unserved task is an allocation residual, not evidence that its local methods failed. A capacity change invalidates affected allocation proposals, whereas a semantic change may invalidate role mappings and qualification contracts. A revoked permission must not be bypassed through delegation or cached echoes.

## 9. Three-site growth and method learning

Site A/B retains local task interpretation and partner experience; each provider retains its own capability and execution intelligence; Site X is a logical shared site for authorized cooperation contracts, candidate organization methods and dependency records. Shared access does not imply transitive disclosure, training or retention rights.

A candidate method might reuse a coalition template when capability and capacity dependencies remain valid. A separate verifier must test the template against current global constraints and independent fixtures. Retention requires explicit permission and a justified cost model. This lab implements a bounded candidate generator and verifier, not autonomous method learning or persistent registries.

## 10. Executable reference laboratory

Python 3.10+, standard library only. Save the following block as `ex018.py` and run `python ex018.py`. The synthetic provider registry stands in for qualified IHPs; the role join stands in for bounded Calling–Echoing–Grouping. No network calls or external commitments occur.

```python
from itertools import product
from collections import Counter

TASKS = {'A': (9, 6), 'B': (10, 9)}
ROLES = ('analysis', 'verification')
CAPS = {'X': {'analysis'}, 'Y': {'verification'},
        'Z': set(ROLES)}
PRICE = {'X': 4, 'Y': 3, 'Z': 5}


def candidates(task, allowed):
    budget, _ = TASKS[task]
    return [p for p in product(CAPS, repeat=2)
            if len(set(p)) == 2
            and all(k in allowed and r in CAPS[k]
                    for r, k in zip(ROLES, p))
            and sum(PRICE[k] for k in p) <= budget]


def verify(plan, capacity, allowed):
    # Separate feasibility implementation; does not call candidates().
    usage = Counter()
    for task, pair in plan.items():
        if task not in TASKS or len(pair) != len(ROLES):
            return False
        if pair[0] == pair[1]:
            return False
        if any(k not in allowed or k not in CAPS for k in pair):
            return False
        if any(role not in CAPS[k] for role, k in zip(ROLES, pair)):
            return False
        if sum(PRICE[k] for k in pair) > TASKS[task][0]:
            return False
        usage.update(pair)
    return all(n <= capacity.get(k, 0) for k, n in usage.items())


def solve(capacity, allowed):
    pools = {t: candidates(t, allowed) for t in TASKS}
    feasible = []
    checked = 0
    for choices in product(*[[None] + pools[t] for t in TASKS]):
        plan = {t: p for t, p in zip(TASKS, choices) if p is not None}
        checked += 1
        if verify(plan, capacity, allowed):
            priority = sum(TASKS[t][1] for t in plan)
            cost = sum(PRICE[k] for p in plan.values() for k in p)
            feasible.append((-priority, cost, tuple(sorted(plan.items())), plan))
    best = min(feasible, key=lambda x: x[:3])
    return best[3], -best[0], best[1], checked


def commit_allowed(plan, capacity, allowed, approvals):
    required = set(plan) | {k for p in plan.values() for k in p}
    return bool(plan) and verify(plan, capacity, allowed) and required <= approvals


allowed = set(CAPS)
c0 = dict.fromkeys(CAPS, 1)
c1 = dict(c0, Z=2)
assert len(candidates('A', allowed)) == 3
assert len(candidates('B', allowed)) == 3
assert verify({'A': ('X', 'Y')}, c0, allowed)
assert verify({'B': ('X', 'Y')}, c0, allowed)
assert not verify({'A': ('X', 'Y'), 'B': ('X', 'Y')}, c0, allowed)
assert not verify({'A': ('Z', 'Z')}, c1, allowed)
assert not verify({'A': ('Y', 'X')}, c1, allowed)
assert not verify({'A': ('X', 'Z'), 'B': ('X', 'Y')}, c1, allowed)
p0, v0, r0, n0 = solve(c0, allowed)
p1, v1, r1, n1 = solve(c1, allowed)
p2, v2, r2, n2 = solve(c1, allowed - {'Z'})
assert (len(p0), v0, r0, n0) == (1, 9, 7, 16)
assert (len(p1), v1, r1, n1) == (2, 15, 17, 16)
assert (len(p2), v2, r2, n2) == (1, 9, 7, 4)
assert not verify(p1, c1, allowed - {'Z'})
assert not commit_allowed(p1, c1, allowed, {'A', 'B', 'X', 'Y'})
assert commit_allowed(p1, c1, allowed, {'A', 'B', 'X', 'Y', 'Z'})
assert not commit_allowed(p1, c0, allowed, {'A', 'B', 'X', 'Y', 'Z'})
for name, result in [('initial', (p0,v0,r0,n0)),
                     ('capacity delta', (p1,v1,r1,n1)),
                     ('revocation', (p2,v2,r2,n2))]:
    print(name, result)
print('EX-018: all assertions passed')
```

## 11. Baselines and computational economy

Compare independent local selection, globally constrained exhaustive allocation, and the same allocation wrapped in DSMEI interfaces. Independent selection can assign XY to both tasks, violating capacity. The exhaustive solver and the DSMEI-wrapped solver use the same feasible search space and objective; no speed advantage follows from wrapping.

The candidate combination counts are 16, 16 and 4 across the three stages, including the empty plan. These counts exclude handshake, candidate generation, communication, verification maintenance and recovery costs. The implementation recomputes the allocation after each delta; it does not implement incremental coalition indexing. A future dependency-aware solver must be compared with an equally indexed conventional constraint solver.

For N repeated planning windows, retention is economically justified only when N times the net per-window saving exceeds build, verification, maintenance, migration and recovery costs. Quality and authorization are mandatory gates, not compensatory scores.

## 12. Acceptance tests

| Test | Evidence status |
|---|---|
| AT01–02: three coalitions per task | Executable assertions |
| AT03–04: individually feasible XY coalitions | Executable assertions |
| AT05: shared capacity conflict | Executable assertion |
| AT06: separation policy | Executable assertion |
| AT07: role mismatch | Executable assertion |
| AT08: overlapping analysis allocation | Executable assertion |
| AT09: initial optimum | Executable assertion |
| AT10: capacity delta optimum | Executable assertion |
| AT11: revocation optimum | Executable assertion |
| AT12: stale plan rejected after revocation | Executable assertion |
| AT13: missing participant approval | Executable assertion |
| AT14: complete simulated approval | Executable assertion |
| AT15: stale capacity rejected at commitment gate | Executable assertion |
| AT16: concurrent atomic reservation | Future |
| AT17: unknown and conflicting echo evidence | Future |
| AT18: independently learned organization method | Future |
| AT19: distributed privacy and fairness | Future |

## 13. Testable research hypotheses

H1: Qualified coalition grouping reduces invalid proposals relative to independent pair matching; compare identical tasks and resource constraints, including grouping overhead.

H2: Dependency-aware organization updates reduce total cost relative to full reallocation under sparse deltas; compare against conventional incremental optimization and verify identical feasibility and objective quality.

H3: Retained cooperation templates reduce discovery cost across recurring task families without increasing constraint violations; use held-out task distributions and include maintenance cost.

H4: Caller-side mapping and bounded capability projections enable cross-system cooperation with less disclosure than full-state exchange; measure bytes, sensitive fields, mapping errors and decision quality under equal authorization.

## 14. Governance and commitment

A proposed organization must be independently verified before any commitment. Each participant grants its own scoped approval; no coordinator can infer approval from a positive echo. The reference gate rechecks current capacity but does not reserve resources. Production execution requires atomic reservation or a qualified distributed transaction protocol, expiry, idempotency, audit and explicit recovery semantics. Restoring a registry snapshot does not reverse external effects.

## 15. MTE and organization evolution

Minimal Threshold Evolution favors the smallest qualified change that resolves the current residual. Increasing Z's capacity is an exogenous fixture delta, not a learned intervention. Candidate responses to a residual include reusing a coalition, substituting a provider, negotiating a different window, extracting a secondary coordination structure, or deferring. The control plane must compare these alternatives without assuming growth is always preferable to simplification.

## 16. Cross-domain research relay

DSMEI owns qualified cross-system interaction; BUSI owns growing partner, cooperation and organization intelligence; SISL owns independent secondary structures and dependency maintenance; MET owns method generation/execution/verification; FIU owns qualified reusable flow composition. A coalition may become a candidate FIU only after separate integration qualification.

The same skeleton may be explored in industrial scheduling, supply networks, distributed knowledge work and multi-agent computation. The domain objectives, constraints, incentives and governance must be independently qualified. This finite example is not evidence of universal applicability.

## 17. Open residuals and conclusion

The laboratory uses hand-authored capability mappings, known deterministic offers, synthetic tasks, centralized exhaustive enumeration and simulated approvals. It does not implement autonomous Mountain-Echo discovery, unknown-evidence handling, negotiation, distributed consensus, independent organizational verification, persistent IDG or collective learning. Exhaustive enumeration grows combinatorially; practical alternatives include constraint programming, matching, decomposition and bounded search, with explicit optimality or approximation guarantees.

**Discover collective power before organizing it; qualify the whole organization before committing it; learn cooperation only from verified and authorized experience.**

The next research step is to turn recurring qualified cooperation paths into candidate collective methods and test their transfer, retention and evolution under changing partner capabilities.
