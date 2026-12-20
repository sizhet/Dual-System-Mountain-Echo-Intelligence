# EXT-003 — Generalized Calling Driver Intelligence and Method Learning

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Research extension; proposed architecture and bounded executable illustration, not a validated general-purpose learning system.

## 1. Research motivation

A call is not necessarily a prompt. A system may activate another system's intelligence through a natural-language request, a structured constraint, a residual, an event sequence, a method reference, or a composite workflow. The relevant question is not which representation is universally superior, but which driver can activate the required intelligence under a qualified interaction contract.

This extension proposes Calling Driver Intelligence (CDI) as an independently growing secondary intelligence structure. It extends the Generalized Calling Driver Interface (SPEC-006), the adaptive dispatch responsibility (SPEC-007), and the caller-side perspective translation principle established in DISC-008 and developed in EXT-002.

The central hypothesis is that the production of calling drivers can itself become a learnable method, rather than remaining a collection of manually authored prompts or fixed adapters. This is a research hypothesis, not an assertion that current language models cannot learn calling behavior.

## 2. Responsibility separation

| Responsibility | Input | Output |
|---|---|---|
| Seed Intelligence | Objective, evidence, delta, residual | Bounded task intent |
| CPTU | Task intent, target IHP, partner knowledge | Candidate target perspectives and semantic mappings |
| CDI | Intent, qualified mappings, target capabilities | Candidate executable calling drivers |
| Calling Control Plane | Candidates, budget, authorization, uncertainty | Dispatch, defer, clarify, or stop |
| Per-Node Echo Intelligence | Admitted driver and local assets | Qualified response or explicit residual |
| Method Learning | Outcome-linked interaction history | Candidate reusable driver-generation methods |

The caller owns task-level selection and qualification. Physical driver construction may be delegated. The responder retains authority over admission, local execution, disclosure and capability publication. Neither a successful translation nor a syntactically valid driver grants permission to execute.

## 3. A generalized driver contract

Represent a driver as a logical tuple:

`D = (id, kind, seed, target, perspective, payload, scope, dependencies, budget, authority, echo_contract, provenance)`.

A driver instance is distinct from a driver-generation method. The latter maps a class of qualified task contexts into candidate driver instances. A method may generate several candidates or abstain. Its applicability domain and dependencies must be explicit.

The echo contract specifies whether a decision, complete evidence, a ranked candidate set, or a residual is required. A decision-only driver may permit early termination; a complete-evidence driver may not. An omitted calculation is not negative evidence. Correlation identifiers, subject identity, semantic versions and freshness requirements must survive every representation change.

## 4. Driver families and their boundaries

| Family | Typical responsibility | Qualification concern |
|---|---|---|
| Language | Clarification and novel intent | Ambiguity and grounding |
| CCC | Structured comparison/localization | Perspective and CCC semantics |
| SQL | In-situ relational computation | Schema, read-only policy, null semantics |
| Delta | Change-driven interaction | Base version and affected scope |
| Residual | Targeted unresolved responsibility | Valid cached context and residual identity |
| UTN | Typed capability or object localization | Identity is not semantic equivalence |
| Event sequence | Temporal pattern localization | Ordering, time scale, event definitions |
| Structural pattern | Structural matching | Invariants and distortion |
| Method reference | Reuse of qualified computation | Version, applicability and authority |
| Method candidate | Isolated method exploration | Independent qualification before activation |
| Scoring tree | Multi-perspective evaluation | Calibration, dependencies, uncertainty |
| FIU reference | Composite workflow activation | Member, edge and composite qualification |
| Composite | Coordinated heterogeneous calls | Joint constraints and bounded delegation |

These are candidate families, not mutually exclusive wire types. A SQL driver may carry a residual and refer to a qualified method. A natural-language driver may be the most economical option for a rare, unfamiliar request. A structured driver is not automatically more reliable.

## 5. From seed to qualified activation

```text
Seed / Delta / Residual
  -> caller-side perspective localization and translation
  -> driver candidate generation
  -> semantic, applicability and authority gates
  -> budgeted selection and dispatch
  -> responder admission and in-situ execution
  -> qualified echo and grouping
  -> residual localization
  -> candidate driver-method generation
  -> isolated execution / independent verification
  -> authorized retention or rejection
```

Direct calling is preferred when a current qualified driver satisfies the contract and its use is justified. Mountain-Echo exploration is appropriate when the relevant perspective, capability or driver remains uncertain. Exploration must have explicit stopping conditions; stopping is not equivalent to resolution.

A candidate generator may use templates, differential trees, retrieval, an ANN, a Transformer or an LLM. Ranking is advisory. Mandatory gates remain conjunctive and cannot be overridden by a high predicted score.

## 6. Multi-granularity and composition

A driver can activate a single predicate, a perspective-specific method, a complete task, or a recursive FIU. Fine granularity supports residual-driven updates and localized verification, while coarse granularity can reduce communication overhead. Neither is universally optimal.

A composite driver is a graph of typed calls with data dependencies, budgets and termination conditions. Its qualification includes the members, their connecting contracts and the composite behavior. Authorization is not transitive. A child call cannot expand the parent scope merely because a downstream system advertises a capability.

For example, a procurement call may use a CCC driver for travel mass, a read-only SQL driver for delivered price, and a method reference for measured runtime. A later runtime residual should not force the caller to repeat independent price and mass computations when their evidence remains current. A composite driver must nevertheless invalidate cached conclusions when the relevant semantic contract changes.

## 7. Growing driver methods and lineage

A Mother Driver Method may produce a full decision request. A Child Driver Method can inherit its subject binding, perspective mapping and echo contract while narrowing execution to an unresolved predicate. The child requires independent qualification of its applicability and composition with cached evidence.

Method lineage records generation history. Executable dependencies determine invalidation. A child that no longer depends on a replaced mother implementation need not be suspended merely because the mother changes; a child that retains the mother's semantic contract must be requalified when that contract changes.

Candidate generation, execution and verification are separate responsibilities (MET). A successful call is an experience record, not sufficient evidence for general method qualification. Retention, training, disclosure and transfer require distinct permissions.

## 8. Three-site intelligence growth

Site A retains authorized partner-specific driver-generation knowledge, failure cases and dispatch methods. Site B grows local admission, execution and response intelligence and publishes qualified capability deltas. Site X is a logical shared location for authorized interaction contracts, reusable cooperation methods and their versioned dependencies.

A driver method may remain local even when its output is shared. Moving a request before moving intelligence assets is useful only when cost, privacy, latency and qualification favor that choice. Shared cooperation intelligence does not imply shared ownership of private models or data.

## 9. Explicit–implicit co-growth

Online explicit dispatch can organize qualified driver methods by task scope, target perspective, capability version, residual type and authorization class. A differential tree is one candidate index; ordinary indexed dispatch is a strong baseline.

Offline learned models can propose new driver forms, rank candidates or identify recurring failure patterns. Four flows should be investigated: F1, distill authorized explicit experience into implicit models; F2, extract explicit candidate methods from learned behavior; F3, qualify implicit proposals with explicit checks; F4, use implicit proposals to guide local explicit growth.

Training agreement is not independent evidence when the verifier and generator share the same underlying labels. Evaluation should hold out semantic families, partners and time periods, not merely randomly split near-duplicate requests. Unknown capability classes require abstention or bounded exploration.

## 10. Bounded executable illustration

The following synthetic lab compares full evaluation, ordinary cached short-circuit evaluation and retained driver dispatch. It uses a laptop procurement contract: price <= 100000 cents, travel mass <= 1400 g, measured light-office runtime >= 540 minutes. It intentionally uses hand-written mappings and candidate methods. The residual child is a proposed method, not an autonomously learned one.

Run with Python 3, standard library only. The independent oracle is a separately written fixture-level decision function, not an independent organization or external measurement source.

```python
from dataclasses import dataclass
from itertools import product

P, F, U = 'PASS', 'FAIL', 'UNKNOWN'
rows = {'P1': (95000,1200,600), 'P2': (80000,1700,840),
        'P3': (85000,1300,None), 'H1': (100001,1100,600),
        'H2': (100000,1400,540)}
limits = (100000,1400,540)
versions = {'price':1,'mass':1,'runtime':1}
keys = ('price','mass','runtime')
counts = {'full':0,'short':0,'driver':0,'cache':0}

def group(values):
    return F if F in values else P if all(x == P for x in values) else U

def oracle(row):
    a,b,c = row
    if a > 100000 or b > 1400 or (c is not None and c < 540):
        return F
    return U if c is None else P

def leaf(row, i, counter):
    counts[counter] += 1
    x = row[i]
    if x is None: return U
    return P if (x >= limits[i] if i == 2 else x <= limits[i]) else F

@dataclass(frozen=True)
class DriverMethod:
    name: str
    indices: tuple
    deps: tuple
    scope: str
    parent: str = ''

mother = DriverMethod('full-decision',(1,0,2),tuple(versions.items()),'decision')
child = DriverMethod('runtime-recall',(2,), (('runtime',1),), 'runtime-residual', mother.name)
active = {mother.name}

def admitted(method, scope, execute=True):
    return (execute and method.name in active and method.scope == scope
            and all(versions[k] == v for k,v in method.deps))

def run_full(row):
    return group([leaf(row,i,'full') for i in range(3)])

def run_short(row, counter, cache):
    for i in (1,0,2):
        cache[i] = leaf(row,i,counter)
        if cache[i] == F: return F
    return group(list(cache.values()))

cache, baseline_cache = {}, {}
for name,row in rows.items():
    assert run_full(row) == oracle(row)
    baseline_cache[name] = {}
    assert run_short(row,'short',baseline_cache[name]) == oracle(row)
    cache[name] = {}
    assert admitted(mother,'decision')
    assert run_short(row,'driver',cache[name]) == oracle(row)
assert (counts['full'],counts['short'],counts['driver']) == (15,12,12)
assert not admitted(child,'runtime-residual')

# Qualify the proposed child in isolation across all three-valued contexts.
# This tests composition logic, not measurement accuracy or real permissions.
for a,b,c in product((P,F,U),repeat=3):
    expected = F if a == F or b == F or c == F else (P if a == b == c == P else U)
    assert group([a,b,c]) == expected
# A runtime-only call needs current price/mass evidence; missing cache is rejected.
def recall(method, subject, scope, execute, evidence, stamps, counter):
    if not admitted(method,scope,execute): return 'BLOCKED'
    if not all(i in evidence and stamps.get(i) == versions[keys[i]] for i in (0,1)):
        return 'NEEDS_CONTEXT'
    evidence[2] = leaf(rows[subject],2,counter)
    return group([evidence[i] for i in range(3)])

retain_permission = True  # simulated policy decision, separate from execution
if retain_permission: active.add(child.name)
assert recall(child,'P3','runtime-residual',True,{}, {},'driver') == 'NEEDS_CONTEXT'
assert recall(child,'P3','runtime-residual',False,cache['P3'],{0:1,1:1},'driver') == 'BLOCKED'
rows['P3'] = (85000,1300,660)
assert recall(child,'P3','runtime-residual',True,cache['P3'],{0:1,1:1},'driver') == P
# Ordinary cache baseline performs the same targeted update.
baseline_cache['P3'][2] = leaf(rows['P3'],2,'cache')
assert group(list(baseline_cache['P3'].values())) == oracle(rows['P3']) == P
assert counts['driver'] == 13 and counts['cache'] == 1
versions['runtime'] = 2  # semantic change, not merely a new measurement
assert not admitted(mother,'decision') and not admitted(child,'runtime-residual')
assert versions['price'] == versions['mass'] == 1
print('Initial full / short / driver: 15 / 12 / 12')
print('Targeted recall: driver 1, ordinary cache 1')
print('27 composition cases; stale and unauthorized calls blocked')
print('EXT-003: all assertions passed')
```

The code assumes the caller supplies current subject-bound evidence and trusted version stamps. It does not implement provenance authentication, per-call identifiers, actual unit conversion, a network, SQL execution, differential trees or neural training. The mother dispatch order is hand-coded. The child qualification checks only the finite composition truth table; a production qualification must also establish evidence validity, semantic scope, authorization and independent regression coverage.

## 11. Benchmark interpretation and economy

The initial predicate counts are 15, 12 and 12 for full, short-circuit and driver evaluation respectively. A runtime-only evidence update needs one additional predicate with either retained driver dispatch or ordinary caching. A full reevaluation would require three. These are operation counts, not wall-clock performance. The example does not establish an advantage over a conventional versioned cache or indexed dispatch table.

For N comparable future calls, a conditional retention criterion is `N(d-h) > B+M`, where d is repeated discovery cost, h is lookup and validity-check cost, B is generation and qualification cost, and M is maintenance and recovery cost. Common execution costs may cancel only when genuinely equal. Otherwise include execution, communication, training, verification and risk costs separately. Quality and authority are mandatory gates, not quantities to trade away for savings.

MTE (Minimal Threshold Evolution) favors the smallest justified change: reuse an existing driver, repair its mapping, narrow its scope, extract a child method, or defer. MET (Method Evolution and Transfer) supplies the method-learning responsibility separation.

## 12. Research hypotheses and falsification

| ID | Hypothesis | Strong baseline and falsification condition |
|---|---|---|
| H1 | Retained driver methods reduce repeated discovery cost | Versioned template registry; reject advantage if lifecycle cost is not lower at matched quality |
| H2 | Residual drivers reduce unnecessary computation | Ordinary incremental cache; no distinctive advantage if equivalent operations and maintenance suffice |
| H3 | Typed composite drivers improve contract compliance | Typed workflow engine; reject if violation rate is not improved under matched gates |
| H4 | Hybrid candidate ranking improves discovery under fixed budget | Retrieval, rules and learned ranker alone; reject if held-out qualified recall does not improve |
| H5 | Mother–child generation reduces adaptation effort | Manual template specialization; reject if verification and maintenance erase savings |
| H6 | Multi-granularity selection improves lifecycle economy | Fixed fine/coarse granularity; reject if adaptive selection fails to improve matched workloads |

Report confidence intervals where sampling permits, separate discovery from holdout, and record rejected candidates, abstentions, stale calls and unauthorized attempts. Do not count a blocked request as a correct negative domain judgment.

## 13. Acceptance and open residuals

The executable illustration covers fixture decisions, boundary equality, missing evidence, finite three-valued composition, inactive child blocking, missing context, execution denial, targeted recall, ordinary-cache equivalence and semantic version invalidation. It does not qualify the full architecture.

Open experiments include actual heterogeneous driver adapters, read-only SQL sandboxing, semantic translation loss, adaptive budget selection, correlated echo provenance, concurrent version changes, delegated authority, neural proposal generation, cross-partner transfer and persistent method lineage. Evaluate adversarial or malformed drivers and require responder-side enforcement even when the caller claims qualification.

A production residual should identify the unresolved responsibility, affected subject, evidence gap, semantic version, authorized next actions and stopping condition. Unknown, denied, deferred and not evaluated must remain distinguishable.

## 14. Cross-repository responsibilities

DSMEI owns qualified cross-system activation; SISL may investigate CDI as a candidate secondary structure; LMSI studies language-mediated intelligence and language scaling; MET studies method generation, execution, verification and transfer; FIU studies recursive flow composition; BUSI studies partner and cooperation intelligence; EFI studies open-ended evolution. These are proposed research interfaces, not claims that the respective repositories already implement CDI.

The wider application hypothesis includes database federation, industrial orchestration, scientific workflows, market informetrics and heterogeneous intelligent agents. Transfer the driver-generation responsibility and qualification skeleton, not arbitrary domain predicates or permissions.

## 15. Research relay and conclusion

A first engineering relay should implement two independent read-only processes with versioned IHPs and language, CCC, residual and method-reference drivers. A second relay should introduce a persistent method registry and dependency-aware dispatch. A third should compare explicit, implicit and hybrid candidate generators on held-out partners and semantic classes. A fourth should qualify recursive composite drivers and measure lifecycle cost against mature workflow systems.

The proposed principle is: **Learn why to call, where to call and how to call as distinct but cooperating intelligence responsibilities. Qualify the driver before activation, and qualify the method before retention.**

Calling Driver Intelligence is potentially a reusable intelligence-production structure, rather than merely an interface layer. Its generality, economic value and capacity for autonomous evolution remain open research questions.
