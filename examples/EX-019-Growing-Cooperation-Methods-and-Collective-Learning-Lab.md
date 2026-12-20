# EX-019 — Growing Cooperation Methods and Collective Learning Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Executable synthetic laboratory; proposed research architecture, not production validation.

## 1. Purpose

EX-019 moves from discovering collective power to producing reusable cooperation intelligence. A successful interaction is an observation, not automatically a qualified method. The laboratory separates partner capability learning, cooperation method generation, execution, independent qualification and authorized retention. It follows EX-018 and the caller-side mapping amendment DISC-008. MET, FIU, SISL and BUSI provide complementary research interfaces.

The central hypothesis is that cooperation paths can become explicit, versioned learning objects without requiring the participating systems to surrender their local intelligence or objectives.

## 2. Research boundaries

Collective intelligence consumption uses existing capabilities. Collective intelligence production creates or improves reusable capabilities, interaction contracts or organizational methods. Collective learning is not established merely by simultaneous local training. The learning object here is a cross-system cooperation path, including its applicability and verification obligations.

This example uses synthetic tasks, a finite candidate space and deterministic Python. It does not demonstrate autonomous language emergence, neural learning, distributed consensus or real organizational learning.

## 3. Independent systems and perspectives

| System | Local responsibility | Initial version |
|---|---|---|
| A | Task objective, caller-side mapping and selection | 1 |
| X | Analysis | 1 |
| Y | Verification of analysis | 1 |
| Z | Alternative verification, including restricted tasks | 1 |

A requests an analysis and a verification. X, Y and Z retain local admission authority. A learns how to use their projected capabilities, rather than requiring them to infer A's complete task. A verifier must differ from the analyst; distinct identifiers alone do not prove statistical or organizational independence.

Tasks have a public or restricted scope. Y is initially qualified for public tasks only; Z supports both scopes. A task can also contain a missing analysis result. Missing evidence is not a negative result. The task-level contract requires a verified result, not merely two successful calls.

## 4. Intelligence handshaking and partner learning

An Intelligence Handshaking Profile (IHP) projects identity, responsibility, scope, version and permitted operations. A stores this projection separately from observed cooperation outcomes. Self-described capability is not verified capability. A qualified mapping binds a caller perspective to a versioned responder responsibility.

Partner intelligence should retain successful and failed interactions, unresolved residuals and scope boundaries. It should not extrapolate from public tasks to restricted tasks without qualification. Profile changes invalidate dependent methods, not unrelated partner knowledge.

## 5. Cooperation method representation

A cooperation method is represented by an identifier, version, parent reference, applicability scope, ordered responsibility path, dependency versions and qualification evidence. In a production system it also requires typed input/output contracts, resource bounds, evidence policy and separate execution, disclosure, training, retention and transfer permissions.

A method is a reusable procedure rather than a cached task answer. Each new task requires fresh execution unless an independently qualified result cache is applicable. The laboratory deliberately does not cache task results.

## 6. Learning from cooperation experience

The finite experiment records public-task cooperation attempts through X→Y and X→Z. The observations identify candidate paths; the generator ranks successful paths by declared cost, not by a claim of universal superiority. Duplicate records sharing an evidence root are counted once for discovery. Records lacking training permission are excluded.

Generation, execution and verification are separate functions. The verifier uses held-out synthetic fixtures with explicitly specified expected outcomes. Function separation is only a minimal engineering proxy for independent verification. The fixtures are human-designed, not independent external evidence.

## 7. Mother–Child cooperation methods

The mother method uses X→Y for public tasks. A restricted task produces an applicability residual, not proof that the mother method is defective. A child candidate replaces Y with Z and narrows applicability to restricted tasks. It inherits the analysis responsibility and the ordered analysis–verification skeleton, but not the mother's qualification or permissions.

The child must pass its own tests and retention gate. Parent lineage records provenance; runtime dependencies determine invalidation. A parent becoming stale does not automatically invalidate a child whose executable dependencies remain valid. Conversely, a shared dependency change can invalidate both.

## 8. Three-site intelligence growth

Site A owns partner mappings, task selection and local learning history. Each responder owns its methods and capability profile. Site X_shared is a logical authorized cooperation space containing only the approved method contract, dependency versions and qualification summary. It need not be a physical server. Do not confuse Site X_shared with participant X.

Execution permission does not imply permission to disclose, train, retain or transfer. The laboratory models execution, training and retention explicitly; disclosure and transfer are proposed additional gates. No raw private assets are exchanged in the simulation.

## 9. Executable reference laboratory

Save the following block as `ex019.py` and run `python3 ex019.py`. It uses only the Python standard library.

```python
from dataclasses import dataclass, replace
from itertools import product

@dataclass(frozen=True)
class Profile:
    version: int
    scopes: tuple
    execute: bool = True

profiles = {
    'X': Profile(1, ('public', 'restricted')),
    'Y': Profile(1, ('public',)),
    'Z': Profile(1, ('public', 'restricted')),
}
paths = (('X', 'Y'), ('X', 'Z'))
cost = {'Y': 1, 'Z': 2}

@dataclass(frozen=True)
class Task:
    scope: str
    value: int | None

@dataclass(frozen=True)
class Method:
    name: str
    scope: str
    path: tuple
    deps: tuple
    parent: str | None = None

@dataclass(frozen=True)
class Experience:
    path: tuple
    root: str
    result: str
    training: bool
    scope: str
    deps: tuple

def dependencies(path):
    return tuple((p, profiles[p].version) for p in path)

def applicable(path, scope):
    return (path in paths and path[0] != path[1] and
            all(profiles[p].execute and scope in profiles[p].scopes
                for p in path))

def execute(path, task):
    if not applicable(path, task.scope):
        return 'BLOCKED'
    if task.value is None:
        return 'UNKNOWN'
    # X computes a local result; Y or Z checks the result.
    analysis = task.value * 2
    verified = analysis == task.value + task.value
    return 'PASS' if verified else 'FAIL'

def generate(history, scope, name, parent=None):
    seen = set()
    candidates = set()
    for e in history:
        if not e.training or e.scope != scope or e.result != 'PASS':
            continue
        if e.deps != dependencies(e.path):
            continue
        key = (e.path, e.root)
        if key in seen:
            continue
        seen.add(key)
        if applicable(e.path, scope):
            candidates.add(e.path)
    if not candidates:
        return None, len(seen)
    path = min(candidates, key=lambda p: (cost[p[1]], p))
    return Method(name, scope, path, dependencies(path), parent), len(seen)

registry = {}

def qualify(method, fixtures):
    if method is None or not fixtures:
        return False
    if method.deps != dependencies(method.path):
        return False
    if not applicable(method.path, method.scope):
        return False
    if any(t.scope != method.scope for t, _ in fixtures):
        return False
    if not {'PASS', 'UNKNOWN'} <= {expected for _, expected in fixtures}:
        return False
    return all(execute(method.path, t) == expected for t, expected in fixtures)

def retain(method, fixtures, authorized):
    if not authorized or not qualify(method, fixtures):
        return False
    registry[method.name] = method
    return True

def reuse(name, task):
    m = registry[name]
    if m.scope != task.scope:
        return 'SCOPE_RESIDUAL'
    if m.deps != dependencies(m.path):
        return 'STALE'
    return execute(m.path, task)

def observe(path, task, root, training=True):
    return Experience(path, root, execute(path, task), training,
                      task.scope, dependencies(path))

public = Task('public', 3)
history = [observe(p, public, 'public-1') for p in paths]
history += [history[0], observe(paths[1], public, 'private', False)]
mother, roots = generate(history, 'public', 'mother-v1')
assert roots == 2 and mother.path == ('X', 'Y')
public_tests = [(Task('public', 7), 'PASS'),
                (Task('public', None), 'UNKNOWN')]
assert not retain(mother, public_tests, False)
assert retain(mother, public_tests, True)
assert reuse(mother.name, Task('public', 9)) == 'PASS'
assert reuse(mother.name, Task('restricted', 9)) == 'SCOPE_RESIDUAL'

restricted = Task('restricted', 4)
restricted_history = [observe(p, restricted, 'restricted-1') for p in paths]
assert restricted_history[0].result == 'BLOCKED'
child, child_roots = generate(restricted_history, 'restricted',
                              'child-v1', mother.name)
assert child_roots == 1 and child.path == ('X', 'Z')
assert child.parent == mother.name
restricted_tests = [(Task('restricted', 8), 'PASS'),
                    (Task('restricted', None), 'UNKNOWN')]
assert not qualify(child, public_tests)
assert not qualify(replace(child, path=('X', 'Y'),
                           deps=dependencies(('X', 'Y'))), restricted_tests)
assert retain(child, restricted_tests, True)
assert reuse(child.name, Task('restricted', 10)) == 'PASS'
assert reuse(child.name, Task('restricted', None)) == 'UNKNOWN'

# Compare equal decision contracts, including a fixed-path baseline.
tasks = [Task(s, v) for s, v in product(('public', 'restricted'), (5, None))]
exhaustive = first_eligible = retained = 0
for t in tasks:
    outcomes = []
    for p in paths:
        exhaustive += 1
        outcomes.append(execute(p, t))
    for p in paths:
        first_eligible += 1
        if applicable(p, t.scope):
            fixed_result = execute(p, t)
            break
    retained += 1
    result = reuse(mother.name if t.scope == 'public' else child.name, t)
    expected = 'UNKNOWN' if t.value is None else 'PASS'
    assert result == fixed_result == expected
    assert expected in outcomes
assert (exhaustive, first_eligible, retained) == (8, 6, 4)

# Version delta affects Y, but not the child's executable dependencies.
profiles['Y'] = replace(profiles['Y'], version=2)
assert reuse(mother.name, public) == 'STALE'
assert reuse(child.name, restricted) == 'PASS'
assert not qualify(mother, public_tests)
# Fresh observations and qualification are required for a new version.
fresh = [observe(p, public, 'public-2') for p in paths]
new_mother, _ = generate(fresh, 'public', 'mother-v2', mother.name)
assert retain(new_mother, public_tests, True)
assert reuse(new_mother.name, public) == 'PASS'
# Authorization is checked at execution even without a version change.
profiles['Z'] = replace(profiles['Z'], execute=False)
assert reuse(child.name, restricted) == 'BLOCKED'
assert reuse(new_mother.name, public) == 'PASS'
# No permitted learning evidence means no generated method.
assert generate([replace(e, training=False) for e in fresh],
                'public', 'denied')[0] is None
print('Discovery roots by scope:', roots, child_roots)
print('Path attempts: exhaustive / fixed / retained:',
      exhaustive, first_eligible, retained)
print('Mother v1 stale; mother v2 qualified; child blocked after revocation')
print('EX-019: all assertions passed')
```

## 10. Expected interpretation of results

Public discovery produces two path/root observations after duplicate and unauthorized-training exclusion. Restricted discovery produces one successful eligible path. The mother and child each pass two synthetic qualification fixtures. Four later tasks compare exhaustive enumeration, fixed first-eligible dispatch and retained method dispatch. Their decisions agree, including UNKNOWN outcomes.

The counted operation is a candidate path considered, including blocked paths; it is not a count of remote calls, CPU time or evidence roots. A fixed scope-indexed dispatch table can achieve the same four attempts as retained methods without learning. This is an essential baseline, not an inconvenience to omit.

## 11. Computational economy

Let N be future reuse count, d the cost of repeated path discovery, h the cost of retained-path lookup and validity checks, B the cost of generating and qualifying the method, and M the expected maintenance and recovery cost. Retention has a direct economic advantage only when N(d-h) > B+M, holding execution quality and scope constant. Include communication, permission checks and failed experiments in measured costs.

The four-task comparison excludes discovery and qualification costs. It cannot establish amortized savings. A future benchmark should compare fixed scope dispatch, adaptive caching, conventional workflow orchestration and DSMEI under changing capabilities and task distributions.

## 12. Evolution control and IDG

The dependency graph has edges from partner profiles to method contracts. Y v2 invalidates mother-v1 but not child-v1. The child lineage edge is provenance, not an executable dependency. A fresh public observation and fresh qualification permit mother-v2. Revoking Z execution permission blocks child execution immediately in this sequential model. A production system needs atomic authorization checks and persistent invalidation records; rollback cannot reverse external effects automatically.

MTE (Minimal Threshold Evolution) favors a local change when sufficient. MET (Method Evolution and Transfer) provides the generation–execution–verification separation. They are distinct concepts.

## 13. Acceptance tests

| Test | Expected result | Coverage |
|---|---|---|
| AT01 | Duplicate path/root excluded | Executable |
| AT02 | Unauthorized training excluded | Executable |
| AT03 | Public mother selected | Executable |
| AT04 | Retention denial respected | Executable |
| AT05 | Public mother qualified | Executable |
| AT06 | Restricted scope residual preserved | Executable |
| AT07 | Ineligible Y blocked | Executable |
| AT08 | Child path and lineage recorded | Executable |
| AT09 | Wrong-scope qualification rejected | Executable |
| AT10 | Ineligible child rejected | Executable |
| AT11 | Missing result remains UNKNOWN | Executable |
| AT12 | Equal decisions across baselines | Executable |
| AT13 | Path attempt counts verified | Executable |
| AT14 | Version-specific invalidation | Executable |
| AT15 | Fresh qualification restores reuse | Executable |
| AT16 | Revocation blocks execution | Executable |
| AT17 | No training permission, no proposal | Executable |
| AT18 | Independent external verification | Future |
| AT19 | Concurrent authorization and reservation | Future |
| AT20 | Cross-organization transfer and consent | Future |

## 14. Testable hypotheses

H1: Versioned cooperation methods reduce repeated discovery costs relative to equally qualified rediscovery when reuse exceeds the measured break-even threshold.

H2: Dependency-aware invalidation reduces unnecessary requalification relative to global invalidation without increasing stale executions.

H3: Scope-constrained mother–child generation reduces candidate search costs relative to generation from scratch while preserving held-out qualification quality.

H4: Authorized outcome-linked partner experience improves path selection under changing capabilities relative to static dispatch. Test with temporal splits, changing costs, failed interactions and independent verification.

These hypotheses are not established by the small synthetic experiment.

## 15. Collective learning and FIU interfaces

A retained path is a candidate FIU, not automatically a qualified FIU. Further qualification must cover its flow contract, failure behavior, resource bounds and composition with other units. A mother–child method family can support reuse of stable responsibilities while replacing locally unsuitable steps. BUSI studies the wider social organization of such cooperation assets; SISL studies independent secondary structures; DSMEI supplies qualified interaction and experience interfaces.

## 16. Open residuals and next experiments

The toy verification checks arithmetic consistency, not substantive expert quality. All paths and scopes are manually specified. The generator ranks declared costs and does not discover novel paths. Evidence-root deduplication does not establish statistical independence. No real learning authorization, identity authentication, persistent registry, network transport, negotiation, privacy enforcement or distributed resource commitment is implemented. The experiment uses two positive/unknown qualification cases per method and no real negative verification evidence; future tests must include adversarial and incorrect results. A real benchmark should include changing partner availability, multi-task conflicts, independent verifiers, explicit transfer consent and full lifecycle cost accounting.

## 17. Engineering conclusion

Discover cooperation through qualified interaction; retain methods only with evidence and authority; inherit structure without inheriting qualification; evolve locally with dependency-aware verification. Collective learning becomes an engineering research object when cooperation procedures, partner mappings and organizational responsibilities can be generated, tested, retained and revised separately from the local intelligence they connect.

The next proposed laboratory is EX-020 — Integrated DSMEI Research Benchmark and Open Evolution Lab, consolidating regression, baselines, lifecycle costs and open research residuals.
