# EX-003 — Generalized Calling Driver and Adaptive Dispatch Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Release target:** v0.1.0  
**Status:** Synthetic, deterministic reference experiment; not a production implementation.

## 1. Research objective

A seed expresses an intelligence need, not necessarily a query or a particular invocation. A calling driver is an executable, qualified projection of that need into a partner's available intelligence. This lab isolates the generation and selection of drivers from the intelligence of the responder. It asks whether a caller can reuse qualified calling methods, explore when uncertain, and localize unresolved evidence without repeatedly invoking unrelated computations.

The lab follows SPEC-003, SPEC-004, SPEC-005, SPEC-006, SPEC-007 and SPEC-009, and extends EX-001 and EX-002. The caller-side mapping principle of DISC-008 remains authoritative. The exact wire representation below is illustrative, not a frozen schema.

## 2. Experimental boundaries

System A owns procurement objectives, partner mappings, dispatch and final decisions. System B owns catalog evidence, its capability projection, local execution and admission. Both qualify the interaction. All records are synthetic. No external model, network, persistent registry or autonomous method generator is required.

The CCC driver is a simplified explicit constraint-comparison representation for this experiment, not a complete implementation of SI CCC encoding or Two-Ways CCC. The language driver uses a fixed phrase dictionary, not general natural-language understanding.

## 3. Seed and independent perspectives

The seed requests all devices with total price at most USD 1,000, travel mass at most 1.4 kg, and measured light-office runtime at least nine hours. B uses cents, grams and minutes. A must map the semantics as well as the units. Advertised runtime and bare-device mass are not substitutes.

| Subject | Total cents | Travel grams | Measured minutes |
|---|---:|---:|---:|
| P1 | 95000 | 1200 | 600 |
| P2 | 80000 | 1700 | 840 |
| P3 | 85000 | 1300 | unknown |

A later authorized evidence delta supplies P3 runtime of 660 minutes. Missing evidence is UNKNOWN, not a negative result.

## 4. Four driver families

| Driver | Payload | Qualification requirement |
|---|---|---|
| LANGUAGE | Controlled phrase | Recognized phrase and qualified semantic interpretation |
| CCC | Typed comparison constraints | Valid perspective, units, operators and thresholds |
| RESIDUAL | Subject and unresolved predicate | Valid prior echo, unchanged context and evidence delta |
| METHOD_REF | Method identifier and arguments | Qualified method, current profile and applicability |

A driver is not inherently superior because it is structured. A method reference can be cheaper to dispatch but expensive to execute. Language can be the most economical interface for a novel task when interpretation is reliable. Selection must be evidence- and context-dependent.

## 5. Intelligence handshaking and contract

B publishes an authorized IHP containing profile version, supported driver types, perspective semantics, method identifiers and permitted operations. A retains only qualified mappings and their dependencies. B validates incoming contracts independently. In this lab all calls are read-only and restricted to the three known subjects.

Example logical driver:

```json
{"kind":"CCC","profile":1,"seed":"procurement-1","payload":{"price_cents_max":100000,"travel_grams_max":1400,"office_minutes_min":540}}
```

A production envelope additionally needs authenticated identity, correlation, deadline, replay protection, authorization scope and evidence lineage.

## 6. Dispatch policy

1. Stop when the budget is exhausted or the task is resolved.
2. If a localized residual has an authorized relevant evidence delta, select RESIDUAL.
3. If a method reference is qualified for the current profile and seed, select METHOD_REF.
4. Otherwise use CCC if the caller has a qualified mapping.
5. Otherwise explore with LANGUAGE only if a supported interpretation exists; if not, clarify or defer.

A stale contract must not silently fall back to a weaker semantic interpretation. The caller must obtain a fresh qualified mapping or return a residual. Direct calling is preferred when qualified, not merely when available.

## 7. Execution architecture

```mermaid
flowchart TD
 S[Seed or Delta] --> A[Caller-side mapping and driver candidates]
 A --> C[Calling Control Plane]
 C --> Q{Qualified and within budget?}
 Q -->|Yes| B[Responder admission and local execution]
 Q -->|No| D[Clarify or defer]
 B --> E[Echo qualification and grouping]
 E --> R{Residual?}
 R -->|Yes| C
 R -->|No| V[Verify and retain scoped method]
```

The diagram is a logical loop; a finite budget and progress check are required. No unrestricted broadcast or recursive calling is implied.

## 8. Deterministic reference implementation

Save the following block as `ex003.py` and run `python ex003.py` using Python 3.10 or later. No third-party packages are needed.

```python
from dataclasses import dataclass

ROWS = {"P1": [95000,1200,600], "P2": [80000,1700,840],
        "P3": [85000,1300,None]}
LIMITS = (100000,1400,540)
PHRASE = "qualified travel laptop"

@dataclass(frozen=True)
class Driver:
    kind: str
    profile: int
    payload: object

class Responder:
    def __init__(self):
        self.profile = 1
        self.rows = {k:v.copy() for k,v in ROWS.items()}
        self.rev = {k:1 for k in ROWS}
        self.checks = 0
        self.calls = 0

    def execute(self, d):
        self.calls += 1
        if d.profile != self.profile:
            return "STALE", {}
        if d.kind == "LANGUAGE" and d.payload == PHRASE:
            limits = LIMITS
        elif d.kind == "CCC" and d.payload == LIMITS:
            limits = d.payload
        elif d.kind == "METHOD_REF" and d.payload == ("filter-v1", LIMITS):
            limits = LIMITS
        elif d.kind == "RESIDUAL":
            subject, prior_rev = d.payload
            if subject not in self.rows or self.rev[subject] != prior_rev + 1:
                return "DEFERRED", {}
            self.checks += 1
            v = self.rows[subject][2]
            return "OK", {subject: (None if v is None else v >= LIMITS[2], self.rev[subject])}
        else:
            return "NOT_UNDERSTOOD", {}
        out = {}
        for k,(p,w,h) in self.rows.items():
            self.checks += 3
            out[k] = ((p <= limits[0], w <= limits[1],
                       None if h is None else h >= limits[2]), self.rev[k])
        return "OK", out

    def runtime_delta(self, subject, minutes):
        self.rows[subject][2] = minutes
        self.rev[subject] += 1


def classify(predicates):
    if False in predicates:
        return "NEGATIVE"
    if None in predicates:
        return "UNKNOWN"
    return "POSITIVE"

class Caller:
    def __init__(self):
        self.profile = 1
        self.mapping = False
        self.method = False
        self.cache = {}
        self.budget = 8

    def dispatch(self, residual=None):
        if self.budget <= 0:
            return None
        if residual:
            k, delta_rev = residual
            if k not in self.cache:
                return None
            predicates, rev = self.cache[k]
            if predicates[:2] != (True, True) or predicates[2] is not None or delta_rev != rev + 1:
                return None
            d = Driver("RESIDUAL", self.profile, (k, rev))
        elif self.method:
            d = Driver("METHOD_REF", self.profile, ("filter-v1", LIMITS))
        elif self.mapping:
            d = Driver("CCC", self.profile, LIMITS)
        else:
            d = Driver("LANGUAGE", self.profile, PHRASE)
        self.budget -= 1
        return d

    def accept(self, d, result):
        status, out = result
        if status != "OK" or d.profile != self.profile:
            return False
        if d.kind == "RESIDUAL":
            k, rev = d.payload
            if set(out) != {k} or k not in self.cache:
                return False
            old, old_rev = self.cache[k]
            value, new_rev = out[k]
            if old_rev != rev or new_rev != rev + 1:
                return False
            self.cache[k] = (old[:2] + (value,), new_rev)
        else:
            self.cache = out.copy()
        return True

    def states(self):
        return {k:classify(p) for k,(p,_) in self.cache.items()}

    def refresh_profile(self, version):
        if version != self.profile:
            self.profile = version
            self.mapping = self.method = False
            self.cache.clear()


def main():
    b, a = Responder(), Caller()
    d = a.dispatch()
    assert d.kind == "LANGUAGE"
    assert a.accept(d, b.execute(d))
    expected = {"P1":"POSITIVE", "P2":"NEGATIVE", "P3":"UNKNOWN"}
    assert a.states() == expected
    assert b.checks == 9
    # Fixture-controlled qualification, not autonomous learning.
    a.mapping = True
    d = a.dispatch()
    assert d.kind == "CCC" and a.accept(d,b.execute(d))
    assert a.states() == expected
    a.method = True
    d = a.dispatch()
    assert d.kind == "METHOD_REF" and a.accept(d,b.execute(d))
    assert a.states() == expected
    assert a.dispatch(("P3",1)) is None
    b.runtime_delta("P3",660)
    before = b.checks
    d = a.dispatch(("P3",2))
    assert d.kind == "RESIDUAL" and a.accept(d,b.execute(d))
    assert b.checks - before == 1
    assert a.states() == {**expected,"P3":"POSITIVE"}
    assert not a.accept(d,b.execute(d))  # duplicate cannot overwrite cache
    stale = Driver("METHOD_REF",1,("filter-v1",LIMITS))
    b.profile = 2
    assert b.execute(stale)[0] == "STALE"
    a.refresh_profile(2)
    assert not a.mapping and not a.method and not a.cache
    assert a.dispatch().kind == "LANGUAGE"
    assert b.execute(Driver("LANGUAGE",2,"ambiguous"))[0] == "NOT_UNDERSTOOD"
    a.budget = 0
    assert a.dispatch() is None
    print("EX-003: all assertions passed")
    print("Initial full evaluation: 9; targeted delta: 1; full rescan: 9")

if __name__ == "__main__":
    main()
```

## 9. Experiment procedure and expected observations

Run LANGUAGE, CCC and METHOD_REF against the same frozen snapshot. Compare all three echo sets to the independent fixture labels. The mapping and method flags are deliberately set by the experimenter after qualification; they do not represent learned parameters. Then supply the P3 runtime delta and use a residual driver. Finally change the profile and check that cached qualification is invalidated.

The expected initial classifications are P1 POSITIVE, P2 NEGATIVE, P3 UNKNOWN. After the delta, P3 becomes POSITIVE. The reference code preserves the price and mass predicates only because the fixture guarantees that the delta changes runtime alone. A general system needs field-level evidence dependencies and atomic snapshots.

## 10. Cost accounting

For a single initial evaluation followed by the runtime delta, full rescan requires 9 + 9 = 18 predicate evaluations. Targeted predicate reuse requires 9 + 1 = 10, a reduction of 44.4% in this metric. This is a separate workload from the three-driver qualification experiment. The actual test also invokes a duplicate response, which is rejected by the caller but still consumes responder computation. Production deduplication should prevent that cost.

All three full drivers execute nine predicates. No execution advantage for METHOD_REF is established. Measure parsing, mapping, qualification, communication, storage, invalidation and recovery separately before claiming end-to-end savings. Conventional incremental computation is a necessary baseline.

## 11. Driver method learning

Retain a candidate driver-selection rule only after outcome verification and authorization. A useful experience record includes seed class, profile version, mapping version, driver family, method identifier, outcome, residual, cost vector and evidence lineage. Candidate generation, execution and verification must remain separable. The reference implementation demonstrates rule selection and fixture-controlled retention, not autonomous rule discovery.

## 12. Three-site growth

A may retain qualified partner mappings and dispatch rules. B may retain local execution improvements under its own governance. X, a logical shared site, may retain an authorized interaction contract or reusable cooperation method. No shared site requires copying B's complete catalog or internal intelligence. This lab uses only ephemeral state; persistent three-site growth is an extension.

## 13. Failure and safety semantics

STALE, NOT_UNDERSTOOD and DEFERRED are interaction-level statuses, not subject-level NEGATIVE echoes. Silence is not evidence. Unknown semantics require clarification. Repeated identical residuals without new evidence must terminate. Production systems require responder-side authorization and resource enforcement, not merely caller-side budgets. The fixture's restricted payloads are not an authentication mechanism.

## 14. Acceptance tests

| ID | Criterion | Coverage |
|---|---|---|
| AT01 | Seed distinct from driver | Reference design |
| AT02 | Initial language dispatch | Assertion |
| AT03 | Correct three-way echo classification | Assertion |
| AT04 | CCC dispatch after qualification | Assertion |
| AT05 | Method reference dispatch | Assertion |
| AT06 | Equivalent outcomes across full drivers | Assertion |
| AT07 | No residual call without new revision | Assertion |
| AT08 | Targeted residual selection | Assertion |
| AT09 | One predicate evaluated on runtime delta | Assertion |
| AT10 | Correct merged result | Assertion |
| AT11 | Duplicate response rejected | Assertion |
| AT12 | Stale profile rejected | Assertion |
| AT13 | Cached qualification invalidated | Assertion |
| AT14 | Unsupported phrase rejected; budget stops | Assertions |
| AT15 | Independent authorization, field dependency and network replay controls | Future integration test |

## 15. Comparative research design

Compare fixed language calling, fixed structured calling, static method dispatch, conventional cached incremental computation and adaptive DSMEI dispatch on identical task streams. Vary semantic drift, missing evidence, partner capability changes and reuse frequency. Report task accuracy, unsupported acceptance, abstention, predicate counts, dispatch overhead and total cost. Separate training or tuning traces from held-out tasks. Ablate residual localization and version invalidation independently.

## 16. Open residuals

The fixture lacks genuine natural-language interpretation, full CCC encoding, automatic driver generation, authenticated IHP, independent qualification services, durable registries and learned control-plane policies. A profile update in this lab clears all cached state conservatively; selective invalidation requires an IDG. Future work should compare explicit differential-tree dispatch with implicit candidate ranking and qualify any extracted rules independently. The goal is minimal justified evolution (MTE: Minimal Threshold Evolution), not proliferation of driver types.

## 17. Research conclusion and next lab

A generalized calling interface separates the intelligence need from the mechanism used to activate partner intelligence. Qualified direct calling and bounded residual-driven exploration can coexist. The synthetic experiment establishes a reproducible starting point, not superiority over conventional architectures.

Next proposed lab: `EX-004-Per-Node-Echo-Intelligence-and-Response-Qualification-Lab.md`, focusing on responder admission, local perspective qualification, method selection, evidence construction and distinct echo statuses.
