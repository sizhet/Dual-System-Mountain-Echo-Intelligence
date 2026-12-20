# EXT-009 — Hybrid Explicit–Implicit Intelligence and Bidirectional Distillation

**Research program:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Status:** Proposed research extension; bounded executable illustration  
**Version:** v0.1.0 draft

## Abstract

This extension proposes an architecture in which explicit structural intelligence and implicit learned intelligence cooperate not only in execution but also in the production of qualified methods. An online differential tree may retain locally qualified dispatch methods, while an offline ANN or Transformer may learn candidate mappings, drivers and calling paths from authorized interaction histories. Neither substrate is presumed universally superior. Their comparative advantages depend on task structure, available evidence, distribution shift, verification cost and lifecycle economics. Four directional flows distinguish knowledge transfer from mutual assistance. Base–Guest roles are temporary and responsibility-specific. A small executable experiment illustrates supervised learning, behavioral extraction, independent contract checks and bounded explicit growth. It does not establish autonomous method discovery or a performance advantage over conventional dispatch.

## 1. Research boundary and motivation

SPEC-015 establishes the hybrid interface; this extension studies its evolution. EXT-002, EXT-003 and EXT-004 supply translation, driver and path learning objects. EXT-008 supplies responsibility discovery. The new question is whether cooperation between representations can improve the production of independently qualified intelligence assets, rather than merely improve prediction accuracy.

Explicit intelligence means inspectable representations of applicability, methods, dependencies and evidence. Implicit intelligence means learned behavior whose relevant method is not necessarily available as a faithful explicit procedure. These are functional distinctions, not a claim that all trees are interpretable or all neural computations opaque. A neural model can implement an explicit contract, and a tree can contain poorly understood learned decisions.

## 2. Three levels of hybrid intelligence

| Level | Learning object | Success criterion |
|---|---|---|
| Execution | Selection and coordination of existing methods | Qualified task result |
| Learning | Transfer and assistance between substrates | Improved candidate discovery under fixed gates |
| Production | New qualified methods and responsibility allocation | Retained, reusable assets with verified benefit |

A prediction is not a method. A generated method is not a qualified method. A qualified method is not automatically authorized for retention or deployment. The production level must preserve these distinctions.

## 3. Reference architecture

```mermaid
flowchart TD
 S[Seed / Delta / Residual] --> C[Hybrid Control Plane]
 C --> E[Online explicit localization and dispatch]
 C --> I[Implicit candidate generation]
 E --> V[Independent qualification]
 I --> V
 V --> R[Authorized method registry]
 R --> E
 R --> H[Authorized experience projection]
 H --> T[Offline model learning]
 T --> I
 V --> D[Residual localization]
 D --> C
```

The caller owns task-level perspective selection and driver qualification. A responder owns its local capability projection and execution authority. A logical cooperation site may retain shared methods only under explicit agreements. The verifier can be a separate service or a logically isolated responsibility with independently controlled evidence and acceptance criteria.

The architecture is not a mandatory central orchestrator. Each participating system can maintain its own control plane and publish only the qualified capabilities needed for interaction.

## 4. Four directional flows

| Flow | Direction | Responsibility | Retained output |
|---|---|---|---|
| F1 | Explicit to implicit | Distill qualified examples and method behavior | Candidate learned model |
| F2 | Implicit to explicit | Extract behavioral rules or propose explicit methods | Candidate structural method |
| F3 | Explicit to implicit | Qualify model proposals against contracts and evidence | Scoped acceptance or residual |
| F4 | Implicit to explicit | Guide localization, branch ordering and structural growth | Candidate intervention |

F1 and F2 primarily transfer intelligence; F3 and F4 primarily assist intelligence. F3 does not imply modifying model weights. F4 does not imply that a model may directly mutate an active tree. Behavioral extraction is not proof of faithful reconstruction of internal neural computation.

A complete cycle can begin with any flow. For example, a model may propose a new perspective mapping (F4), an isolated executor may test it, an independent verifier may qualify it (F3), and authorized successful and unsuccessful experiences may later enter F1. The loop need not run continuously when no residual justifies intervention.

## 5. Base–Guest bidirectional distillation

Base and Guest denote temporary roles relative to a specified intelligence responsibility. The Base supplies a currently qualified reference within a declared scope. The Guest receives a projection, learns a candidate behavior or proposes an improvement. Roles may reverse for a different responsibility or after independent qualification of a new asset.

A transfer record should contain source and destination versions, task scope, semantic contract, evidence roots, permitted uses, transformation, uncertainty, acceptance criteria and expiry. A Guest must not inherit the Base's execution or disclosure authority. A qualified local method can teach a model without transferring private source records if an authorized sufficient projection exists; this is not a guarantee of privacy against inference or memorization.

The term bidirectional distillation here is broader than conventional teacher–student neural distillation. It includes explicit method extraction and structured experience transfer. Conventional soft-target distillation remains a relevant baseline, not a synonym for the entire proposed framework.

## 6. Fast local growth and slow global learning

Online explicit growth can repair a qualified local mapping, add a narrow branch or invalidate an affected dependency without retraining a large model. Offline learning can aggregate authorized histories and propose more general candidate methods. The separation is a design hypothesis, not a timing requirement: small neural adapters can update quickly and large explicit indexes can be expensive to rebuild.

A differential tree should localize candidate methods by task scope, semantic version, evidence requirements and applicable constraints. Boundary cases must remain discoverable. Approximate pruning must be tested for recall; exact pruning requires a sound exclusion rule. SISL boundary compensation and secondary indexes are candidate techniques, not automatically necessary components.

Offline training should retain failed proposals, unresolved cases and selection propensities where authorized. Training solely on successful retained paths can amplify historical selection bias. Grouped and temporal splits should separate related evidence roots, not merely random rows.

## 7. Hybrid control plane

For a task seed s and current profile h, construct a bounded candidate set from qualified explicit methods, implicit proposals and conventional fallbacks. Apply noncompensatory gates before economic ranking:

- Semantic applicability and required evidence are satisfied.
- Execution authority, disclosure scope and dependency versions are current.
- Resource limits and termination conditions are satisfied.
- Any new method is independently qualified before active retention.

Use direct calling when a qualified method is available and adequate. Use bounded Mountain-Echo when the relevant perspective or method is uncertain. If no candidate passes, return a typed residual, defer or stop. Do not turn missing evidence into negative evidence or interpret a model confidence score as a permission.

The controller can learn ranking, exploration budgets and differentiation order, but it must not silently relax the qualification gates to improve its reported success rate.

## 8. Evidence dependence and uncertainty

Agreement between a model and the tree that supplied its training examples is not independent corroboration. Preserve evidence roots and derivation links through F1–F4. A copied echo, a distilled prediction and an extracted rule may all descend from one observation.

Two-Ways CCC may help identify shared and differing evidence components. Scoring Trees may represent task-specific evidence quality and uncertainty. For comparable unbiased estimators with fixed linear weights, variance is w^T Sigma w; this does not justify treating arbitrary semantic scores as independent probabilities. Where dependence cannot be estimated, report uncertainty or use conservative bounds rather than inventing a covariance matrix.

Verification must use a contract or oracle not defined by the candidate's own predictions. Independent role assignment alone does not guarantee independent evidence. Record both role separation and provenance separation.

## 9. Method lifecycle and dependency-aware evolution

Use the MET (Method Evolution and Transfer) separation of generation, execution and verification. Candidate assets progress through isolated testing, qualification, authorized activation, monitoring, suspension and retirement. Retention requires an explicit decision distinct from successful execution.

The Intelligence Dependency Graph records semantic contracts, model versions, training projections, extracted rules, executable methods and composite paths. A semantic delta invalidates affected assets, not every asset with a shared ancestor. A model update does not necessarily invalidate an independently qualified extracted rule if its contract and actual dependencies remain unchanged. Conversely, a rule that invokes the model at runtime does depend on its version.

MTE (Minimal Threshold Evolution) favors the smallest justified intervention: repair a branch, reuse an existing method, change a ranking policy, retrain an adapter or defer before replacing an entire structure. Method lineage and executable dependency are separate relations.

## 10. Lifecycle economics

Let C_E and C_H denote the total cost of a strong explicit baseline and a hybrid candidate over the same task horizon. Include discovery, training, inference, execution, verification, communication, maintenance, migration and recovery. For constant per-task costs and fixed overheads, hybrid benefit is N(c_E-c_H)-(B_H-B_E). This simplified model is meaningful only under equivalent task coverage, quality, permissions and resource constraints.

If the hybrid has higher fixed cost and lower marginal cost, it is strictly favorable only beyond the corresponding break-even horizon. If it improves coverage rather than cost, report coverage and cost separately. Never offset unauthorized execution or unacceptable errors with savings.

## 11. Bounded executable experiment

The following standard-library Python illustration trains a single logistic unit to distinguish device and travel mass scope from a synthetic scope bit. Unit is a nuisance bit. It extracts a candidate scope dispatch rule from model behavior, checks it against an independently written contract, and grows an explicit registry by one branch. The scope feature deliberately exposes the answer; this is a mechanism check, not a realistic semantic discovery benchmark. Held-out subjects test execution, not unseen semantic classes.

```python
import math
from itertools import product

cases = list(product((0, 1), repeat=2))
w = [0.0, 0.0, 0.0]
def predict(s, u):
    z = w[0] + w[1]*s + w[2]*u
    return 1/(1+math.exp(-z))

# F1: supervised transfer of a qualified synthetic scope label.
for epoch in range(400):
    for s, u in cases:
        error = s - predict(s, u)
        for i, x in enumerate((1, s, u)):
            w[i] += 0.2*error*x

# F2: extract a behavioral rule, not internal neural reasoning.
labels = {0: 'device', 1: 'travel'}
proposal = {}
for s in (0, 1):
    outputs = {labels[int(predict(s,u)>=0.5)] for u in (0,1)}
    assert len(outputs)==1
    proposal[s] = outputs.pop()

# F3: independent contract, not agreement with the teacher.
def oracle_scope(s):
    return 'travel' if s == 1 else 'device'
def qualify(rule, version, authorized):
    return (authorized and version == 1 and
            all(rule.get(s)==oracle_scope(s) for s in (0,1)))
assert qualify(proposal, 1, True)
assert not qualify({0:'device',1:'device'},1,True)
assert not qualify(proposal,2,True)
assert not qualify(proposal,1,False)

# F4: model-guided explicit growth; simulated retention authority.
registry = {0:'device'}
retain_allowed = True
if retain_allowed and qualify(proposal,1,True):
    registry = dict(proposal)
assert registry == {0:'device',1:'travel'}

def evaluate(scope, device, charger):
    if scope == 'travel' and charger is None:
        return 'UNKNOWN'
    mass = device + (charger if scope == 'travel' else 0)
    return 'PASS' if mass <= 1400 else 'FAIL'

# Held-out execution fixtures; expected decisions specified separately.
fixtures = [(900,600,'PASS','FAIL'),
            (1400,0,'PASS','PASS'),
            (1200,None,'PASS','UNKNOWN'),
            (1401,0,'FAIL','FAIL')]
checks = 0
for d,c,expected_device,expected_travel in fixtures:
    for s,expected in enumerate((expected_device,expected_travel)):
        assert evaluate(registry[s],d,c)==expected
        checks += 1

# Compare lookup attempts, not runtime or full lifecycle cost.
full = len(cases)*2
indexed = len(cases)
assert full == 8 and indexed == 4
print('Training updates:',400*len(cases))
print('Extracted rule:',proposal)
print('Held-out execution checks:',checks)
print('Candidate checks: exhaustive / retained / handwritten:',full,indexed,indexed)
print('EXT-009: all assertions passed')
```

The handwritten scope-indexed table achieves the same lookup count without training. The experiment therefore cannot demonstrate hybrid superiority. It illustrates the four flows and their boundaries. It does not implement a full differential tree, Transformer, network protocol, real authorization, unit conversion, independent external evidence or persistent registry. The training and qualification examples share a deliberately simple semantic contract; their agreement is not independent empirical evidence of generalization.

## 12. Benchmark design and falsifiable hypotheses

| ID | Hypothesis | Strong baseline | Falsification condition |
|---|---|---|---|
| H1 | Local explicit repair reduces recovery time after scoped drift | Versioned rule registry and incremental index | No improvement at matched correctness and maintenance cost |
| H2 | Implicit proposals improve discovery under a fixed verification budget | Heuristic search, retrieval and active learning | No increase in qualified novel candidates on held-out task families |
| H3 | Bidirectional transfer improves method production | One-way distillation and independent learners | No lifecycle gain after charging transfer and verification |
| H4 | Dependency-aware retention reduces unnecessary requalification | Conventional dependency tracking | Equal or worse affected-set accuracy and cost |
| H5 | Evidence-aware grouping reduces false corroboration | Provenance-aware ensemble | No reduction in false acceptance at matched coverage |
| H6 | Adaptive hybrid dispatch improves lifecycle economy | Tuned explicit-only, neural-only and static hybrid | No Pareto improvement across declared workload regimes |

Pre-register task families, semantic drift scenarios, quality thresholds, budgets and evaluation metrics. Include rare cases, missing evidence, conflicting echoes, revocation and out-of-distribution perspectives. Report candidate acceptance, false acceptance, abstention, coverage, latency, training and maintenance costs. Use repeated seeds and uncertainty intervals where stochastic methods are evaluated. Do not tune acceptance criteria on the held-out set.

## 13. 2027 MVP roadmap

Phase A: implement two independent read-only systems with versioned contracts, explicit dispatch and provenance-preserving echoes. Establish strong conventional baselines before introducing learning.

Phase B: add an offline candidate ranker and isolated verification. Measure candidate yield under identical budgets. Keep active methods unchanged until authorized qualification.

Phase C: extract explicit candidates from model behavior and test on held-out semantic families, including adversarially similar names and changed scopes. Compare with direct rule induction and handwritten adapters.

Phase D: introduce controlled structural growth, mother–child method lineage, dependency invalidation and bounded recursive FIU composition. Test rollback of registry state separately from recovery of external effects.

## 14. Cross-domain research and responsibility allocation

CPTU can use learned semantic candidates and explicit scope contracts. CDI can use model-generated drivers and typed templates. CPI can use learned path ranking and explicit composition checks. SI-SQL can retain qualified parameterized queries while learning candidate query structures offline. Market curve matching can learn candidate phase orderings while preserving exact or bounded matching requirements. Geometric localization can combine learned candidate ranking with independently verified boundary compensation. These are proposed applications, not validated transfers.

DSMEI owns cross-system interaction and hybrid cooperation; SISL owns reusable secondary structures; MET owns method production and transfer; NCII owns conditional inheritance; FIU owns recursive flow encapsulation; LMSI owns language-mediated intelligence; EFI owns open-ended evolution; BUSI owns collective learning and organization. Cross-links should avoid duplicating primary research homes.

## 15. Open residuals and governance

How can a model propose a genuinely new method rather than retrieve a known template? How can behavioral extraction preserve applicability outside finite probes? What evidence is sufficient to authorize training across organizational boundaries? How should model deletion, memorization and derived-asset revocation be handled? How can the control plane learn without optimizing away safety gates? These questions remain open.

Execution, disclosure, training, retention and transfer permissions must be separate. Shared training requires explicit authorization and provenance. A revocation should block affected future use and initiate appropriate remediation; it does not guarantee removal of information from trained weights or reversal of external effects.

## 16. Guiding principle

**Let explicit and implicit intelligence grow independently, assist each other directionally, transfer only authorized experience, and retain new methods only after independent qualification.**

The research objective is not to replace one substrate with another. It is to discover when their cooperation produces qualified intelligence that neither isolated implementation produces as economically or reliably under the same constraints. That comparative claim remains a hypothesis until tested.
