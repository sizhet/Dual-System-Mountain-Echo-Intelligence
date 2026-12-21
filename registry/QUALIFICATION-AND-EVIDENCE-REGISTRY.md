# Qualification and Evidence Registry

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
Registry version: v0.1.0 | Status: proposed research interface

## 1. Purpose and responsibility

This registry defines candidate qualification and evidence contracts for independently growing intelligence systems. It connects research claims, actual asset revisions, scoped verification results, operational admission and subsequent evolution. It does not certify the preceding registries or replace local governance.

Registration is not qualification. Qualification is not operational authorization. Experimental illustration is not general validation. These distinctions allow open-ended candidate generation without uncontrolled operational proliferation.

The primary structure for governance is DSMEI-S-021. Method generation, isolated execution and independent verification are associated with DSMEI-M-028, DSMEI-M-029 and DSMEI-M-030 respectively. MET means Method Evolution and Transfer; MTE means Minimal Threshold Evolution. MTE selects a justified intervention only after mandatory gates have been satisfied; it cannot waive verification.

## 2. Independent state axes

| Axis | Values | Interpretation |
|---|---|---|
| Evidence maturity | PROPOSED, ILLUSTRATED, EXPERIMENTALLY_TESTED | Strength and kind of support for a particular claim, not a universal quality rank |
| Qualification | NOT_ASSESSED, PASS, FAIL, INCONCLUSIVE | Outcome against a versioned acceptance contract and scope |
| Lifecycle | CANDIDATE, ISOLATED, QUALIFIED, ACTIVE, SUSPENDED, RETIRED, REJECTED | Governed asset state |

Evidence maturity is claim-specific. An executable toy example can support an illustrated mechanism without establishing production effectiveness. EXPERIMENTALLY_TESTED does not imply PASS. A historical PASS remains a historical record even when its applicability expires. Current eligibility is computed separately.

A candidate can enter isolated evaluation under explicit test authority. Promotion to QUALIFIED requires a current scoped PASS. ACTIVE additionally requires operation-specific authority, compatible dependencies and current operational admission. SUSPENDED blocks affected use pending review. RETIRED prevents new use under that binding; REJECTED records a rejected candidate. Historical records remain subject to retention policy. No state transition itself authorizes disclosure or training.

## 3. Qualification contract family registry

The following IDs identify proposed contract families, not completed qualification events. All start as PROPOSED / NOT_ASSESSED / CANDIDATE. The initial numbering is local to DSMEI, not a globally assigned UTN namespace.

| Family ID | Canonical family | Scope and acceptance obligation |
|---|---|---|
| DSMEI-QE-001 | Identity and Contract Qualification | Bind actual asset revision, owner, canonical contract and scope; reject ambiguous identity |
| DSMEI-QE-002 | Semantic and Perspective Qualification | Verify meaning, units, subject binding, direction and boundary cases; retain unresolved ambiguity |
| DSMEI-QE-003 | Node and Capability Qualification | Verify a local capability against declared inputs, outputs and failure behavior |
| DSMEI-QE-004 | Edge and Interaction Qualification | Verify directional compatibility, correlation, authorization boundaries and response obligations |
| DSMEI-QE-005 | Calling Path Qualification | Verify ordering, intermediate contracts, termination, budgets and failure propagation |
| DSMEI-QE-006 | Composite and Joint Qualification | Verify joint behavior, shared resource feasibility, conflicts and external contract |
| DSMEI-QE-007 | Independent Method Verification | Separate generation, execution and verification; compare against independent acceptance criteria |
| DSMEI-QE-008 | Evidence Provenance and Uncertainty | Verify evidence roots, freshness, conflicts, dependence assumptions and calibration where applicable |
| DSMEI-QE-009 | Conditional Inheritance Qualification | Establish which obligations and evidence remain applicable after a change or transfer |
| DSMEI-QE-010 | Economic Qualification | Compare lifecycle cost and benefit against a declared strong baseline under equal quality constraints |
| DSMEI-QE-011 | Authority and Operational Admission | Check current operation-specific grants, scope, effects and resource limits independently of technical PASS |
| DSMEI-QE-012 | Regression and Requalification | Localize delta impact, preserve unaffected evidence, retest affected obligations and record new decisions |
| DSMEI-QE-013 | Reproducibility and Evidence Ledger | Bind run artifacts, environment, inputs, metrics, failures and reproducible acceptance procedure |

### Cross-registry interfaces

| Reference | Responsibility |
|---|---|
| DSMEI-C-039 | Conditional intelligence inheritance |
| DSMEI-S-006 | Per-node echo intelligence |
| DSMEI-S-009 | Scoring tree with uncertainty |
| DSMEI-S-017 | Dependency impact localization |
| DSMEI-M-030 | Independent method verification |
| DSMEI-P-013 | Evidence provenance perspective |
| DSMEI-P-028 | Authority perspective |
| DSMEI-IP-008 | QUALIFY interaction primitive |
| DSMEI-IHP-007 | Qualification and evidence projection |
| DSMEI-CD-010 | Method candidate driver |
| DSMEI-EC-004 | Evidence root contract |
| DSMEI-IDG-004 | Method qualification dependency |

These associations identify responsibilities, not actual executable edges or verified interoperability.

## 4. Actual records and immutable evidence

A qualification record has a unique event ID, family references, asset key (owner, local ID, immutable revision), contract revision, exact applicability scope, acceptance criteria revision, verifier identity and role, execution run references, evidence references, dependency snapshot, outcome, limitations, issue time, expiry and supersession references. Record a FAIL or INCONCLUSIVE as faithfully as a PASS. Do not overwrite a failed historical event when a later candidate passes.

An evidence record has a unique evidence ID, claim reference, source identity, root identifiers, derivation references, subject and perspective binding, observation time, collection method, units, uncertainty descriptor, content digest, storage reference, access restrictions and retention policy. A digest identifies bytes under a specified canonicalization procedure; it does not establish truth, authenticity or statistical independence.

A run record binds code commit, configuration, input and fixture digests, environment, random seeds where relevant, start and end times, counters, baseline, acceptance criteria, outputs, failures and verifier report. Record unavailable fields explicitly. Synthetic fixtures and real observations must be distinguishable. Access to evidence may be restricted; publish only authorized projections, not private source data.

Evidence count is not independent evidence count. Shared upstream observations, models or verification methods may induce dependence even when evidence roots have different identifiers. Uncertainty-aware scoring requires justified assumptions; a score is not automatically a calibrated probability.

## 5. Multi-level qualification and noncompensatory gates

Node PASS does not establish edge PASS. Edge PASS does not establish path PASS. Path PASS does not establish composite PASS. Each level has additional obligations. A composite must check shared resources, joint semantics, correlated failures, delegated authority and external effects. A reservation plan is not a committed reservation.

For a specified operation, admission requires all applicable mandatory gates: exact asset binding, current scoped technical PASS, valid dependency snapshot, current authority, allowed lifecycle, resource feasibility and effect controls. A high score or expected economic benefit cannot compensate for a failed mandatory gate. An isolated experiment uses its own test admission contract, not production admission.

Generation, execution and verification roles must be separately recorded. Different role identifiers alone do not establish independent evidence or independent judgment. Verification should use acceptance criteria not tuned after observing candidate results, held-out cases where appropriate, and an independently justified oracle or measurement procedure. Preserve negative cases and unresolved residuals.

## 6. Conditional inheritance and delta governance

Use DSMEI-IDG-004 to bind qualification dependencies and DSMEI-IDG-009 to bind authority dependencies. A semantic delta may require new qualification; a capacity delta may require feasibility review without falsifying semantic evidence; revocation blocks affected operations without rewriting historical observations. Metadata changes may preserve qualification only when relevant equivalence is established.

A mother-child lineage link is not an executable dependency. Inheritance requires explicit comparison of old and new scopes, contracts, assumptions, dependencies and evidence coverage. Retain only justified obligations; test the residual. A child can be independently qualified even when its mother is retired. Conversely, shared dependencies can affect both.

Economic qualification uses a declared horizon and includes construction, execution, communication, verification, maintenance and recovery costs. For equal-quality alternatives, a simple conditional benefit model is N(d-h)-B, where d and h are per-use costs and B is incremental fixed cost. With d=10, h=6, B=28, break-even is seven uses and strictly positive benefit begins at eight. This is illustrative arithmetic, not measured performance. A negative result may justify retaining a simpler method. MTE is not a rule to minimize lines of code or maximize benefit irrespective of constraints.

## 7. Executable reference illustration

The following standard-library example models scoped admission, dependency freshness, independent grants and joint qualification. It uses simulated time and trusted in-memory records. The verification outcomes are fixtures, not results produced by an independent verifier.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Qualification:
    asset: str
    revision: int
    scope: str
    outcome: str
    expiry: int
    dependencies: tuple


def admit(q, asset, revision, scope, now, versions, grants,
          operation, lifecycle='ACTIVE', feasible=True):
    return (q.asset == asset and q.revision == revision
            and q.scope == scope and q.outcome == 'PASS'
            and now < q.expiry and lifecycle == 'ACTIVE'
            and all(versions.get(k) == v for k, v in q.dependencies)
            and (asset, operation) in grants and feasible)

q = Qualification('travel', 1, 'travel-mass', 'PASS', 10,
                  (('mass-contract', 1),))
versions = {'mass-contract': 1, 'price-contract': 1}
grants = {('travel', 'execute')}

def check(record=q, **changes):
    args = dict(asset='travel', revision=1, scope='travel-mass',
                now=5, versions=versions, grants=grants,
                operation='execute')
    args.update(changes)
    return admit(record, **args)

assert check()
assert not check(scope='device-mass')
assert not check(revision=2)
assert not check(now=10)
assert not check(operation='retain')
assert not check(grants=set())
assert not check(lifecycle='SUSPENDED')
assert not check(feasible=False)
assert not check(replace(q, outcome='INCONCLUSIVE'))
assert not check(replace(q, outcome='FAIL'))
assert not check(versions={'mass-contract': 2})
assert check(versions={'mass-contract': 1, 'price-contract': 2})

# A separate, simulated joint qualification is required.
def composite_admit(member_results, joint_pass, joint_authority):
    return bool(member_results) and all(member_results) and joint_pass and joint_authority

assert not composite_admit([True, True], False, True)
assert not composite_admit([True, True], True, False)
assert composite_admit([True, True], True, True)
assert not composite_admit([], True, True)
assert not composite_admit([True, False], True, True)
assert q.outcome == 'PASS'  # historical outcome is not overwritten
print('18 assertions passed')
```

Expected result: 18 assertions pass. The example tests admission logic only. It does not implement authentication, independent verification, distributed clocks, evidence persistence, actual reservation, revocation propagation or autonomous learning. A conventional policy engine can implement the same logic.

## 8. Testable research hypotheses

| Hypothesis | Strong baseline | Measurement and falsification |
|---|---|---|
| Scoped qualification reduces unsafe reuse | Typed contract validation | Compare false admissions and false rejections on semantic shifts; reject if no improvement at equal coverage and cost |
| IDG-guided requalification reduces maintenance work | Versioned build graph and incremental cache | Count missed impacts and unnecessary retests; reject if any required safety obligation is missed or lifecycle cost does not improve |
| Provenance-aware grouping improves uncertainty handling | Provenance DAG and calibrated ensemble | Measure duplicate inflation and calibration on held-out dependent observations; reject if calibration worsens |
| Independent verification improves retained method quality | Conventional held-out regression pipeline | Compare retained defects and coverage under equal verification budgets; reject if no reproducible benefit |
| Conditional inheritance improves evolution economy | Full rebuild and regression | Measure total cost, correctness and recovery across version changes; reject if savings require weaker acceptance criteria |

Pre-register acceptance thresholds, dataset splits and budget. Report failures, uncertainty intervals where justified, and all relevant maintenance costs. These hypotheses remain proposed.

## 9. MVP validation and governance roadmap

Phase 1: local immutable records, explicit scope, fixed acceptance contracts, synthetic negative cases and separate admission checks. Phase 2: persistent evidence ledger, typed IDG bindings, delta impact and regression with a full-rebuild oracle. Phase 3: independently governed processes with authenticated IHP exchange, scoped grants, evidence projection and revocation tests. Phase 4: candidate generation, isolated execution, independent verification, conditional inheritance and recursive composition under bounded budgets.

Acceptance tests must include stale versions, wrong subjects, wrong units, conflicting evidence, missing evidence, unauthorized retention, expired grants, failed joint qualification, duplicate resource use, and recovery after interrupted operations. Rollback of a binding does not undo external effects; compensation requires its own qualified contract. No autonomous promotion is justified until these controls are independently tested.

## 10. Registry maintenance and open residuals

Maintain stable family IDs and separate record revisions. Split a family with new IDs and explicit supersession; do not silently reuse identity. Store actual qualification events separately from family definitions. The machine-readable DSMEI registry should preserve all three state axes, typed references, source paths and proposed status. It must not manufacture PASS records from narrative examples.

Open residuals include evidence independence under shared models, cross-system verifier trust, privacy-preserving evidence projection, semantic equivalence across revisions, concurrent revocation and resource admission, and economic qualification under changing workloads. These are research opportunities, not established capabilities.

The intended evolution loop is candidate generation → isolated execution → independent verification → scoped qualification → authorized retention and use → delta localization → selective requalification. This connects MET, NCII, SISL, FIU and EFI while preserving each research home's responsibility. The next registry artifact is `DSMEI-REGISTRY.json`, which should encode the actual preceding family records and validate references without promoting their evidence status.
