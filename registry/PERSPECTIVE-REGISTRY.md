# DSMEI Perspective Registry

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
**Registry version:** 0.1.0 — proposed R0 research baseline  
**Status:** Candidate semantic views; not operational certification

## 1. Purpose and responsibility

A perspective is a scoped semantic view under which a subject is represented, differentiated, localized or compared. It specifies what is observed and how observations are interpreted, rather than merely naming a feature. A method performs a procedure; a structure organizes responsibility; a perspective establishes the view under which that procedure is meaningful. These objects evolve independently subject to their contracts.

The caller owns task-level perspective selection and mapping. The responder publishes an authorized IHP projection and qualifies local responses. Translation computation may be delegated without transferring task-level responsibility. Direct calling is preferred when qualified; bounded Mountain-Echo discovery is appropriate when uncertainty warrants it.

## 2. Record contract

Each record below inherits version 0.1.0, evidence maturity PROPOSED, qualification NOT_ASSESSED and lifecycle CANDIDATE. IDs are stable local identifiers, not globally allocated UTNs. Concept, structure and method references are candidate semantic or responsibility associations, not executable dependencies. A concrete perspective instance must additionally bind owner, subject type, field semantics, units, observation protocol, missing-value policy, comparison operator, scope, version, authority, resource limits and evidence references. A mapping instance must bind both endpoints and their versions.

## 3. Candidate perspective families

| Family | IDs | Count |
|---|---|---:|
| Subject and structural localization | P-001–P-006 | 6 |
| Cross-system interaction | P-007–P-012 | 6 |
| Evidence and residual localization | P-013–P-018 | 6 |
| Cooperation and organization | P-019–P-024 | 6 |
| Learning and evolution | P-025–P-030 | 6 |

## 4. Perspective records

### DSMEI-P-001 — Subject Identity Perspective

- **Family:** Subject.
- **Concept references:** DSMEI-C-002, DSMEI-C-003, DSMEI-C-044.
- **Structure references:** DSMEI-S-001, DSMEI-S-008.
- **Candidate methods:** DSMEI-M-004, DSMEI-M-005.
- **Semantic projection:** entity type, namespace, identity key.
- **Comparison and localization:** exact or qualified entity resolution.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that same name does not establish identity.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-002 — Subject State Perspective

- **Family:** Subject.
- **Concept references:** DSMEI-C-002, DSMEI-C-009.
- **Structure references:** DSMEI-S-008, DSMEI-S-010.
- **Candidate methods:** DSMEI-M-005, DSMEI-M-015.
- **Semantic projection:** state fields, observation time, version.
- **Comparison and localization:** state predicates and temporal validity.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that missing state is unknown.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-003 — Event Sequence Perspective

- **Family:** Subject.
- **Concept references:** DSMEI-C-002, DSMEI-C-004.
- **Structure references:** DSMEI-S-008.
- **Candidate methods:** DSMEI-M-002, DSMEI-M-005.
- **Semantic projection:** event vocabulary, order, time window.
- **Comparison and localization:** ordered subsequence or declared temporal relation.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that event vocabulary and clock alignment required.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-004 — Structural Pattern Perspective

- **Family:** Subject.
- **Concept references:** DSMEI-C-003, DSMEI-C-022, DSMEI-C-023.
- **Structure references:** DSMEI-S-008.
- **Candidate methods:** DSMEI-M-005, DSMEI-M-014.
- **Semantic projection:** typed nodes, links, roles and constraints.
- **Comparison and localization:** qualified structural correspondence.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that topological similarity is not semantic equivalence.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-005 — Metric Distance Perspective

- **Family:** Subject.
- **Concept references:** DSMEI-C-003, DSMEI-C-004, DSMEI-C-023.
- **Structure references:** DSMEI-S-008.
- **Candidate methods:** DSMEI-M-005.
- **Semantic projection:** metric, units, domain, radius.
- **Comparison and localization:** distance within declared radius.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that boundary candidates must not be silently excluded.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-006 — Directional CCC Perspective

- **Family:** Subject.
- **Concept references:** DSMEI-C-022, DSMEI-C-003.
- **Structure references:** DSMEI-S-008, DSMEI-S-009.
- **Candidate methods:** DSMEI-M-014.
- **Semantic projection:** comparison direction, operands, commonality contract.
- **Comparison and localization:** directional common and residual components.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that not necessarily symmetric or statistical covariance.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-007 — Task Objective Perspective

- **Family:** Interaction.
- **Concept references:** DSMEI-C-008, DSMEI-C-012, DSMEI-C-019.
- **Structure references:** DSMEI-S-003, DSMEI-S-005.
- **Candidate methods:** DSMEI-M-004, DSMEI-M-009.
- **Semantic projection:** objective, hard constraints, desired output.
- **Comparison and localization:** task applicability.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that caller owns task interpretation.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-008 — Caller Requirement Perspective

- **Family:** Interaction.
- **Concept references:** DSMEI-C-008, DSMEI-C-012, DSMEI-C-014.
- **Structure references:** DSMEI-S-003, DSMEI-S-004.
- **Candidate methods:** DSMEI-M-004, DSMEI-M-006.
- **Semantic projection:** required semantics, threshold, context.
- **Comparison and localization:** qualified target mapping.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that requirement is not responder capability.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-009 — Responder Capability Perspective

- **Family:** Interaction.
- **Concept references:** DSMEI-C-011, DSMEI-C-017.
- **Structure references:** DSMEI-S-002, DSMEI-S-006.
- **Candidate methods:** DSMEI-M-003, DSMEI-M-010.
- **Semantic projection:** authorized capability projection, version.
- **Comparison and localization:** capability applicability.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that self-description is not proof.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-010 — Driver Compatibility Perspective

- **Family:** Interaction.
- **Concept references:** DSMEI-C-013, DSMEI-C-016.
- **Structure references:** DSMEI-S-004, DSMEI-S-005.
- **Candidate methods:** DSMEI-M-008, DSMEI-M-009.
- **Semantic projection:** driver schema, target, scope.
- **Comparison and localization:** admission and dispatch compatibility.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that syntactic acceptance is insufficient.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-011 — Echo Semantics Perspective

- **Family:** Interaction.
- **Concept references:** DSMEI-C-015, DSMEI-C-020.
- **Structure references:** DSMEI-S-006, DSMEI-S-007.
- **Candidate methods:** DSMEI-M-010, DSMEI-M-011.
- **Semantic projection:** response status, correlation, contract.
- **Comparison and localization:** semantic and provenance admission.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that silence is not negative.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-012 — Semantic Translation Perspective

- **Family:** Interaction.
- **Concept references:** DSMEI-C-012, DSMEI-C-014.
- **Structure references:** DSMEI-S-003, DSMEI-S-011.
- **Candidate methods:** DSMEI-M-006, DSMEI-M-007, DSMEI-M-018.
- **Semantic projection:** source and target semantics, direction, context.
- **Comparison and localization:** discriminating probes and mapping qualification.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that reverse mapping requires separate qualification.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-013 — Evidence Provenance Perspective

- **Family:** Evidence.
- **Concept references:** DSMEI-C-015, DSMEI-C-020, DSMEI-C-021.
- **Structure references:** DSMEI-S-007, DSMEI-S-009.
- **Candidate methods:** DSMEI-M-010, DSMEI-M-011.
- **Semantic projection:** root, source, subject, version.
- **Comparison and localization:** root-aware grouping.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that different echoes may share evidence.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-014 — Evidence Freshness Perspective

- **Family:** Evidence.
- **Concept references:** DSMEI-C-009, DSMEI-C-020.
- **Structure references:** DSMEI-S-006, DSMEI-S-010.
- **Candidate methods:** DSMEI-M-010, DSMEI-M-015.
- **Semantic projection:** observation time, validity, contract version.
- **Comparison and localization:** freshness under task policy.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that fresh evidence may still be irrelevant.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-015 — Uncertainty Perspective

- **Family:** Evidence.
- **Concept references:** DSMEI-C-024, DSMEI-C-021.
- **Structure references:** DSMEI-S-009.
- **Candidate methods:** DSMEI-M-013.
- **Semantic projection:** uncertainty representation, calibration scope.
- **Comparison and localization:** interval or calibrated evaluation.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that score is not automatically probability.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-016 — Conflict Perspective

- **Family:** Evidence.
- **Concept references:** DSMEI-C-010, DSMEI-C-021.
- **Structure references:** DSMEI-S-007, DSMEI-S-009.
- **Candidate methods:** DSMEI-M-011, DSMEI-M-012.
- **Semantic projection:** incompatible admitted claims and provenance.
- **Comparison and localization:** preserve conflict and localize discrepancy.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that majority does not establish truth.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-017 — Delta Perspective

- **Family:** Evidence.
- **Concept references:** DSMEI-C-009, DSMEI-C-036.
- **Structure references:** DSMEI-S-010, DSMEI-S-017.
- **Candidate methods:** DSMEI-M-015, DSMEI-M-025.
- **Semantic projection:** old/new version, change type, affected scope.
- **Comparison and localization:** impact localization.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that evidence delta differs from semantic delta.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-018 — Residual Perspective

- **Family:** Evidence.
- **Concept references:** DSMEI-C-010, DSMEI-C-018, DSMEI-C-037.
- **Structure references:** DSMEI-S-010, DSMEI-S-018.
- **Candidate methods:** DSMEI-M-015, DSMEI-M-026.
- **Semantic projection:** unresolved requirement, cause hypothesis, budget.
- **Comparison and localization:** targeted recall or responsibility discovery.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that defer when no justified probe exists.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-019 — Demand Qualification Perspective

- **Family:** Cooperation.
- **Concept references:** DSMEI-C-029, DSMEI-C-003.
- **Structure references:** DSMEI-S-014.
- **Candidate methods:** DSMEI-M-022.
- **Semantic projection:** buyer constraints and supplier evidence.
- **Comparison and localization:** demand-to-supply predicates.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that one direction is insufficient.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-020 — Supply Qualification Perspective

- **Family:** Cooperation.
- **Concept references:** DSMEI-C-029, DSMEI-C-003.
- **Structure references:** DSMEI-S-014.
- **Candidate methods:** DSMEI-M-022.
- **Semantic projection:** supplier constraints and demand evidence.
- **Comparison and localization:** supply-to-demand predicates.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that matching is not consent.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-021 — Resource Feasibility Perspective

- **Family:** Cooperation.
- **Concept references:** DSMEI-C-030, DSMEI-C-019.
- **Structure references:** DSMEI-S-015.
- **Candidate methods:** DSMEI-M-023.
- **Semantic projection:** canonical resource identity, capacity, commitments.
- **Comparison and localization:** joint constraint satisfaction.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that pairwise pass does not imply global feasibility.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-022 — Responsibility Perspective

- **Family:** Cooperation.
- **Concept references:** DSMEI-C-025, DSMEI-C-037.
- **Structure references:** DSMEI-S-018, DSMEI-S-019.
- **Candidate methods:** DSMEI-M-026, DSMEI-M-027.
- **Semantic projection:** owner, obligation, input/output contract.
- **Comparison and localization:** coverage and responsibility residual.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that physical deployment differs from responsibility.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-023 — Calling Path Perspective

- **Family:** Cooperation.
- **Concept references:** DSMEI-C-019, DSMEI-C-004.
- **Structure references:** DSMEI-S-012, DSMEI-S-016.
- **Candidate methods:** DSMEI-M-020, DSMEI-M-024.
- **Semantic projection:** typed path, edge contracts, budget.
- **Comparison and localization:** path applicability and composition.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that node qualification is insufficient.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-024 — Organization Perspective

- **Family:** Cooperation.
- **Concept references:** DSMEI-C-007, DSMEI-C-028.
- **Structure references:** DSMEI-S-015, DSMEI-S-016.
- **Candidate methods:** DSMEI-M-023, DSMEI-M-024.
- **Semantic projection:** members, roles, joint contracts, external projection.
- **Comparison and localization:** joint qualification.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that membership is not authorization.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-025 — Method Applicability Perspective

- **Family:** Evolution.
- **Concept references:** DSMEI-C-041, DSMEI-C-003.
- **Structure references:** DSMEI-S-020, DSMEI-S-021.
- **Candidate methods:** DSMEI-M-030, DSMEI-M-035.
- **Semantic projection:** method version, scope, dependencies.
- **Comparison and localization:** scope and qualification lookup.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that registry presence is not eligibility.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-026 — Method Lineage Perspective

- **Family:** Evolution.
- **Concept references:** DSMEI-C-036, DSMEI-C-041.
- **Structure references:** DSMEI-S-020.
- **Candidate methods:** DSMEI-M-031.
- **Semantic projection:** parent, child, inherited components.
- **Comparison and localization:** historical lineage lookup.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that lineage is not executable dependency.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-027 — Dependency Impact Perspective

- **Family:** Evolution.
- **Concept references:** DSMEI-C-036, DSMEI-C-009.
- **Structure references:** DSMEI-S-017.
- **Candidate methods:** DSMEI-M-025.
- **Semantic projection:** typed versioned dependency edges.
- **Comparison and localization:** reverse reachability with scope filters.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that concept links are not dependency edges.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-028 — Authority Perspective

- **Family:** Evolution.
- **Concept references:** DSMEI-C-020, DSMEI-C-019.
- **Structure references:** DSMEI-S-005, DSMEI-S-021.
- **Candidate methods:** DSMEI-M-009, DSMEI-M-032, DSMEI-M-034.
- **Semantic projection:** principal, action, asset, scope, expiry.
- **Comparison and localization:** noncompensatory authorization gate.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that execution does not imply retention or transfer.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-029 — Lifecycle Economy Perspective

- **Family:** Evolution.
- **Concept references:** DSMEI-C-042, DSMEI-C-041.
- **Structure references:** DSMEI-S-018, DSMEI-S-021.
- **Candidate methods:** DSMEI-M-033, DSMEI-M-035.
- **Semantic projection:** build, execute, verify, maintain and recovery costs.
- **Comparison and localization:** threshold and lifecycle comparison.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that hypothetical savings are not measured.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

### DSMEI-P-030 — Semantic Evolution Perspective

- **Family:** Evolution.
- **Concept references:** DSMEI-C-044, DSMEI-C-014.
- **Structure references:** DSMEI-S-013, DSMEI-S-021.
- **Candidate methods:** DSMEI-M-021, DSMEI-M-035.
- **Semantic projection:** semantic version, discriminating evidence, mapping scope.
- **Comparison and localization:** versioned vocabulary and requalification.
- **Qualification obligation:** Establish scope, semantic compatibility, missing-data behavior and regression evidence; specifically test that stable identity does not imply unchanged meaning.
- **Evolution boundary:** Requalify material changes to the projection, comparison semantics or bound dependencies; preserve the stable identifier only when conceptual continuity is justified.

## 5. Directional mapping and CPTU

A mapping candidate is a tuple `(source_perspective, source_version, target_perspective, target_version, direction, context, transform, uncertainty, qualification_ref)`. The transform may be a typed adapter, explicit differential dispatch or learned proposal. Mapping is not automatically invertible or transitive. A composed mapping needs qualification for the composed scope. Unit conversion does not repair a semantic mismatch. The caller retains responsibility for selecting the view that answers its task; the responder retains authority over its local representation and execution.

For example, device mass and travel mass can share grams as units while referring to different objects. A travel-mass requirement cannot be mapped to device mass alone unless a qualified condition establishes equivalence. Missing charger mass is UNKNOWN, not zero. A change in the definition of travel mass invalidates mappings bound to the old definition even if the numeric values are unchanged.

## 6. Multi-perspective sequential differentiation

Let C0 be an admitted candidate set. For each qualified perspective p_i, partition the current set into PASS, FAIL and UNKNOWN. For conjunctive hard requirements, remove only candidates with a sound decisive FAIL. Retain unknown candidates for residual localization; do not promote them to PASS. The final decision is PASS only if all mandatory requirements pass, FAIL if any decisive failure exists, and UNKNOWN otherwise. Authorization and freshness gates remain separate from this decision algebra.

A differential tree can implement localization within a perspective; a sequence of such trees can progressively reduce the candidate space. Phase ordering can be learned from selectivity, evaluation cost and uncertainty, provided decision equivalence and diagnostic obligations are preserved. Joint differentiation may be necessary when predicates interact or cannot be evaluated independently. Boundary compensation, including SISL-style impacting-point collection, is a candidate mechanism when partitions can hide relevant neighbors. Its completeness and maintenance cost require separate tests.

A scoring tree ranks admitted candidates or integrates evidence under declared uncertainty assumptions. It cannot override hard gates. Two-Ways CCC may help identify shared structural evidence, but commonality alone does not establish statistical dependence or independence. Decision-only short-circuit execution is not equivalent to full diagnostic collection.

## 7. Executable synthetic illustration

The following standard-library example compares full evaluation with two sequential orders. It uses manually specified semantics and integer units. It is a finite decision-algebra illustration, not an implemented differential tree or a distributed CPTU.

```python
from itertools import product
P, F, U = 'PASS', 'FAIL', 'UNKNOWN'
rows = [(95000,1100,100,600), (80000,1300,400,840),
        (85000,1200,None,None), (100000,1400,0,540),
        (100001,1400,1,539)]
def le(x, limit):
    return U if x is None else P if x <= limit else F
def mass(r):
    return None if r[1] is None or r[2] is None else r[1]+r[2]
def predicates(r):
    return (lambda: le(r[0],100000), lambda: le(mass(r),1400),
            lambda: U if r[3] is None else P if r[3]>=540 else F)
def integrate(values):
    return F if F in values else U if U in values else P
def evaluate(r, order, short):
    fs = predicates(r); values=[]
    for i in order:
        values.append(fs[i]())
        if short and values[-1]==F: break
    return integrate(values), len(values)
expected=[P,F,U,P,F]
for order in [(0,1,2),(1,0,2),(2,1,0)]:
    assert [evaluate(r,order,True)[0] for r in rows]==expected
for v in product((P,F,U),repeat=3):
    assert integrate(v)==integrate(v[::-1])
assert le(rows[1][1],1400)==P and le(mass(rows[1]),1400)==F
assert le(mass(rows[2]),1400)==U
full=sum(evaluate(r,(0,1,2),False)[1] for r in rows)
price=sum(evaluate(r,(0,1,2),True)[1] for r in rows)
mass_first=sum(evaluate(r,(1,0,2),True)[1] for r in rows)
assert (full,price,mass_first)==(15,12,11)
print('Decisions:', expected)
print('Predicate evaluations:', full,price,mass_first)
print('All assertions passed')
```

Price-first uses 12 and mass-first uses 11 predicate evaluations rather than 15. Ordinary short-circuit evaluation achieves the same result. No measured latency, learned ordering, index advantage or general superiority is claimed. The 27 finite truth combinations check reversal invariance only. The fixture exposes a semantic false acceptance if device mass is substituted for travel mass.

## 8. Perspective qualification and evolution

A candidate perspective must be tested for semantic discrimination, boundary behavior, missingness, version compatibility, authorized scope and comparison correctness. Mapping qualification is directional and independent of the qualification of either endpoint. A learned proposal cannot qualify itself. Preserve evidence roots, negative results and counterexamples. Changes in labels alone may preserve semantics; changes in measurement protocol, units, subject definition or threshold interpretation require impact assessment. Bind concrete dependencies in the IDG rather than converting every conceptual association into an edge.

## 9. Research hypotheses and baselines

| Hypothesis | Strong baseline | Falsification condition |
|---|---|---|
| Sequential differentiation reduces lifecycle cost | Cost-based query optimizer and indexed filtering | No net saving at matched recall and diagnostic scope |
| Qualified mapping reduces semantic false acceptance | Typed schema adapters | No improvement on held-out semantic mismatches |
| Learned phase ordering improves dispatch | Tuned static ordering | No out-of-sample gain after training and maintenance cost |
| Delta-aware mapping reduces requalification work | Versioned dependency cache | Missed invalidations or no cost improvement |
| Hybrid proposals extend semantic coverage | Neural retrieval plus symbolic verification | No increase in independently qualified coverage |

Measure false exclusions, false acceptances, unresolved residuals, candidate evaluations, latency, communication, qualification cost and maintenance. Use held-out task families and equal authority and diagnostic contracts. No hypothesis is established by the synthetic example.

## 10. Registry integration and research boundaries

- [Concept Registry](CONCEPT-REGISTRY.md): semantic identities.
- [Structure Registry](INTELLIGENCE-STRUCTURE-REGISTRY.md): responsibility organization.
- [Method Registry](METHOD-REGISTRY.md): candidate procedures.
- Future IHP, Calling Driver and Echo Contract registries: authorized interface bindings.
- Future IDG and Qualification registries: actual dependencies and scoped evidence.

SISL is the primary research home for secondary structures and boundary compensation; DSMEI owns cross-system qualified interaction. MET (Method Evolution and Transfer) governs generation, execution and verification responsibilities. MTE (Minimal Threshold Evolution) motivates bounded, justified evolution interventions. NCII supports conditional inheritance, FIU recursive composition, EFI open-ended evolution and BUSI collective cooperation and organization. These are research links, not certified interoperability.

## 11. Bottom-up implementation roadmap

R0: maintain stable local identifiers and check cross-registry references. R1: implement typed perspective instances, directional mapping contracts and exhaustive reference oracles. R2: implement indexed sequential differentiation, boundary compensation and delta invalidation. R3: run independent caller and responder processes with authorized IHP exchange and semantic mismatch tests. R4: evaluate learned mapping and phase ordering on held-out task families, including lifecycle costs and failure recovery. Keep each phase separately qualified; do not infer operational readiness from registration.
