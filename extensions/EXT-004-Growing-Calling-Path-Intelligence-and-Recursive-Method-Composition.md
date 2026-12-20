# EXT-004 — Growing Calling Path Intelligence and Recursive Method Composition

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Research extension; proposed architecture with a bounded executable illustration, not a validated distributed implementation.

## 1. Research motivation

A successful call activates an intelligence responsibility. A successful calling path organizes several such responsibilities into a task-level computation. Repeated successful paths may provide seeds for learning reusable methods, but success alone does not establish general applicability.

EXT-002 develops cross-system perspective translation; EXT-003 develops generalized calling driver intelligence. This extension introduces Calling Path Intelligence (CPI) as a candidate secondary intelligence structure responsible for discovering, organizing, qualifying, retaining, simplifying and evolving calling paths.

The central hypothesis is that intelligence can grow not only inside nodes but also in the organization of interactions among nodes. A qualified path may become a method; a qualified composite method may be encapsulated as a Flow Intelligence Unit (FIU); that FIU may subsequently participate as a node in a higher-level path.

This is a proposed recursive production mechanism, not a claim that every successful interaction automatically produces intelligence.

## 2. Separation of intelligence responsibilities

| Responsibility | Learning object | Output |
|---|---|---|
| Seed Intelligence | Objective, delta, residual | Task seed |
| CPTU | Target perspective and semantic correspondence | Qualified mapping or candidate |
| CDI | How to activate a target responsibility | Calling driver |
| CPI | Organization of calls and conditional transitions | Candidate calling method |
| Execution Intelligence | Actual invocation and state transitions | Correlated echoes |
| Verification Intelligence | Applicability and task-level correctness | Qualification record |
| Control Plane | Budget, authority, selection and termination | Authorized execution policy |

These responsibilities may share an implementation but should remain distinguishable in contracts and evidence. CPI does not acquire the authority of a responder merely by including it in a path. The caller remains responsible for task-level mapping and organization, while each responder retains local admission and execution authority.

## 3. Calling path as a conditional structural object

Represent a candidate path by P = (V, E, G, D, Q, K, R), where V contains typed call nodes, E contains directed transitions, G contains guards, D contains data and version dependencies, Q defines qualification, K defines governance and resource bounds, and R defines residual and termination behavior.

A path need not be a linear sequence. It may contain parallel branches, guarded alternatives, joins, bounded retries and nested composite calls. A runtime trace is one realization of the path, not the complete method. Distinguish a trace, a candidate path, a qualified method and an active authorized method.

Every call node should identify its responsibility, target system, perspective, driver contract, expected echo, dependency versions and applicable authority. Every transition should specify the evidence or control condition that permits it. A join should state whether all branches are required, any branch suffices, or a more general scoring or constraint rule applies.

Cycles are permitted only with explicit termination conditions and budgets. A finite graph does not imply finite execution. Repeated calls should use correlation identifiers and, where appropriate, idempotency keys. External effects require separate commitment and recovery semantics.

## 4. Discovery through Mountain-Echo

The discovery process begins with a seed and an unresolved responsibility. The caller localizes potential partners using authorized Intelligence Handshaking Profiles (IHPs), selects perspectives through CPTU, generates drivers through CDI and collects qualified echoes. Residual localization determines whether another call, a different partner, a clarification or termination is appropriate.

A proposed discovery loop is:

1. Localize the unresolved responsibility and admissible partners.
2. Generate candidate transitions and drivers under the current budget.
3. Execute reversible or read-only probes where authorized.
4. Group evidence and localize semantic, computational or governance residuals.
5. Construct candidate path fragments from the observed interactions.
6. Independently qualify the resulting path against its task contract.
7. Retain only when authorized and economically justified.

Direct calling remains preferable when a qualified path already exists. Exploration is not a mandatory overhead on every task. Silence, denial, missing evidence and a decisive negative answer must remain distinct.

## 5. Calling Path Differential Tree

A Calling Path Differential Tree is proposed as an explicit dispatch structure over path applicability, rather than a tree that necessarily represents the execution graph itself.

Potential differentiation perspectives include task type, semantic scope, evidence completeness, partner capability, contract version, authorization, resource budget and expected residual. Leaves may reference qualified paths, candidate paths, or a bounded discovery policy. The execution graph referenced by a leaf can be a DAG or a guarded workflow.

The order of differentiation may itself become a learning object. Cheap, reliable necessary conditions can be evaluated early; expensive checks may be deferred when the contract permits. An unknown condition must not be treated as a failed necessary condition without an explicit conservative policy. Such a policy should report the resulting exclusion or abstention.

A tree is only one candidate index. A versioned dispatch table, decision DAG, rule engine or conventional workflow planner may be more economical. Compare maintenance, lookup, recall and qualification costs before introducing a new structure.

## 6. Multi-granularity qualification

Qualification should be separated into node, edge, path and composite levels.

| Level | Required checks |
|---|---|
| Node | Local capability, semantic contract, authorization |
| Edge | Output-input compatibility, evidence scope, permitted transition |
| Path | Task coverage, decision semantics, termination, budget |
| Composite | External contract, hidden dependencies, resource conflicts, evidence lineage |

Locally qualified nodes do not imply a qualified path. A path may lose information at a transition, use correlated evidence twice, or exceed a shared resource budget. A composite may introduce further constraints even when every constituent path is individually valid.

Qualification must distinguish PASS, FAIL and INCONCLUSIVE. Execution results such as UNKNOWN, BLOCKED and STALE must not be conflated with task failure. An unexecuted branch is NOT_EVALUATED, not evidence of absence.

## 7. Recursive method composition and FIU generation

A qualified path can be proposed for FIU encapsulation when it has a stable responsibility, explicit input/output contract, applicability conditions, evidence and residual interface, versioned dependencies and bounded governance.

The external FIU interface should expose enough information for a higher-level caller to qualify its use without requiring disclosure of the entire internal implementation. Internal evidence roots and dependency identifiers must remain traceable to authorized verifiers. Encapsulation must not hide material uncertainty, resource use or permission restrictions.

The recursive construction is:

    Call nodes -> candidate path -> qualified method -> candidate FIU
        -> qualified composite node -> higher-level candidate path

Each arrow is a separate qualification or construction step. A candidate FIU is not automatically qualified merely because its internal method was qualified. Recursive composition should impose depth, time, resource and delegation limits; shared budgets should not be multiplied by nesting.

A logical shared cooperation site may retain a jointly authorized method contract while local systems retain their private methods and execution authority. No central repository is required by the logical model.

## 8. Mother–Child paths and conditional inheritance

A mother path provides a structural seed. A child may narrow scope, substitute a partner, add a verification branch, reorder independent calls, or replace a full evaluation with a residual recall.

For example, a procurement method evaluates price, travel mass and measured runtime. If price and travel mass evidence remain valid and only runtime changes, a child method can recall runtime and combine it with the retained evidence. Its applicability requires matching subject, semantic contract, freshness and authorization. If those conditions fail, the child must abstain or invoke an independently qualified fallback.

Method lineage records origin; executable dependency graphs record what must remain valid at runtime. A child that replaces a mother's verifier need not depend on that verifier, but may still depend on the mother's shared analysis contract. Invalidation follows actual dependencies, not ancestry alone.

Method inheritance is not qualification inheritance. Retention, execution, disclosure and transfer permissions are separate.

## 9. Explicit–implicit co-growth

Online explicit CPI can retain qualified path fragments, maintain a differential dispatch tree and perform dependency-aware local repair. Offline ANN or Transformer models may learn candidate paths, transition rankings or useful differentiation perspectives from authorized outcome-linked experience.

Four flows are proposed:

- F1: distill qualified explicit path experience into an implicit proposal model.
- F2: extract explicit candidate paths or guards from learned behavior.
- F3: use explicit contracts and independent verification to qualify model proposals.
- F4: use model proposals to guide local growth or restructuring of explicit dispatch.

F1 and F2 are transfer directions; F3 and F4 are assistance directions. Agreement between a model and its training source is not independent evidence. Failed and inconclusive interactions should be retained only under appropriate permissions and labeled accurately; training only on successful paths may conceal important applicability boundaries.

Fast local growth and slow global learning are candidate complementary time scales, not universal requirements. A deterministic table may outperform a learned ranker in small stable domains.

## 10. Executable illustration: guarded paths and recursive composition

The following standard-library Python experiment uses synthetic laptop procurement records. Price is in cents, travel mass in grams and measured light-office runtime in minutes. The decision contract is price <= 100000, mass <= 1400 and runtime >= 540. Missing evidence yields UNKNOWN unless another predicate decisively fails.

The experiment compares full evaluation, a conventional short-circuit path and a manually retained guarded path. A nested composite groups price and mass into a candidate FIU-like function. A targeted child recalls runtime only when the retained context is fresh, authorized and sufficient. This is a finite illustration, not autonomous path discovery or production FIU qualification.

```python
from itertools import product

PASS, FAIL, UNKNOWN = 'PASS', 'FAIL', 'UNKNOWN'
LIMIT = (100000, 1400, 540)
ROWS = [(95000,1200,600), (80000,1700,840),
        (85000,1300,None), (110000,1200,720),
        (100000,1400,540)]

def join(values):
    return FAIL if FAIL in values else UNKNOWN if UNKNOWN in values else PASS

def leaf(row, i, counter):
    counter[0] += 1
    v = row[i]
    if v is None: return UNKNOWN
    return PASS if (v <= LIMIT[i] if i < 2 else v >= LIMIT[i]) else FAIL

def full(row, counter):
    return join([leaf(row,i,counter) for i in range(3)])

def short(row, counter):
    results = []
    for i in range(3):
        results.append(leaf(row,i,counter))
        if results[-1] == FAIL: break
    return join(results)

def context_fiu(row, counter):
    p = leaf(row,0,counter)
    if p == FAIL: return FAIL
    return join([p,leaf(row,1,counter)])

def retained(row, counter):
    context = context_fiu(row,counter)
    if context == FAIL: return FAIL
    return join([context,leaf(row,2,counter)])

def oracle(row):
    p,m,r = row
    if (p is not None and p > 100000) or (m is not None and m > 1400) or (r is not None and r < 540):
        return FAIL
    return UNKNOWN if None in row else PASS

counts = []
for method in (full,short,retained):
    c = [0]
    assert [method(row,c) for row in ROWS] == [oracle(row) for row in ROWS]
    counts.append(c[0])
assert counts == [15,12,12]

for a,b,c in product((PASS,FAIL,UNKNOWN), repeat=3):
    expected = FAIL if FAIL in (a,b,c) else PASS if a == b == c == PASS else UNKNOWN
    assert join([join([a,b]),c]) == expected

# A synthetic cache record includes scope and version, not merely a value.
cache = {'subject':'P3','context':PASS,'version':1,'fresh':True}
def child(row, subject, version, authorized, record, counter):
    if not authorized: return 'BLOCKED'
    if record['version'] != version or not record['fresh']: return 'STALE'
    if record['subject'] != subject or record['context'] != PASS:
        return 'NEEDS_CONTEXT'
    return join([record['context'],leaf(row,2,counter)])

updated = (85000,1300,660)
c = [0]
assert child(updated,'P3',1,True,cache,c) == oracle(updated) == PASS
assert c[0] == 1
assert child(updated,'P3',2,True,cache,c) == 'STALE'
assert child(updated,'P3',1,False,cache,c) == 'BLOCKED'
assert child(updated,'P4',1,True,cache,c) == 'NEEDS_CONTEXT'
assert c[0] == 1

# Dependency invalidation is independent of genealogical origin.
deps = {'mother':{'analysis-v1','verify-Y-v1'},
        'child':{'analysis-v1','verify-Z-v1'},
        'composite':{'child'}}
def affected(changed):
    invalid = set(changed)
    while True:
        new = invalid | {k for k,v in deps.items() if v & invalid}
        if new == invalid: return invalid - set(changed)
        invalid = new
assert affected({'verify-Y-v1'}) == {'mother'}
assert affected({'analysis-v1'}) == {'mother','child','composite'}
print('Full / short / retained:', counts)
print('Composition cases: 27; targeted recall: 1')
print('EXT-004: all assertions passed')
```

Run with Python 3 after extracting the code block. The oracle uses a separately expressed decision rule, but shares the same human-designed fixture and contract; it is not independent external evidence. The cache freshness flag is simulated and must not be mistaken for actual provenance verification. The dependency example is a separate illustrative graph, not an integrated runtime registry.

## 11. Computational economy and simplification

The experiment counts predicate evaluations, not wall-clock latency. Full evaluation requires 15 calls, while both short-circuit and retained paths require 12. Targeted recall requires one new predicate evaluation rather than three for full reevaluation. Conventional versioned caching can achieve the same count. No unique DSMEI speed advantage follows.

Let d denote repeated discovery cost, h denote lookup and validity-check cost, B denote construction and qualification cost, and M denote maintenance and recovery cost. Under constant-cost assumptions, retention has positive net benefit when N(d-h) > B+M. Execution and communication costs must also be included if they differ between methods. In practice use measured distributions and changing workloads rather than a single fixed estimate.

Path simplification is a first-class evolution operation. Remove redundant calls only when the required output contract, evidence coverage and authorization remain satisfied. A decision-only path and a full-diagnostics path are different contracts and should not be compared as if they produce identical evidence.

## 12. Research hypotheses and strong baselines

| ID | Hypothesis | Baseline and falsification condition |
|---|---|---|
| H1 | Retained paths reduce recurring discovery costs | Compare with indexed workflow templates; reject benefit if lifecycle cost is not lower |
| H2 | Residual-driven paths reduce irrelevant work | Compare with dependency-aware caching; report equivalence or loss |
| H3 | Recursive FIU composition improves reuse | Compare with ordinary subroutines and workflow modules; reject if adaptation plus overhead outweigh savings |
| H4 | Explicit–implicit co-growth improves discovery under bounded verification | Compare with rule search, neural retrieval and hybrid rankers; reject if qualified recall or cost does not improve |
| H5 | Dependency-aware repair reduces unnecessary requalification | Compare with incremental build systems; require no missed invalidations |
| H6 | Learned differentiation order improves dispatch economy | Compare with fixed and cost-based decision trees; reject if held-out cost or quality deteriorates |

Use identical task contracts, permission models, resource limits and output requirements. Separate discovery, validation and held-out evaluation by task family and time where feasible. Report failures, abstentions, false acceptances, missed candidates, communication volume, latency, maintenance and verification costs. Avoid tuning on the final test set.

## 13. Acceptance and open residuals

The executable illustration covers five fixture decisions for each of three methods, 27 three-valued composition cases, targeted recall, stale context, denied execution, subject mismatch and two dependency invalidation cases. It does not establish semantic equivalence beyond the finite contract.

Future acceptance gates include authenticated multi-process interaction; bounded recursive execution; independent verification of generated paths; concurrent resource reservation; provenance-aware evidence joins; measured lifecycle economy; transfer to a new domain; and recovery from partial external effects. Each gate requires a reproducible test and a versioned evidence record.

Open residuals include automatic discovery of useful path fragments, learning guards without unsafe generalization, comparing alternative composite boundaries, selecting between exploration and direct dispatch, and detecting when an apparently reusable path should be retired. Failed candidates should be localized into structured residuals rather than silently discarded.

## 14. Cross-research responsibilities and universal significance

DSMEI owns qualified cross-system interaction; SISL provides a research home for CPI as a candidate secondary structure; MET separates method generation, execution and verification; FIU investigates recursive encapsulation and method lineage; NCII studies conditional inheritance; BUSI studies cooperation and organization learning; EFI investigates open-ended evolution.

The same CPI abstraction may be relevant to database query orchestration, industrial scheduling, scientific workflows, market information analysis and multi-agent knowledge cooperation. These are transfer hypotheses, not established applications. Existing workflow engines, query optimizers, hierarchical task networks, behavior trees and program synthesis are essential related-work and baseline families. This extension does not claim novelty over them without a systematic comparison.

## 15. Research relay and guiding principle

A bottom-up research relay should begin with a read-only two-system path, then introduce persistent qualified dispatch, dependency-aware repair, model-assisted proposals and finally recursive multi-system composition. Each stage should preserve regression tests and independently qualify newly introduced responsibilities.

Minimal Threshold Evolution (MTE) motivates choosing the smallest justified repair, reuse, extraction, reorganization or simplification. Method Evolution and Transfer (MET) provides the complementary method-learning framework. Neither principle licenses uncontrolled proliferation.

> Discover paths through qualified interaction; learn methods from verified experience; encapsulate only qualified responsibilities; compose recursively without inheriting authority or qualification automatically.

**Suggested research links:** EXT-001 (multi-system interaction), EXT-002 (perspective translation), EXT-003 (calling drivers), SPEC-013 (interaction primitives and dynamic calling paths), SPEC-016 (recursive composition), SPEC-018 (governance), EX-009 (calling paths), EX-012 (recursive composition), EX-019 (cooperation method learning), EX-020 (integrated benchmark). These are conceptual cross-references; repository link consistency should be checked before release.
