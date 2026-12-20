# EX-008 — Interaction-Driven Language Growth and Semantic Qualification Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Release:** v0.1.0  
**Status:** Proposed laboratory experiment with a deterministic executable reference model  
**Dependencies:** SPEC-012 (Interaction-Driven Language Growth and Semantic Qualification), SPEC-004 (Intelligence Handshaking Profile), SPEC-005 (Caller-Side Perspective Mapping), EX-002, EX-003, EX-006.

## 1. Research objective

Investigate whether repeated qualified interactions can produce reusable semantic conventions between independent intelligence systems. Language is treated as a mechanism for activating local intelligence, rather than a container that must transmit all intelligence assets. The experiment separates candidate association, semantic differentiation, qualification, retention, composition, and method activation.

The hypothesis is that residual-directed differentiation can improve task-level semantic interoperability without requiring identical internal representations. This is not a claim about the historical origin of human language or a demonstration of autonomous natural-language emergence.

## 2. Minimal architecture and bootstrap boundary

System A owns procurement objectives and caller-side mapping. System B owns catalog measurements and local methods. Site X is a logical, jointly authorized convention registry, not necessarily a physical server.

```text
A: seed -> candidate symbol -> calling driver
                 |                    |
                 v                    v
X: candidate convention       B: local interpretation
                 ^                    |
                 |                    v
A: qualification <- echo <- local computation
                 |
                 +-> residual -> contrastive probe
```

G0 is pre-shared-task-language, not communication without any conventions. Both systems already share message framing, correlation identifiers, integer encoding, a probe protocol and the meaning of an acknowledgement. A human-designed fixture provides reference situations and a verifier. These are substantial bootstrap assumptions and must be reported in any replication.

## 3. Synthetic reference situations

A wants travel mass (device plus charger) at most 1,400 grams, total purchase price at most 100,000 cents and measured light-office runtime at least 540 minutes. B has distinct local fields. A does not receive the complete private catalog in the proposed deployment; the laboratory verifier can inspect synthetic reference situations.

| Subject | Device g | Charger g | Price cents | Measured minutes | Advertised minutes |
|---|---:|---:|---:|---:|---:|
| P1 | 1100 | 100 | 95000 | 600 | 720 |
| P2 | 1300 | 400 | 80000 | 840 | 900 |
| P3 | 1200 | 100 | 85000 | unknown | 660 |
| P4 (holdout) | 1250 | 150 | 100000 | 540 | 700 |
| P5 (holdout) | 1400 | 1 | 100001 | 539 | 800 |

P1 alone cannot distinguish device mass from travel mass under the threshold. P2 is a contrastive situation: device mass passes, travel mass fails. P3 distinguishes measured runtime from advertised runtime without turning missing evidence into negative evidence. P4 and P5 test inclusive boundaries. The holdout fixtures are separate from candidate selection, but are still authored by the same experiment designer.

## 4. G0–G5 experimental progression

| Stage | Operation | Qualification boundary |
|---|---|---|
| G0 | Exchange structured probes and reference identifiers | Transport only; no shared task vocabulary assumed |
| G1 | Associate opaque symbol `m7` with candidate mass predicates | Association is not equivalence |
| G2 | Use P2 to reject device-only semantics; test held-out cases | Task-bounded semantic qualification |
| G3 | Retain `m7`, `r4`, `p2` with definitions and dependencies | Joint authorization and version required |
| G4 | Compose qualified symbols using three-valued conjunction | Composition has its own verification obligation |
| G5 | Bind a qualified composite to a versioned local method reference | Method activation is not autonomous method invention |

These stages are analytical distinctions, not a mandatory universal developmental sequence. A system may import a qualified vocabulary or revisit an earlier stage after drift.

## 5. Residual-driven semantic differentiation

Let C be a finite set of candidate interpretations and q a reference situation. Retain candidates whose observable response agrees with the reference response on q. If several candidates survive, retain ambiguity rather than choosing arbitrarily. Select a new authorized probe that distinguishes surviving candidates, subject to budget and evidence availability.

A useful candidate probe partitions C by predicted response. A possible heuristic is to minimize the largest remaining partition; this is a proposal, not implemented by the fixed probe sequence below. If no admissible discriminating probe exists, return an unresolved semantic residual.

The residual is directional: `m7` requires clarification of included accessories; `r4` requires clarification of measurement protocol. Neither is simply a numerical prediction error.

## 6. Semantic contract and UTN organization

Each retained convention should carry a namespace, stable identifier, local aliases, version, quantity type, units, subject scope, measurement protocol, comparison operator, threshold binding, method dependencies, evidence references, qualification scope and authorization. An opaque symbol is only a local alias, not a globally unique UTN. Example proposed identifiers are `dsmei:procurement:travel-mass:v1` and `dsmei:procurement:office-runtime:v1`.

A convention must not silently change meaning when a local field name remains unchanged. The runtime protocol changing from light-office to heavy-workload invalidates the affected convention and dependent composite. Price and mass need not be invalidated if their dependencies remain unchanged.

## 7. Composition and method language

Use PASS, FAIL and UNKNOWN at predicate level. Conjunction is FAIL if any qualified predicate fails, PASS if all pass, otherwise UNKNOWN. At subject level, UNKNOWN may be expressed as PARTIAL when some relevant evidence is qualified. A method reference activates a specific version of a qualified implementation; it does not grant execution or disclosure permissions by itself.

The composite `AND(p2,m7,r4)` must be verified independently of the individual symbol mappings. The reference implementation tests all 27 three-valued input combinations against an explicit oracle. This establishes finite truth-table agreement, not unrestricted semantic compositionality.

## 8. Executable reference implementation

Save the following as `ex008.py` and run `python3 ex008.py`. Python 3.9+; standard library only. No network, LLM or external dataset is required.

```python
from itertools import product
from dataclasses import dataclass

P, F, U = 'PASS', 'FAIL', 'UNKNOWN'
rows = {
    'P1': (1100,100,95000,600,720),
    'P2': (1300,400,80000,840,900),
    'P3': (1200,100,85000,None,660),
    'P4': (1250,150,100000,540,700),
    'P5': (1400,1,100001,539,800),
}

def le(x, limit):
    return U if x is None else P if x <= limit else F

def ge(x, limit):
    return U if x is None else P if x >= limit else F

methods = {
    'device': lambda r: le(r[0],1400),
    'travel': lambda r: le(r[0]+r[1],1400),
    'measured': lambda r: ge(r[3],540),
    'advertised': lambda r: ge(r[4],540),
    'price': lambda r: le(r[2],100000),
}
# Independent fixture labels, not generated by candidate methods.
fixtures = {
    'm7': {'P1':P,'P2':F,'P3':P,'P4':P,'P5':F},
    'r4': {'P1':P,'P2':P,'P3':U,'P4':P,'P5':F},
    'p2': {'P1':P,'P2':P,'P3':P,'P4':P,'P5':F},
}
checks = 0

def narrow(symbol, candidates, subject):
    global checks
    checks += len(candidates)
    return [c for c in candidates
            if methods[c](rows[subject]) == fixtures[symbol][subject]]

mass = narrow('m7',['device','travel'],'P1')
assert len(mass) == 2
mass = narrow('m7',mass,'P2')
assert mass == ['travel']
runtime = narrow('r4',['measured','advertised'],'P1')
assert len(runtime) == 2
runtime = narrow('r4',runtime,'P3')
assert runtime == ['measured']
price = narrow('p2',['price'],'P1')
assert price == ['price']
assert checks == 9

@dataclass(frozen=True)
class Convention:
    method: str
    dependency: str
    version: int

versions = {'mass':1,'runtime':1,'price':1}
registry = {}

def retain(symbol, candidates, dependency, authorized):
    if not authorized or len(candidates) != 1:
        return False
    candidate = candidates[0]
    if not all(methods[candidate](rows[s]) == fixtures[symbol][s]
               for s in ('P4','P5')):
        return False
    registry[symbol] = Convention(candidate,dependency,versions[dependency])
    return True

assert not retain('m7',['device','travel'],'mass',True)
assert not retain('m7',mass,'mass',False)
assert not retain('m7',['device'],'mass',True)
assert retain('m7',mass,'mass',True)
assert retain('r4',runtime,'runtime',True)
assert retain('p2',price,'price',True)

def active(symbol):
    c = registry.get(symbol)
    return c is not None and versions[c.dependency] == c.version

def call(symbol, subject, authorized=True):
    if not authorized:
        raise PermissionError('execution denied')
    if not active(symbol):
        raise ValueError('semantic requalification required')
    return methods[registry[symbol].method](rows[subject])

def conjunction(values):
    return F if F in values else P if all(v == P for v in values) else U

oracle = {P:{P:P,F:F,U:U}, F:{P:F,F:F,U:F}, U:{P:U,F:F,U:U}}
for a,b,c in product((P,F,U),repeat=3):
    assert conjunction((a,b,c)) == oracle[oracle[a][b]][c]

symbols = ('p2','m7','r4')
def method_ref(subject, authorized=True):
    if not authorized:
        raise PermissionError('method execution denied')
    if not all(active(s) for s in symbols):
        raise ValueError('stale composite dependency')
    return conjunction([call(s,subject) for s in symbols])

results = {s:method_ref(s) for s in rows}
assert results == {'P1':P,'P2':F,'P3':U,'P4':P,'P5':F}
assert checks == 9
try:
    method_ref('P1',False)
    raise AssertionError('authorization bypass')
except PermissionError:
    pass
versions['runtime'] += 1
assert active('m7') and active('p2') and not active('r4')
try:
    method_ref('P1')
    raise AssertionError('stale method accepted')
except ValueError:
    pass
print('Candidate evaluations:', checks)
print('Qualified composite results:', results)
print('27 composition cases passed')
print('Runtime drift invalidates runtime and composite only')
print('EX-008: all assertions passed')
```

## 9. Expected observations

Initial mass and runtime associations remain ambiguous. Contrastive probes remove one candidate each. The retained vocabulary supports direct structured calling, and the composite returns PASS for P1 and P4, FAIL for P2 and P5, UNKNOWN for P3. A runtime version change blocks the composite while leaving unrelated conventions active. A failed authorization check blocks execution, regardless of semantic qualification.

## 10. Computational economy and Language Scaling

The fixed discovery sequence evaluates nine candidate–probe pairs, plus six holdout evaluations for the three successful conventions. Failed qualification attempts in the test suite incur additional checks and are not included in that discovery-path count. Subsequent calls reuse the mappings but still require dependency checks, authorization and local execution.

For N stable uses, compare repeated discovery cost N D against D + V + N H + M, where D is discovery, V initial qualification, H per-use validity checking and M maintenance. Common execution costs cancel only when the output contracts match. Reuse is economically favorable if (N-1)D > V + N H + M. No latency or bandwidth advantage is measured here. Language Scaling is the proposed growth of qualified calling capability, not merely vocabulary size or token compression.

## 11. Three-site intelligence growth

A retains verified caller-side associations and probe-selection experience. B retains its local semantic definitions and method qualification records. X retains only mutually authorized shared conventions and cooperation contracts. Execution, disclosure, retention and training permissions are distinct. The single-process registry models X only; separate durable A/B stores and actual authorization negotiation remain future work.

## 12. Baselines and controlled comparisons

Compare against a fixed manually authored schema mapping, unit-only mapping, conventional ontology alignment, and exhaustive candidate probing with the same fixtures and permission constraints. A fixed correct mapping may be cheaper than discovery in a stable environment. Compare semantic errors, unresolved ambiguity, candidate evaluations, maintenance cost and recovery after drift. Use additional unseen domains and independently authored fixtures before claiming generalization.

## 13. Acceptance tests

| ID | Criterion | Coverage |
|---|---|---|
| AT01 | Initial mass association remains ambiguous | Executable |
| AT02 | Contrastive mass probe rejects device-only mapping | Executable |
| AT03 | Initial runtime association remains ambiguous | Executable |
| AT04 | Missing measurement rejects advertised substitute | Executable |
| AT05 | Ambiguous mapping cannot be retained | Executable |
| AT06 | Unauthorized retention rejected | Executable |
| AT07 | Incorrect mapping fails holdout | Executable |
| AT08 | Qualified conventions retained | Executable |
| AT09 | Inclusive thresholds and missing evidence preserved | Executable |
| AT10 | All 27 conjunction combinations agree with oracle | Executable |
| AT11 | Unauthorized method activation rejected | Executable |
| AT12 | Runtime delta invalidates dependent composite | Executable |
| AT13 | Unrelated mappings remain active | Executable |
| AT14 | Discovery cost counted explicitly | Executable |
| AT15 | No discriminating probe available: bounded unresolved outcome | Proposed |
| AT16 | Independent network peers negotiate shared conventions | Proposed |
| AT17 | Autonomous candidate and probe generation on unseen domains | Proposed |

## 14. Method learning and evolution

Treat symbol proposal, contrastive probe selection, semantic verification, composition and method binding as separate learning objects. Apply MET (Method Evolution and Transfer) to generation, execution and verification. Apply MTE (Minimal Threshold Evolution) to bounded, qualified changes: add a distinction only when a residual justifies it, and retire redundant conventions when safe. A future explicit differential tree can organize semantic contrasts; an implicit learner may propose candidate interpretations, but neither replaces independent qualification.

## 15. Testable hypotheses

H1: contrastive probing reduces semantic misqualification relative to unit-only mapping. H2: retained conventions reduce recurring discovery work under stable dependencies. H3: dependency-aware invalidation reduces unnecessary requalification relative to global invalidation. H4: qualified composition expands calling capability without requiring identical internal representations. Each requires matched baselines, controlled drift, independently authored evaluation cases and cost accounting. The present fixture illustrates mechanisms rather than establishing these hypotheses generally.

## 16. Limitations and open residuals

Symbols, candidate meanings, probe order, thresholds and oracle labels are human-designed. No autonomous vocabulary invention, natural-language acquisition, complete CCC encoding, UTN registry, actual network handshake, statistical learning, persistent three-site growth or automatic method synthesis is implemented. The version counter represents a semantic change; the new measurement method and its requalification are not implemented. Distinct semantic labels do not guarantee equivalence outside the tested scope. A shared convention can activate local intelligence without implying shared internal cognition. The biomimetic language-origin analogy remains speculative.

## 17. Relay and next experiment

Extend this lab toward EX-009 — Brain Unit Interaction Primitives and Dynamic Calling Paths. Use qualified semantic conventions to support HANDSHAKE, CALL, ECHO, GROUP, CLARIFY, RECALL, DELEGATE, QUALIFY, RETAIN and REVOKE. Investigate how repeated interactions produce qualified reusable paths and eventually FIU candidates, while preserving local autonomy, bounded delegation and explicit verification.

**Research principle:** Grow language through qualified interaction; retain distinctions where justified; reuse conventions only within their verified and authorized scope.
