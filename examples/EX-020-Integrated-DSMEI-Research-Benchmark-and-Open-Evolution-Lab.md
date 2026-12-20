# EX-020 — Integrated DSMEI Research Benchmark and Open Evolution Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Release target:** v0.1.0  
**Evidence status:** Executable synthetic benchmark seed; broader research claims remain unvalidated.  
**Dependencies:** SPEC-001 through SPEC-018; EX-001 through EX-019; DISC-008 (caller-side perspective mapping).

## 1. Purpose

This closing laboratory turns the preceding example series into an open research program rather than a claim of completed autonomous intelligence. It defines a common evaluation contract, a small reproducible reference experiment, and a relay mechanism for unresolved research responsibilities. It asks whether independently growing systems can discover, qualify, reuse and revise cooperation methods without sacrificing correctness, autonomy or computational economy.

The benchmark itself is an intelligence asset: its failures can generate seeds for new experiments, secondary structures and method learning. A benchmark must not be allowed to lower its own acceptance criteria to make a candidate appear successful.

## 2. Research responsibility map

The following is a proposed coverage map, not an audit or certification of the preceding files. Each referenced example should be independently rerun before its results enter an aggregate report.

| Example | Primary benchmark responsibility | Required evidence |
|---|---|---|
| EX-001 | Basic dual-system interaction | Correlated qualified echoes |
| EX-002 | Perspective translation | Semantic counterexamples |
| EX-003 | Adaptive calling drivers | Dispatch and bounded recall traces |
| EX-004 | Per-node echo qualification | Status and admission tests |
| EX-005 | Grouping and evidence dependency | Duplicate and conflict tests |
| EX-006 | In-situ computation and growth | Communication and ownership accounting |
| EX-007 | Algorithm refactoring | Legacy regression equivalence |
| EX-008 | Interaction-driven language | Semantic discrimination and retention |
| EX-009 | Dynamic calling paths | Path discovery and reuse costs |
| EX-010 | Growing protocol | Compatibility and version changes |
| EX-011 | Explicit–implicit co-growth | Held-out qualification and distillation |
| EX-012 | Recursive composition | Member, edge and composite gates |
| EX-013 | Responsibility discovery | Repair/reuse/extraction alternatives |
| EX-014 | Evolution governance | Non-compensatory gates and recovery |
| EX-015 | Integrated MVP | End-to-end traces |
| EX-016 | Cross-domain refactoring | Transfer and regression |
| EX-017 | Mutual Mountain-Echo | Bidirectional feasibility |
| EX-018 | Collective organization | Global resource feasibility |
| EX-019 | Cooperation method learning | Lineage, scope and reuse |

## 3. Benchmark architecture

```mermaid
flowchart TD
 S[Versioned seed and task contract] --> A[Caller IHP cache and perspective mapping]
 A --> B[Qualified driver and bounded dispatch]
 B --> C[Responder local execution and echo]
 C --> D[Grouping and residual localization]
 D --> E[Independent verifier]
 E --> F[Authorized retention or rejection]
 F --> G[Dependency-aware evolution]
 G --> A
 E --> H[Evidence ledger and open residuals]
 H --> S
```

Site A owns task-level mapping and calling decisions; Site B owns local execution and capability publication; Site X is a logical, authorized cooperation asset space. These are responsibilities, not mandatory physical deployment locations. A caller may delegate translation without surrendering task-level accountability.

## 4. Evaluation contract

Freeze the task semantics, dataset version, allowed evidence, permissions, output completeness, resource budget and cost units before comparing methods. Decision-only contracts permit early termination after a decisive negative result; full-evidence contracts do not. UNKNOWN is missing or insufficient evidence, not FAIL. BLOCKED denotes a governance or compatibility barrier, not a negative domain result. NOT_EVALUATED denotes a skipped computation.

The reference lab uses integer cents, grams and minutes. Its predicates are delivered price at most 100000 cents, packed travel mass at most 1400 g and measured light-office runtime at least 540 minutes. Advertised runtime is not a substitute. All records are synthetic. Boundary cases are regression fixtures, not independent real-world observations.

## 5. Claims and evidence levels

| Claim | Status after this lab | Further evidence needed |
|---|---|---|
| C1: A bounded decision skeleton preserves conjunction semantics | Tested on finite fixtures and exhaustive three-valued inputs | Domain-specific independent oracles |
| C2: Targeted evidence recall can avoid unrelated predicate calls | Tested in a single-process cache | Distributed consistency and total cost |
| C3: Semantic change can invalidate dependent mappings selectively | Tested with a small explicit dependency set | Persistent transitive IDG and concurrency |
| C4: Learned cooperation methods improve lifecycle economy | Hypothesis | Prospective comparison including training and maintenance |
| C5: Explicit–implicit co-growth improves transfer | Hypothesis | Held-out semantic classes and neural baselines |
| C6: Multi-system organization produces new intelligence | Hypothesis | Autonomous generation, qualification and retained reuse |

No aggregate score can compensate for a failed mandatory correctness or authorization gate.

## 6. Fair baselines

B0 evaluates every predicate. B1 uses the same mass-first short-circuit order as the candidate. B2 uses ordinary versioned memoization and targeted invalidation. B3 is the DSMEI-inspired reference skeleton. Compare B0 only on final decisions, not evidence completeness. B1 and B2 are strong controls: early termination and incremental caching are not unique to DSMEI. The reference code uses the same cache mechanism for B2 and B3 deliberately; it does not claim a performance advantage over an equivalent conventional implementation.

Future comparisons should include hand-written dispatch, standard workflow orchestration, constraint optimization, incremental joins, and learned ranking where applicable. Report all unsuccessful discovery attempts and qualification costs.

## 7. Executable reference experiment

Save the following block as `ex020.py` and run `python3 ex020.py` without third-party dependencies. Python 3.10+ is recommended. The experiment is a deterministic, single-process benchmark, not a distributed DSMEI implementation.

```python
from itertools import product

PASS, FAIL, UNKNOWN = 'PASS', 'FAIL', 'UNKNOWN'
BLOCKED = 'BLOCKED'
ORDER = ('mass', 'price', 'runtime')
LIMIT = {'mass': 1400, 'price': 100000, 'runtime': 540}
ROWS = {
    'P1': {'mass': 1200, 'price': 95000, 'runtime': 600},
    'P2': {'mass': 1700, 'price': 80000, 'runtime': 840},
    'P3': {'mass': 1300, 'price': 85000, 'runtime': None},
    'H1': {'mass': 1100, 'price': 100001, 'runtime': 600},
    'H2': {'mass': 1400, 'price': 100000, 'runtime': 540},
}
EXPECTED = [PASS, FAIL, UNKNOWN, FAIL, PASS]


def predicate(k, value):
    if value is None:
        return UNKNOWN
    ok = value >= LIMIT[k] if k == 'runtime' else value <= LIMIT[k]
    return PASS if ok else FAIL


def group(states):
    if FAIL in states:
        return FAIL
    return PASS if all(s == PASS for s in states) else UNKNOWN


def oracle(states):
    # Independent truth-table formulation, not independent empirical evidence.
    return {0: FAIL, 1: UNKNOWN, 2: PASS}[
        min({FAIL: 0, UNKNOWN: 1, PASS: 2}[s] for s in states)]


def flat(row, short=False):
    states = []
    for k in ORDER:
        states.append(predicate(k, row[k]))
        if short and states[-1] == FAIL:
            break
    return group(states), len(states)


class LocalSystem:
    def __init__(self):
        self.rows = {s: dict(r) for s, r in ROWS.items()}
        self.versions = dict.fromkeys(ORDER, 1)
        self.allowed = set(ORDER)
        self.calls = 0

    def echo(self, subject, k, version, correlation):
        if k not in self.allowed or version != self.versions[k]:
            return BLOCKED, correlation
        self.calls += 1
        return predicate(k, self.rows[subject][k]), correlation


class Caller:
    def __init__(self, local):
        self.local = local
        self.mapping = dict(local.versions)  # prequalified fixture mappings
        self.cache = {}
        self.path_active = True
        self.hits = 0

    def run(self, subject):
        states = []
        for k in ORDER:
            # Permission and freshness checks precede cached reuse.
            if k not in self.local.allowed or self.mapping.get(k) != self.local.versions[k]:
                return BLOCKED
            key = (subject, k, self.mapping[k])
            if key in self.cache:
                self.hits += 1
                state = self.cache[key]
            else:
                correlation = (subject, k, self.mapping[k])
                state, returned = self.local.echo(subject, k, self.mapping[k], correlation)
                if returned != correlation or state == BLOCKED:
                    return BLOCKED
                self.cache[key] = state
            states.append(state)
            if state == FAIL:
                break
        return group(states)

    def evidence_delta(self, subject, k, value):
        self.local.rows[subject][k] = value
        self.cache.pop((subject, k, self.mapping[k]), None)

    def semantic_delta(self, k):
        self.local.versions[k] += 1
        self.mapping.pop(k, None)
        self.path_active = False
        self.cache = {key: v for key, v in self.cache.items() if key[1] != k}


def eligible_to_retain(correct, authorized, fresh, net):
    return correct and authorized and fresh and net > 0


for states in product((PASS, FAIL, UNKNOWN), repeat=3):
    assert group(states) == oracle(states)

full = [flat(r) for r in ROWS.values()]
short = [flat(r, True) for r in ROWS.values()]
assert [x[0] for x in full] == [x[0] for x in short] == EXPECTED
local = LocalSystem()
caller = Caller(local)
assert [caller.run(s) for s in ROWS] == EXPECTED
initial = local.calls
assert initial == sum(x[1] for x in short) == 12
caller.evidence_delta('P3', 'runtime', 660)
assert caller.run('P3') == PASS
assert local.calls - initial == 1
assert flat(local.rows['P3'])[0] == PASS
assert caller.hits == 2
caller.semantic_delta('runtime')
assert not caller.path_active and 'runtime' not in caller.mapping
assert caller.mapping == {'mass': 1, 'price': 1}
assert caller.run('P3') == BLOCKED
assert caller.run('P2') == FAIL  # decisive mass failure needs no runtime
# Simulated externally authorized requalification, not autonomous verification.
caller.mapping['runtime'] = local.versions['runtime']
caller.path_active = True
assert caller.run('P3') == PASS
local.allowed.remove('runtime')
assert caller.run('P3') == BLOCKED  # even with cached runtime evidence
assert not eligible_to_retain(False, True, True, 1000000)
assert not eligible_to_retain(True, False, True, 1000000)
assert not eligible_to_retain(True, True, False, 1000000)
assert not eligible_to_retain(True, True, True, 0)
assert eligible_to_retain(True, True, True, 1)
print('Truth-table cases: 27')
print('Initial full / short / DSMEI leaf calls:', sum(x[1] for x in full), sum(x[1] for x in short), initial)
print('Evidence recall: 1 versus 3 full calls; ordinary cache: 1')
print('EX-020: all assertions passed')
```

## 8. Expected results and interpretation

| Metric | B0 full | B1 short | B2 ordinary cache | B3 reference |
|---|---:|---:|---:|---:|
| Initial predicate calls | 15 | 12 | 12 | 12 |
| P3 evidence update calls | 3 | 3 | 1 | 1 |
| Combined calls | 18 | 15 | 13 | 13 |

B2 is an analytical equivalent of the cache mechanism used by B3, not a separately timed implementation. The initial B3 call count excludes prequalification, cache checks and governance checks. The 27 truth-table cases establish only the finite conjunction property. The code demonstrates local invalidation and permission checking, not a secure distributed protocol. The path-active flag represents shared-path eligibility; direct qualified calls remain possible even when the shared path is inactive. The semantic restoration is a simulated external requalification event.

## 9. Transfer benchmark extension

Use at least three domains: commerce, industrial scheduling and knowledge cooperation. Freeze the shared interaction interface, replace only domain adapters and independent domain oracles, and report adapter construction cost. Add adversarial cases where identical units conceal different meanings, where different units encode equivalent meanings, and where a capability exists but is not authorized. Separate transfer of interaction intelligence from transfer of domain intelligence. Hold out entire semantic classes or partner systems, not merely rows from the same fixture generator.

## 10. Explicit–implicit co-growth benchmark

Compare explicit dispatch, implicit ranking, hybrid ranking with explicit qualification, and an oracle upper bound. Use time-separated training, qualification and test partitions. Record model version, random seed, training cost, calibration, rejected proposals and abstentions. Evaluate four flows: explicit experience to implicit model; implicit behavior to explicit candidate; explicit qualification of implicit output; implicit guidance of explicit structure growth. Agreement between a model and its training source is not independent evidence. Neural experiments are proposed, not executed here.

## 11. Lifecycle economy

For a fixed horizon, report total cost as discovery + adaptation + training + execution + communication + verification + maintenance + recovery. Use comparable resource units or report a vector of costs instead of summing incompatible quantities. For reuse count N, per-use discovery cost d, reuse overhead h, build cost B and maintenance M, positive projected benefit requires N(d-h)>B+M. Include sensitivity to drift, failed candidates and uncertain future reuse. If d<=h and fixed costs are nonnegative, no positive break-even exists under this model. A positive projection cannot override mandatory gates.

## 12. Acceptance tests

| ID | Requirement | Coverage |
|---|---|---|
| AT01 | Three-valued conjunction | Executed: 27 cases |
| AT02 | Full and short decision equivalence | Executed: five fixtures |
| AT03 | Integrated decision equivalence | Executed |
| AT04 | Initial call accounting | Executed |
| AT05 | Targeted evidence update | Executed |
| AT06 | Cache reuse accounting | Executed |
| AT07 | Selective mapping invalidation | Executed |
| AT08 | Stale runtime blocked | Executed |
| AT09 | Unaffected decisive negative remains available | Executed |
| AT10 | Recovery after external requalification | Simulated event, executed check |
| AT11 | Revocation blocks cached reuse | Executed |
| AT12 | Correctness gate cannot be compensated | Executed |
| AT13 | Authorization and freshness gates | Executed |
| AT14 | Strict positive economic threshold | Executed |
| AT15 | Independent distributed echo provenance | Proposed |
| AT16 | Concurrent delta and revocation safety | Proposed |
| AT17 | Cross-domain held-out semantic transfer | Proposed |
| AT18 | Neural co-growth and autonomous method discovery | Proposed |
| AT19 | Global allocation and atomic commitment | Proposed |
| AT20 | Full lifecycle economy under drift | Proposed |

## 13. Reproducibility and evidence ledger

Each run should record run ID, source commit, dataset digest, environment, task contract, candidate and baseline versions, permissions, seeds, raw counters, failed tests, uncertainty, and artifact locations. Preserve negative results. Distinguish executable evidence, analytical derivation, simulated events and proposed experiments. A successful assertion is not a proof of general intelligence. Do not aggregate prior example counts until their code and data have been independently checked.

## 14. Open evolution and relay protocol

A residual record contains a stable ID, originating claim, failed or missing evidence, scope, dependency versions, proposed minimal intervention, independent acceptance test, authorization and owner. Candidate interventions include local repair, existing structure reuse, responsibility reallocation, secondary structure extraction, merge/retirement and deferral. MTE means Minimal Threshold Evolution: prefer the smallest justified intervention, not indiscriminate proliferation. MET means Method Evolution and Transfer: separate method generation, execution and verification.

Retain a failed benchmark as a regression seed. Version the benchmark contract separately from candidate methods. Changes to acceptance thresholds require independent approval and a new benchmark version; historical results remain attached to their original contract. Recovery of a local registry does not reverse external effects.

## 15. Cross-repository research responsibilities

DSMEI owns qualified cross-system interaction; SISL owns secondary structure qualification and dependency organization; MET owns method evolution and transfer; FIU owns reusable flow composition and lineage; BUSI owns partner, cooperation and organization intelligence; EFI owns open-ended intelligence evolution hypotheses. These are proposed primary research homes, not exclusive boundaries. Use one primary research home and multiple qualified research links. A new relay should identify its owner and avoid duplicating mature specifications.

## 16. 2027 bottom-up validation roadmap

Phase 1: two independent read-only processes, authenticated identity, versioned IHP and correlated echoes. Exit gate: semantic counterexamples, authorization and reproducible regression.

Phase 2: persistent mapping registry, differential-tree dispatch, evidence deltas and transitive IDG. Exit gate: incremental results equal full recomputation under controlled changes.

Phase 3: hybrid explicit–implicit method learning and independent qualification. Exit gate: held-out semantic transfer, calibrated abstention and complete cost accounting.

Phase 4: recursive multi-system cooperation, resource allocation and collective learning. Exit gate: member/edge/composite qualification, bounded delegation, atomic commitment and monitored evolution. None of these phases is certified by this miniature lab.

## 17. Research conclusion

A benchmark should qualify intelligence, localize limitations and generate seeds for further intelligence growth. The immediate evidence is modest: a finite decision skeleton, targeted recall, selective invalidation and non-compensatory retention gates. The broader research program concerns whether interaction intelligence itself can grow, transfer and produce new cooperation methods under independent verification. Preserve strong conventional baselines and invite falsification. Open evolution requires open residuals, not open-ended claims.
