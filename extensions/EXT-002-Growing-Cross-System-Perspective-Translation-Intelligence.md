# EXT-002 — Growing Cross-System Perspective Translation Intelligence

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Research extension; proposed architecture and bounded executable illustration, not a validated general translation system.

## 1. Research seed and scope

Independent intelligence systems need not organize the same world through the same perspectives. A procurement system may reason about travel mass, a manufacturer about device mass, and a logistics system about shipment mass. Even identical units do not establish semantic equivalence. Translation must therefore address the responsibility and applicability of a perspective, not merely its name or representation.

This extension proposes that the Cross-System Perspective Translation Unit (CPTU) become an independently growing secondary intelligence structure. Its research object is the production and maintenance of qualified cross-system translation methods. It complements EXT-001's multi-system interaction model and extends the caller-side mapping principle of DISC-008. SPEC-005 and SPEC-015 provide the intended interface and hybrid-learning context; this extension is not a replacement for them.

The central hypothesis is that qualified translation experience can be retained as reusable intelligence, rather than repeatedly rediscovered in every interaction. This is conditional on semantic stability, verification, authorization and lifecycle economy.

## 2. Translation is a family of intelligence responsibilities

| Level | Responsibility | Example |
|---|---|---|
| L1 | Perspective selection | Identify travel mass rather than device mass |
| L2 | Calling-driver translation | Convert a qualified threshold from kilograms to grams |
| L3 | Localization-method generation | Compose device and accessory measurements when no direct travel-mass perspective exists |

L3 is method generation, not ordinary unit conversion. It may require multiple calls, evidence alignment, a new applicability contract and independent verification. A translation unit should be permitted to return a residual rather than fabricate a target perspective.

A successful translation may preserve a decision without preserving every detail of the source representation. The preservation contract must state which information matters: exact values, ordering, threshold decisions, uncertainty bounds, or a qualified subset of subjects. These are distinct guarantees.

## 3. Caller-side ownership and distributed execution

The responder publishes an authorized Intelligence Handshaking Profile (IHP): perspective definitions, scope, units, available methods, evidence requirements, version and resource constraints. The caller owns the task-level responsibility of choosing and qualifying how to use those capabilities. Physical execution of translation may be delegated to the responder or a specialized third system. Delegation does not transfer accountability for the caller's objective or imply permission to access private intelligence assets.

The responder independently qualifies admission, local applicability and returned evidence. Both sides can propose corrections to the shared interaction contract. Neither is required to expose its complete differential tree, training corpus or internal method registry.

Three sites of growth are distinguished:

- Site A: caller-specific perspective selection, partner experience and qualified dispatch methods.
- Site B: responder-local semantic definitions, capabilities and evidence-producing methods.
- Site X: authorized shared mappings, interoperability contracts and cooperation methods. X is a logical site, not necessarily a central service.

The same system may become a caller or responder in a later interaction. Reverse translation requires its own qualification; it is not automatically the inverse of a forward mapping.

## 4. Candidate translation contract

Let a caller driver be d, its context c, and the current authorized partner profile h. A candidate generator produces a finite or budget-bounded set:

$$T_{A\to B}(d,c,h)=\{(p_j,d_j,q_j,u_j)\}_{j=1}^{k}.$$

Here p is the target perspective, d_j the translated driver, q the proposed qualification descriptor, and u the uncertainty descriptor. Uncertainty need not be a calibrated probability. Candidate generation does not establish qualification.

A retained mapping should carry source and target UTN identifiers, semantic scope, units, conversion or composition method, applicability predicate, evidence requirements, dependency versions, authorization, preservation guarantee, verification references and expiry or review policy. UTN is Universal Type and Name; a shared identifier helps localization but does not by itself prove semantic equivalence.

Distinguish EXACT, BOUNDED, PARTIAL, UNKNOWN and INCOMPATIBLE translation outcomes. Keep NOT_AUTHORIZED, STALE and DEFERRED as separate control outcomes. A missing measurement is not a negative measurement; a blocked call is not evidence of incompatibility.

## 5. Non-isomorphic and directional perspective spaces

A source perspective may correspond to zero, one or several target perspectives. Several source perspectives may collapse into one target perspective, losing distinctions needed for reverse translation. For example, shipment mass includes packaging that travel mass may exclude. Recovering travel mass from shipment mass requires additional evidence; it is not justified by converting kilograms to grams.

A useful research representation is a directed, typed mapping graph with versioned edges and optional joint contracts for many-to-one or one-to-many transformations. The graph represents qualified responsibilities, not universal semantic equivalence classes. Transitivity is a candidate property to test, not a default rule.

## 6. Recursive translation and distortion

For a path A → B → C, the composition of two individually qualified translations is only a candidate A → C translation. The output scope of the first must satisfy the input scope of the second. Intermediate rounding, information loss, context restrictions, evidence dependencies and authorization must be checked at the composite level.

For scalar numerical mappings with justified error bounds, suppose the first mapping has absolute error at most e1, the second has error at most e2 and its ideal transformation is L-Lipschitz on the applicable intermediate domain. Then a sufficient composite bound is L e1 + e2, provided the intermediate value remains in that domain. This bound does not establish semantic equivalence and does not require independent errors. Do not apply it to arbitrary categorical or structural transformations.

For a maximum threshold t and a translated interval [l,u], return PASS if u <= t, FAIL if l > t, and UNKNOWN otherwise. The overlap with the decision boundary becomes a residual for finer measurement or an alternative translation path. For a minimum threshold, reverse the inequalities appropriately.

Cycle consistency can help detect discrepancies but cannot establish truth: several mappings may share the same incorrect assumption or evidence root.

## 7. Online explicit translation intelligence

An explicit differential tree may partition interaction contexts by semantic scope, evidence availability, partner profile version and preservation requirements. A leaf can dispatch a qualified mapping, a candidate-generation method or a clarification request. Differential trees are proposed here as a structured dispatch mechanism, not as a claim of logarithmic search complexity.

A stable skeleton can support pluggable methods: exact unit conversion, ontology alignment, component composition, bounded numerical approximation, SQL projection, or local responder method reference. A novel residual may trigger a local branch proposal. Existing branches should be retained when unaffected by the new distinction.

Partition boundaries can cause missed candidates. SISL-style secondary indexes and impacting-zone mechanisms are candidate remedies where a meaningful metric and boundary model exist. They should not be imposed on purely categorical semantics without justification.

## 8. Offline implicit translation intelligence

An ANN or Transformer may learn to rank target perspectives, suggest translation paths or propose missing distinctions from authorized interaction histories. Training records should include source intent, partner profile, candidate mapping, verification outcome, residual, dependency versions and provenance. Failed and inconclusive cases matter as much as successful ones.

A model's confidence is not qualification. The model may propose a mapping from device mass to travel mass because historical examples often agree; a counterexample with a heavy charger can invalidate that proposal. The verifier must test the intended semantics and decision boundaries rather than merely reproduce historical labels.

Fast local explicit growth and slower offline implicit learning are complementary hypotheses. Their relative cost and utility depend on drift, data availability, verification expense and task diversity.

## 9. Four explicit–implicit intelligence flows

| Flow | Transfer or assistance | Required gate |
|---|---|---|
| F1 | Explicit → implicit: distill qualified interaction examples | Training permission, provenance and split integrity |
| F2 | Implicit → explicit: extract candidate rules or dispatch branches | Independent semantic and regression verification |
| F3 | Explicit qualification of implicit proposals | Current applicability, evidence and authorization |
| F4 | Implicit guidance of explicit local growth | Isolated candidate testing and authorized retention |

F1 and F2 are candidate intelligence-transfer flows; F3 and F4 are assistance flows. Agreement between a model and a rule derived from its training data is not independent corroboration. Holdouts should separate evidence roots, partners and semantic regimes where feasible, rather than randomly splitting near-duplicate calls.

## 10. Residual-driven growth and inheritance

Translation failures should be localized into missing perspective, ambiguous scope, missing evidence, conversion error, stale dependency, incompatible contract, denied authorization or exhausted budget. Each residual suggests a different next action. A denied permission must not trigger attempts to circumvent the denial.

A mother mapping may supply a reusable responsibility skeleton to a child mapping. For example, a travel-mass composition method may be adapted to include a new accessory category. The child inherits structure, not automatic qualification. Its scope, dependencies and evidence must be checked independently. Lineage records origin; executable dependencies determine invalidation.

Apply MTE (Minimal Threshold Evolution): prefer a sufficient local correction, reuse or clarification over unnecessary model retraining or structural proliferation. MET (Method Evolution and Transfer) supplies the distinct generation, execution and verification responsibilities. Retention is a separate authorized action.

## 11. Bounded executable illustration

The following Python 3 example uses synthetic procurement data and explicit contracts. It tests a semantic trap, a bounded translation, a composition gate and dependency-aware invalidation. It does not implement a neural model or a general differential tree.

```python
from dataclasses import dataclass
from itertools import product

@dataclass(frozen=True)
class Mapping:
    source: str
    target: str
    version: int
    error: int = 0
    authorized: bool = True

# Values are integer grams; None denotes unavailable evidence.
rows = [(1100,100), (1300,400), (1200,None), (1400,0)]
def travel(device, accessory):
    return None if accessory is None else device + accessory

def decide(value, error=0, threshold=1400):
    if value is None:
        return 'UNKNOWN'
    if value + error <= threshold:
        return 'PASS'
    if value - error > threshold:
        return 'FAIL'
    return 'UNKNOWN'

expected = ['PASS','FAIL','UNKNOWN','PASS']
assert [decide(travel(*r)) for r in rows] == expected
assert [decide(r[0]) for r in rows] == ['PASS'] * 4
assert decide(1390,20) == 'UNKNOWN'
assert decide(1380,20) == 'PASS'
assert decide(1421,20) == 'FAIL'

# Composition of identity-scale numerical mappings only.
def compose(a,b):
    if not a.authorized or not b.authorized:
        return 'BLOCKED'
    if a.target != b.source:
        return 'INCOMPATIBLE'
    return (a.source,b.target,a.error+b.error)

a = Mapping('travel:A','travel:B',1,10)
b = Mapping('travel:B','travel:C',1,15)
wrong = Mapping('shipment:B','shipment:C',1,15)
assert compose(a,b) == ('travel:A','travel:C',25)
assert compose(a,wrong) == 'INCOMPATIBLE'
assert compose(a,Mapping('travel:B','travel:C',1,15,False)) == 'BLOCKED'
assert decide(1380,compose(a,b)[2]) == 'UNKNOWN'

# Simplified executable dependency registry.
versions = {'AB':1,'BC':1,'price':1}
assets = {'AB':{'AB':1}, 'BC':{'BC':1},
          'AC':{'AB':1,'BC':1}, 'price':{'price':1}}
def fresh(name):
    return all(versions[k]==v for k,v in assets[name].items())
assert all(fresh(k) for k in assets)
versions['BC']=2
assert [k for k in assets if not fresh(k)] == ['BC','AC']
assert fresh('AB') and fresh('price')
# A new version does not automatically requalify a mapping.

# Compare a complete finite candidate scan with retained dispatch.
# The oracle and candidates are hand-designed; no learning is claimed.
contexts = list(product(['device','travel'],['g','kg']))
candidates = ['device','travel']
scan_checks = reuse_checks = 0
for scope,unit in contexts:
    matches=[]
    for c in candidates:
        scan_checks += 1
        if c == scope:
            matches.append(c)
    retained = {'device':'device','travel':'travel'}[scope]
    reuse_checks += 1
    assert matches == [retained]
assert (scan_checks,reuse_checks)==(8,4)
print('Travel decisions:', expected)
print('Stale assets:', [k for k in assets if not fresh(k)])
print('Candidate checks: scan / retained =',scan_checks,reuse_checks)
print('EXT-002: all assertions passed')
```

The example deliberately makes the direct device-mass substitution fail the semantic oracle. The finite dispatch comparison counts candidate checks, not wall-clock cost. A conventional hand-written scope-indexed table achieves the same four checks. The unit labels in the dispatch example are context labels; actual unit conversion is not exercised. The composition function tests only matching symbolic intermediate scopes and authorization, not full semantic equivalence or version freshness; freshness is demonstrated separately.

## 12. Lifecycle economy and strong baselines

Let N be expected qualified reuses, d repeated discovery cost, h reuse lookup and validity-check cost, B construction and verification cost, and M maintenance and recovery cost. Under constant comparable costs, reuse has positive net benefit only if N(d-h)>B+M. When d<=h, increasing reuse cannot recover positive fixed costs under this model.

For hybrid learning, include training, inference, data preparation, candidate rejection and verification costs. For multi-hop translation, include communication and accumulated uncertainty. Compare direct translation, composed translation and clarification rather than assuming composition is preferable.

Strong baselines include manual schema adapters, ontology alignment, conventional versioned dispatch tables, cached graph paths, neural retrieval with the same verifier, and direct responder-side translation. All methods must receive comparable information, permissions, task contracts and verification budgets. Report accuracy, coverage, abstention, false qualification, candidate checks, latency, communication volume and full lifecycle costs separately.

## 13. Testable hypotheses

| ID | Hypothesis | Experiment and falsification condition |
|---|---|---|
| H1 | Retained caller mappings reduce recurring discovery cost | Compare with versioned manual adapters; reject advantage if total cost is not lower at matched quality |
| H2 | Composite qualification reduces false acceptance | Compare edge-only versus joint verification on semantic traps; reject if false acceptance does not improve |
| H3 | Local explicit growth reduces maintenance scope | Inject version and semantic changes; compare dependency-aware and full requalification at equal correctness |
| H4 | Hybrid ranking improves candidate discovery | Compare explicit-only, neural-only and hybrid under equal verification budgets on held-out partners |
| H5 | Bidirectional distillation improves reusable method production | Measure independently qualified new methods per total cost; reject if gains disappear after provenance-separated evaluation |
| H6 | Bounded translation supports safe progressive localization | Measure false exclusion and abstention near thresholds against exact evidence; reject if certified bounds are violated |

Pre-register evaluation thresholds and holdout design before running comparative experiments. Report negative results and unresolved residuals.

## 14. Acceptance and evidence boundaries

The executable illustration checks four fixture decisions, an incorrect substitution, three interval boundary cases, compatible and incompatible compositions, authorization blocking, composite uncertainty, selective invalidation and finite dispatch equivalence. These are bounded synthetic checks, not evidence of autonomous translation learning.

Future acceptance gates include actual cross-process IHP exchange; qualified unit conversion and multi-component evidence alignment; independently verified composition; graph-wide dependency maintenance; provenance-separated neural training; measured lifecycle cost; and adversarial tests for stale or misleading profiles. A system should fail closed on authorization and explicitly abstain on insufficient semantic evidence.

## 15. Cross-repository responsibility and open relay

DSMEI owns qualified cross-system interaction; SISL provides the research home for independently reusable secondary structures; LMSI investigates language-mediated structural intelligence and UTN; MET investigates method production and transfer; FIU investigates qualified recursive encapsulation; BUSI investigates growing partner and organization intelligence. CPTU can be proposed as a candidate SISL structure without assigning an established library identifier or claiming qualification.

Open relay directions include asymmetric translation networks, semantic boundary indexes, compositional uncertainty, active discriminating probes, SQL-mediated translation, partner-specific learning, cross-partner transfer and governance-aware distillation. A mature independent CPTU research package should have its own contracts, benchmark, baselines and evidence registry rather than duplicating all DSMEI material.

## 16. Conclusion

Translate the intelligence responsibility before translating its representation. Preserve independent systems, qualify directional mappings, verify composite semantics, and retain only authorized and evidenced translation methods. Growing perspective translation intelligence is a research hypothesis with broad potential applicability to databases, industrial systems, knowledge cooperation and heterogeneous AI systems. Its generality and comparative advantages remain open to independent experimental qualification.
